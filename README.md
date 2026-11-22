# Stream Deck Download Center

This directory is reserved for the separate Download Center website. Keep all
website source and assets inside `streamdeck-download-center/`; do not move
website code into `android-app/` or `windows-companion/`.

The website is a standalone static download center. Its `latest.json` contains
the public Android and Windows release metadata displayed by `index.html`.

## Local preview

Serve this directory with any static server:

```powershell
python -m http.server 4173
```

Then open `http://127.0.0.1:4173/`. The page loads `latest.json` from this
directory.

## Publishing

Upload the complete `streamdeck-download-center/` directory to a static HTTPS
host such as GitHub Pages, Netlify, or Cloudflare Pages. No build step or
application runtime is required. Production download URLs in `latest.json`
must use HTTPS and point directly to public release assets.

## Public release metadata

The website reads its local `latest.json`; update its Android and Windows
objects when publishing new website release metadata. The repository-root
`latest.json` is a separate feed consumed by the Android Update Center:

```text
https://raw.githubusercontent.com/GITHUB_USERNAME/GITHUB_REPOSITORY/main/latest.json
```

The Android updater validates that its APK URL uses the configured repository
and expected asset name. Keep its feed and release asset configuration
consistent when preparing Android in-app updates. Both website download URLs
should be direct HTTPS GitHub Release asset URLs, not repository pages.

## Separation and security

- Keep site source files in this directory.
- Keep website download metadata in this directory's `latest.json`.
- Configure the repository-root `latest.json` separately for the Android
  Update Center.
- Do not put signing keys, keystores, passwords, or GitHub tokens in website
  source or public assets.
- See [`../android-app/RELEASE_SETUP.md`](../android-app/RELEASE_SETUP.md) for
  local signing, Android release, and Update Center testing instructions.

