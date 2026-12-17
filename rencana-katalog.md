# Rencana Katalog Produk: Violet - Food & More

Rencana ini disusun untuk menyesuaikan template katalog 1 file HTML (React) yang sebelumnya memakai data DummyJSON menjadi katalog siap pakai bagi UMKM **Violet - Food & More**, dengan fokus pengerjaan bertahap untuk pemula.

---

## 1. Masalah Pelanggan

Pelanggan Gen-Z kesulitan menemukan dan memilih produk berdasarkan kategori secara cepat karena foto produk yang dikirim lewat chat WhatsApp mudah tenggelam, tidak terstruktur, dan merepotkan untuk ditelusuri ulang.

---

## 2. Fitur dan Alasan Tiap Fitur

Ruang lingkup dibatasi ketat pada 4 fitur inti dan 1 fitur/aturan dari keputusan bisnis yang Anda pilih (tanpa login, keranjang, maupun pembayaran):

1. **Daftar Produk**
   - **Alasan:** Menggantikan kiriman foto beruntun di WhatsApp dengan tampilan produk yang rapi dan seragam (foto, nama, harga, dan kategori). Data contoh dari DummyJSON diganti menjadi produk asli Violet - Food & More sehingga pelanggan bisa langsung melihat seluruh pilihan dalam satu halaman.
2. **Pencarian**
   - **Alasan:** Gen-Z terbiasa serba cepat. Ketika pelanggan sudah mengingat nama makanan atau produk tertentu, kolom pencarian memungkinkan mereka menemukannya dalam hitungan detik tanpa perlu menggulir layar terlalu jauh.
3. **Filter Kategori**
   - **Alasan:** Menjawab perilaku utama pelanggan Violet - Food & More yang mencari barang berdasarkan kategori (misalnya kategori makanan, minuman, camilan, atau kategori produk lainnya). Satu klik kategori langsung menyaring daftar agar lebih fokus dan relevan.
4. **Tombol Pesan WhatsApp**
   - **Alasan:** Mempertahankan alur transaksi UMKM yang sudah berjalan di WhatsApp tanpa perlu membuat sistem keranjang atau pembayaran. Saat tombol diklik, pelanggan langsung diarahkan ke chat admin dengan pesan otomatis yang sudah mencantumkan nama produk pilihan mereka.
5. **Satu Keputusan Logis (Dipilih dari Bagian 4)**
   - **Alasan:** Menjadi pelengkap paling berdampak agar katalog tidak sekadar memindahkan foto ke halaman web, tetapi benar-benar mengurangi hambatan beli Gen-Z dan beban balas chat admin. Pilihan spesifiknya ditentukan oleh Anda pada bagian 4.

---

## 3. Urutan Pengerjaan (Satu Fitur per Langkah)

Kerjakan berurutan di dalam **1 file HTML yang sama**. Pastikan setiap langkah berjalan baik di layar HP sebelum lanjut ke langkah berikutnya:

1. **Langkah 1 — Siapkan Daftar Produk Asli**
   - Lepaskan ketergantungan pada DummyJSON dan ganti sumber datanya dengan daftar produk asli Violet - Food & More (nama produk, harga, kategori, dan foto produk). Pastikan seluruh kartu produk tampil rapi dan mudah dibaca.
2. **Langkah 2 — Sesuaikan Filter Kategori**
   - Ubah daftar kategori pada tombol filter agar sesuai dengan pengelompokan produk Violet - Food & More, ditambah opsi "Semua". Uji apakah mengklik tiap kategori benar-benar hanya menampilkan produk dari kategori tersebut.
3. **Langkah 3 — Aktifkan Pencarian**
   - Pastikan kolom pencarian menyaring nama produk secara langsung saat diketik, tetap bekerja selaras dengan filter kategori yang sedang dipilih, dan menampilkan pesan yang jelas bila produk tidak ditemukan.
4. **Langkah 4 — Pasang Tombol Pesan WhatsApp**
   - Pasang tombol pesan pada setiap produk yang mengarah ke nomor WhatsApp resmi Violet - Food & More, lengkap dengan teks sapaan otomatis berisi nama produk yang diklik agar admin langsung paham pesanan pelanggan.
5. **Langkah 5 — Terapkan Satu Keputusan Bisnis Terpilih**
   - Setelah 4 fitur utama stabil, tambahkan satu fitur/aturan dari pilihan keputusan bisnis yang Anda tentukan di bagian 4. Lakukan uji coba akhir dengan membuka file HTML tersebut lewat browser HP untuk memastikan alurnya nyaman bagi Gen-Z.

---

## 4. Tiga Pilihan Keputusan Bisnis (Silakan Pilih Satu)

Untuk menjaga file tetap sederhana bagi pemula, pilih **satu** saja dari tiga keputusan di bawah ini sebagai fitur logis kelima:

### Pilihan A: Label Status Ketersediaan ("Tersedia" / "Habis")
Menampilkan penanda status stok sederhana pada setiap kartu produk (misalnya menandai produk yang sedang kosong agar tombol WhatsApp-nya nonaktif atau bertuliskan habis).
- **Kelebihan:** Mencegah kekecewaan pelanggan Gen-Z yang sudah berniat pesan tetapi stoknya kosong; mengurangi chat masuk yang hanya menanyakan ketersediaan barang; memberi kesan toko dikelola dengan rapi.
- **Kekurangan:** Pemilik usaha harus rutin mengubah status di file HTML setiap kali stok habis atau kembali ada; jika lupa memperbarui, potensi penjualan bisa hilang.

### Pilihan B: Sorotan Label Produk ("Best Seller" / "Menu Baru")
Memberi penanda visual khusus pada beberapa produk andalan atau produk terbaru di dalam daftar produk.
- **Kelebihan:** Membantu pelanggan Gen-Z yang sering bingung memilih (mengurangi kebingungan saat melihat banyak produk); efektif mendorong penjualan produk unggulan atau produk dengan keuntungan lebih baik; tidak perlu diperbarui setiap hari seperti stok.
- **Kekurangan:** Tidak membantu mencegah pelanggan menanyakan produk yang kebetulan sedang habis; jika terlalu banyak produk diberi label, sorotannya menjadi tidak efektif.

### Pilihan C: Ringkasan Detail Produk (Popup Informasi Singkat)
Menampilkan jendela ringkasan singkat saat produk diklik (berisi deskripsi singkat, isi/porsi, atau catatan varian yang tersedia) sebelum menekan tombol pesan WhatsApp.
- **Kelebihan:** Mengurangi pertanyaan berulang ke admin soal detail produk (ukuran, rasa, atau isi); membuat pelanggan lebih yakin sebelum pindah ke WhatsApp; menjaga tampilan halaman utama tetap bersih dan minimalis ala Gen-Z.
- **Kekurangan:** Menambah sedikit kerumitan struktur tampilan di dalam 1 file HTML bagi pemula; pemilik usaha perlu meluangkan waktu menulis deskripsi singkat untuk tiap produk.

---

**Langkah Selanjutnya:** Silakan pilih **Pilihan A, B, atau C** sesuai kesiapan operasional harian Violet - Food & More.
