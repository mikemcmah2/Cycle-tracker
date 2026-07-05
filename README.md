# Two of Us — Cycle Tracker

Two files: `index.html` and `bloom-icon.svg`. No build step, no Babel, no Tailwind CDN.

## Why this version is different

The JSX/React code has been pre-compiled into plain, widely-compatible JavaScript ahead of time (targeting ES5), so the browser never has to transform anything on the fly. Only two CDN scripts are used — the official React and ReactDOM libraries — nothing else. This was built specifically to fix a Safari/iPadOS compatibility issue with in-browser JSX compilation.

## Deploy on GitHub Pages

1. Put `index.html` and `bloom-icon.svg` at the **root** of the repo.
2. Repo **Settings → Pages** → **Source: Deploy from a branch** → branch `main`, folder `/ (root)`.
3. Wait ~30–60 seconds, then visit your Pages URL.

## Notes

- Password is hashed and stored in `localStorage`; it deters casual snooping, it isn't encryption.
- Cycle/intimacy data lives in `localStorage` in whatever browser you use — no sync between devices.
- If anything ever fails to load, the page will show the exact error as readable text instead of staying blank.
