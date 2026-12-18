# Ribbon Studio

A single-file rich text editor and reusable ribbon interface built with HTML, CSS and vanilla JavaScript. Write offline, navigate by heading, save local versions and export a finished document. All editor code and styles live in [index.html](./index.html).

## Quick start

1. Open [index.html](./index.html) on GitHub and choose **Download raw file**, or clone the repository with the command below.
2. Open `index.html` in a modern browser. No package installation, build step or server is required.
3. Replace the starter text with your own. Press **Ctrl+K** and type `table` to try the command palette.

```sh
git clone https://github.com/kai9987kai/Ribbon-Bar-Template.git
```

On a small screen, use **Jump to document** to skip the expanded ribbon. Use the menu button to collapse it while writing.

## Explore the ribbon

| Tab | What you can do |
| --- | --- |
| Home | Format text and headings, change fonts and colours, align paragraphs, create lists, undo and redo edits. |
| Insert | Add tables, links, local images, shapes, dividers, dates, callouts and starter sections. |
| View | Switch between light, dark and system themes, choose an accent colour, adjust zoom from 70% to 140% and enter focus mode. |
| Review | Check word count and estimated reading time, export HTML or reset the document. |

## Writing tools

| Tool | How to use it |
| --- | --- |
| **Outline** | Apply heading styles in Home, then select a heading in the panel to jump to it. The panel recognises H1 through H6. |
| **Find & replace** | Search for literal text, optionally match case, then replace one occurrence or all matches. Leave the replacement empty to delete matches. |
| **Versions** | Choose **Save version** to keep a snapshot. Select a timestamp and confirm to restore it. |
| **Set word goal** | Enter a target to see the live word count, progress bar and remaining words. |
| **Export TXT** | Download the document as plain text. Choose **Export HTML** for a formatted copy or use **Print** for the browser’s print dialog. |

Search works within individual text nodes. For example, a phrase that starts in normal text and ends in bold may be split across nodes and missed. Browsers with CSS Custom Highlights support highlight up to 5,000 matches at once.

## Keyboard shortcuts

Use **Command** in place of **Ctrl** on macOS for the palette, document search and save shortcuts.

| Shortcut | Action |
| --- | --- |
| Ctrl+K | Open the command palette |
| ↑ / ↓, then Enter | Select and run a palette command |
| Ctrl+Shift+F | Open Find & replace |
| Enter / Shift+Enter | Move to the next or previous result in the search field |
| Ctrl+S | Save the current draft locally |
| Ctrl+B / Ctrl+I / Ctrl+U | Toggle bold, italic or underline while editing |
| Escape | Dismiss the palette or close a focused writing panel |

## Saving and recovering work

**Save Draft** in the top bar updates a single working copy. **Save version** keeps a separate snapshot you can return to. The editor autosaves about 700 ms after typing stops and keeps up to eight snapshots. Replacing text or restoring a version first captures the current document. To reverse a bulk replacement, open **Versions** and select the snapshot from just before the change.

Drafts, versions and preferences use browser storage. They do not sync across devices. Opening a local file from a different path or browser profile can give you a separate storage area. Clearing site data can remove your work.

If a save fails, **export HTML before closing the tab**. Embedded pictures can fill browser storage quickly, especially when several versions contain them. Keep independent copies of important documents.

## Customise the template

### Add a command to the ribbon and palette

Place a button inside an existing ribbon group in `index.html`.

```html
<button type="button" class="ribbon-button-large" data-command="insertNote">
  <span class="ribbon-button-text">Insert note</span>
</button>
```

Register the same ID after the `commands` array is defined and before `initialize()` runs. The palette uses the command label, and the ribbon uses the button’s `data-command` attribute.

```js
commands.push({
  id: 'insertNote',
  label: 'Insert note',
  hint: '',
  run: () => insertHtmlAtCursor('<p><strong>Note</strong> — </p>')
});
```

### Adapt the layout and defaults

- **New tab** — Add a `.ribbon-tab` button inside `.ribbon-tabs` and a corresponding `.ribbon-content` panel inside `.ribbon-sections`. Match `data-tab` with `data-tab-content`. Link the IDs using `aria-controls` and `aria-labelledby`, and follow the existing inactive tabs’ keyboard and visibility attributes.
- **Starter content** — Edit both the initial `#editor` markup and `defaultDocument` so first use and reset show the same content. A stored draft takes precedence on reload.
- **Accent colour** — Update the CSS variables in `:root`, the colour input and the fallback in `loadAccent()`. A saved preference overrides the default.
- **Multiple editors on one origin** — Give each editor a distinct storage prefix. Check `storageKeys`, `historyKey` and the `advancedRibbon.goal` references to avoid sharing drafts and settings unintentionally.

## Browser and security notes

Formatting uses `contenteditable` and the deprecated `document.execCommand()` API. Editing behaviour can vary by browser. Clipboard access may require permission or a secure context. If the Paste button is blocked, use the browser’s usual paste shortcut.

The editor stores and renders HTML. Before adapting it for shared documents or external imports, sanitise untrusted markup and validate link and image URLs. Browser storage is accessible to scripts running on the same origin.

## Licence

[GNU General Public License, version 3](./LICENSE).
