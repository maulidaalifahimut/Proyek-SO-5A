# Portofolio Proyek Akhir Sistem Operasi (Topik 5A)

## 1. Identitas
* **Nama:** Maulida Nabil Alifah
* **NIM:** 2510512138
* **Kelas / Kelompok:** PBI / Kelompok 04 (Topik 5A)
* **Peran & Modul:** Anggota 3 — Pengembang modul `verify.sh` dan analisis integritas data menggunakan SHA-256.
* **Repository Utama:** https://github.com/by-dhikagalng/Proyek-SO-5A
* **Commit Acuan Final:** `8a667f1`

## 2. Ringkasan Proyek
Proyek ini membangun sistem otomasi backup dan pemulihan data berbasis Bash Script secara modular di lingkungan Linux menggunakan Ubuntu WSL 2. Sistem terdiri dari lima modul utama, yaitu `validate.sh`, `backup.sh`, `verify.sh`, `restore.sh`, dan `main.sh`. Sistem juga dilengkapi dengan verifikasi integritas SHA-256, mitigasi path traversal, sinkronisasi proses menggunakan `flock`, pengaturan permission non-root, serta isolasi Docker menggunakan bind mount read-only.

## 3. Kontribusi Teknis Pribadi
* **Modul yang Dikerjakan:** `scripts/verify.sh` dan `evidence/verify-nonroot.txt`.
* **Implementasi Utama:**
  * Mengembangkan mekanisme verifikasi integritas arsip backup menggunakan algoritma SHA-256 dengan perintah `sha256sum -c`.
  * Menambahkan pemeriksaan parameter, keberadaan file arsip, dan file checksum sebelum proses verifikasi dilakukan.
  * Melakukan pemeriksaan struktur arsip `.tar.gz` menggunakan perintah `tar -tzf` untuk memastikan arsip dapat dibaca dan memiliki struktur yang valid.
  * Menangani skenario positif dengan exit status 0 ketika checksum cocok dan arsip valid, serta skenario negatif dengan exit status 4 ketika arsip mengalami perubahan atau tidak valid.
* **Kolaborasi Git/GitHub:** Menggunakan branch terpisah `fitur-verify-nonroot`, melakukan commit dan push perubahan bukti pengujian serta perbaikan file arsip pengujian ke repository utama untuk proses integrasi melalui Pull Request.

## 4. Bukti Pengujian
* **File Bukti di Repository:** `evidence/verify-nonroot.txt`
* **Ringkasan Hasil:**
  * **Skenario Positif:** Arsip backup valid dan nilai checksum SHA-256 sesuai. Verifikasi berhasil dengan exit status 0.
  * **Skenario Negatif:** Arsip dimodifikasi dengan menambahkan data sehingga checksum tidak cocok. Sistem mendeteksi perubahan dan menolak arsip dengan exit status 4.
  * **Lingkungan Pengujian:** Ubuntu WSL 2 menggunakan akun non-root `maulida`.
* **Commit Kontribusi:** `b5fdb6b` (commit pada branch `fitur-verify-nonroot`).

## 5. Refleksi Konsep Sistem Operasi
Melalui pengerjaan modul verifikasi, saya mempelajari pentingnya integritas data dalam pengelolaan sistem berkas pada Linux. Algoritma SHA-256 dapat digunakan untuk mendeteksi perubahan atau kerusakan file dengan membandingkan nilai hash aktual dan nilai hash yang tersimpan sebelumnya. Saya juga memahami bahwa pemeriksaan checksum perlu dilengkapi dengan validasi struktur arsip agar file backup benar-benar dapat dibaca sebelum digunakan untuk pemulihan data. Pengujian menggunakan akun non-root memberikan pemahaman mengenai pelaksanaan proses verifikasi tanpa harus menggunakan hak akses administrator.
