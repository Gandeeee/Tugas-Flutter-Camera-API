# Tugas 7 - Implementasi Camera API pada Flutter

## Identitas
* **Nama**: Kadek Gandhi Wahyu Jaya Suastika
* **NIM**: 1202230017
* **Program Studi**: S1 Teknologi Informasi (Cybersecurity & Digital Innovations)
* **Mata Kuliah**: Aplikasi Perangkat Bergerak (APB)

---

## Deskripsi Aplikasi
Aplikasi ini merupakan hasil implementasi fitur integrasi perangkat keras kamera menggunakan framework Flutter. Fungsi utama aplikasi adalah memungkinkan pengguna untuk mengakses sensor kamera secara langsung, melihat tampilan pratinjau (preview), dan melakukan penangkapan gambar (capture) melalui antarmuka yang estetis.

Aplikasi dirancang dengan tema gelap (dark mode) dan memiliki sistem navigasi otomatis yang akan mengarahkan pengguna ke layar hasil tangkapan segera setelah tombol kamera ditekan. Layar hasil tersebut dilengkapi dengan informasi metadata seperti jalur penyimpanan file dan waktu pengambilan gambar.

---

## Pembelajaran Teknis
Dalam proses pengerjaan proyek ini, terdapat beberapa aspek teknis mendalam yang berhasil dipelajari dan diimplementasikan:

1. **Integrasi Hardware Asinkron**: Mempelajari cara melakukan inisialisasi CameraController secara asinkron sebelum widget dirender untuk mencegah error pada siklus hidup aplikasi.
2. **Optimasi Arsitektur ARM64**: Melakukan penyesuaian lingkungan pengembangan pada MacBook Air M2 dengan mengunci konfigurasi Java Development Kit pada versi 17 (LTS) melalui pengaturan "jdk-dir" guna menghindari konflik versi mayor pada sistem build Gradle.
3. **Java Desugaring Versi Terbaru**: Mengimplementasikan "coreLibraryDesugaring" versi 2.1.5 untuk mendukung fungsionalitas Java 8+ yang diwajibkan oleh library kamera terbaru pada platform Android.
4. **Manajemen State dan Dispose**: Memahami pentingnya pembersihan resource (dispose) pada kontroler kamera untuk mencegah kebocoran memori (memory leak) saat pengguna berpindah halaman.
5. **Modern Flutter Syntax**: Menerapkan standar penulisan kode tahun 2026 yang menggunakan parameter bernama (named parameters) secara penuh pada seluruh komponen dekorasi dan logika navigasi.

---

## Evidence (Dokumentasi)

Bagian ini menunjukkan bukti bahwa aplikasi telah berhasil berjalan pada emulator Pixel 7a dengan spesifikasi Android 17 (API 37).
<img width="1710" height="1112" alt="Screenshot 2026-04-16 at 23 26 30" src="https://github.com/user-attachments/assets/197a3574-3a0b-448a-8e60-e6bd2f948202" />
<img width="1710" height="1112" alt="Screenshot 2026-04-16 at 23 26 58" src="https://github.com/user-attachments/assets/6c4e6209-cfe3-4694-90f3-ed683820465e" />
<img width="1710" height="1112" alt="Screenshot 2026-04-16 at 23 27 09" src="https://github.com/user-attachments/assets/c6abe93e-0821-48b7-a29d-51e1e5a0fd35" />


---
*Dokumen ini disusun sebagai bagian dari pemenuhan tugas mata kuliah Aplikasi Perangkat Bergerak.*
