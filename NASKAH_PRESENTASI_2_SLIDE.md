# Naskah Kalimat Presentasi (2 Slide OOP)

> Naskah ini sudah dirapikan agar **lebih singkat, natural saat diucapkan, dan gampang diikuti audiens**. Tanda `[Tunjuk ...]` membantu kamu mengarahkan perhatian audiens ke bagian slide yang sedang dibahas.

---

## Slide 1: Penerapan Konsep OOP (Bagian 1)

**Pembuka:**
> *"Selanjutnya, saya akan menjelaskan penerapan konsep OOP pada proyek Sistem Antrean Klinik ini. Di slide pertama ada empat konsep dasar yang kami gunakan."*

1. **Class & Object** `[Tunjuk kotak Class & Object]`  
   > *"Pertama, **Class dan Object**. Kami membagi sistem menjadi **9 tipe program** yang saling bekerja sama—ada class data seperti Pasien, Dokter, dan Tiket, ada `ClinicService` untuk mengatur logika, dan `MainFrameGUI` untuk tampilan. Jadi kodenya terstruktur, tidak menumpuk di satu file."*

2. **Constructor** `[Tunjuk kotak Constructor]`  
   > *"Kedua, **Constructor**. Saat membuat objek baru—seperti pasien atau tiket antrean—kami memakai **constructor berparameter** supaya datanya langsung lengkap sejak awal. Pada kelas turunan, kami juga memanggil `super(...)` untuk meneruskan data dasar ke kelas induknya."*

3. **Encapsulation** `[Tunjuk kotak Encapsulation / ikon gembok]`  
   > *"Ketiga, **Encapsulation**. Semua atribut di class entitas kami buat **`private`** agar datanya aman dan tidak bisa diubah sembarangan dari luar. Aksesnya wajib lewat **`getter` dan `setter`**—misalnya `id` pasien hanya punya getter agar tidak tertimpa, sedangkan `status` antrean punya setter karena berubah dari Menunggu ke Diperiksa sampai Selesai."*

4. **Abstraction** `[Tunjuk kotak Abstraction]`  
   > *"Keempat, **Abstraction**. Kami memakai dua `abstract class`, yaitu `Person` dan `QueueTicket`, serta satu `interface`, yaitu `Storable`. `Person` dan `QueueTicket` dibuat abstract karena tidak ada objek 'orang umum' atau 'tiket umum'—harus spesifik. Sedangkan `Storable` jadi kontrak agar setiap objek wajib punya method `toCsv()` untuk disimpan ke file."*

**Transisi:**
> *"Berikutnya di slide kedua, kita lihat bagaimana kelas-kelas ini saling mewarisi, bekerja secara polimorfik, dan menyimpan datanya."*

---

## Slide 2: Penerapan Konsep OOP (Bagian 2)

**Pembuka:**
> *"Di slide kedua ini ada lima konsep lanjutan yang melengkapi sistem kami."*

1. **Inheritance** `[Tunjuk diagram Inheritance di kiri atas]`  
   > *"Pertama, **Inheritance**. `Patient` dan `Doctor` mewarisi `Person` karena sama-sama punya nama, umur, dan nomor telepon. Begitu juga `RegularTicket` dan `PriorityTicket` yang mewarisi `QueueTicket`, di mana `PriorityTicket` tinggal menambahkan atribut alasan prioritas."*

2. **Polymorphism** `[Tunjuk panah getPrioritas() di tengah]`  
   > *"Kedua, **Polymorphism**. Semua tiket—baik reguler maupun prioritas—ditangani oleh `ClinicService`. Saat tombol Panggil Berikutnya ditekan, `ClinicService` cukup memanggil `getPrioritas()`. Java otomatis mendahulukan tiket prioritas yang bernilai `1` sebelum reguler yang bernilai `2`, tanpa perlu banyak `if-else`."*

3. **Collection Framework (`ArrayList`)** `[Tunjuk kotak Collection Framework]`  
   > *"Ketiga, **Collection Framework**. Kami memakai **`ArrayList`** untuk menampung data pasien, dokter, dan tiket antrean di memori, karena jumlah datanya dinamis dan terus bertambah setiap hari."*

4. **Exception Handling (`try-catch`)** `[Tunjuk kotak Exception Handling]`  
   > *"Keempat, **Exception Handling**. Kami memasang **`try-catch`** untuk menangkap `NumberFormatException`—jadi kalau petugas salah ketik huruf di kolom angka, aplikasi tidak *crash* melainkan memunculkan peringatan—serta `IOException` saat mengakses file CSV."*

5. **File Handling** `[Tunjuk kotak File Handling]`  
   > *"Terakhir, **File Handling**. Supaya data tidak hilang saat aplikasi ditutup, kami memakai `BufferedReader`, `FileReader`, `BufferedWriter`, dan `FileWriter` untuk menyinkronkan data ke tiga file CSV: `pasien.csv`, `dokter.csv`, dan `antrean.csv`."*

**Penutup:**
> *"Sekian penjelasan penerapan OOP pada proyek kami. Terima kasih."*
