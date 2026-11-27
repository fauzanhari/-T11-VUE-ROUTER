## NAMA : FAUZAN HARI RAMDANI

## NIM : F1D02410047

# Tugas 11 — LOKA Explore

LOKA Explore adalah website sederhana untuk menjelajahi berbagai destinasi wisata di Lombok. Tampilannya dibuat dengan gaya travel journal, memakai warna biru laut dan coral, serta font Poppins supaya terasa lebih segar dan berbeda dari website katalog biasa.

Di website ini, pengunjung bisa melihat rekomendasi tempat, mencari destinasi, memilih kategori, dan membuka informasi detail dari setiap tempat.

## Menjalankan project

Pastikan Node.js dan npm sudah terpasang.

1. Ekstrak project, lalu buka foldernya di VS Code.
2. Buka terminal di folder yang berisi `package.json`.
3. Install package yang dibutuhkan:

   ```bash
   npm install
   ```

4. Jalankan website:

   ```bash
   npm run dev
   ```

5. Buka alamat yang muncul di terminal. Biasanya `http://localhost:5173`.

Untuk mengecek apakah project bisa dibuat ke versi production, jalankan:

```bash
npm run build
```

## Halaman dan route

| Route            | Isi                             |
| ---------------- | ------------------------------- |
| `/`              | Halaman utama                   |
| `/destinasi`     | Daftar destinasi                |
| `/destinasi/:id` | Detail destinasi berdasarkan ID |
| `/tentang`       | Halaman About                   |
| Route lain       | Halaman 404                     |

## Fitur

- Tampilan responsif untuk desktop dan mobile
- Daftar destinasi wisata Lombok
- Pencarian berdasarkan nama destinasi
- Filter berdasarkan kategori
- Halaman detail destinasi menggunakan ID pada URL
- Halaman khusus jika ID destinasi tidak ditemukan
- Halaman 404 untuk route yang tidak tersedia
- Navigasi halaman menggunakan Vue Router

Data destinasi disimpan secara lokal di `src/data/destinations.js`, jadi belum menggunakan database atau API eksternal.

## Screenshot

### 1. Halaman Home

![Halaman Home LOKA Explore](screenshot/1.home.png)

Halaman utama berisi pengenalan LOKA Explore dan ajakan untuk mulai menjelajahi destinasi.

### 2. Halaman Destinasi

![Halaman Destinasi](screenshot/2.destinasi.png)

Menampilkan daftar tempat wisata yang bisa dijelajahi pengunjung.

### 3. Detail Destinasi

![Detail Destinasi](screenshot/3.detaildestinasi.png)

Halaman informasi lebih lengkap tentang destinasi yang dipilih.

### 4. ID Destinasi Tidak Ditemukan

![ID destinasi tidak ditemukan](screenshot/4.gaknemu.png)

Menunjukkan kondisi ketika pengguna membuka ID destinasi yang tidak tersedia.

### 5. Halaman Tentang

![Halaman Tentang](screenshot/5.tentang.png)

Berisi informasi singkat mengenai website dan pembuatnya.

### 6. Route Tidak Dikenal (404)

![Halaman 404](screenshot/6.asalasalan.png)

Halaman yang muncul ketika alamat URL yang dibuka tidak terdaftar.

### 7. Build Production

![Build berhasil](screenshot/7.testbuild.png)

Screenshot terminal saat proses build project dijalankan untuk mengecek apakah project siap dibuat ke versi production.

## Tentang penggunaan AI

AI dipakai seperlunya sebagai alat bantu saat menyusun ide, mencari solusi ketika ada kendala, dan merapikan dokumentasi. Pengembangan serta pengecekan fitur tetap dilakukan secara langsung pada project.
