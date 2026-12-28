<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg">
    <img src="assets/wordmark.svg" width="280" alt="Page Right">
  </picture>
</h1>

Review GitHub pull requests one after another, and see which ones you've already seen.

Keyboards have Page Up and Page Down. This browser extension adds the one that was missing: press `]` and the next pull request in your list opens. Press `[` to go back.

<p>
  <img src="docs/next.png" width="49%" alt="Press ] for the next pull request. A bar at the bottom of the page has Prev, Next and your place in the list.">
  <img src="docs/preview.png" width="49%" alt="See what's next before you open it. Hovering over Next shows the pull requests on either side, with their size, review state and description.">
  <img src="docs/list.png" width="49%" alt="Follow the list you came from. Clicking the middle of the bar shows the whole list, with the same filters and order.">
  <img src="docs/settings.png" width="49%" alt="Pick the look you like. Settings for the look, highlighter color, size, corners and position of the bar.">
</p>

If you open a pull request from a link instead of a list, the bar follows the repository's open pull requests, newest first.

It uses the GitHub login you already have, and sends nothing to anyone but GitHub. See [PRIVACY.md](PRIVACY.md).

## Install

### Chrome, Edge, Brave and other Chromium browsers

<p>
  <a href="https://chromewebstore.google.com/detail/geapekadklffahcjheklkkmjemmcimmm"><img src="assets/chrome-web-store-badge.png" height="48" alt="Available in the Chrome Web Store"></a>
  &nbsp;&nbsp;
  <a href="https://microsoftedge.microsoft.com/addons/detail/hlkihkmhofecjmdogngnfbejjhihbkon"><img src="assets/microsoft-edge-badge.png" height="48" alt="Get it from Microsoft Edge"></a>
</p>

In Edge, use the Microsoft Edge link. In Chrome, Brave, Opera, Vivaldi and other Chromium browsers, use the Chrome Web Store.

### Firefox

It isn't in the Firefox store yet, so for now you build it yourself with [Node.js](https://nodejs.org) 24 or later. You need Firefox 140 or later.

```sh
git clone https://github.com/ttebify/page-right.git
cd page-right
npm install
npm run build:firefox
```

In `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on** and choose `.output/firefox-mv3/manifest.json`. Firefox removes it when you quit.

### After installing

Reload any GitHub tabs that are already open.

## Limits

- On `github.com/pulls`, Prev and Next cover only the page of results you clicked from.
- It relies on GitHub's HTML, which can change without notice. If something breaks, please [open an issue](https://github.com/ttebify/page-right/issues).
- It doesn't support GitHub Enterprise Server.

---

[Contributing](CONTRIBUTING.md) · [MIT license](LICENSE) · Icons from [Octicons](https://github.com/primer/octicons), also MIT · Page numbers in [Besley](https://github.com/indestructible-type/Besley), under the [SIL Open Font License](public/fonts/Besley-OFL.txt)

This is an independent project. It is not made or endorsed by GitHub.
