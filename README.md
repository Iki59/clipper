# Clipper

Web app yang otomatis membuat klip vertikal (YouTube Shorts / TikTok) dari link video panjang.
AI memilih momen terbaik, lalu klip dipotong ke format 9:16 dan diberi subtitle.

## Versi 1 (yang dikerjakan sekarang)

Alur: link video → unduh → transkrip → AI memilih momen → potong vertikal 9:16 → subtitle → file klip siap unduh.

- Input: link video YouTube.
- Output: file video klip (tidak diunggah otomatis ke platform).
- Jumlah klip per video: TODO.
- Durasi klip: AI menentukan jenis video dari isi transkrip.
  - Video tips: sekitar 30 detik per klip.
  - Video storytelling / movie telling: 1–2 menit per klip.
- Kriteria "momen terbaik" (dinilai dari isi transkrip):
  - Umum (semua jenis video):
    - Klip bisa dipahami sendiri tanpa menonton bagian sebelumnya.
    - Mulai dan berakhir di batas kalimat, tidak terpotong di tengah kalimat.
    - Kalimat pertama langsung menarik perhatian (pertanyaan, pernyataan mengejutkan, atau angka).
    - Hindari salam pembuka, promosi sponsor, ajakan subscribe, dan penutup.
    - Antar klip tidak boleh tumpang tindih.
  - Video tips:
    - Berisi satu tips utuh yang bisa langsung dipraktikkan.
    - Ada inti/kesimpulan yang jelas di dalam klip.
  - Video storytelling:
    - Ada alur: pembuka → konflik/ketegangan → puncak atau twist.
    - Berakhir di resolusi atau di titik yang bikin penasaran.
  - Untuk setiap klip, AI wajib menyertakan alasan singkat kenapa bagian itu dipilih.
- Format vertikal: latar blur (belum mengikuti wajah).
- Subtitle: per kalimat.
- Pengguna: dipakai sendiri, tanpa login.

## Nanti (BUKAN untuk Versi 1)

- Dubbing: narasi/komentar AI yang ditambahkan di atas video.
- Fitur lain menyusul.

## Stack & alat

- Web: Next.js (full stack) + Tailwind CSS.
- Unduh video: yt-dlp.
- Transkrip: Whisper (jalan lokal). Implementasi: TODO (harus bisa jalan di GPU AMD atau CPU).
- Pemilih momen: Gemini via API. Model: Flash.
- Potong & render video: ffmpeg.
- Spesifikasi komputer: RAM 16 GB, CPU AMD Ryzen 7, GPU AMD Radeon (bukan NVIDIA).

## Pertanyaan terbuka

- Proses video bisa makan waktu beberapa menit. Bagaimana menjalankannya tanpa membuat request web timeout?

## Batasan

- Whisper jalan lokal; pemilih momen memakai Gemini API.
- API key disimpan di file `.env` dan tidak boleh di-commit ke Git.
- Untuk development & testing, hanya pakai video milik sendiri atau berlisensi bebas (Creative Commons).
- Jangan menambah fitur di luar bagian "Versi 1" tanpa persetujuan.
