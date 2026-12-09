# HSE Tool Template

A starter template for free, single-file HSE governance tools by Taner Cetinkaya.

Every tool built from it shares the same design language and the same basic behaviour:

* One `index.html` file. No login, no backend, no database, no external libraries.
* Data stays in the user's browser (localStorage), saved automatically.
* Export and import JSON, export CSV, print or save as PDF.
* Mobile-first layout that widens to a two-column view on desktop.
* Light, dark and automatic colour modes.
* A consistent status scheme: green, amber, red, blue and grey.

## Live demo

https://tanercetinkaya-hse.github.io/hse-tool-template/

## Starting a new tool

1. Copy `index.html` into a new repository.
2. Edit the `CONFIG` block at the top of the script:
   * `name`, `tagline`, `version`
   * `storageKey`, which must be unique for each tool
   * `details`, the header fields of a record
   * `item`, the fields of each register item
   * `disclaimer`
3. Replace or extend the Register card with the tool's own logic. Keep the shell, the design tokens and the credit.
4. Before publishing, add the link preview tags (`og:*`) and a 1200 × 627 `preview.png`.

## Built-in governance rules

* An item cannot be closed without evidence.
* Overdue items (open and past their due date) are flagged automatically.
* CSV export protects against spreadsheet formula injection.
* All user and imported text is escaped before display.

## Design tokens

| Token | Light | Use |
|---|---|---|
| `--nav` | `#1c2a36` | Top bar |
| `--primary` | `#26384a` | Main buttons |
| `--accent` | `#157a74` | Highlights, progress, focus |
| `--ink` / `--muted` | `#17212b` / `#607080` | Text |
| `--bg` / `--panel` | `#f4f6f8` / `#ffffff` | Page and cards |
| `--radius` | `10px` | Cards; `7px` for controls |
| Font | Arial, Helvetica, sans-serif | System fonts only |

## Disclaimer

Prototype for practical use and demonstration. It is not a certified management system and does not replace legal advice or authority requirements.

## Author

Taner Cetinkaya
https://www.linkedin.com/in/tanercetinkaya/
