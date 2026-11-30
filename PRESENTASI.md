# Materi Presentasi: Sistem Manajemen Antrean Prioritas dan Pemeriksaan Pasien Rawat Jalan pada Klinik Pratama

> **Mata Kuliah:** Praktikum Pemrograman Berorientasi Objek (PBO)  
> **Program Studi:** D3 Teknik Informatika PSDKU Lamongan – Politeknik Elektronika Negeri Surabaya (PENS)  
> **Tahun:** 2026  

---

## Slide 1: Judul & Tim Pengembang

**Sistem Manajemen Antrean Prioritas dan Pemeriksaan Pasien Rawat Jalan pada Klinik Pratama Berbasis Java GUI**

**Kelompok IT-A:**
1. **Fajrian Aprilio** (`3125521012`) — *Modul Antrean, Polimorfisme & Logika Prioritas*
2. **Arvin Dzaky Nugraha** (`3125521027`) — *Modul Entitas Person, Pasien, Dokter & Operasi CRUD*
3. **Muhammad Hanif Wijayanto** (`3125521029`) — *Modul Antarmuka Java Swing GUI, Interface `Storable` & File Handling CSV*

---

## Slide 2: Latar Belakang & Permasalahan

1. **Pencatatan Manual Rawan Kesalahan:** Pengelolaan data pasien, jadwal praktik dokter, dan antrean tanpa sistem terstruktur menyulitkan administrasi klinik.
2. **Kebutuhan Prioritas Pasien:** Pasien dengan kondisi khusus (lansia usia $\ge 60$ tahun, ibu hamil, atau kondisi darurat) perlu didahulukan dibandingkan pasien reguler.
3. **Kontrol Kuota Dokter:** Pendaftaran pasien harus mengecek sisa kuota praktik dokter secara otomatis agar tidak melebihi kapasitas harian.

**Solusi:** Aplikasi desktop berbasis **Java Swing (GUI)** dengan arsitektur **Object-Oriented Programming (OOP)** dan penyimpanan data permanen berbasis **CSV**.

---

## Slide 3: Fitur Utama Aplikasi

Aplikasi memiliki **3 tab utama** pada `MainFrameGUI`:

1. **Tab `📋 Pendaftaran & Antrean`**
   * Pendaftaran antrean dengan pengecekan sisa kuota dokter otomatis.
   * Klasifikasi tiket otomatis: **Prioritas (`P-00x`)** (lansia $\ge 60$ tahun, ibu hamil, darurat) dan **Reguler (`R-00x`)** (pasien umum).
   * Tombol **Panggil Berikutnya** yang otomatis mendahulukan tiket `PRIORITAS` berstatus `MENUNGGU` sebelum `REGULER`.
   * Siklus status antrean: `MENUNGGU` $\rightarrow$ `DIPERIKSA` $\rightarrow$ `SELESAI`, atau `BATAL` (kuota dokter otomatis dikembalikan).
2. **Tab `👤 Kelola Data Pasien`**
   * CRUD data pasien (Tambah, Tampilkan pada `JTable`, Ubah, Hapus).
   * *Search Bar* untuk mencari pasien berdasarkan ID atau Nama.
3. **Tab `🩺 Kelola Data Dokter`**
   * CRUD data dokter, poli, jadwal praktik, dan kuota harian.
   * *Search Bar* untuk mencari dokter berdasarkan ID, Nama, atau Poli.

---

## Slide 4: Arsitektur & Struktur Proyek

Proyek terdiri dari **9 tipe (`class`/`interface`)** di dalam `src/klinik/` dan **3 file CSV** di dalam `data/`:

```text
ClinicQueueManagement/
├── data/
│   ├── pasien.csv          # Data pasien
│   ├── dokter.csv          # Data dokter, poli, jadwal, dan kuota
│   └── antrean.csv         # Data tiket antrean & status pemeriksaan
└── src/klinik/
    ├── Storable.java       # Interface kontrak konversi objek ke CSV
    ├── Person.java         # Abstract superclass entitas orang
    ├── Patient.java        # Subclass pasien (extends Person)
    ├── Doctor.java         # Subclass dokter (extends Person)
    ├── QueueTicket.java    # Abstract superclass tiket antrean
    ├── RegularTicket.java  # Subclass tiket reguler (Prioritas 2)
    ├── PriorityTicket.java # Subclass tiket prioritas (Prioritas 1)
    ├── ClinicService.java  # Service/Controller logika bisnis & File I/O
    └── MainFrameGUI.java   # Antarmuka pengguna (extends JFrame)
```

### Diagram Hubungan Kelas

```mermaid
classDiagram
    class Storable {
        <<interface>>
    }
    class Person {
        <<abstract>>
    }
    class Patient
    class Doctor
    class QueueTicket {
        <<abstract>>
    }
    class RegularTicket
    class PriorityTicket
    class ClinicService
    class MainFrameGUI

    Person <|-- Patient
    Person <|-- Doctor
    QueueTicket <|-- RegularTicket
    QueueTicket <|-- PriorityTicket
    Storable <|.. Person
    Storable <|.. QueueTicket
    MainFrameGUI --> ClinicService
    ClinicService --> Patient
    ClinicService --> Doctor
    ClinicService --> QueueTicket
```

