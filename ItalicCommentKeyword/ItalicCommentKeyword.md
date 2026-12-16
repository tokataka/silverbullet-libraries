---
name: Library/tokataka/ItalicCommentKeyword/ItalicCommentKeyword
tags: meta/library
---

```space-lua
-- boot: true
config.define("italic-comment-keyword.enabled", {
  type = "boolean",
  default = false,
  description = "Show comments and keywords in italics inside fenced code blocks.",
  ui = { category = "Editor", label = "Italic Comments and Keywords" },
})
```

```space-lua
-- priority: -1
js.window.document.documentElement.classList.toggle("tokataka-italic-comment-keyword", config.get("italic-comment-keyword.enabled"))
```

```space-style
html.tokataka-italic-comment-keyword #sb-main .cm-editor .sb-line-fenced-code :is(.sb-comment, .sb-keyword) {
  font-style: italic;
}
```
