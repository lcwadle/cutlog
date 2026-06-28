# CutLog

A self-contained, single-file mobile web app. Everything — HTML, CSS, and JavaScript — lives in **`index.html`**. There is no build step, no framework, and no dependencies.

## How it works

- **Hosting:** Served as a static file by GitHub Pages from the `main` branch root.
- **Data:** All user data is stored in the browser's `localStorage`. There is no backend or database. Data is **device-local** — it lives on the phone/browser that created it and persists across app updates (because it's tied to the site URL, which never changes).
- **Backup:** Use the app's "Copy for Chat" feature to export your data as an off-device backup.

## Live URL

https://lcwadle.github.io/cutlog/

## Update workflow

To ship a change, edit `index.html`, then run:

```bash
git add index.html
git commit -m "Describe your change"
git push
```

GitHub Pages redeploys automatically in about a minute. The URL stays the same, and your `localStorage` data is preserved across updates.

### Replacing the whole file

When you get a new version of `index.html` (e.g. from a chat), just overwrite the existing file, then commit and push with the same three commands above.
