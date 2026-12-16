# DRGmod-AllDescriptionMedia

Preview animations (`.gif`) and screenshots embedded in the [mod.io](https://mod.io/g/drg) descriptions of **AdvinxCNN**'s *Deep Rock Galactic* mods.

用于托管 **AdvinxCNN** 发布的《深岩银河》(Deep Rock Galactic) 各模组在 [mod.io](https://mod.io/g/drg) 介绍页中引用的演示动图（`.gif`）与配图。

## Layout / 目录结构

Files are grouped by mod directory (`<ModName>/<file>.gif`) and referenced via commit-pinned `raw.githubusercontent.com` URLs:

```text
https://raw.githubusercontent.com/AdvinxCNN/DRGmod-AllDescriptionMedia/<commit-sha>/<ModName>/<file>.gif
```

> Regular Git blobs only (do **not** enable Git LFS, as `raw.githubusercontent.com` serves LFS text pointers rather than binary image data).
