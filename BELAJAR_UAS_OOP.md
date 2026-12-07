# Panduan Belajar UAS PBO (Dari Nol Sampai Paham Projek Sendiri)

> File ini dibuat khusus supaya kamu paham **OOP (Object-Oriented Programming)** dari **nol**, dengan bahasa yang paling sederhana, lalu langsung melihat bukti nyatanya di kode projek **Sistem Antrean Klinik** milikmu sendiri.

---

## Bagian 0: Pemanasan Dari Nol (Sebelum Masuk ke 5 Konsep Utama)

Kalau kamu masih bingung *"sebenernya class dan object itu apa sih?"*, bayangkan seperti ini:

1. **Class = Cetakan Kue**
   * Cetakan kue **bukan** kuenya, tapi **gambar/aturan** tentang kue itu nanti bentuknya seperti apa (ada warna, ada rasa).
   * Di projekmu, `Patient.java` adalah **cetakan** untuk data pasien. Di dalamnya ditulis: *"setiap pasien punya `id`, `nama`, `umur`, `noTelp`, `alamat`, `keluhan`"*.

2. **Object = Kue yang Sudah Jadi**
   * Dari satu cetakan `Patient`, kamu bisa mencetak banyak pasien sungguhan:
     * Pasien 1: `P01`, Andi Pratama, 22 tahun.
     * Pasien 2: `P02`, Mbah Karto, 65 tahun.
   * Setiap pasien sungguhan itu disebut **Object** (dibuat pakai kata kunci `new`, contoh: `new Patient(...)`).

3. **Constructor = Proses Mencetak Kue Pertama Kali**
   * Waktu kamu bikin kue (`new Patient("P01", "Andi", 22, ...)`), yang jalan pertama kali adalah **Constructor**.
   * Fungsinya memastikan objek langsung punya data lengkap saat baru lahir.

4. **Method = Kemampuan / Aksi yang Bisa Dilakukan Object**
   * Kalau atribut itu **data** (nama, umur), method itu **aksi** (misal: `isLansia()` untuk mengecek apakah umur $\ge 60$, atau `toCsv()` untuk mengubah data pasien jadi teks CSV).

---

## 1. Encapsulation (Pembungkusan & Perlindungan Data)

### Bahasa Bayinya:
Bayangkan data di dalam objek itu seperti **uang di dalam brankas**.  
Orang luar **tidak boleh** langsung merogoh brankas seenaknya. Kalau mau ambil atau ganti isi, harus lewat **satpam** (method `getter` dan `setter`).

### Kenapa Kita Butuh Encapsulation?
Kalau atribut dibuat `public`, siapa saja dari file lain bisa menulis `pasien.umur = -999;` atau `pasien.id = "";` secara sembarangan, dan datanya jadi rusak.  
Dengan `private`:
* Data aman dari perubahan sembarangan.
* Kita bisa **membatasi** mana yang boleh diubah dan mana yang **tidak boleh** diubah.

### Bukti di Projekmu:
Lihat file `src/klinik/Person.java`:
```java
public abstract class Person implements Storable {
    private String id;
    private String nama;
    private int umur;
    private String noTelp;
```
* Semua variabelnya pakai **`private`** (brankas terkunci).
* Untuk **melihat** isinya, pakai **Getter** (`getId()`, `getNama()`, `getUmur()`, `getNoTelp()`).
* Untuk **mengubah** isinya, pakai **Setter** (`setNama(...)`, `setUmur(...)`, `setNoTelp(...)`).
* **Perhatikan ini (nilai plus saat ditanya dosen!):**  
  `id` di `Person.java` dan `nomorAntrean` di `QueueTicket.java` **hanya punya `getId()` / `getNomorAntrean()`, TIDAK punya `setId()` / `setNomorAntrean()`**.  
  **Kenapa?** Karena ID pasien dan nomor tiket antrean tidak boleh diganti-ganti setelah dibuat! Sedangkan `status` di `QueueTicket.java` punya `setStatus(...)` karena status memang harus berubah dari `MENUNGGU` $\rightarrow$ `DIPERIKSA` $\rightarrow$ `SELESAI` atau `BATAL`.

---

## 2. Inheritance (Pewarisan)