---

## Slide 5: Penerapan Konsep OOP (Bagian 1)

| Konsep OOP | Penerapan di Kode Program |
| :--- | :--- |
| **Class & Object** | 9 tipe (`Person`, `Patient`, `Doctor`, `QueueTicket`, `RegularTicket`, `PriorityTicket`, `Storable`, `ClinicService`, `MainFrameGUI`) yang saling berinteraksi. |
| **Constructor** | Seluruh kelas entitas memakai *constructor* berparameter dan memanggil `super(...)` untuk menginisialisasi atribut kelas induk. |
| **Encapsulation** | Seluruh atribut menggunakan *access modifier* `private` dan diakses/diubah melalui *getter* dan *setter*. |
| **Abstraction** | Menggunakan 2 *abstract class* (`Person`, `QueueTicket`) dan 1 *interface* (`Storable`). |

---

## Slide 6: Penerapan Konsep OOP (Bagian 2)

| Konsep OOP | Penerapan di Kode Program |
| :--- | :--- |
| **Inheritance** | `Patient` & `Doctor` mewarisi `Person`; `RegularTicket` & `PriorityTicket` mewarisi `QueueTicket`; `MainFrameGUI` mewarisi `javax.swing.JFrame`. |
| **Polymorphism** | *Method overriding* pada `getRole()`, `toCsv()`, `getPrioritas()`, dan `getJenisAntrean()`. Saat memanggil antrean, `ClinicService` memeriksa `getPrioritas()` pada `ArrayList<QueueTicket>` secara polimorfik. |
| **Collection Framework** | `ClinicService` menggunakan `ArrayList<Patient>`, `ArrayList<Doctor>`, dan `ArrayList<QueueTicket>`. |
| **Exception Handling** | Blok `try-catch` untuk `NumberFormatException` (validasi input angka di GUI dengan `JOptionPane`) dan `IOException` (baca/tulis CSV). |
| **File Handling** | Menggunakan `BufferedReader`, `FileReader`, `BufferedWriter`, dan `FileWriter` untuk sinkronisasi data ke `pasien.csv`, `dokter.csv`, dan `antrean.csv`. |

---

## Slide 7: Skenario Live Demo Aplikasi

Urutan demo saat presentasi agar seluruh fitur terlihat jelas:

1. **Menjalankan Aplikasi**
   ```bash
   javac -d bin src/klinik/*.java
   java -cp bin klinik.MainFrameGUI
   ```
2. **Demo Tab Data Pasien:** Tambah 1 pasien reguler (usia $< 60$) dan 1 pasien lansia (usia $\ge 60$), lalu uji fitur *Search Bar*.
3. **Demo Tab Data Dokter:** Tampilkan daftar dokter, jadwal praktik, dan sisa kuota harian.
4. **Demo Tab Pendaftaran & Antrean:**
   * Daftarkan pasien reguler terlebih dahulu $\rightarrow$ mendapat nomor `R-00x`.
   * Daftarkan pasien lansia $\rightarrow$ otomatis mendapat nomor `P-00x` (`PRIORITAS`).
   * Klik **Panggil Berikutnya** $\rightarrow$ buktikan `P-00x` dipanggil **lebih dulu** daripada `R-00x`.
   * Ubah status antrean ke `SELESAI`, dan tunjukkan status `BATAL` mengembalikan sisa kuota dokter.
5. **Demo Validasi Input:** Masukkan huruf pada kolom Umur/Kuota untuk menunjukkan penanganan `NumberFormatException` melalui dialog `JOptionPane` tanpa *crash*.
6. **Demo Persistensi CSV:** Tutup lalu buka kembali aplikasi (atau periksa `data/antrean.csv`) untuk membuktikan data tersimpan permanen.

---

## Slide 8: Daftar Pertanyaan Umum Saat Tanya Jawab (Q&A)

* **Di mana letak polimorfisme pada proyek ini?**  
  Pada `ClinicService` yang menyimpan objek `RegularTicket` dan `PriorityTicket` di dalam satu koleksi `ArrayList<QueueTicket>`, lalu memanggil `getPrioritas()` dan `getJenisAntrean()` secara polimorfik untuk menentukan urutan pemanggilan.
* **Mengapa menggunakan `abstract class` (`Person`, `QueueTicket`) dan `interface` (`Storable`) sekaligus?**  
  `Person` dan `QueueTicket` merepresentasikan pewarisan sifat dasar entitas (*is-a*), sedangkan `Storable` berfungsi sebagai kontrak kemampuan serialisasi ke format CSV (*can-do*) yang dapat diterapkan lintas hierarki kelas.
* **Bagaimana jika terjadi salah input pada form GUI?**  
  Input angka divalidasi dengan `try-catch (NumberFormatException)` dan menampilkan peringatan `JOptionPane` sehingga program tetap berjalan stabil.

---

## Slide 9: Penutup

* Aplikasi **Sistem Manajemen Antrean Prioritas Klinik Pratama** berhasil mengotomatiskan pengelolaan pasien, kuota dokter, antrean prioritas, dan penyimpanan CSV dalam antarmuka Java Swing yang interaktif.
* **Terima kasih & Sesi Tanya Jawab.**
