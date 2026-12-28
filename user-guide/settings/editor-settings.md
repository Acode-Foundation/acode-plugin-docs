# Editor Settings

Customize the CodeMirror editor used by Acode.

## Text & Layout

| Setting | Description | Allowed Values / Notes | Default |
| :------ | :---------- | :--------------------- | :------ |
| **Renderer** | How code is drawn. **Canvas** uses the GPU for smoother scrolling in large files. It is experimental, and some plugins may not work with it. Applies after a reload. | `DOM`, `Canvas (experimental)` | `DOM` |
| **Editor Font** | Font family used in editor. | Any installed editor font | `Roboto Mono` |
| **Font Size** | Editor text size. | CSS size string (e.g. `12px`) | `12px` |
| **Line Height** | Line spacing in editor. | `1.0` to `2.0` | `1.4` |
| **Text Wrap** | Wrap long lines in editor viewport. | On/Off | `Off` |
| **Word wrap indentation** | Where wrapped text starts. | None, same as the line, or one or two levels deeper | Same as the line |

## Editing

| Setting | Description | Allowed Values / Notes | Default |
| :------ | :---------- | :--------------------- | :------ |
| **Autosave** | Auto-save after delay. | `0` (off) or `>= 1000` ms | `0` |
| **Soft Tab** | Insert spaces instead of tab character. | On/Off | `On` |
| **Tab Size** | Visual/indent tab width. | `1` to `8` | `2` |
| **Format on Save** | Runs selected formatter on save. | On/Off | `Off` |
| **Max file size (MB)** | Ask before opening files larger than this. Files over 500 MB can't be opened. | `1` to `100` | `12` |

## Assistance

| Setting | Description | Allowed Values / Notes | Default |
| :------ | :---------- | :--------------------- | :------ |
| **Live Autocompletion** | Suggest completions while typing. | On/Off | `On` |
| **Local word completion** | Suggest words from the current file. | On/Off | `On` |
| **Language package completion** | Suggest keywords and snippets for the language. | On/Off | `On` |
| **Recommend extensions** | Suggest plugins when a file opens as plain text because its language isn't supported. | On/Off | `On` |
| **Use Emmet** | Expand Emmet abbreviations. | On/Off | `On` |
| **Auto close tags** | Insert closing tags in HTML-like files. | On/Off | `On` |
| **Auto rename tags** | Rename the matching tag while editing HTML-like tags. | On/Off | `On` |
| **Color Preview** | Inline color swatches for color values. | On/Off | `On` |

## Guides & Indicators

| Setting | Description | Allowed Values / Notes | Default |
| :------ | :---------- | :--------------------- | :------ |
| **Show Line Numbers** | Show line number gutter. | On/Off | `On` |
| **Relative Line Numbers** | Show relative numbers from cursor line. | On/Off | `Off` |
| **Lint Gutter** | Show diagnostics markers in gutter (LSP-related). | On/Off | `On` |
| **Show Spaces** | Show spaces/tabs/trailing whitespace markers. | On/Off | `Off` |
| **Indent Guides** | Show indentation guide lines. | On/Off | `Off` |
| **Rainbow Brackets** | Color bracket pairs with nested colors. | On/Off | `On` |
| **Fade Fold Widgets** | Folds gutter icons fade until hover. | On/Off | `Off` |

## Cursor & Selection

| Setting | Description | Allowed Values / Notes | Default |
| :------ | :---------- | :--------------------- | :------ |
| **Show share button** | Show a share button in the selection menu. | On/Off | `On` |
| **Shift click selection** | Extend the selection with Shift + tap or click. | On/Off | `On` |
| **Line Based RTL Switching** | Per-line right-to-left direction support. | On/Off | `Off` |

## Canvas Renderer

These settings appear only when **Renderer** is set to **Canvas**.

| Setting | Description | Allowed Values / Notes | Default |
| :------ | :---------- | :--------------------- | :------ |
| **Canvas backend** | Graphics API used for drawing. Applies after a reload. | `Auto (WebGL2)`, `WebGL2`, `WebGPU` | `Auto` |
| **Sticky scroll** | Keep the first lines of the surrounding functions, classes and blocks pinned at the top while scrolling. | On/Off | `Off` |
| **Sticky scroll lines** | The most lines sticky scroll can pin. | `1` to `10` | `5` |
| **Gutter markers** | Where lint and other markers go. | One column, a column per gutter, or over line numbers | One column |
| **Cursor blink rate** | Length of one blink. `0` keeps the cursor steady. | `0` to `10000` ms | `1200` |

## Scroll Settings (Sub-page)

The **Scroll Settings** item opens a sub-page.

| Setting | Description | Values | Default |
| :------ | :---------- | :----- | :------ |
| **Scroll speed** | How far a fling or a mouse wheel turn scrolls. Canvas renderer only. | Slow, Normal, Fast, Fast x2 | Normal |
| **Scrollbar Size** | Width of editor scrollbars. | `5`, `10`, `15`, `20` px | `20` |
| **Scrollbar height** | Height of the scrollbar handle. | `20` to `60` px | `50` |
| **Scroll past end** | Empty space after the last line. | None, Small, Medium, Full | Medium |
| **Horizontal scroll margin** | Empty space after the longest line when text wrap is off. | `0` px or more | `50` |

## Notes

- The cursor controller is in [App Settings](./app-settings#quicktools).
- **Lint Gutter** visibility is tied to diagnostics UI from active language servers (LSP).
