# Desain Tampilan Katalog: Violet - Food & More

Dokumen ini merancang tampilan katalog 1 halaman untuk pelanggan **Violet - Food & More** dengan fokus utama penggunaan dari layar HP, teks yang mudah dibaca, tombol yang nyaman ditekan jempol, serta warna dan font yang senada dengan [index.html](file:///C:/Users/nindy/.gemini/antigravity/scratch/cv-landing-page/index.html).

---

## 1. Urutan Informasi di Kartu Produk

Data yang tersedia per produk adalah `thumbnail`, `title`, `category`, `price`, dan `stock`, ditambah tombol aksi **Pesan via WhatsApp**. Urutan dari paling atas (paling penting) ke paling bawah di dalam setiap kartu:

1. **Foto Produk (`thumbnail`)** — Paling atas, memenuhi lebar kartu dengan rasio kotak seragam.
   - **Alasan:** Pelanggan Gen-Z menilai dan mengenali produk secara visual terlebih dahulu sebelum membaca tulisan. Foto yang seragam juga membuat susunan kartu tampak rapi saat digulir di HP.
2. **Kategori (`category`) dan Status Stok (`stock`)** — Satu baris ringkas tepat di bawah foto (label kategori di sisi kiri, status stok "Tersedia" atau "Habis" di sisi kanan).
   - **Alasan:** Setelah tertarik pada foto, pelanggan langsung memastikan jenis produk dan apakah barang masih bisa dipesan sebelum melihat detail selanjutnya.
3. **Nama Produk (`title`)** — Teks tebal berukuran minimal 15 px, dibatasi maksimal 2 baris agar tinggi antar kartu tetap sejajar.
   - **Alasan:** Menjadi identitas utama produk setelah visual dan kategori cocok. Ukuran minimal 15 px dan pembatasan 2 baris menjaga teks tetap mudah dibaca tanpa membuat kartu terlalu panjang.
4. **Harga (`price`)** — Teks tebal dengan warna paling kontras tepat di bawah nama produk.
   - **Alasan:** Harga adalah pertimbangan terakhir sebelum memutuskan membeli; menempatkannya tepat sebelum tombol pesan membuat alur baca mata mengarah langsung ke aksi.
5. **Tombol "Pesan via WhatsApp"** — Paling bawah, melebar penuh mengikuti lebar kartu dengan tinggi area tekan minimal 44 px (nonaktif dan berubah redup jika `stock` bernilai 0).
   - **Alasan:** Area sentuh minimal 44 px dan lebar penuh memudahkan tombol ditekan satu tangan memakai jempol di HP tanpa salah pencet.

---

## 2. Letak Pencarian dan Filter

- **Posisi:** Berada di **bagian atas halaman tepat di bawah nama toko "Violet - Food & More"**, sebelum daftar kartu produk, dan **menempel di bagian atas layar saat halaman digulir** agar tetap mudah diakses kapan saja.
- **Susunan di dalam area kontrol:**
  1. **Kolom Pencarian** di baris pertama dengan lebar penuh (tinggi minimal 44 px, teks minimal 16 px agar browser HP tidak melakukan zoom otomatis saat diketik).
  2. **Filter Kategori** di baris kedua tepat di bawah pencarian, berupa deretan tombol pil kategori (diawali pilihan **"Semua"**) yang bisa digeser ke samping secara horizontal di layar HP.
- **Alasan:** Pelanggan Gen-Z terbiasa langsung memilih kategori atau mengetik nama produk begitu membuka tautan. Menaruh keduanya di bagian atas memastikan fitur langsung terlihat tanpa perlu mencari, sedangkan filter pil yang bisa digeser menyamping menghemat ruang layar HP agar daftar produk tetap langsung terlihat di layar pertama.

---

## 3. Jumlah Kolom di HP dan Desktop

- **Di HP (layar di bawah 640 px):** **2 kolom** dengan jarak antar kartu secukupnya (sekitar 12 px) dan ruang isi kartu yang lega. Untuk layar HP ekstra sempit (di bawah 360 px), turun otomatis menjadi **1 kolom**.
  - **Alasan:** Di HP standar, 2 kolom memungkinkan pelanggan membandingkan beberapa produk sekaligus tanpa harus menggulir terlalu panjang, sementara tombol selebar kartu dan ukuran teks 15 px ke atas tetap nyaman dibaca dan ditekan.
- **Di Tablet (layar 640 px – 1023 px):** **3 kolom**.
  - **Alasan:** Mengisi ruang layar sedang secara proporsional tanpa membuat kartu terlihat terlalu lebar atau terlalu sempit.
- **Di Desktop (layar 1024 px ke atas):** **4 kolom** di dalam wadah halaman selebar maksimal 1100 px (mengikuti lebar kontainer pada `index.html`).
  - **Alasan:** Memanfaatkan layar lebar secara efisien sehingga banyak produk terlihat rapi sekaligus, tanpa membuat foto membesar berlebihan.

---

## 4. Warna (Kode Hex) dan Font (Senada dengan `index.html`)

Seluruh pilihan warna dan huruf diselaraskan dengan sistem desain pada `index.html` agar tampilan terasa konsisten, bersih, dan memiliki kontras baca tinggi:

### Font
- **Font Utama (Judul toko, nama produk, harga, tombol, kolom pencarian, dan filter):** `Plus Jakarta Sans` (dengan cadangan huruf sistem).
  - **Alasan:** Font yang sama dengan `index.html`, tampil modern untuk audiens Gen-Z, serta memiliki bentuk huruf yang terbuka dan jelas terbaca di layar HP berukuran kecil.
- **Font Pendukung (Label kategori dan penanda ringkas):** `JetBrains Mono` (opsional untuk label kecil/kode).
  - **Alasan:** Mengikuti gaya label *eyebrow* pada `index.html` sehingga penanda kategori terlihat tegas dan berbeda dari nama produk.

### Palet Warna (Kode Hex)
- **Latar Belakang Halaman:** `#f8fafc`
  - **Alasan:** Putih keabuan lembut yang mengurangi silau di layar HP dibanding putih polos.
- **Latar Belakang Kartu & Kolom Pencarian:** `#ffffff` dengan garis tepi `#e2e8f0`
  - **Alasan:** Membuat setiap kartu produk terpisah jelas dari latar belakang halaman dan memudahkan pemindaian cepat.
- **Latar Belakang Pil Filter Non-Aktif & Kartu Stok Habis:** `#f1f5f9`
  - **Alasan:** Memberi pembeda halus antara elemen aktif dan elemen pasif tanpa mengganggu fokus mata.
- **Teks Utama (Nama toko, nama produk, harga):** `#0f172a`
  - **Alasan:** Hitam kebiruan pekat dengan tingkat kontras tinggi di atas latar putih sehingga teks sangat mudah dibaca meski di luar ruangan.
- **Teks Sekunder & Placeholder Pencarian:** `#475569` (teks pendukung) dan `#64748b` (teks redup/habis)
  - **Alasan:** Menjaga hierarki baca yang jelas antara informasi utama (nama & harga) dan informasi pelengkap.
- **Warna Aksen Utama (Filter kategori aktif & garis fokus pencarian):** `#2563eb` (saat ditekan `#1d4ed8`, latar lembut `#eff6ff`)
  - **Alasan:** Warna identitas utama dari `index.html` yang langsung menandakan filter atau kolom yang sedang aktif digunakan.
- **Warna Tombol Pesan WhatsApp & Status Tersedia:** `#059669` (latar lembut `#ecfdf5` untuk label "Tersedia")
  - **Alasan:** Menggunakan warna hijau sukses yang sudah ada di `index.html` untuk menonjolkan tombol aksi WhatsApp dan status stok tersedia secara intuitif tanpa menambah warna baru di luar palet.

---

## 5. Tampilan dan Kalimat untuk Tiap Kondisi

Bagian ini menjelaskan apa yang dilihat pelanggan, kalimat yang muncul di layar, dan langkah yang bisa mereka lakukan saat menghadapi kondisi tertentu di katalog **Violet - Food & More**.

### 1. Produk Sedang Dibuat (Masih Disiapkan)
- **Yang dilihat pelanggan:** Kolom pencarian dan pilihan kategori sudah terlihat di atas. Di area daftar produk, muncul beberapa kotak abu-abu polos berbentuk susunan kartu yang berkedip pelan sebagai tanda halaman sedang menyiapkan daftar barang, disertai pesan singkat di bagian atasnya.
- **Kalimat di layar:** *"Sebentar ya, daftar produk Violet lagi disiapkan..."*
- **Yang bisa pelanggan lakukan berikutnya:** Menunggu beberapa detik tanpa perlu menutup halaman sampai foto, nama, dan harga produk muncul penuh.

### 2. Gagal Memuat Produk
- **Yang dilihat pelanggan:** Daftar produk tidak muncul dan digantikan oleh satu kotak pemberitahuan rapi di tengah layar berisi ikon tanda seru lembut, penjelasan singkat, serta dua tombol besar yang mudah ditekan: **Coba Lagi** dan **Chat WhatsApp**.
- **Kalimat di layar:** *"Maaf, daftar produk belum bisa ditampilkan sekarang. Coba muat ulang atau langsung chat kami di WhatsApp ya."*
- **Yang bisa pelanggan lakukan berikutnya:**
  - Menekan tombol **Coba Lagi** untuk menampilkan ulang daftar produk setelah sambungan internet kembali lancar.
  - Menekan tombol **Chat WhatsApp** jika ingin langsung menanyakan menu atau produk ke admin tanpa menunggu halaman terbuka.

### 3. Hasil Pencarian Kosong
- **Yang dilihat pelanggan:** Area daftar produk kosong dan menampilkan kotak pemberitahuan sederhana di tengah layar dengan ikon kaca pembesar, kalimat ramah, serta dua tombol pilihan di bawahnya: **Lihat Semua Produk** dan **Tanya ke WhatsApp**.
- **Kalimat di layar:** *"Produk yang kamu cari belum ketemu nih. Coba kata kunci lain atau pilih kategori lain ya!"*
- **Yang bisa pelanggan lakukan berikutnya:**
  - Menghapus atau mengganti kata yang diketik di kotak pencarian.
  - Memilih kategori lain pada deretan pilihan kategori di atas.
  - Menekan tombol **Lihat Semua Produk** untuk langsung membersihkan pencarian dan kembali melihat seluruh barang.
  - Menekan tombol **Tanya ke WhatsApp** untuk menanyakan langsung ke admin apakah barang yang dicari sedang tersedia.

### 4. Stok Habis
- **Yang dilihat pelanggan:** Kartu produk tetap terlihat di daftar agar pelanggan tahu produk tersebut memang dijual oleh toko, tetapi tampilannya dibuat lebih redup. Penanda di bawah foto bertuliskan **Habis**, dan tombol di bagian bawah kartu berwarna abu-abu dengan tulisan **Stok Habis** yang tidak bisa ditekan untuk memesan.
- **Kalimat di layar:**
  - Pada penanda kartu: *"Habis"*
  - Pada tombol kartu: *"Stok Habis"*
  - Keterangan kecil di bawah harga: *"Lagi kosong, cek produk lain atau tanya admin ya."*
- **Yang bisa pelanggan lakukan berikutnya:**
  - Melanjutkan melihat dan memesan produk lain yang bertanda **Tersedia**.
  - Menghubungi admin lewat WhatsApp (dari tombol produk lain atau kontak toko) bila ingin menanyakan kapan produk tersebut ada lagi.

### 5. Foto Produk Tidak Muncul
- **Yang dilihat pelanggan:** Di bagian atas kartu yang seharusnya berisi foto, muncul kotak abu-abu lembut dengan gambar ikon makanan/belanja sederhana di tengahnya. Sementara itu, kategori, status stok, nama produk, harga, dan tombol **Pesan via WhatsApp** tetap tampil utuh dan rapi di bawahnya.
- **Kalimat di layar:** *"Foto belum tersedia"* (teks kecil di tengah kotak pengganti foto).
- **Yang bisa pelanggan lakukan berikutnya:**
  - Tetap membaca nama produk, kategori, status stok, dan harganya seperti biasa.
  - Menekan tombol **Pesan via WhatsApp** untuk langsung memesan atau meminta admin mengirimkan foto asli produk lewat chat WhatsApp.
