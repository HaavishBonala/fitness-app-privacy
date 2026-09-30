# Privacy Policy — Olympus Training Log

_Effective date: 24 August 2026_

Olympus Training Log ("the app") is an offline training journal.

**We collect nothing. We transmit nothing. We see nothing.**

## What the app stores

Everything you record — sessions, exercises, body-weight entries, runs,
stretch logs, custom routines and settings — is written to storage that
lives only on your device (IndexedDB inside the app's own sandbox). It
never leaves your device unless **you** choose to export it.

## What the app sends over the network

Almost nothing, and never your data:

- On first launches with a connection, the app fetches its display fonts
  (Cinzel, Archivo, IBM Plex Mono) from Google Fonts. If the request
  fails or you are offline, built-in fallback fonts are used and nothing
  about your usage is recorded by the app.
- Tapping "Watch demo" on an exercise opens YouTube in your browser or
  the system browser. That visit is governed by Google's policies, not
  ours, and happens only when you tap it.

There are no analytics SDKs, no advertising, no crash-reporting services,
no tracking of any kind in either the Android or iOS app.

## Permissions

- **Android — Vibrate**: so rest-timer alerts and set-confirmations can be
  felt with the phone face-down on a bench. Can be denied; the app then
  falls back to visual alerts only.
- No location, camera, microphone, contacts, or storage-scan permissions
  are requested. Exports are handed to the system share sheet; imports
  are files you pick.

## Backups and deletion

- **Backup**: History › "Export backup (JSON)" writes a complete copy of
  everything to a file you choose where to keep.
- **Delete**: History › "Erase all data" permanently removes every record
  from the device immediately, with no server copy to linger anywhere.

Uninstalling the app also removes all app data from the device through
the operating system's normal uninstall process.

## Children

The app contains no content directed at children, collects no data from
anyone, and shows no third-party content beyond optional YouTube demo
links tapped explicitly by the user.

## Changes

If a future version ever changes any of the above, this document will be
updated and the change will ship with a version bump — the offline-first,
no-collection guarantee will not be traded away quietly.

## Health data

The app does not access Health Connect (Android), HealthKit (iOS), step
counters, or any other health-data API. Body weight, run times and
training volume you type in are stored only on-device as described
above.

## Contact

Questions about this policy: contact the developer through the store
listing, or at <!-- BLOCKER: replace before publishing --> <!-- Named constant CONTACT_EMAIL. The address that follows is an RFC 2606 reserved placeholder, not a real inbox, and is the only occurrence of it in this file. privacy-static.html carries the same value once, as #contact-email; privacy.html carries it once, as the CONTACT_EMAIL constant. -->
**olympus-training-log@example.com** (replace with your
public contact before publishing — Play Console requires an email).

_Hosting: publish this file at a public HTTPS URL (e.g.
`https://<you>.github.io/fitness-app-privacy/privacy.html` via GitHub Pages,
whose source branch for this repository is `main` / root) and paste that URL
into Play Console › App content › Privacy policy and App Store Connect ›
App Information › Privacy Policy URL._
