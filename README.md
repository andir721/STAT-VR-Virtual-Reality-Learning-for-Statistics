# STAT-VR — Pasar Data

**Media Pembelajaran Statistika Deskriptif Berbasis Virtual Reality, Generative AI, dan Kearifan Lokal Sulawesi Selatan**

## Deskripsi
STAT-VR adalah prototipe media pembelajaran interaktif yang menghadirkan konteks pasar tradisional sebagai laboratorium statistika virtual. Mahasiswa berperan sebagai analis data harga beras dari tujuh kios, mengeksplorasi grafik tiga dimensi, melakukan eksperimen nilai ekstrem, dan menarik kesimpulan berdasarkan data. Seluruh data harga merupakan data sintetis untuk pembelajaran, bukan hasil survei harga pasar aktual.

## Tujuan pembelajaran
- Menghitung dan menginterpretasikan mean, median, modus, range, varians sampel, dan standar deviasi sampel.
- Menganalisis dampak perubahan nilai ekstrem terhadap ukuran pemusatan dan penyebaran data.
- Mengembangkan literasi data, berpikir kritis, dan pengambilan keputusan berbasis bukti.
- Memanfaatkan Generative AI secara kritis sebagai pendamping belajar mandiri.

## Fitur
- Lingkungan pasar virtual 3D berbasis A-Frame dan WebXR.
- Simulasi harga komoditas dengan grafik dan hasil perhitungan dinamis.
- Kuis interaktif dengan umpan balik langsung.
- Tutor Generative AI melalui prompt kontekstual yang disalin ke ChatGPT eksternal. Tidak membutuhkan API key dan bukan chatbot tertanam.
- Narasi suara opsional sesuai dukungan browser.
- Mode AR eksperimental pada perangkat yang kompatibel.

## Kearifan lokal dan pedagogi
Konteks pasar tradisional Sulawesi Selatan digunakan sebagai bagian dari aktivitas analisis, bukan sekadar dekorasi. Nilai sipakatau (saling memanusiakan dan menghargai) dan sipakainge (saling mengingatkan) dikaitkan dengan interpretasi data yang adil, pemeriksaan ketelitian, dan refleksi sebelum mengambil keputusan. Pendekatan pembelajaran berbasis masalah dan pengalaman mendorong mahasiswa untuk mengamati, bereksperimen, menganalisis, dan mengevaluasi.

## Cara menggunakan
1. Buka aplikasi melalui GitHub Pages atau buka `index.html` di browser dengan koneksi internet.
2. Amati data harga pada pasar virtual dan ikuti misi analis.
3. Ubah nilai harga kios untuk menguji dampak nilai ekstrem.
4. Bandingkan hasil statistik sebelum dan sesudah perubahan.
5. Kerjakan kuis, lalu gunakan prompt tutor AI untuk membantu refleksi. Verifikasi penjelasan AI dengan hasil perhitungan aplikasi.

## Teknologi
HTML5, CSS3, JavaScript, A-Frame 1.6.0, WebXR, dan ChatGPT eksternal. Koneksi internet diperlukan untuk memuat pustaka A-Frame dari CDN dan mengakses layanan AI. Mode VR/AR imersif memerlukan browser dan perangkat yang mendukung WebXR serta konteks aman (HTTPS).

## Publikasi di GitHub Pages
1. Buat repositori publik bernama `STAT-VR`.
2. Unggah `index.html` dan `README.md` langsung ke root repositori, lalu commit ke branch `main`.
3. Buka Settings → Pages → Build and deployment → Source: Deploy from a branch.
4. Pilih branch `main` dan folder `/ (root)`, kemudian Save.
5. Gunakan tautan yang ditampilkan oleh GitHub Pages setelah deployment berhasil. Format umumnya `https://USERNAME.github.io/STAT-VR/`.

## Status dan batasan
Prototipe ditujukan untuk mini project pengembangan media pembelajaran. Pengujian pada headset VR, perangkat AR, dan audio serta evaluasi efektivitas pembelajaran dengan mahasiswa masih diperlukan. Tidak ada klaim hasil peningkatan belajar yang telah dibuktikan secara empiris.

## Identitas pengembang
- Nama: Andi Indra Jaya, S.Stat., M.Stat.
- Institusi: Institut Teknologi Bacharuddin Jusuf Habibie
- Mata kuliah: Statistika
- Tahun: 2026

---
**STAT-VR — Explore, Visualize, Analyze, and Learn Statistics.**
