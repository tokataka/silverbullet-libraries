---
name: Library/tokataka/CascadiaCode/CascadiaCode
tags: meta/library
files:
  - CascadiaCode.woff2
  - CascadiaCodeItalic.woff2
  - OFL.txt
---

```space-lua
-- boot: true
local regular = "Library/tokataka/CascadiaCode/CascadiaCode.woff2"
local italic = "Library/tokataka/CascadiaCode/CascadiaCodeItalic.woff2"

config.set("fonts.available.cascadia-code", {
  name = "Cascadia Code",
  family = "Cascadia Code, ui-monospace, monospace",
  kind = "mono",
  license = "OFL-1.1",
  faces = {
    { src = regular, weight = 350 },
    { src = regular, weight = 700 },
    { src = italic, weight = 350, style = "italic" },
    { src = italic, weight = 700, style = "italic" },
  },
})
```
