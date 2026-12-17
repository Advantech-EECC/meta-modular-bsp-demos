# Advantech modular BSP demos

This layer holds demo applications and their integration for the Advantech
modular BSP layers (for example
[preprod-meta-modular-bsp-rockchip](https://dev.azure.com/AdvEECC/EECC_Internal/_git/preprod-meta-modular-bsp-rockchip)).
The BSP layers stay minimal and only carry board support; demos, sample
applications and their library configuration live here instead.

## Dependencies

This layer depends on the following layers (all on the `wrynose` branch):

* [openembedded-core](https://git.openembedded.org/openembedded-core) (or poky)
* [meta-oe](https://git.openembedded.org/meta-openembedded) (`meta-openembedded/meta-oe`)

The demos target specific SoCs and need the BSP layer for the board; see
their sections below.

## Building

Set up a build as usual for openembedded-core/poky, add the BSP layer for
your board, the layers above and this layer to `conf/bblayers.conf`, then
enable the demos you want in `conf/local.conf` as described in their
sections.

## LVGL

[LVGL](https://lvgl.io/) v9.4 from meta-oe (`lvgl_9.4.0.bb`) is configured for
the RK3568 by `recipes-graphics/lvgl/lvgl_%.bbappend`
(applied only when `rk3568` is in `MACHINEOVERRIDES`; other machines get the
plain meta-oe recipe). LVGL applications can run in two ways, chosen at
runtime:

* **Wayland:** as a client of Weston (`core-image-weston`), next to other
  applications. Pointer, touch and keyboard come from the compositor.
* **DRM/KMS:** directly on the display without a compositor (e.g.
  `core-image-base`), with evdev input.

**Enabling it in an image.** Add this layer (and meta-oe) to `bblayers.conf`,
then in `local.conf`:

```
EXTRA_IMAGE_FEATURES += "lvgl"
```

This installs `packagegroup-advantech-lvgl`: `liblvgl`, `liblvgl_demos` and
the `lvgl-demo` widgets demo. Nothing is added to images by default.
Applications build against the installed library with
`DEPENDS += "lvgl"` and `pkg-config lvgl` (headers in `/usr/include/lvgl`,
including the generated `lv_conf.h`).

**Build options** (`PACKAGECONFIG` of `lvgl`; defaults follow the distro
features):

| Option      | Default                | Effect |
| ----------- | ---------------------- | ------ |
| `drm`       | on                     | DRM/KMS display backend (meta-oe default) |
| `egl`       | with `opengl`          | DRM backend presents through EGL/OpenGL ES on a GBM surface (Mali-G52, Mesa panfrost from meta-rockchip's `mesa.bbappend`); without it, software rendering into DRM dumb buffers |
| `wayland`   | with `wayland`         | Wayland client backend |
| `gles-draw` | off                    | OpenGL ES draw unit (GPU drawing); needs `egl`, not possible with `wayland` |
| `libinput`  | off                    | libinput input driver in addition to evdev |

Change them in `local.conf`, e.g. `PACKAGECONFIG:remove:pn-lvgl = "egl"` for
pure software rendering, or `PACKAGECONFIG:append:pn-lvgl = " gles-draw"`
together with `PACKAGECONFIG:remove:pn-lvgl = "wayland"`.

Rendering notes for LVGL v9.4:

* Drawing is done on the CPU with 4 draw threads unless `gles-draw` is
  enabled. With `egl`, the GPU presents the frames.
* The Wayland backend renders into shared-memory (`wl_shm`) buffers; its
  DMA-buffer path needs NXP G2D. Weston composites the window on the GPU.
* The OpenGL ES draw unit is registered for every display and needs a GL
  context, so it cannot be combined with the Wayland backend.
* There is no NanoVG renderer before v9.5.

The configuration is in Kconfig fragments next to the bbappend
(`lvgl/rk3568/*.cfg`, LVGL v9.4 symbol names). The bbappend also carries two
small patches for v9.4: a Kconfig "Linux DRM rendering backend" choice, as
found in LVGL master, and a Wayland fix for windows that the compositor
configures larger than requested (full screen, kiosk shell). LVGL asserts
abort the process instead of looping forever. Check the resulting
configuration in `/usr/include/lvgl/lv_conf.h` of the SDK or sysroot.

**Running the demo.** `lvgl-demo` picks the backend automatically:

* **Wayland,** if `WAYLAND_DISPLAY` is set or Weston's socket
  `/run/wayland-0` exists. This is the `core-image-weston` case, also from a
  root shell on the serial console. It opens a full-screen window.
* **DRM/KMS** otherwise. This needs exclusive access to the display, so
  stop Weston first (`systemctl stop weston.socket weston.service`).

```sh
lvgl-demo                                      # Wayland under Weston, else DRM/KMS
LV_BACKEND=drm LV_DRM_CONNECTOR=<id> LV_EVDEV_DEVICE=/dev/input/eventN lvgl-demo
```

| Variable                | Default                    | Meaning |
| ----------------------- | -------------------------- | ------- |
| `LV_BACKEND`            | auto                       | `wayland` or `drm` |
| `LV_WAYLAND_FULLSCREEN` | `1`                        | `0` for a normal window |
| `LV_WAYLAND_SIZE`       | `800x480`                  | window size |
| `LV_DRM_DEVICE`         | first card with connectors | DRM card, e.g. `/dev/dri/card0` (the VOP2 `rockchip` card, not the panfrost render node) |
| `LV_DRM_CONNECTOR`      | first connected connector  | DRM connector id, for HDMI vs. LVDS |
| `LV_EVDEV_DEVICE`       | auto                       | pointer/touch device for DRM (default: all pointer/touch devices, also ones plugged in later), `none` to disable |

**HDMI vs. LVDS.** Under Weston, the outputs are Weston's: the window opens
on the output Weston chooses. For DRM/KMS, take the connector ids of
`HDMI-A-1` and `LVDS-1` from `modetest -M rockchip -c`. LVDS needs the
`lvds` overlay (see "RSB-4810 LVDS panel" in the
[rockchip BSP README](https://dev.azure.com/AdvEECC/EECC_Internal/_git/preprod-meta-modular-bsp-rockchip?path=/README.md)). Find the
touchscreen's `eventN` in `/proc/bus/input/devices`.

**Kiosk use.** For a single full-screen LVGL application under Weston, use
Weston's kiosk shell, which shows every window full screen without a
panel. In `/etc/xdg/weston/weston.ini`:

```
[core]
shell=kiosk-shell.so
```

With the default desktop shell, the full-screen request is acknowledged,
but in tests with Weston 13 the window kept its normal position. The board's
Weston 15 is untested.

To start the demo at boot, install `lvgl-demo-service` (not part of the
packagegroup). Set the variables with `systemctl edit lvgl-demo`, then run
`systemctl enable --now lvgl-demo`.

**Known limitations.**

* LVGL has no draw unit for the Rockchip RGA 2D engine.
* With DRM/KMS: one LVGL display per DRM device. The LVGL DRM driver opens
  the card as DRM master and drives a single connector/CRTC, so HDMI and
  LVDS cannot be driven as two LVGL displays at the same time, and not while
  Weston or X owns the device.
* Not yet tested on RSB-4810 hardware. The Wayland backend was tested
  against a headless Weston (window and full screen under the kiosk shell);
  the DRM/KMS and EGL paths only built.

## Layer structure

```
conf/layer.conf                        layer configuration
recipes-graphics/lvgl/                 lvgl bbappend (per-SoC .inc, Kconfig
                                       fragments, patches), lvgl-demo
recipes-graphics/packagegroups/        packagegroup-advantech-lvgl
```
