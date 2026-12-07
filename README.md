# SMA Negeri 9 Harapan

Aplikasi tata usaha sekolah untuk menyimpan pindaian rapor dan ijazah ke **Cloud Object Storage** S3 (RustFS). Hanya boleh diakses guru melalui jaringan privat.


## Kebutuhan
- Node.js 20 atau lebih baru
- Object Storage S3 (RustFS) dengan bucket **rapor-siswa**

## Konfigurasi
Semua pengaturan ada di file `.env`.

## Menjalankan tanpa Docker
```
npm install
npm start
```
Aplikasi berjalan di port **8081**. Endpoint cek kesehatan: `/health`.

## Tugas
Repository ini **belum memiliki Dockerfile** dan **konfigurasinya belum benar**.
Perbaiki konfigurasi, tulis Dockerfile, lalu jalankan aplikasi sebagai container.
