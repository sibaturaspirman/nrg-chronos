CHRONOS 2026 – Photo NRG kiosk (TV portrait 4K)
================================================

Engine sama dengan "Another Side of You" (kamera, auto-framing, remove background, QR, panel admin),
tampilan dan output diganti ke asset CHRONOS.

FLOW
1. Start      – logo CHRONOS + "Curiosity Beyond Time" + READY
2. Consent    – "Before you continue..." + OK, LET'S GO!   (kamera menyala setelah ini)
3. Choose your frame – ART NOUVEAU (bronze), ART DECO (silver), VICTORIAN (gold)
   Foto tetap natural (kamera biasa, tanpa filter warna) di semua frame.
4. Brief      – "2 Shots. 2 Poses."
5. Capture    – 2 foto otomatis (countdown 3-2-1), background ruangan di belakang pengunjung diganti tirai hitam.
6. Result     – strip + QR. FINISH kembali ke awal.

OUTPUT
- Print 4x6 (2400x3600 JPG): frame asli client, 2 strip berdampingan, masing-masing 2 foto,
  dengan tulisan "CURIOSITY BEYOND TIME" di tepi atas tiap strip.
- Download via QR: 1 strip (1200x3600 JPG).

CARA PAKAI
- Jalankan:  npx http-server chronos-kiosk -p 5710 -c-1   lalu buka http://localhost:5710 di Chrome.
  WAJIB lewat http://localhost (bukan dobel-klik index.html): kamera dan deteksi jendela foto di frame
  tidak jalan dari file://.
- Mode kiosk: chrome --kiosk --use-fake-ui-for-media-stream "http://localhost:5710"
- Butuh internet saat dibuka: model deteksi orang/wajah (MediaPipe).
  Offline: aplikasi tetap jalan, tapi background ruangan tidak diganti tirai dan auto-zoom ke wajah mati.

PANEL ADMIN (tahan pojok kiri atas 2 detik / Ctrl+M)
- Kamera, mirror, ganti background jadi tirai (default NYALA), reset otomatis, orientasi layar, layar penuh.
- Upload URL: file strip dikirim ke server ini (POST, field "file"), server membalas {"url":"..."} → jadi QR.
  Tanpa server, QR hanya berisi ID sesi.
- Download print 4x6 terakhir / Download strip (QR) terakhir.

GANTI ASSET
- Frame: assets/frame-copper.webp, frame-silver.webp, frame-gold.webp (1200x1800, jendela foto transparan).
  Posisi foto otomatis mengikuti jendela transparan, tidak perlu diatur manual.
- Background: assets/curtain.jpg
