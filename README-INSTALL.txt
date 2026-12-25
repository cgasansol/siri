GL❤️SP — Installable Web App Package

FILES
- index.html: CBT portal
- manifest.webmanifest: app identity, icons and standalone display mode
- service-worker.js: app-shell and runtime caching for offline use
- assets/: launcher icons

INSTALL ON ANDROID (GOOGLE CHROME)
1. Upload the complete GLSP_PWA folder contents to an HTTPS website (for example GitHub Pages).
2. Open the deployed HTTPS URL in Google Chrome.
3. Wait for the portal to load once while online so the service worker can install and cache the app shell.
4. Tap “INSTALL GL❤️SP APP” on the splash screen, or Chrome ⋮ > Install app / Add to Home screen.
5. Launch GL❤️SP from the Android home screen/app drawer. It opens in standalone app mode.

IMPORTANT
- Do not open index.html directly using file://. Service workers and PWA installation require HTTPS (localhost is allowed for development).
- Keep index.html, manifest.webmanifest, service-worker.js and assets/ at the same relative paths.
- Camera access for the selfie feature also requires HTTPS and browser permission.
- Installation is always confirmed by the user through Chrome; a webpage cannot silently install itself.
- The app shell is cached for offline startup after the first successful online visit. External images are cached as they are loaded; not every remote resource can be guaranteed offline before it has been visited once.
