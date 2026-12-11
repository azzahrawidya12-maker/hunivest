# HUNIVEST — Website Prototype

Website statis responsif untuk demonstrasi UAS. Seluruh data properti dan angka imbal hasil adalah simulasi.

## Menjalankan di komputer
1. Ekstrak ZIP.
2. Buka folder `hunivest-website`.
3. Klik dua kali `index.html` atau jalankan dengan ekstensi Live Server di VS Code.

## Fitur demo
- Navigasi ke bagian halaman.
- Pencarian dan filter properti.
- Detail ringkas properti melalui notifikasi.
- Kalkulator investasi interaktif (nominal, asumsi hasil, periode).
- Form masuk dan daftar demo (tanpa autentikasi/backend).
- Layout responsif untuk desktop dan ponsel.

## Deploy ke Vercel
1. Buat repository GitHub dan unggah tiga file: `index.html`, `style.css`, `script.js`.
2. Di Vercel pilih **Add New → Project**, impor repository.
3. Framework Preset: **Other**. Build Command dan Output Directory dikosongkan (atau default static).
4. Klik Deploy.

Catatan: Ini prototipe frontend. Belum ada database, penyimpanan akun, transaksi, wallet, atau koneksi blockchain. Jangan masukkan data pribadi/rahasia.
