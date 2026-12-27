<div align="center">
  <img src="pics/Icon.png" width="96" height="96" alt="Coursera Helper icon" />
  <h1>Coursera Helper</h1>
  <p>A Chrome side panel for Coursera study work: copy questions as structured JSON, and mark ungraded course items as completed with verified writes.</p>
  <p><a href="README.md"><b>English</b></a> | <a href="README.vi.md"><b>Tiếng Việt</b></a></p>
  <p>
    <img src="https://img.shields.io/badge/Version-2.4-1f2937?style=flat-square" alt="Version 2.4" />
    <img src="https://img.shields.io/badge/Manifest-V3-1f2937?style=flat-square" alt="Manifest V3" />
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

## License

[MIT](LICENSE)
