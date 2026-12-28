# Absensi (`absen_kelas`)

Aplikasi pencatatan kehadiran mahasiswa berbasis mobile yang dirancang **100% offline-first** untuk menggantikan buku absensi konvensional bagi dosen. Seluruh data tersimpan langsung di penyimpanan internal perangkat menggunakan **SQLite (`sqflite`)**, sehingga aplikasi tetap cepat dan dapat diakses kapan saja tanpa koneksi internet, server, maupun API eksternal.

---

## Fitur Utama (Berdasarkan SRS)

* **FR-01 — Manajemen Kelas & Mata Kuliah:** Tambah, lihat, edit, dan hapus data mata kuliah (nama mata kuliah, kode kelas, SKS, dan semester).
* **FR-02 — Manajemen Mahasiswa:** Input data mahasiswa secara manual (NIM & Nama Lengkap) atau impor massal dari file `.csv` ke dalam kelas.
* **FR-03 — Sesi Pertemuan:** Buat sesi pertemuan baru dengan penomoran pertemuan otomatis, tanggal, serta catatan materi bahasan opsional.
* **FR-04 — Input Absensi Cepat (*One-Tap*):** Status default seluruh mahasiswa otomatis **Hadir (H)** saat sesi baru dibuat. Dosen cukup mengetuk tombol status (`H / I / S / A`) dan setiap perubahan langsung tersimpan otomatis ke SQLite.
* **FR-05 — Edit Absensi Lama:** Buka kembali dan perbarui status kehadiran atau keterangan pada pertemuan-pertemuan sebelumnya.
* **FR-06 — Rekapitulasi Otomatis:** Hitung total pertemuan, jumlah H/I/S/A, serta persentase kehadiran tiap mahasiswa secara otomatis (dengan indikator warna merah jika kehadiran < 75%).
* **FR-07 — Ekspor Laporan:** Ekspor tabel rekap kehadiran ke format **PDF** (siap cetak) atau **CSV** yang tersimpan langsung di penyimpanan lokal perangkat.
* **FR-08 — Backup & Restore Database:** Cadangkan (salin file `.db`) dan pulihkan database SQLite lokal dari penyimpanan internal perangkat agar data tetap aman saat pindah HP.

---

## Teknologi yang Digunakan

* **Framework:** Flutter (Dart)
* **Database Lokal:** SQLite (`sqflite`)
* **State Management:** Provider
* **Utilitas Dokumen:** `pdf`, `printing`, `csv`, `file_picker`, `intl`
* **Platform:** Android (dan mendukung iOS)

---

## Struktur Database Lokal (SQLite)

1. `mata_kuliah` (`id_matkul`, `kode_kelas`, `nama_matkul`, `sks`, `semester`)
2. `mahasiswa` (`nim`, `id_matkul` \[Composite PK\], `nama_lengkap`)
3. `pertemuan` (`id_pertemuan`, `id_matkul`, `pertemuan_ke`, `tanggal`, `materi`)
4. `detail_absensi` (`id_absen`, `id_pertemuan`, `nim`, `id_matkul`, `status`, `keterangan`)

---

## Cara Instalasi APK

1. Buka tab **Releases** di sisi kanan halaman repository GitHub ini.
2. Pada rilis terbaru (**`Absensi v1.0.0`**), unduh file **`Absensi-v1.0.0.apk`** di bagian **Assets**.
3. Buka file APK yang sudah diunduh di HP Android Anda.
4. Jika muncul peringatan keamanan, izinkan **Instal dari sumber tidak dikenal**.
5. Setelah terpasang, buka aplikasi **Absensi** — aplikasi siap digunakan langsung dalam mode offline.

---

## Penyusun

* **Nama:** Ahmad Bagas Ardiansyah
* **NIM:** 701240001