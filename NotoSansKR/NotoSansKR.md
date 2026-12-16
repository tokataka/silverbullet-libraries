---
name: Library/tokataka/NotoSansKR/NotoSansKR
tags: meta/library
files:
  - NotoSans-VariableFont_wdth,wght.woff2
  - NotoSans-Italic-VariableFont_wdth,wght.woff2
  - NotoSansKR-VariableFont_wght.woff2
  - OFL.txt
---

```space-lua
-- boot: true
local regular = "Library/tokataka/NotoSansKR/NotoSans-VariableFont_wdth,wght.woff2"
local italic = "Library/tokataka/NotoSansKR/NotoSans-Italic-VariableFont_wdth,wght.woff2"
local kr = "Library/tokataka/NotoSansKR/NotoSansKR-VariableFont_wght.woff2"

config.set("fonts.available.noto-sans-kr", {
  name = "Noto Sans KR",
  family = "Noto Sans KR",
  kind = "sans",
  license = "OFL-1.1",
  faces = {
    { src = kr, weight = 400 },
    { src = kr, weight = 700 },
    { src = regular, weight = 400 },
    { src = regular, weight = 700 },
    { src = italic, weight = 400, style = "italic" },
    { src = italic, weight = 700, style = "italic" },
  },
})
```
