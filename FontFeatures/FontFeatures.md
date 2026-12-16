---
name: Library/tokataka/FontFeatures/FontFeatures
tags: meta/library
---

```space-lua
-- boot: true
config.define("font-features.editor", {
  type = "string",
  default = "",
  description = "Comma-separated OpenType features for page text, e.g. kern, liga. Leave empty for the font defaults.",
  ui = { category = "Appearance", label = "Editor Font Features" },
})

config.define("font-features.code", {
  type = "string",
  default = "",
  description = "Comma-separated OpenType features for code, e.g. calt, ss01. Leave empty for the font defaults.",
  ui = { category = "Appearance", label = "Code Font Features" },
})
```

```space-lua
-- priority: -1
local style = js.window.document.documentElement.style
for _, slot in ipairs({ "editor", "code" }) do
  local features = {}
  for item in config.get("font-features." .. slot):gmatch("[^,]+") do
    local feature = item:trim():gsub("^(%w+)", '"%1"')
    if js.window.CSS.supports("font-feature-settings", feature) then
      table.insert(features, feature)
    end
  end
  style.setProperty("--tokataka-" .. slot .. "-font-features", table.concat(features, ", "))
end
```

```space-style
#sb-main .cm-editor .cm-content {
  font-feature-settings: var(--tokataka-editor-font-features, normal);
}

#sb-main .cm-editor :is(.sb-code, code, .sb-line-fenced-code, .sb-line-code, .sb-frontmatter, .sb-lua-directive-source, .sb-line-tbl:not(:has(.sb-table-widget))) {
  font-feature-settings: var(--tokataka-code-font-features, normal);
}
```
