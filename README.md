# Advantech modular BSP demos

This layer holds demo applications and their integration for the Advantech
modular BSP layers (for example
[preprod-meta-modular-bsp-rockchip](https://dev.azure.com/AdvEECC/EECC_Internal/_git/preprod-meta-modular-bsp-rockchip)).
The BSP layers stay minimal and only carry board support; demos, sample
applications and their library configuration live here instead.

## Dependencies

This layer depends on the following layers (all on the `wrynose` branch):

* [openembedded-core](https://git.openembedded.org/openembedded-core) (or poky)

Individual demos may need further layers and a BSP layer for the target
board; see their sections below.

## Building

Set up a build as usual for openembedded-core/poky, add the BSP layer for
your board, the layers above and this layer to `conf/bblayers.conf`, then
enable the demos you want in `conf/local.conf` as described in their
sections.

## Layer structure

```
conf/layer.conf                        layer configuration
recipes-<category>/<recipe>/           recipes, bbappends and their files
```
