HTTPS FF — PAKET PROJECT (UPDATED)

ISI FOLDER
- index.html: aplikasi web utama (sudah termasuk upload foto feed, login/tautkan Google, like, komentar, reaksi chat, pin pesan, dan view story)
- manifest.json: metadata PWA
- service-worker.js: cache shell agar aplikasi bisa dibuka saat koneksi terputus
- firestore.rules: aturan akses database Firestore
- storage.rules: aturan upload foto Firebase Storage
- icon-192.png & icon-512.png: ikon aplikasi PWA

LANGKAH SETUP
1. Upload semua file di dalam folder ini ke root repository GitHub, lalu aktifkan GitHub Pages (Branch: main, Folder: /root).
2. Buka https://console.firebase.google.com/ lalu buat project.
3. Authentication > Sign-in method > aktifkan Anonymous dan Google.
4. Authentication > Settings > Authorized domains > tambahkan domain GitHub Pages kamu (contoh: username.github.io).
5. Firestore Database > Create database > tab Rules > tempel isi firestore.rules lalu Publish.
6. Storage > Get started > tab Rules > tempel isi storage.rules lalu Publish.
7. Project settings > Your apps > Web app > salin firebaseConfig dan tempelkan ke bagian firebaseConfig di index.html.
