# Georges River Creates

A staff reference site for a library's creative collections and spaces: the Digital Tool Library, the Musical Instrument Collection, in-house equipment kits, Canva packs, the Media Lab and the Sound Booth. Staff can browse items by category, read item details and lending conditions, check FAQs and terms, and search across everything.

> **Prototype.** This is a portfolio prototype built for Georges River Libraries staff. It is not an official Georges River Council service. Item details are sample data written into the page; check current policies and fees before relying on them.

Live site: https://cwrigh13.github.io/Georges-River-Creates/ (served from the `main` branch)

## What it does

- **Navigation** by collection, space, FAQ and terms, with collapsible sub-menus.
- **Item pages** with descriptions, contents, loan conditions and, where they exist, links to the Spydus catalogue and manufacturer manuals.
- **Search** across all items, spaces and events as you type.
- **Quick Answers.** Type a question and the page shows a prepared answer when your question contains a matching keyword (for example "booking" or "sound booth"). It is keyword matching against a fixed list. It is not AI and does not understand questions.
- **Issues board** (`issues.html`). A simple board for logging problems with items. Issues are kept in the browser's local storage only: they are not shared between computers or staff.
- **Report an issue.** Opens the user's email program with a pre-filled message to the address in `REPORT_ISSUE_EMAIL` near the top of the script in `index.html`. It is set to a placeholder (`creative-spaces@example.org`); change it before use.

## What it does not do

- No database or back end. All item data is the `mockData` object in `index.html`.
- No live loan status. Availability links go to the Spydus catalogue where an item has one.

## Run it locally

No build step. The pages load Tailwind CSS from the Tailwind Play CDN, so an internet connection is needed.

```bash
git clone https://github.com/cwrigh13/Georges-River-Creates.git
cd Georges-River-Creates
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly in a browser also works.

## Publishing

GitHub Pages serves the root of the `main` branch (Settings > Pages > Deploy from a branch, `main`, `/ (root)`). GitHub Actions is turned off for this account, so no workflow runs on push.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: markup, styles, sample data and script |
| `issues.html` | Browser-only issues board |
| `images/` | Equipment and space photos |

## Built with

HTML, Tailwind CSS (Play CDN) and plain JavaScript.

## Author

Built by [Court Laszlo Wright](https://www.cwrigh13.com/).

## Licence

MIT. See [LICENSE](LICENSE).