### Bahasa Bayinya:
Bayangkan **Orang Tua** mewariskan sifat ke **Anak**.  
Kalau Orang Tua punya mata, hidung, dan nama keluarga, maka Anak otomatis punya mata, hidung, dan nama keluarga **tanpa perlu bikin dari awal lagi**. Anak tinggal nambahin bakat khususnya sendiri.

### Kenapa Kita Butuh Inheritance?
Supaya kita **tidak capek menulis kode yang sama berulang-ulang** (*an◊ti copy-paste*).

### Bukti di Projekmu (Ada 3 Pasang Pewarisan):
Kata kunci pewarisan di Java adalah **`extends`**.

1. **`Patient extends Person` dan `Doctor extends Person`**
   * Pasien dan Dokter sama-sama manusia. Keduanya sama-sama punya `id`, `nama`, `umur`, `noTelp`.
   * Daripada menulis 4 variabel + getter/setter itu dua kali, cukup tulis sekali di `Person.java`.
   * Lalu:
     * `Patient.java` cukup menambahkan yang khusus pasien: `alamat` dan `keluhan`, plus `isLansia()`.
     * `Doctor.java` cukup menambahkan yang khusus dokter: `poli`, `jadwalPraktik`, `kuota`, `terisi`.
   * Di constructor anak, kita memanggil **`super(...)`** untuk menitipkan pengisian data dasar ke orang tuanya (`Person`):
     ```java
     // Patient.java
     public Patient(String id, String nama, int umur, String noTelp, String alamat, String keluhan) {
         super(id, nama, umur, noTelp); // kirim ke constructor Person
         this.alamat = alamat;
         this.keluhan = keluhan;
     }
     ```

2. **`RegularTicket extends QueueTicket` dan `PriorityTicket extends QueueTicket`**
   * Tiket Reguler dan Tiket Prioritas sama-sama punya `nomorAntrean`, `patient`, `doctor`, `status` (diwarisi dari `QueueTicket.java`).
   * `PriorityTicket.java` tinggal menambahkan atribut khusus `alasanPrioritas` (misalnya `"Lansia"`, `"Ibu Hamil"`, `"Darurat"`).

3. **`MainFrameGUI extends JFrame`**
   * `MainFrameGUI` mewarisi `JFrame` (bawaan Java Swing) supaya kelas kita otomatis punya kemampuan jadi jendela aplikasi desktop (ada tombol close, judul jendela, ukuran layar, dll.).

---

## 3. Polymorphism (Satu Perintah, Banyak Bentuk/Hasil)

### Bahasa Bayinya:
Bayangkan kamu memberi satu perintah yang sama: **"Bersuara!"**
* Kalau yang disuruh **Kucing**, keluarnya *"Meong"*.
* Kalau yang disuruh **Anjing**, keluarnya *"Guk-guk"*.
Perintahnya **sama**, tapi hasilnya **berbeda tergantung siapa objeknya**.

### Kenapa Kita Butuh Polymorphism?
Supaya kode utama kita (`ClinicService`) tidak pusing memeriksa jenis objek satu per satu pakai banyak `if-else`.

### Bukti di Projekmu:
Ada dua hal yang saling berhubungan:
1. **Method Overriding (`@Override`)** — Anak menulis ulang method milik Orang Tua dengan caranya sendiri:
   * Di `Person.java` ada `getRole()`.
     * `Patient.java` meng-override menjadi `"Pasien"`.
     * `Doctor.java` meng-override menjadi `"Dokter"`.
   * Di `QueueTicket.java` ada `getPrioritas()` dan `getJenisAntrean()`.
     * `PriorityTicket.java` meng-override `getPrioritas()` mengembalikan **`1`** dan `getJenisAntrean()` mengembalikan **`"PRIORITAS"`**.
     * `RegularTicket.java` meng-override `getPrioritas()` mengembalikan **`2`** dan `getJenisAntrean()` mengembalikan **`"REGULER"`**.
   * Di `PriorityTicket.java`, `toCsv()` juga di-override agar ikut mencetak `alasanPrioritas` di kolom terakhir CSV (sedangkan tiket reguler hanya `-`).

