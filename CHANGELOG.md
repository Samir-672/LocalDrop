# Changelog

## v1.0.1

- Keep browser pairing across page refreshes and browser restarts with a persistent `HttpOnly`, `SameSite=Strict` session cookie; sessions are invalidated on disconnect or when the Android server restarts.
- Keep successful upload progress cards and confirmation messages temporary, while retaining failed uploads for retry or dismissal.
- Upload multiple selected files concurrently and keep each transfer's progress and cleanup independent.

## v1.0.0

Initial feature set:

- Android foreground service hosts the LocalDrop web app over the local network.
- A generated six-digit access code authenticates browser clients; authenticated sessions use expiring tokens.
- Android and browser clients can share text and files, copy or delete individual items, and clear all shared items.
- Browser uploads support multiple files and display transfer progress; received files can be downloaded.
- Fixed text items being presented as files; stabilized Gson field names for R8-minified releases and hardened file sharing against missing or empty data while preserving filename, MIME type, and size.
- Android provides file selection, access-code visibility and copy controls, server status, and light, dark, and system themes.
- Shared item metadata and files persist in the app's private storage, and connected clients refresh the list automatically.
- Responsive browser interface supports desktop and mobile layouts.

The project uses plain HTTP and is intended only for trusted local networks; see [SECURITY.md](./SECURITY.md).

Text and file sharing fixes were manually verified with Debug and Signed Release APKs on Android and in a desktop browser.
