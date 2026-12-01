# Public README and website

The application source remains in the private CullThing repository. This public repository contains only distribution materials and the static website.

- Website: https://andrei930.github.io/cullthing-releases/
- GitHub Pages source: `main`, `/docs`, using **Deploy from a branch**.
- All website assets except the Satoshi web font are committed under `docs/`. No build, package installation, secrets, custom domain, paid runners, backend, analytics, or third-party hosting are required.
- The README uses the stable website download routes (`download/?platform=macos` and `download/?platform=windows`), which resolve the latest published installers. Keep its release link version-free and do not replace these routes with version-pinned asset URLs. The download page includes a latest-release fallback if JavaScript or the API is unavailable.
- The home page links directly to the published Mac `.dmg` and Windows `x64-setup.exe` as a fallback. Keep downloads above the first screenshot. When publishing a new stable release, update these static asset URLs and the displayed release version in `docs/index.html`; verify both files are uploaded first.
- The home page also refreshes all `data-download` links from the latest release API. If JavaScript or that API is unavailable, the static download links still work. The optional `docs/download/` route resolves the latest installers too, with a link to the GitHub release page if lookup fails.
- Screenshots show the real application frontend with illustrative mock data, captured on 2026-11-22. Sample photos come from [Lorem Picsum](https://picsum.photos/) and [Unsplash](https://unsplash.com/); no user library or private application source is published.
- The home page shows screenshots as WebP files in `docs/assets/web/` (at most 1920 px wide, `cwebp -q 82 -resize 1920 0`), about 1.2 MB of stills plus the 2 MB `layout.webp` animation, which is lazy-loaded. The README shows the same WebP files; `docs/assets/og.jpg` (1200×750) is the link-preview image. The older full-size PNGs are kept for reference. When a screenshot changes, regenerate its WebP copy. See [SCREENSHOTS.md](SCREENSHOTS.md) for capture intent and demo-data notes.
- "What's new" on the home page is written by hand for the release named in its `data-release-tag`. When a newer stable release is published, `site.js` replaces it with the release's own notes (`docs/assets/notes.mjs`, tested in `scripts/notes.test.mjs`), and updates the version and date. When you update the static links for a release, rewrite the hand-written notes and the tag too.
- Text uses Satoshi, loaded from Fontshare's CSS API as its free licence asks; do not copy the Satoshi font file into this public repository. Geist Mono (OFL) is self-hosted in `docs/assets/fonts/`. Colours follow the app's theme (`#c5a059` accent).
- Keep the installation warnings in sync with the actual signing/notarization status of published builds.
- Check downloads, release notes and the Mac helper with `node --test scripts/*.test.mjs` and `shellcheck install-macos.sh`. Run `bash install-macos.sh --dry-run` on macOS for the real download, checksum, mount, and app integrity checks without installing or changing quarantine. To inspect the site locally, serve `docs/` with any static HTTP server; no compilation is needed.

## Hosting cost

GitHub Pages is included for public repositories on GitHub Free. This site uses the included `github.io` address and branch publishing. It does not enable any paid product or register a domain. Pages usage limits can lead to rate limiting or a request to reduce usage, rather than a metered hosting bill. Large installers stay in GitHub Releases, not in the Pages site.

References: [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits), [publishing from a branch](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Optional Mac installer

`install-macos.sh` uses built-in macOS tools and the official latest stable release API. Keep the exact asset-name, official URL, uploaded-state, digest, bundle-identity and signature-integrity checks. Never weaken them for a missing checksum. It stages the app beside its destination, changes quarantine only on that verified copy, and restores the previous installation on a failed replacement. It never changes system Gatekeeper policy or uses sudo. Test replacements, scoped quarantine handling, and rollback using disposable fixtures; do not install over a developer’s app to test it. Update the helper and these instructions when Apple notarization becomes available.
