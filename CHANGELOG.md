# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-28

### Added
- **Lapisan Data & SQLite Offline (`sqflite` + `sqflite_common_ffi`)**:
  - 4 tabel relasional sesuai SRS (`mata_kuliah`, `mahasiswa` dengan composite PK `(nim, id_matkul)`, `pertemuan`, `detail_absensi` dengan `UNIQUE(id_pertemuan, nim)`).
  - `PRAGMA foreign_keys = ON` aktif di `onConfigure` dengan `ON DELETE CASCADE`.
  - Model Dart lengkap (`MataKuliah`, `Mahasiswa`, `Pertemuan`, `DetailAbsensi`, `RekapAbsensi`) beserta `fromMap()`/`toMap()`.
  - Transaksi atomik `createPertemuanWithDefaultAbsen()` untuk membuat pertemuan baru sekaligus mengisi status default `H` untuk seluruh mahasiswa di kelas.
- **FR-01 — Manajemen Mata Kuliah**: CRUD mata kuliah (kode kelas, nama, SKS, semester) dalam tampilan `Card` dan modal bottom sheet di `KelasScreen`.
- **FR-02 — Manajemen Mahasiswa**: Tambah/edit/hapus mahasiswa manual dan **Import CSV** (`NIM,Nama Lengkap`, mendukung pemisah `,`/`;`, BOM UTF-8, deteksi header, dan pengabaian NIM duplikat) di `DetailKelasScreen` + `CsvHelper`.
- **FR-03 — Sesi Pertemuan**: Riwayat pertemuan dan pembuatan sesi pertemuan baru dengan `pertemuan_ke` otomatis, tanggal default hari ini, dan catatan materi opsional.
- **FR-04 & FR-05 — Input Absensi Cepat & Edit Absensi Lama**: Layar `AbsensiScreen` dengan tombol status horizontal `H | I | S | A` berkode warna (Hijau/Biru/Kuning/Merah), *auto-save* instan ke SQLite (*optimistic UI* dengan rollback saat gagal), dialog keterangan per mahasiswa, serta dukungan pengeditan pertemuan lama.
- **FR-06 — Rekap Kehadiran Otomatis**: Layar `RekapScreen` dengan dropdown pilih mata kuliah, perhitungan otomatis total pertemuan, `H/I/S/A`, dan persentase `(H / totalPertemuan) × 100%` beserta indikator warna merah untuk kehadiran `< 75%`.
- **FR-07 — Ekspor Laporan Lokal**: Export PDF A4 siap cetak 100% offline (`pdf` & `printing`) dan Export CSV (`csv` & `file_picker`).
- **FR-08 — Backup & Restore Database**: Layar `PengaturanScreen` & `BackupHelper` untuk mencadangkan dan memulihkan file `.db` SQLite lokal dengan validasi *magic header* SQLite dan pembersihan file sidecar (`-wal`, `-shm`, `-journal`).
- **Navigasi & UI**: Material 3 (Light/Dark Mode mengikuti sistem) dengan `NavigationBar` utama (`Kelas`, `Rekap`, `Pengaturan`).
- **Branding & Ikon**: Nama tampilan aplikasi diubah menjadi **`Absensi`** dan ikon launcher Android dibuat menggunakan `flutter_launcher_icons`.

### Fixed
- Menampilkan pesan error secara langsung di `KelasScreen` dan di dalam modal bottom sheet tambah/edit kelas agar tidak tertutup sheet.
- Memperbaiki error `TextEditingController was used after being disposed` pada dialog keterangan izin/catatan di `AbsensiScreen` dengan memisahkannya ke `StatefulWidget` (`_KeteranganDialog`).
- Memperbarui `test/widget_test.dart` agar menguji `AbsenKelasApp` (bukan `MyApp` dari template lama).
- Menghapus penggunaan parameter deprecated `allowedExtensions` pada `FilePicker.saveFile`.
- Mengubah `ios: false` pada konfigurasi `flutter_launcher_icons` karena proyek saat ini tidak memiliki direktori `ios/`.
- Menambahkan aturan ignore pada `.gitignore` untuk file database/backup lokal (`*.db*`), metadata Windows, dan file keystore Android.

### Verified
- `flutter analyze`: **No issues found!**
- Bebas dari import/panggilan jaringan internet dan tidak meminta `android.permission.INTERNET` di `android/app/src/main/AndroidManifest.xml`.
