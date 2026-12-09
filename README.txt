mellow days PWA prototype

Files: index.html, manifest.webmanifest, sw.js

To use as an iPhone home-screen web app, these files must be hosted at an HTTPS address. Then open index.html in Safari > Share > Add to Home Screen > enable Open as Web App > Add.

The PiyoLog feed URL is saved in this browser's localStorage on this device. This prototype fetches PiyoLog directly from the browser (the official feed supports CORS). The URL is visible to anyone who can inspect this device/browser storage. Do not share the URL. For stronger protection and widget support, a native app plus a secure backend is a later phase.

PiyoLog schema v1: Formula, BreastFeeding and ExpressedBreastMilk are treated as feeding records. The next estimate is calculated from the latest of these records plus the chosen interval (default 4 hours). This is an estimate, not medical advice.

This is a prototype, not a production-hardened app. It has not been tested against your private feed.
