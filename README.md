# BOLT Linux Website

The first static website concept for BOLT Linux.

## Stack
- HTML
- CSS
- Vanilla JavaScript
- GitHub Pages-ready (static files only)

## Preview locally
Open `index.html` in a browser, or run a local server from this directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a GitHub repository, for example `bolt-website`.
2. Upload the contents of this folder to the repository root.
3. In repository Settings → Pages, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.
5. Add `BoltOS.org` as the custom domain in Pages settings after registering and configuring the domain's DNS.

## Before public launch
- Replace the placeholder GitHub link in `index.html` with the official project repository.
- Register `BoltOS.org` and configure DNS for GitHub Pages.
- Publish only real release files and verified checksums. The current page clearly marks downloads as unavailable because BOLT has not released an ISO yet.
- Review the copy, privacy requirements, and project contact details.

## Project status
This is an early website prototype. BOLT Linux is not yet a released operating system.


## v0.3 — Scroll reveal
- Added progressive section reveals while scrolling.
- Elements fade in, sharpen from a soft blur, and move gently upward.
- Feature cards reveal with a staggered delay.
- Respects the user's reduced-motion accessibility preference.
