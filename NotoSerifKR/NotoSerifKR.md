---
name: Library/tokataka/NotoSerifKR/NotoSerifKR
tags: meta/library
files:
  - NotoSerif-VariableFont_wdth,wght.woff2
  - NotoSerif-Italic-VariableFont_wdth,wght.woff2
  - NotoSerifKR-VariableFont_wght.woff2
  - OFL.txt
---

```space-lua
-- boot: true
local regular = "Library/tokataka/NotoSerifKR/NotoSerif-VariableFont_wdth,wght.woff2"
local italic = "Library/tokataka/NotoSerifKR/NotoSerif-Italic-VariableFont_wdth,wght.woff2"
local kr = "Library/tokataka/NotoSerifKR/NotoSerifKR-VariableFont_wght.woff2"

config.set("fonts.available.noto-serif-kr", {
  name = "Noto Serif KR",
  family = "Noto Serif KR",
  kind = "serif",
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
