OFFLINE NET — Basic Android PWA
================================

WHAT IT DOES
- Saves text/notes locally on this phone.
- Saves website URLs as bookmarks (not full webpage copies).
- Saves files selected from the phone into local browser storage.
- Shows saved items when offline.
- Caches the app shell for offline reopening after first successful online visit.

IMPORTANT LIMITATIONS
- This is not a way to store mobile data or create live internet offline.
- WhatsApp, live Google searches, new YouTube streams and live websites need internet.
- A saved website URL is only a bookmark. To preserve webpage content, copy its important text into a Note.
- Storage can be cleared by clearing Chrome site data. Keep backups of important files.
- PWA installation requires the files to be hosted on HTTPS (or localhost). Opening index.html directly from a ZIP/file manager will not enable install/offline service worker behavior.

INSTALL ON ANDROID (FREE ROUTE)
1. Extract this ZIP.
2. Publish the OFFLINE_NET folder to a free HTTPS static host, such as GitHub Pages.
3. Open the published HTTPS URL in Chrome on Android.
4. Visit once while online; wait for the page to finish loading.
5. Chrome menu (⋮) > Install app or Add to Home screen.
6. Open OFFLINE NET from the home screen. Test with Airplane mode using content saved beforehand.

PROJECT FILES
index.html     App interface
style.css      Dark blue + neon blue design
app.js         Offline notes/files storage (IndexedDB)
manifest.json  Installable web app settings
sw.js          App-shell offline cache

This project is a basic installable web app (PWA), not a compiled APK.
