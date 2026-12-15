# Catatan Produksi: Aluna Dress Iklan Video (Dusty Blue)

## Ringkasan
- **Durasi Total:** 25.0 detik
- **Resolusi:** 1080x1920 (9:16 vertikal)
- **FPS:** 30 fps
- **Audio Loudness:** -14.0 LUFS, True Peak <= -1.0 dBTP
- **Suara Narasi (VO):** `edge-tts` memakai suara wanita Indonesia berkelas: `id-ID-GadisNeural`.
- **Musik Latar:** Piano bed orisinal lembut (dibuat secara prosedural dengan sintesa chord sederhana) di-ducking menggunakan `sidechaincompress` agar pas di bawah vokal.
- **Visual Utama:** Hanya menggunakan 1 (satu) foto asli produk dari klien (tanpa generator AI). Untuk menjaga ketajaman dan detail asli, gambar di-crop ke rasio 9:16 lalu di-zoom menggunakan filter `zoompan` dari ffmpeg.

## Struktur & Sinkronisasi Scene vs VO
- **Scene 1 (0.0s - 4.8s):** Tampilan full-body, kamera bergerak halus mendekati model (`dolly-in`).
  - *VO 1 (mulai 0.3s):* "Eh, tunggu dulu! Siapa sangka dress sesimpel ini bisa bikin penampilan secantik ini!"
- **Scene 2 (4.8s - 6.8s):** Crop menengah ke bagian tubuh, tangan/pose dengan efek pan.
  - *VO 2 (mulai 5.3s):* "Lihat motif floralnya, perpaduan warnanya cantik banget. Modelnya juga anggun dan feminin."
- **Scene 3 (6.8s - 9.3s):** Close-up ke detail motif floral, kancing, dan lengan puff.
  - *(Melanjutkan VO 2)*
- **Scene 4 (9.3s - 12.3s):** Crop wajah/upper body, gerak kamera sangat lembut.
  - *VO 3 (mulai 9.8s):* "Mau dipakai kondangan atau acara keluarga, cocok banget!"
- **Scene 5 (12.3s - 25.0s):** Zoom-out perlahan ke full-body final elegan, disusul teks overlay CTA "Cek Keranjang Kuning" dan "Aluna Dress" (mulai detik 19.0).
  - *VO 4 (mulai 14.0s):* "Daripada cuma masuk wishlist, langsung cek keranjang kuning sekarang! Siapa tahu masih ada promo menarik!"

## Hal Teknis yang Perlu Dicatat
1. **Gerak Kamera vs Gerakan Model:** Karena kita dibatasi hanya menggunakan 1 foto asli produk (tanpa bantuan AI), tidak ada gerakan model sungguhan (seperti berjalan atau memutar badan). Gerakan yang tercipta murni berasal dari animasi kamera sinematik (`zoompan`, pan halus, cross-dissolve transition).
2. **Ketajaman Gambar:** Foto asli yang diberikan memiliki dimensi 1254x1254 (persegi). Untuk menghasilkan video rasio 9:16 (1080x1920) dengan kualitas tinggi, kami melakukan cropping pada bagian tengah dan scaling. Saat memotong ke bagian detail motif (Scene 3), gambar sedikit di-zoom melampaui resolusi aslinya (sekitar 1.2x dari rasio crop) yang secara alami akan sedikit kehilangan ketajaman di area kecil tersebut, namun tetap sangat baik dan estetik untuk ditonton di layar HP (Instagram/TikTok).
3. **Tanpa Subtitle:** Sesuai permintaan, tidak ada subtitle yang ditambahkan, hanya teks overlay minimalis.
4. **Tanpa Watermark:** Video dibuat bersih tanpa watermark channel.