2. **Pemakaian Polimorfik di `ClinicService.java` (INI YANG PALING PENTING!):**
   * Semua tiket—baik `RegularTicket` maupun `PriorityTicket`—disimpan dalam **satu daftar yang sama**:
     ```java
     private ArrayList<QueueTicket> daftarAntrean = new ArrayList<>();
     ```
   * Saat tombol **Panggil Berikutnya** ditekan (`panggilBerikutnya()`), `ClinicService` cukup memanggil:
     ```java
     if (t.getStatus().equals("MENUNGGU") && t.getPrioritas() == 1)
     ```
   * `ClinicService` **tidak peduli** apakah `t` itu `PriorityTicket` atau `RegularTicket`—dia cukup panggil `t.getPrioritas()`, dan Java otomatis menjalankan method milik objek aslinya!

---

## 4. Abstraction (Kerangka Setengah Jadi & Kontrak Kerja)

### Bahasa Bayinya:
Ada dua alat di Java untuk membuat abstraksi:
1. **`abstract class` = Kerangka Setengah Jadi**
   * Bayangkan kata **"Kendaraan"**. Kamu tidak bisa datang ke dealer lalu bilang *"Mas, beli Kendaraan satu"* — pasti ditanya *"Kendaraan apa? Motor atau Mobil?"*.
   * Jadi "Kendaraan" hanya **konsep induk**, tidak bisa dibuat objeknya langsung (`new Person(...)` akan error!).
2. **`interface` = Surat Kontrak Kerja**
   * Isinya hanya daftar janji: *"Siapa pun yang tanda tangan kontrak ini, WAJIB punya kemampuan X"*. Tidak peduli kamu orang, tiket, atau barang.

### Kenapa Kita Butuh Abstraction?
* Mencegah programmer salah membuat objek umum yang tidak masuk akal di dunia nyata (tidak ada "orang tanpa peran" atau "tiket tanpa jenis").
* Memaksa semua kelas anak wajib mengisi method penting (kalau lupa, kode langsung merah/error saat dikompilasi).

### Bukti di Projekmu:
1. **2 Abstract Class:**
   * `public abstract class Person` (`Person.java`):
     Punya `public abstract String getRole();` — artinya *"Saya tidak tahu kamu siapa, jadi anak saya (`Patient` dan `Doctor`) WAJIB menentukan perannya masing-masing!"*
   * `public abstract class QueueTicket` (`QueueTicket.java`):
     Punya `public abstract int getPrioritas();` dan `public abstract String getJenisAntrean();` — memaksa `RegularTicket` dan `PriorityTicket` wajib menentukan angka prioritas dan namanya.
2. **1 Interface:**
   * `public interface Storable` (`Storable.java`):
     ```java
     public interface Storable {
         String toCsv();
     }
     ```
     Ini adalah **kontrak penyimpanan CSV**. Karena `Person` dan `QueueTicket` menulis `implements Storable`, maka semua turunannya (`Patient`, `Doctor`, `RegularTicket`, `PriorityTicket`) **wajib** bisa diubah menjadi teks baris CSV lewat `toCsv()`.

---

## 5. Hubungan dan Interaksi Antarkelas (Cara Kerja Seluruh Projek)

Supaya tidak bingung bagaimana 9 file ini saling ngobrol, bayangkan aplikasi klinikmu seperti **Restoran**:

* **`MainFrameGUI.java` = Pelayan (Kasir / Tampilan Depan)**
  * Tugasnya hanya menampilkan layar (3 Tab: Antrean, Pasien, Dokter), menerima ketikan/klik tombol dari user, mengecek kalau user salah ketik huruf di kolom angka (`try-catch NumberFormatException`), lalu **meneruskan perintah ke Dapur (`ClinicService`)**.
* **`ClinicService.java` = Koki di Dapur (Otak & Pengatur Data)**
  * Menyimpan 3 daftar di memori pakai `ArrayList`:
    * `daftarPasien` (`ArrayList<Patient>`)
    * `daftarDokter` (`ArrayList<Doctor>`)
    * `daftarAntrean` (`ArrayList<QueueTicket>`)
  * Menjalankan logika bisnis: cek kuota dokter penuh/tidak, buat `PriorityTicket` kalau lansia ($\ge 60$) atau dicentang prioritas, buat `RegularTicket` kalau umum, panggil prioritas `1` dulu sebelum `2`, kembalikan kuota kalau status `BATAL`, serta baca/tulis 3 file CSV di folder `data/`.
