# Naskah Kalimat Presentasi (2 Slide OOP)

> File ini berisi **kalimat siap ucap** yang disesuaikan persis dengan isi 2 slide PPT kamu. Kalimatnya dibuat santai, mengalir, dan gampang dipahami oleh kamu maupun audiens (dosen & teman-teman).

---

## Slide 1: Penerapan Konsep OOP (Bagian 1)

### Kalimat Pembuka Slide
> *"Baik, sekarang kita masuk ke bagian penerapan konsep OOP pada proyek Sistem Antrean Klinik ini. Di slide pertama, ada empat konsep dasar yang kami terapkan, yaitu Class & Object, Constructor, Encapsulation, dan Abstraction."*

### 1. Class & Object
> *"Pertama, **Class dan Object**. Di proyek ini kami tidak menumpuk semua kode di satu file, melainkan membaginya menjadi **9 tipe program** yang saling bekerja sama—ada class data seperti Pasien, Dokter, dan Tiket Antrean, ada class pengatur logika yaitu `ClinicService`, dan ada class tampilan yaitu `MainFrameGUI`. Jadi tiap bagian punya tugasnya masing-masing."*

### 2. Constructor
> *"Kedua, **Constructor**. Setiap kali objek baru dibuat—misalnya saat mendaftarkan pasien atau menerbitkan tiket—kami menggunakan **constructor berparameter**. Tujuannya supaya data objek langsung terisi lengkap sejak awal. Pada kelas turunan, kami juga memanggil `super(...)` untuk meneruskan data dasar ke kelas induknya."*

### 3. Encapsulation
> *"Ketiga, **Encapsulation**. Semua atribut di dalam class entitas kami buat bersifat **`private`** supaya datanya aman dan tidak bisa diubah sembarangan dari luar. Kalau mau membaca atau mengubah data, harus lewat **`getter` dan `setter`**. Contohnya, `id` pasien hanya punya getter tanpa setter agar identitasnya tidak bisa tertimpa, sedangkan `status` antrean punya setter karena memang berubah dari Menunggu, Diperiksa, sampai Selesai."*

### 4. Abstraction
> *"Keempat, **Abstraction**. Kami menggunakan dua `abstract class`, yaitu `Person` dan `QueueTicket`, serta satu `interface` bernama `Storable`. `Person` dan `QueueTicket` dibuat abstract karena di klinik tidak ada objek 'orang umum' atau 'tiket umum'—yang ada pasti spesifik, seperti Pasien, Dokter, Tiket Reguler, atau Tiket Prioritas. Sedangkan `Storable` berfungsi sebagai kontrak agar setiap objek wajib punya method `toCsv()` untuk disimpan ke file."*

### Kalimat Transisi ke Slide 2
> *"Selanjutnya, di slide kedua ini kita lihat bagaimana kelas-kelas tadi saling mewarisi, bekerja secara polimorfik, dan menyimpan datanya."*

---

## Slide 2: Penerapan Konsep OOP (Bagian 2)

### Kalimat Pembuka Slide
> *"Di slide kedua ini ada lima konsep lanjutan yang melengkapi sistem kami, mulai dari Inheritance sampai File Handling."*

### 1. Inheritance (Pewarisan)
> *"Pertama, **Inheritance**. Seperti yang terlihat di diagram, `Patient` dan `Doctor` mewarisi `Person` karena sama-sama punya nama, umur, dan nomor telepon—jadi kami tidak perlu menulis ulang kode yang sama. Begitu juga `RegularTicket` dan `PriorityTicket` yang mewarisi `QueueTicket`, di mana `PriorityTicket` tinggal menambahkan atribut khusus yaitu alasan prioritas."*

### 2. Polymorphism (Polimorfisme)
> *"Kedua, **Polymorphism**. Ini adalah inti dari logika antrean kami. Semua tiket—baik reguler maupun prioritas—ditangani oleh `ClinicService`. Saat tombol Panggil Berikutnya ditekan, `ClinicService` cukup memanggil method `getPrioritas()` secara polimorfik. Java otomatis tahu kalau itu tiket prioritas nilainya `1` (didahulukan), dan kalau reguler nilainya `2`. Jadi urutannya langsung rapi tanpa perlu banyak `if-else` pengecekan tipe class."*

### 3. Collection Framework (`ArrayList`)
> *"Ketiga, **Collection Framework**. Untuk menampung data pasien, dokter, dan tiket antrean di memori, kami menggunakan **`ArrayList`**. Alasannya karena jumlah pasien dan antrean di klinik selalu bertambah dan berubah setiap hari, jadi jauh lebih fleksibel dibandingkan array biasa yang ukurannya tetap."*

### 4. Exception Handling (`try-catch`)
> *"Keempat, **Exception Handling**. Kami memasang blok **`try-catch`** di dua tempat penting: pertama untuk menangkap `NumberFormatException` di form GUI—jadi kalau petugas salah ketik huruf di kolom umur atau kuota, aplikasi tidak *crash* melainkan memunculkan peringatan. Kedua untuk menangani `IOException` saat proses baca dan tulis file."*

### 5. File Handling (CSV)
> *"Terakhir, **File Handling**. Supaya data tidak hilang saat aplikasi ditutup, kami menggunakan `BufferedReader`, `FileReader`, `BufferedWriter`, dan `FileWriter` untuk menyinkronkan seluruh data ke tiga file CSV, yaitu `pasien.csv`, `dokter.csv`, dan `antrean.csv`."*

### Kalimat Penutup Slide
> *"Demikian penjelasan penerapan konsep OOP pada proyek kami. Terima kasih."*

---

## Tips Singkat Saat Membawakan
1. **Jangan dibaca persis seperti robot** — jadikan teks di atas sebagai panduan alur, dan sesekali tunjuk bagian diagram di slide saat menyebutnya (misalnya tunjuk gambar gembok saat bahas *Encapsulation*, atau tunjuk panah `getPrioritas()` saat bahas *Polymorphism*).
2. **Tekankan alasan ("kenapa")** — dosen paling suka kalau mahasiswa bukan hanya bilang *"kami pakai ArrayList"*, tapi juga *"kenapa pakai ArrayList? Karena jumlah pasien dinamis"*. Semua alasan itu sudah ada di naskah di atas.
