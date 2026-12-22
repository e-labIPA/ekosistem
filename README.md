# EcoLab Kids — Virtual Lab Ekosistem Kelas IV

Website interaktif untuk siswa SD kelas IV. Dibuat dengan HTML, CSS, JavaScript murni (tanpa framework/build step) dan dapat diterbitkan melalui GitHub Pages.

## Isi paket
- `index.html` — struktur seluruh halaman dan modul.
- `style.css` — desain responsif untuk laptop, tablet, dan HP.
- `script.js` — login, eksplorasi, simulasi, asesmen, penyimpanan lokal, dashboard, ekspor CSV.
- `assets/` — ilustrasi SVG buatan khusus untuk website.

## Fitur interaktif
1. **Jelajah Habitat:** pilih hutan, kolam, atau sawah. Klik objek untuk mempelajari komponen biotik/abiotik dan perannya.
2. **Jaring Makanan:** siswa mengisi hubungan organisme dan mendapat umpan balik otomatis.
3. **Simulasi Populasi:** ubah jumlah katak, ketersediaan air, dan penggunaan pestisida. Sistem memperbarui indeks populasi rumput, belalang, katak, dan ular serta memberikan interpretasi.
4. **Misi Penyelamatan:** pilih masalah (kekeringan, pestisida, sampah kolam, penebangan) dan pilih tindakan pemulihan.
5. **Tantangan Sains:** lima soal situasional dengan umpan balik dan skor.
6. **Dashboard guru:** rekap aktivitas pada browser/perangkat yang sama dan ekspor CSV.

## Akun demo guru
- Username: `guru`
- Password: `guru123`

Siswa masuk dengan nama dan kelas; tidak membutuhkan password.

## Jalankan lokal
Ekstrak ZIP dan buka `index.html` melalui browser. Jalur aset memakai path relatif `./assets/nama-file.svg`, sehingga file HTML harus tetap berada di root proyek dan folder `assets` harus ikut diunggah dengan struktur yang sama. Dianjurkan menjalankan melalui VS Code Live Server agar perilakunya mendekati hosting.

## Deploy ke GitHub Pages
1. Buat repository baru bernama `virtual-lab-ekosistem`.
2. Upload **isi folder proyek** (index.html, style.css, script.js, README.md, .nojekyll, dan folder assets) langsung ke root repository.
3. Buka **Settings → Pages**.
4. Pada Build and deployment pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu Save.
6. Setelah deployment selesai, buka `https://USERNAME.github.io/virtual-lab-ekosistem/`.

## Catatan penting
- Seluruh aset gambar merupakan SVG lokal dan dimuat menggunakan `./assets/...`; tidak bergantung pada alamat gambar eksternal.
- Login guru adalah akun demo front-end, bukan autentikasi aman.
- Data siswa disimpan di `localStorage`. Data tidak otomatis tersinkronisasi antarperangkat. Dashboard guru hanya menampilkan data dari browser/perangkat yang sama.
- Untuk penggunaan sekolah lintas perangkat, hubungkan ke Firebase Authentication + Cloud Firestore atau backend sekolah, dengan aturan keamanan dan perlindungan data siswa.
- Simulasi populasi adalah **model konseptual sederhana** untuk belajar sebab-akibat, bukan prediksi ilmiah atau representasi populasi nyata. Guru sebaiknya menjelaskan asumsi model kepada siswa.
- Hubungan makanan dalam aktivitas merupakan contoh sederhana. Di alam nyata, jaring-jaring makanan dapat jauh lebih kompleks dan berbeda menurut habitat.
