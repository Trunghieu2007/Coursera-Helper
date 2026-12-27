<div align="center">
  <img src="pics/Icon.png" width="96" height="96" alt="Coursera Helper icon" />
  <h1>Coursera Helper</h1>
  <p>A Chrome side panel for Coursera study work: copy questions as structured JSON, and mark ungraded course items as completed with verified writes.</p>
  <p><a href="README.md"><b>English</b></a> | <a href="README.vi.md"><b>Tiếng Việt</b></a></p>
  <p>
    <img src="https://img.shields.io/badge/Version-2.4-1f2937?style=flat-square" alt="Version 2.4" />
    <img src="https://img.shields.io/badge/Manifest-V3-1f2937?style=flat-square" alt="Manifest V3" />
    <img src="https://img.shields.io/badge/Permissions-3-1f2937?style=flat-square" alt="Three permissions" />
    <img src="https://img.shields.io/badge/Storage-Local%20Only-1f2937?style=flat-square" alt="Local storage only" />
    <img src="https://img.shields.io/badge/License-MIT-1f2937?style=flat-square" alt="MIT License" />
  </p>
</div>

## Preview

| Light | Dark |
| :---: | :---: |
| <img src="pics/Lightmode.png" alt="Light mode side panel" width="280" /> | <img src="pics/Darkmode.png" alt="Dark mode side panel" width="280" /> |

## What it does

- **Copy questions.** Reads the quiz or assignment page (including the cross-origin quiz widget frame) into structured JSON: question text, choices, type, LaTeX math, fenced code with its language, image links, tables, and text already typed. Optionally prepends two short answer-format lines for the AI model you already use. Nothing is solved or submitted, and no AI key is stored.
- **Complete ungraded items.** Marks lecture videos, readings, discussions, practice items, labs and ungraded app items through Coursera's own API, one item at a time. Every write is read back through Coursera's progress list: an item counts as completed only when the read-back agrees, otherwise it is reported as unverified or failed.
- **Keep a hard boundary around graded work.** Quizzes, exams, graded assignments, peer review and certificate state are never touched. *Check graded apps* is read-only.

## Side panel

- **Dashboard** merges account, learning progress and course progress into one widget with a single state pill (`Not synced` / `Syncing` / `Synced`). The *User information* frame always shows; *Learning progress* and *Course progress* appear independently only after their own fresh read succeeds, and hide again when unsynced (including on initial load). Progress frames include a bar, percentage and per-type breakdown.
- **Quick actions** has the copy button and a split skip row: *Skip sequentially* on the left, *Skip instantly* on the right. Both run the same six ungraded completion modules in order; the pressed button sets the pace for that run without changing the saved Skip mode.
- **Standalone skip modules** has seven buttons in three even pairs plus a full-width centered *Check graded apps*: `Skip videos | Skip readings`, `Skip discussions | Skip labs`, `Skip practice items | Skip ungraded labs`, `Check graded apps`. Every button reports progress in the status dock at the bottom.
- **Narrow square-ish corners (3px)**, blue-tick checkboxes, and small 16px fold buttons; every collapsed state is remembered.

## Settings

| Setting | Default | Meaning |
| :--- | :--- | :--- |
| **Auto copy** | Off | Copies questions automatically when a lesson or assignment page opens. |
| **Include sample prompt** | On | Prepends the two answer-format lines before the JSON array; off copies only the raw JSON. |
| **Skip mode for standalone modules** | Step by step | `Step by step` waits between items; `Instant` removes that pause. Requests are always sequential, never parallel. |
| **Language** | English | Switches the panel and run notices between English and Vietnamese. |
| **Appearance** | System | System / Light / Dark; the toolbar icon follows the choice. |

Always on and hidden from settings: a **3-second wait** before auto copy, **auto reload after skip** (reloads the Coursera tab once after a run finishes, never mid-run), and **auto info update** (refreshes the Dashboard when you open or switch Coursera tabs).

## Install

1. Clone or download this repository.
2. In Chrome/Chromium, open `chrome://extensions/` and enable **Developer mode**.
3. Click **Load unpacked** and select this folder. Chrome 116+ is required.
4. Click the toolbar icon to open the side panel, then open a Coursera course or quiz page.
5. After an extension update, reload the extension and reload the Coursera tab once.

## Privacy

Permissions are `storage`, `clipboardWrite` and `sidePanel`; content scripts run on `https://*.coursera.org/*` and the quiz widget frame host `d10o6em2qtnr4q.cloudfront.net` (read-only). Nothing is sent to a third-party server, no AI key is stored, no cookie is read, and no analytics or remote configuration is used. Account details stay in panel memory only.

## Files

```text
manifest.json   MV3 manifest                 popup.html/css/js   Side panel UI and settings
background.js   Side panel + toolbar icon    content.js          Question extraction, clipboard, account
overview.js     Dashboard progress readers   video.js            Lecture video completion
readings.js     Reading completion           discussions.js      Discussion reply
plugins.js      Practice / lab / LTI         skipall.js          Skip-everything orchestrator
pics/           README preview images        icons/              Toolbar icons
```

The source ships unminified; there is no build step and no dependency to install.

## Notes

For education and research only. Automated completion does not meet the Coursera Honor Code; locked items are left alone, and graded work is never modified. Not affiliated with Coursera.

## License

[MIT](LICENSE)
