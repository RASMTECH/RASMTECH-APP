RASM 360 ERP — INSTALLABLE WEB APP

Upload all five files to the ROOT of the website folder/repository:
- index.html
- manifest.webmanifest
- service-worker.js
- icon-192.png
- icon-512.png

Important:
1. The page must be hosted over HTTPS (GitHub Pages is HTTPS).
2. Keep all five files together in the same published root folder.
3. The HTML is renamed to index.html so it opens as the website homepage.
4. After publishing, open the website in Chrome or Edge. The install invitation
   appears after a short delay. On supported browsers, Install opens the native
   installation prompt. On browsers without native prompt support, it shows
   instructions for adding the website to the Home Screen.
5. On iPhone/iPad, open the website in Safari, tap Share, then Add to Home Screen.
6. Firebase-powered features still require an internet connection. The service
   worker caches the app shell/navigation fallback; it does not make Firebase
   data fully available offline.

If your website already uses index.html, back it up before replacing it.
