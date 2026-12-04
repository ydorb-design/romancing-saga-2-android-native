# 03: Qualcomm's own driver (2026-12-04)

Driver: Qualcomm Adreno Vulkan Driver, build `69e13475cb` (12/27/23). Loaded an existing save, no battle reached. This run started with an empty pipeline cache; it read the Turnip run's list of 541 pipeline keys, so its keys file includes them.

## What happened

- Textures flicker in menus and in the game world. Turnip shows neither.
- 30 to 60 fps after startup.
- Crashed after 131 s inside the driver:

```
[dm] CRASH sig=11 addr=0xa8 pc=(vulkan.adreno.so+0x1ed124)
```

That is the same address as a known Triangle Strategy crash on this driver.

## Not tried

`push_desc_qcom_old off` is the likely fix: Triangle Strategy uses it for this crash (5 of 5 runs crashed without it, 11.5 minutes clean with it), and Untitled Goose Game uses it for scenery flicker on older Qualcomm drivers. On Triangle Strategy it also coincided with some missing characters and trees on this driver, and it may cost speed. Brody chose not to test it for now, since Turnip runs well. The profile recommends Turnip.
