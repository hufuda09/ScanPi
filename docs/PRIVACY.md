# ScanPi privacy

ScanPi is a fork of OpenScan with every network path closed.

- **No internet permission.** `android.permission.INTERNET` is removed from the
  merged manifest (`tools:node="remove"`), so Android blocks every network socket
  the app process opens — including any telemetry from bundled libraries.
- **No uploads.** Scanned pages are never queued for upload; the "Send pictures to
  our servers" toggle, the upload status row and "Upload debug archive" are gone.
  Telemetry endpoint and token are hard-wired blank at build time.
- **Leftover queue purged.** On every launch ScanPi deletes all rows of the old
  upload queue and the `upload-queue` cache folder, so pages queued by an earlier
  OpenScan install can never be sent.
- **No update check.** The app no longer contacts the GitHub releases API.
- **Data stays on the device.** Pages live in app-private storage until you delete
  them or uninstall. Exported PDFs/JPEGs leave the device only when you share them.

## Flavors

- **foss** — own CameraX + OpenCV capture. Nothing runs outside the app process.
  Recommended.
- **play** — capture is done by Google Play services' ML Kit document scanner,
  which runs in Google's own process with its own network access; ScanPi's
  permission removal does not cover that process.

OCR (ML Kit text recognition) uses the bundled on-device model in both flavors.
