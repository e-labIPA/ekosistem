# Virtual Lab Ekosistem – IPA Kelas IV SD

Website pembelajaran interaktif berbasis HTML, CSS, dan JavaScript. Dapat dijalankan secara lokal atau di-host gratis menggunakan GitHub Pages.

## Fitur
- Login siswa dengan nama dan kelas.
- Login guru demo (`guru` / `guru123`).
- Modul pengenalan ekosistem (biotik dan abiotik).
- Modul rantai makanan dengan pertanyaan pemantik.
- Simulasi populasi rumput, belalang, dan katak.
- Pertanyaan observasi dan analisis.
- Dashboard guru dan ekspor rekap ke CSV.
- Layout responsif untuk laptop, tablet, dan HP.

## Menjalankan secara lokal
1. Ekstrak folder.
2. Buka `index.html` di browser.
3. Untuk pengalaman lebih baik, jalankan dengan ekstensi Live Server di VS Code.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `virtual-lab-ekosistem`.
2. Upload seluruh isi folder ini (index.html, style.css, script.js, dan assets).
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses selesai. Situs akan tersedia di `https://USERNAME.github.io/virtual-lab-ekosistem/`.

## Akun demo guru
- Username: `guru`
- Password: `guru123`

## Catatan teknis dan privasi
Versi ini adalah prototipe front-end. Data aktivitas disimpan di `localStorage` browser/perangkat yang digunakan. Artinya, dashboard guru hanya menampilkan data yang tersimpan pada browser yang sama; data tidak otomatis terkirim atau tersinkronisasi ke perangkat guru lain. Login guru demo bukan sistem autentikasi aman. Jangan gunakan password atau data pribadi sensitif pada versi ini.

Untuk implementasi sekolah dengan banyak perangkat, gunakan Firebase Authentication dan Cloud Firestore (atau backend sekolah) dengan aturan keamanan, akun guru terverifikasi, dan persetujuan/ketentuan privasi data siswa.

## Catatan pembelajaran
Simulasi populasi merupakan model konseptual sederhana untuk memantik penalaran sebab-akibat, bukan prediksi ilmiah kuantitatif. Arah hubungan yang dimodelkan: katak memangsa belalang; belalang memakan rumput. Guru dapat meminta siswa membandingkan hasil simulasi dengan pengamatan lingkungan nyata.
