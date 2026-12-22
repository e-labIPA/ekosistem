# Virtual Lab Ekosistem – Revisi 2.1

Website pembelajaran interaktif IPA kelas IV SD berbasis HTML, CSS, dan JavaScript. Proyek dirancang agar dapat dijalankan lokal atau di-host melalui GitHub Pages.

## Isi dan fitur
- Login siswa menggunakan nama dan kelas.
- Login guru demo (`guru` / `guru123`).
- Jelajah habitat: hutan, kolam, dan sawah; klik objek untuk melihat informasi komponen ekosistem.
- Aktivitas jaring-jaring makanan.
- Simulasi perubahan populasi dan faktor lingkungan.
- Misi penyelamatan ekosistem.
- Tantangan sains dengan umpan balik.
- Dashboard guru dan rekap hasil pada perangkat yang sama.

## Struktur file
Semua file gambar SVG diletakkan langsung sejajar dengan `index.html`, bukan di dalam folder `assets`.

```text
virtual-lab-ekosistem-revisi/
├── index.html
├── style.css
├── script.js
├── README.md
├── .nojekyll
├── ekosistem-hero.svg
├── ekosistem-hutan.svg
├── ekosistem-kolam.svg
└── ekosistem-sawah.svg
```

## Menjalankan secara lokal
1. Ekstrak ZIP.
2. Pastikan `index.html`, `style.css`, `script.js`, dan keempat file SVG berada dalam satu folder yang sama.
3. Buka `index.html` melalui browser. Untuk pengujian, dapat juga menggunakan VS Code Live Server.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub.
2. Ekstrak ZIP, lalu unggah seluruh file di dalam folder proyek langsung ke root repository. Jangan mengunggah hanya `index.html`.
3. Pastikan empat file SVG berada di root repository, sejajar dengan `index.html`.
4. Buka **Settings → Pages**.
5. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu klik **Save**.
6. Setelah publikasi selesai, buka `https://USERNAME.github.io/NAMA-REPOSITORY/`.

## Akun demo guru
- Username: `guru`
- Password: `guru123`

## Catatan penting
Versi ini merupakan prototipe front-end. Data aktivitas disimpan menggunakan `localStorage`, sehingga dashboard guru hanya membaca data pada browser/perangkat yang sama. Login guru demo bukan autentikasi aman. Untuk penggunaan banyak perangkat, diperlukan backend seperti Firebase Authentication dan Cloud Firestore dengan aturan keamanan yang sesuai.

Simulasi populasi merupakan model konseptual untuk memantik penalaran sebab-akibat, bukan prediksi ilmiah kuantitatif. Validasi materi, model, dan instrumen pertanyaan tetap diperlukan sebelum digunakan sebagai media penelitian.
