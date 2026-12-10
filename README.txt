ILM DOST AI — PWA STARTER

Files:
- index.html: app interface and demo content
- manifest.webmanifest: installable app metadata
- service-worker.js: offline app-shell caching
- icon.svg: app icon

PHONE-ONLY TEST:
1. Upload these files to a HTTPS static host (for example, GitHub Pages).
2. Open the published HTTPS URL in Chrome on Android.
3. Chrome menu > Install app / Add to Home screen.
4. Open once online before testing offline.

IMPORTANT:
- The AI tutor is currently a demo, not a live AI service.
- Do not put any private AI API key in index.html or other files shipped to phones.
- Offline mode caches the app shell; it does not download all future lessons.
- Google Play publication needs a signed Android App Bundle (AAB), Play Console setup,
  policy declarations, testing and review. A PWA alone is not a Play Store submission.
- A parent/guardian should handle Play Console ownership and publication if the developer
  is under 18. Do not enter false age or identity details.
