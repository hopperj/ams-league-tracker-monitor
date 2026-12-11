# Changelog

Changes are listed newest first. Entries under Unreleased describe source changes that have not yet been published as a tagged download.

## 0.6.13

- Join active AMS2 lobbies through Steam when the webapp supplies a current lobby ID. Explain how to join from Multiplayer when the server does not expose an ID.
- Stabilize transport health checks across Windows timer resolutions.
- Use the webapp's track favicon for the recorder window, Windows executable, installed shortcuts and installer.

## 0.6.12

- Simplify the recorder window by removing the Setup button, capture-mode label and colour legend. The driver name, live status and upload stats remain visible.

## 0.6.11

- Add a per-user Windows installer with a permanent primary executable, Start menu and desktop shortcuts, and data-preserving uninstall. Self-updates replace the installed executable atomically; stale installers cannot downgrade it. Existing Steam links and queues are reused, including personalized setup from website downloads.
- Build, checksum and package the installer in Windows CI, with native checks for installation, running-app protection, updates through stable shortcuts, downgrade refusal and uninstall.
- Check for Windows recorder updates every five minutes while the window is open. Download and verify releases in the background, then check every minute for a five-minute recording-free window before restarting to install. Startup checks and the saved Steam connection are retained.

## 0.6.10

- Distinguish **Queued on PC** from **Server processing** so successfully uploaded recordings do not look lost while the webapp processes them. Server counts refresh with the existing health check; they do not pause capture or uploads.
- Mark in-game and front-end replay snapshots as replay archives instead of live driving, while retaining their original bytes.
- Keep queued uploads back-to-back, including partial batches; the webapp combines stored small uploads for efficient processing.

## 0.6.9

- Add **Join server** beside **Open webapp**. Fetch the current dedicated-server connection and launch AMS2 through Steam; private lobbies ask for a password without saving it.
- Keep recording and uploads running during server lookup and the password prompt. Connection or Steam-launch failures leave recording controls available.

## 0.6.8

- Add an **Open webapp** button to the recorder header. It opens the configured webapp's dashboard in the default browser while recording continues.
- Support native AMS2 dedicated-server snapshots and log events through the dedicated recorder mode.

## 0.6.7

- Upload lossless compact AMS2 snapshots when the server supports the format, with up to 512 frames per batch for backlog recovery.
- Keep live uploads frequent and preserve existing queues and Steam links during updates.

## 0.6.6

- Request acknowledgement as soon as the server safely stores each batch so uploads can continue during background race processing.

## 0.6.5

- Send the next batch immediately whenever samples are queued, including partial batches. Poll only while the queue is empty and back off after failed requests.

## 0.6.4

- Upload live samples about once a second and drain saved data in batches of up to 240 frames within the existing server size limits. Keep the exact bytes of any batch already queued for retry.

## 0.6.3

- Restore Steam approval with clean browser links and retain compatibility with older webapps.
- Enable recording on launch and show that Steam approval is required before capture. Reopen the approval page from the recorder while it is waiting.
- Explain the optional server address and capture code in Setup.

## 0.6.2

- Show amber after a problem persists for three continuous seconds. Show the explanation immediately and reset the delay on recovery.

## 0.6.1

- Detect human and AI participants using matched AMS2 UDP names and timing packets alongside shared memory. Upload evidence for the webapp to verify.
- Retry a busy AMS2 shared-memory snapshot at the next capture tick. Brief contention keeps the recording indicator steady, and sustained contention still shows amber.

## 0.6.0

### Added

- Startup self-updates for the packaged Windows executable, using the published release manifest, checksum verification and packaged-window preflight.
- A separate Windows helper for atomic replacement and restart, preserving the existing Steam link, installation credentials, settings and queued bytes.
- **Skip update & start**, failed-update recovery and a native Windows updater smoke check in the build workflow.
- A checksummed `recorder-update.json` asset generated and published with each release.
- Mandatory server-confirmed Steam linking before shared-memory, replay or UDP capture starts.
- An authenticated health check every five seconds, including while the game is closed, verifying upload permission and committed server storage.
- Separate ready, recording, attention and stopped states, with communication/upload ages and accessible text labels.
- Tests for unlinked and revoked installations, approval/recovery, durable queued bytes, health failures and the minimum window layout.

### Changed

- Connect to the league on standard HTTPS port 443. Saved league connections switch ports while keeping the same Steam link and queued batches.
- Green means **Comms open, awaiting race data**; red means **Recording in progress**; amber means an error or required attention; gray means checking or stopped.
- Browser approval is required before recording. Generic installations open linking automatically, and existing credentials and queues are preserved.
- Personalized setup files remain single-use but never expire, including older unused downloads.
- CLI queue flushing verifies upload access before sending saved batches.
- README, Windows quick start and generated release notes explain the new workflow.

### Fixed

- Safety and pace vehicles are excluded from participant and personal-telemetry projections using vehicle identity, while raw snapshots and SDK arrays remain intact.
- An untrusted local link flag cannot bypass server verification.
- A successful heartbeat cannot hide an upload failure.
- Removed links pause capture without losing saved data or creating a replacement installation.

## 0.4.0 — 2026-11-08

- Added Steam browser approval and personalized Windows recorder downloads.
- Linked recorder installations to permanent racer profiles across game-name changes.
- Preserved existing installation credentials and durable queues during enrollment.

## 0.3.0 — 2026-11-08

- Added automatic, idempotent installation registration without manually copying an upload key.
- Detected recorder identity from supported live AMS2 player data.
- Preserved queued destinations and saved credentials during automatic setup.

## 0.2.0 — 2026-11-07

- Made AUTO capture the default across practice, qualifying, races, track/car changes and restarts.
- Retained explicit capture-code compatibility.
- Added full-rate synthetic Spa qualifying and race scenarios.

## 0.1.0 — 2026-11-07

- Introduced durable full-snapshot capture, retry-safe compressed uploads and a desktop recorder window.
- Added raw UDP archiving, synthetic capture, replay and SDK layout checks.
- Added checked Windows x64 builds, portable Python archives, release ZIPs and SHA-256 checksums.
