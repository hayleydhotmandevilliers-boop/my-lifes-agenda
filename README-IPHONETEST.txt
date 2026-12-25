MY LIFE'S AGENDA — IPHONE HOME SCREEN TEST PACKAGE

WHAT THIS PACKAGE DOES
This is the existing My Life's Agenda web app prepared as an installable-style
Progressive Web App (PWA). It can be opened in Safari and added to the iPhone
Home Screen after it is uploaded to a secure HTTPS web host.

IMPORTANT LIMITATIONS
- This package is not yet a native iPhone App Store app.
- It does not yet include iCloud backup or cross-device sync.
- Existing entries are stored in the browser on this device. Do not clear
  Safari website data or uninstall/clear the web app if you need to preserve them.
- Native push notifications/reminders have not been implemented yet.
- Holiday support remains as in the original project; automatic country/region
  detection has not yet been added.
- Offline caching stores the app shell, not a backup of personal entries.

HOW TO PUT IT ONLINE
1. Choose a static web host that provides HTTPS (for example, Netlify).
2. Upload/extract ALL files in this folder together, keeping the filenames and
   folder structure unchanged. The index.html file should be at the site root.
3. Wait for the host to give you an HTTPS address.
4. On your iPhone, open that HTTPS address in Safari.
5. Tap the Share button (square with the upward arrow).
6. Scroll and tap "Add to Home Screen".
7. Keep "Open as Web App" enabled if that option appears, then tap Add.
8. Open My Life's Agenda from the new Home Screen icon.

TESTING NOTES
- Test adding/editing entries and navigating between sections.
- Keep the hosted URL the same while testing; changing the URL creates a
  separate browser storage location.
- For now, avoid clearing Safari website data. There is no cloud backup yet.
- If the app does not update after a code change, fully close it and reopen it.
  The service worker cache version is updated in this package.

NEXT DEVELOPMENT WORK
1. Add automatic country/region holiday selection.
2. Add task reminders and native iPhone notifications.
3. Implement private iCloud sync/backup and a separate recoverable backup flow.
4. Package and test the native iOS app with Apple's tooling before App Store review.
