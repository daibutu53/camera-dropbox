# CLAUDE.md

Guidance for AI assistants working in this repository.

## Project overview

"Camera to Dropbox" (CamBox) — a single-page web app that captures or picks photos on a mobile browser, compresses them, and uploads them to the user's Dropbox. A scan mode additionally runs OCR (Tesseract.js) and uploads both the image and the extracted text. UI is in Japanese.

Deployed as a static site to GitHub Pages at `https://daibutu53.github.io/camera-dropbox`.

## Repository structure

The entire application lives in **one file**:

- `index.html` — HTML, CSS, and JavaScript all inline. No build step, no bundler, no package manager, no tests, no framework. Plain DOM manipulation.

There is no `package.json`, no `src/`, no CI configuration. Treat the file as the single source of truth.

## Running and testing

- **Local dev**: open `index.html` in a browser, or serve the directory (e.g. `python3 -m http.server`). The redirect URI is hardcoded to the production GitHub Pages URL, so OAuth login only completes end-to-end when accessed via `https://daibutu53.github.io/camera-dropbox`. For local UI work, log in on the deployed site first, then copy `localStorage` values, or test flows that don't need a real token.
- **Deploy**: push to `main` — GitHub Pages serves the repo root.
- **No test suite**. Verify changes by loading the page and exercising the flow (capture → upload, album → upload, scan → OCR).

## Architecture notes

Key constants at the top of the `<script>` block:

- `APP_KEY` (`z24s4o9exwouamy`) — Dropbox app key. Public, used with PKCE (no client secret).
- `REDIRECT_URI` — hardcoded production URL; used both for the OAuth authorize request and to strip the `?code=…` query after callback.

Functional areas inside `index.html`:

- **PKCE OAuth flow**: `generateRandomString`, `generateCodeChallenge`, `startAuth`, `handleAuthCallback`. PKCE verifier is stored in `localStorage` under `dbx_pkce_verifier` between redirect hops.
- **Token management**: `getTokens`, `saveTokens`, `clearTokens`, `isTokenExpired`, `refreshAccessToken`, `getValidAccessToken`. Tokens stored as JSON in `localStorage` under `dbx_auth` with a `saved_at` timestamp; refresh happens transparently when within 300s of expiry.
- **Config** (all in `localStorage`): `dbx_folder` (default `/CameraUploads`), `dbx_quality` (default `0.8`), `dbx_ocr_lang` (default `jpn+eng`).
- **Upload**: `compressImage` (canvas → `toBlob` JPEG) and `uploadToDropbox` (POSTs to `https://content.dropboxapi.com/2/files/upload`). On `expired_access_token` error, tokens are cleared and the login screen re-rendered.
- **OCR**: `runOCR` uses `Tesseract.recognize` from the CDN script tag. `handleScan` uploads the image, runs OCR, then best-effort uploads a `.txt` sibling file and shows the text in a modal with a copy button.
- **Rendering**: `renderApp` chooses between `renderLoginScreen` and `renderMainScreen` based on presence of a refresh token. Both functions re-inject HTML into `#app` and re-bind event listeners.
- **Modals**: Settings modal (`#modal`) and OCR result modal (`#ocrModal`) use a `.open` class toggle.

File-naming convention for uploads: `${prefix}_YYYYMMDD_HHMMSS.jpg` via `generateFilename`. Prefix is `IMG` for camera/album, `SCAN` for scan mode.

## Conventions

- **Language**: UI strings and in-file comments mix Japanese (user-facing) and English (developer-facing). Keep user-visible strings in Japanese.
- **Styling**: dark theme (`#1a1a2e` background, Dropbox blue `#0061fe` accent, orange `#ff9800` for the scan button). All CSS is in the `<style>` block — don't split into separate files.
- **No dependencies**: the only external resource is Tesseract.js from jsdelivr CDN. Don't introduce a build toolchain, framework, or npm packages — the "deploy" model is `git push` to GitHub Pages.
- **State**: everything user-visible that needs to survive a reload goes in `localStorage`. No cookies, no IndexedDB, no server-side state.
- **Errors**: show via `showStatus(msg, 'error')`. Network failures during the optional `.txt` upload in `handleScan` are intentionally swallowed (best-effort).

## Editing guidance

- Prefer small, targeted `Edit`s inside `index.html` over rewriting the file.
- When adding a new flow (e.g. a new button), follow the existing pattern: add markup in `renderMainScreen`, a hidden `<input type="file">` if needed, and wire events in the same function.
- When adding a new setting, add it to the settings modal HTML, the `get…()` helper trio near the top, and the save handler at the bottom.
- Keep everything inline — no new files unless explicitly requested.

## Git workflow

- Default branch: `main`. The current working branch in automation is `claude/add-claude-documentation-QX8dC`.
- Commits are short imperative summaries (see `git log`: "Add scan & OCR feature with Tesseract.js", "Add album/screenshot upload button").
- Do not commit secrets — `APP_KEY` is a public PKCE client ID and is safe to commit; no other credentials belong in the repo.