* **`Patient`, `Doctor`, `RegularTicket`, `PriorityTicket` = Bahan Baku / Data**
  * Objek-objek ini yang diolah oleh `ClinicService` dan ditampilkan ke tabel oleh `MainFrameGUI`.

### Contoh Alur Nyata Saat Kamu Klik "+ Daftarkan Antrean":
```text
User klik tombol di MainFrameGUI
   │
   ▼
MainFrameGUI mengambil Pasien & Dokter yang dipilih di dropdown
   │
   ▼
MainFrameGUI memanggil service.daftarAntrean(pasien, dokter, isPrioritas, alasan)
   │
   ▼
ClinicService mengecek: dokter.isKuotaPenuh() ?
   ├── Jika penuh -> kembalikan null -> MainFrameGUI tampilkan pop-up "Kuota Penuh"
   └── Jika masih ada:
          ├── Jika prioritas -> buat objek new PriorityTicket(...)
          └── Jika reguler   -> buat objek new RegularTicket(...)
          Lalu: dokter.tambahTerisi() (kuota terpakai +1)
          Lalu: masukkan tiket ke ArrayList daftarAntrean
   │
   ▼
MainFrameGUI memperbarui tabel antrean dan dropdown sisa kuota dokter
```

### Hubungan Relasi Antar-Class (Istilah Penting untuk UAS):
* **Inheritance (*is-a* / "adalah"):**  
  `Patient` **adalah** `Person`. `PriorityTicket` **adalah** `QueueTicket`.
* **Realization / Implementation (*can-do* / "bisa"):**  
  `Person` dan `QueueTicket` **bisa** disimpan ke CSV karena `implements Storable`.
* **Association / Aggregation (*has-a* / "memiliki"):**
  * `QueueTicket` **memiliki** 1 `Patient` dan 1 `Doctor` (lihat atribut `private Patient patient;` dan `private Doctor doctor;` di `QueueTicket.java`).
  * `ClinicService` **memiliki** banyak `Patient`, `Doctor`, dan `QueueTicket` di dalam `ArrayList`.
  * `MainFrameGUI` **memiliki** 1 `ClinicService` (`private ClinicService service = new ClinicService();`).

---

## 6. Cheat Sheet Tanya-Jawab UAS (Hafalkan Ini!)

Kalau dosen atau penguji bertanya soal projekmu, jawab dengan poin singkat ini:

1. **"Apa bedanya `abstract class` dan `interface` di projekmu?"**  
   * *Jawab:* `abstract class` (`Person`, `QueueTicket`) dipakai untuk mewariskan atribut dan sifat dasar dari keluarga yang sama (*is-a*), sedangkan `interface` (`Storable`) dipakai sebagai kontrak kemampuan (`toCsv()`) yang bisa dipakai oleh kelas dari keluarga berbeda (*can-do*).

2. **"Mana bukti Encapsulation di kode kamu?"**  
   * *Jawab:* Semua atribut di `Person`, `Patient`, `Doctor`, dan `QueueTicket` memakai `private`. Aksesnya lewat getter/setter. Contohnya `id` dan `nomorAntrean` hanya punya getter tanpa setter agar tidak bisa diubah sembarangan.

3. **"Mana bukti Polymorphism di kode kamu?"**  
   * *Jawab:* Di `ClinicService`, `daftarAntrean` bertipe `ArrayList<QueueTicket>` yang isinya campuran `RegularTicket` dan `PriorityTicket`. Saat memanggil antrean berikutnya, program memanggil `t.getPrioritas()`—hasilnya otomatis `1` untuk prioritas dan `2` untuk reguler sesuai method override masing-masing kelas.

4. **"Kenapa pakai `ArrayList` bukan array biasa?"**  
   * *Jawab:* Karena jumlah pasien, dokter, dan antrean di klinik selalu bertambah dan berkurang secara dinamis, sedangkan array biasa ukurannya tetap.

5. **"Bagaimana kalau user salah input huruf di kolom umur atau kuota?"**  
   * *Jawab:* Ditangani oleh `try-catch (NumberFormatException)` di `MainFrameGUI` sehingga program tidak *crash* dan memunculkan pesan peringatan lewat `JOptionPane`.
