# My SilverBullet Repository

In SilverBullet, open `Workbench: Libraries`, select **Add repository…**, and enter the URI below. Then install the libraries you want from **Available**.

```text
https://github.com/tokataka/silverbullet-libraries/blob/main/REPO.md
```

| Library | Configuration |
| --- | --- |
| Noto Sans KR | `fonts.editor` → `noto-sans-kr` |
| Noto Serif KR | `fonts.editor` → `noto-serif-kr` |
| Cascadia Code | `fonts.code` → `cascadia-code` |
| Font Features | `font-features.editor` and `font-features.code` → empty by default |
| Italic Comments and Keywords | `italic-comment-keyword.enabled` → `true` by default |

Select your fonts under **Configuration → Appearance** or set them in `Library/Config.md`.

```space-lua
config.set("fonts.editor", "noto-sans-kr")
config.set("fonts.code", "cascadia-code")
```

## Font features and italics

Both libraries work independently with any font.

- **Appearance → Editor Font Features** and **Code Font Features** accept comma-separated OpenType tags such as `kern, liga` or `calt, ss01`. You can also use CSS values such as `"liga" 0`. Leave either field empty to use that font's defaults.
- **Editor → Italic Comments and Keywords** shows comments and keywords in italics inside fenced code blocks. It is on by default.

For cursive italics in Cascadia Code, set **Code Font Features** to `calt, ss01`.

## Licenses

The library definitions, styles, and documentation are covered by the [MIT License](LICENSE).

The bundled fonts retain their original **SIL Open Font License 1.1**. Each font library includes the copyright notices and license text for its fonts.

- [Noto Sans and Noto Sans KR](NotoSansKR/OFL.txt)
- [Noto Serif and Noto Serif KR](NotoSerifKR/OFL.txt)
- [Cascadia Code](CascadiaCode/OFL.txt)
