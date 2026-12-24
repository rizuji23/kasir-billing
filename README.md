# Kasir Billing Billiard & Cafe

![App Screenshot](https://github.com/rizuji23/kasir-billing/blob/main/Screenshot%20From%202026-12-24%2020-40-46.png)

| <img width="1604" alt="" src="https://github.com/rizuji23/kasir-billing/blob/main/IMG_20250226_205822.jpg"> | <img width="1604" alt="" src="https://github.com/rizuji23/kasir-billing/blob/main/IMG_20250227_232914.jpg"> |
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|

Aplikasi kasir untuk **tempat billiard yang juga punya cafe**. Aplikasi ini dipasang di komputer kasir dan membantu Anda:

- menghitung waktu dan biaya main di setiap meja,
- menyalakan dan mematikan lampu meja secara otomatis,
- mencatat pesanan makanan dan minuman, lalu mengirimnya ke dapur,
- menerima pembayaran dan mencetak struk,
- melihat laporan pendapatan.

Proyek ini **open source**: siapa pun boleh memakai, mempelajari, dan ikut mengembangkannya. Lihat [Berkontribusi](#berkontribusi) jika ingin membantu.

Data disimpan di komputer kasir, jadi pekerjaan utama tetap bisa berjalan **tanpa internet**. Internet hanya dibutuhkan untuk cadangan data ke server, pemantauan jarak jauh, dan pembaruan aplikasi.

## Daftar Isi

**Untuk pengguna**

1. [Istilah yang perlu diketahui](#istilah-yang-perlu-diketahui)
2. [Alur kerja sehari-hari](#alur-kerja-sehari-hari)
3. [Masuk ke aplikasi](#1-masuk-ke-aplikasi)
4. [Dashboard: mengelola meja](#2-dashboard-mengelola-meja)
5. [Menu: pesanan cafe tanpa meja billiard](#3-menu-pesanan-cafe-tanpa-meja-billiard)
6. [Dapur](#4-dapur)
7. [Laporan](#5-laporan)
8. [Unduh Rekap](#6-unduh-rekap)
9. [Manual Lampu](#7-manual-lampu)
10. [Member](#8-member)
11. [Pengaturan](#9-pengaturan)
12. [Pengaturan Admin](#10-pengaturan-admin)
13. [Pesan antar kasir](#11-pesan-antar-kasir)
14. [Fitur yang belum aktif](#fitur-yang-belum-aktif)
15. [Masalah yang sering terjadi](#masalah-yang-sering-terjadi)

**Untuk pemasang dan teknisi**

16. [Kebutuhan perangkat](#kebutuhan-perangkat)
17. [Pengaturan pertama kali](#pengaturan-pertama-kali)
18. [Panduan teknis](#panduan-teknis)
19. [Berkontribusi](#berkontribusi)

---

## Istilah yang Perlu Diketahui

| Istilah | Artinya |
| --- | --- |
| **Billing** | Biaya sewa meja billiard. |
| **Box / Box Billing** | Alat yang dicolokkan ke komputer kasir untuk menyalakan dan mematikan lampu meja. |
| **Regular** | Main dengan durasi yang ditentukan di awal, misalnya 2 jam. Waktu berjalan **mundur**. |
| **Loss** | Main tanpa batas waktu. Waktu berjalan **maju** dan biaya terus bertambah sampai dibayar. |
| **Paket** | Harga khusus untuk durasi tertentu, misalnya "Paket 3 Jam". |
| **Blink** | Lampu meja berkedip sebagai tanda waktu hampir habis. |
| **Shift** | Pembagian jam kerja: **Pagi** (di beberapa layar tertulis "Siang") dan **Malam**. |
| **Struk** | Bukti pembayaran yang dicetak. |
| **Reset meja** | Membatalkan permainan tanpa pembayaran. Tetap tercatat di laporan. |

## Alur Kerja Sehari-hari

1. Kasir **login**.
2. Pelanggan datang → klik meja yang **Tersedia**, isi nama dan durasi → lampu meja menyala.
3. Pelanggan memesan makanan → klik **Cafe** pada kartu meja, pilih menu → pesanan masuk ke dapur.
4. Waktu tinggal 5 menit → status menjadi **Hampir Habis**, dan lampu berkedip jika Blink dipilih.
5. Waktu habis → lampu mati, status menjadi **Habis**.
6. Pelanggan ingin lanjut → klik **Durasi**. Ingin selesai → klik meja, lalu **Bayar Sekarang**.
7. Cetak struk. Meja kembali **Tersedia**.
8. Di akhir hari → buka **Laporan** untuk melihat pendapatan.

---

# Panduan Fitur

## 1. Masuk ke Aplikasi

Masukkan **username** dan **password**, lalu klik **Login**. Untuk keluar, klik nama Anda di bagian atas layar lalu pilih **Keluar**.

> Semua akun mempunyai hak akses yang sama. Belum ada pembedaan antara admin dan kasir, jadi setiap orang yang bisa login juga bisa mengubah harga dan pengaturan.

## 2. Dashboard: Mengelola Meja

Halaman utama yang menampilkan semua meja dalam bentuk kartu. Di bagian atas terlihat jam, status Box, shift saat ini, status dapur, dan jumlah meja yang sedang dipakai.

Setiap kartu berisi nama meja, nama pemesan, total biaya billing, waktu, dan status:

| Status | Artinya |
| --- | --- |
| **Tersedia** | Meja kosong, siap dipakai. |
| **Terpakai** | Sedang dimainkan. |
| **Hampir Habis** | Sisa waktu 5 menit atau kurang. |
| **Habis** | Waktu selesai dan lampu mati, tetapi **belum dibayar**. |

### Memulai permainan

1. Klik meja yang **Tersedia**.
2. Pilih jenis pelanggan:
  - **Biasa**: isi nama, pilih tipe harga (misalnya REGULAR atau VIP), lalu isi durasi dalam jam.
  - **Paket**: isi nama, pilih kelompok paket (Paket Segment), lalu pilih paketnya. Durasi dan harga terisi otomatis.
3. Pilih **Lamp Blink**: *Iya* jika lampu perlu berkedip saat waktu hampir habis.
4. Periksa rincian jam, waktu berakhir, dan total harga.
5. Klik **Booking Sekarang**. Lampu meja menyala dan waktu mulai berjalan.

**Harga dihitung per jam sesuai jam mulainya.** Contoh: tarif pagi Rp50.000 berlaku sampai 17.00 dan tarif malam Rp70.000 sesudahnya. Pelanggan yang main 2 jam mulai pukul 16.30 membayar Rp50.000 (16.30–17.30) + Rp70.000 (17.30–18.30) = Rp120.000.

### Menambah durasi

Tombol **Durasi** muncul di kartu setelah status meja menjadi **Habis**. Pilih salah satu:

- **REGULAR**: tambah beberapa jam lagi dengan harga per jam.
- **LOSS**: lanjut tanpa batas waktu. Biaya bertambah setiap beberapa menit sampai dibayar.

**Contoh Loss:** dengan tarif Rp6.000 per 2 menit, biaya Rp6.000 langsung dihitung saat mulai, lalu bertambah Rp6.000 setiap 2 menit. Tarif siang dan malam bisa dibedakan di [Pengaturan Admin](#10-pengaturan-admin).

> Mode Loss hanya bisa dipilih saat menambah durasi, bukan saat pertama membuka meja.

### Memesan makanan untuk meja

1. Klik **Cafe** pada kartu meja yang sedang dipakai.
2. Cari dan pilih menu, isi jumlah, dan tulis keterangan jika ada (misalnya "tidak pedas").
3. Klik **Tambah**. Pesanan masuk ke tagihan meja dan dikirim ke dapur.

Klik tombol minus untuk mengurangi pesanan. Jika jumlahnya menjadi nol, pesanan terhapus. Pengurangan ini tidak diberitahukan ke dapur, jadi sampaikan langsung.

### Membayar

1. Klik kartu meja untuk membuka **Detail Pembayaran**. Terlihat daftar jam main, pesanan cafe, dan total.
2. Jika ada potongan, pilih **Diskon Billing** dan/atau **Diskon Menu** (0–100%).
3. Isi **Jumlah Pembayaran**. Kembalian dihitung otomatis.
4. Pilih cara bayar: **Cash**, **Transfer**, atau **QRIS**.
5. Klik **Bayar Sekarang**, lalu pilih apakah struk ingin dicetak.

Setelah dibayar, lampu mati dan meja kembali **Tersedia**. Pembayaran ditolak jika uang yang dimasukkan kurang dari total.

> Pilihan Transfer dan QRIS hanya **mencatat** cara bayar. Aplikasi tidak memeriksa apakah uang sudah masuk, jadi kasir harus mengeceknya sendiri.

### Tombol lain di Detail Pembayaran

| Tombol | Kegunaan |
| --- | --- |
| **Edit** (di samping nama) | Mengganti nama pemesan. |
| **Print Struk Billing** | Mencetak tagihan sementara sebelum dibayar. |
| **Pindah Meja** | Memindahkan pelanggan ke meja lain yang tersedia. Sisa waktu dan tagihan ikut pindah, lampu menyesuaikan. |
| **Reset Meja** | Membatalkan permainan tanpa pembayaran, misalnya karena salah input. |

> **Reset Meja** tidak bisa dilakukan selama masih ada pesanan cafe di meja itu. Semua reset tercatat di **Laporan → Rincian Reset** sehingga bisa diperiksa pemilik.

### Melihat meja kasir lain

Jika ada komputer kasir lain yang terhubung (misalnya di lantai berbeda), meja mereka tampil di bawah meja Anda. Meja tersebut hanya bisa dilihat, tidak bisa diubah.

## 3. Menu: Pesanan Cafe Tanpa Meja Billiard

Untuk pelanggan yang hanya makan atau minum dan **membayar di awal**.

1. Cari menu lewat kotak pencarian atau pilih kategori.
2. Klik menu untuk memasukkannya ke keranjang, lalu atur jumlahnya.
3. Isi **nama pemesan**, **nomor meja**, **jumlah pembayaran**, dan keterangan jika perlu.
4. Pilih cara bayar: Cash, Transfer, atau QRIS.
5. Klik **Pesan**, lalu pilih apakah struk ingin dicetak.

Tombol **Batalkan** mengosongkan keranjang. Pesanan tersimpan dan dikirim ke dapur secara otomatis.

## 4. Dapur

Menampilkan pesanan hari ini dari kasir Anda beserta statusnya:

| Status | Artinya |
| --- | --- |
| **Belum Disiapkan** | Pesanan sudah diterima dapur tetapi belum dikerjakan. |
| **Sedang Disiapkan** | Sedang dimasak. |
| **Selesai** | Siap diantar. |
| **Ditolak** | Dapur tidak bisa memenuhi pesanan. |

Label **CAFE** berarti pesanan dari halaman Menu, sedangkan **TABLE** berarti pesanan dari meja billiard. Pesanan bisa dicari berdasarkan nama atau ID.

**Jika dapur menolak pesanan**, muncul jendela berisi rincian dan alasannya. Klik **Reject Order** untuk membatalkannya. Untuk pesanan yang sudah dibayar di halaman Menu, **uang pelanggan perlu dikembalikan secara manual**.

**Jika dapur sedang tidak terhubung**, pesanan tetap tersimpan di kasir. Beri tahu dapur secara langsung, karena pesanan belum dikirim ulang otomatis walaupun pesan di layar menyebutkannya.

> Status diubah dari **aplikasi dapur**, yaitu program terpisah di komputer dapur. Program itu tidak termasuk dalam proyek ini.

## 5. Laporan

| Tab | Isi |
| --- | --- |
| **Semua** | Ringkasan: total semua, total billiard, total cafe, total shift pagi, dan total shift malam. |
| **Rincian Transaksi** | Daftar semua struk. Klik ID untuk melihat detail atau **mencetak ulang struk**. |
| **Rincian Transaksi Billiard** | Pendapatan dan durasi main per meja. |
| **Rincian Transaksi Cafe** | Setiap menu yang terjual, jumlah, dan totalnya. |
| **Rincian Reset** | Permainan yang dibatalkan. Berguna untuk mengawasi kesalahan atau kecurangan. |

**Memilih periode:** klik **Filter** → Hari Ini, Kemarin, Bulan Ini, Triwulan (3 bulan terakhir), Tahun Ini, atau Custom (pilih tanggal sendiri). Pada tab rincian, data juga bisa dibagi per shift dan dicari berdasarkan nama atau ID.

**Menyimpan laporan:** aplikasi akan menanyakan lokasi penyimpanan file.

- **Print Laporan Semua Omset**: laporan billiard dan cafe.
- **Print Laporan Cafe**: laporan cafe saja.

Keduanya tersedia dalam format **Excel** atau **PDF**. Untuk PDF, Anda bisa memilih shift tertentu. Excel sudah berisi lembar terpisah untuk semua transaksi dan tiap shift.

> **Satu hari laporan dihitung dari pukul 08.00 sampai 05.00 keesokan harinya (WIB)**, mengikuti jam buka tempat billiard. Transaksi pukul 01.00 dini hari masuk ke hari sebelumnya. Transaksi antara 05.00 dan 08.00 tidak muncul di laporan harian.

## 6. Unduh Rekap

Berisi **Rekap Penjualan Cafe**: jumlah setiap menu yang terjual, dikelompokkan per kategori dan diurutkan dari yang paling laku, lengkap dengan total pendapatannya.

Pilih periode (Hari Ini, Kemarin, Minggu Ini, Bulan Ini, Tahun Ini, atau Custom), lalu klik **Simpan Sebagai Excel** atau **Simpan Sebagai PDF**. Cocok untuk memeriksa stok dan mengetahui menu favorit.

## 7. Manual Lampu

Untuk mengatur lampu tanpa membuka meja, misalnya saat membersihkan ruangan atau mengecek alat.

- **Turn On / Turn Off**: menyalakan atau mematikan lampu satu meja.
- **Test Blink**: mencoba kedipan lampu.
- **Semua Table**: menyalakan atau mematikan semua lampu sekaligus.

Tombol ini **hanya mengatur lampu**. Waktu dan biaya main tidak berubah. Lampu juga bisa dikendalikan dari jarak jauh lewat server pemantauan, dan perintah terakhir ditampilkan di halaman ini.

## 8. Member

Untuk mendata pelanggan tetap: nama, nomor telepon, email, dan jenis keanggotaan (**Premium**, **Gold**, atau **Platinum**). Halaman ini juga menampilkan harga per bulan, besar potongan, dan jumlah kesempatan main tiap jenis.

- Nomor telepon otomatis menjadi kode member dan tidak boleh sama dengan member lain.
- Masa berlaku tercatat satu bulan sejak didaftarkan.
- Klik nama member untuk mengubah data, atau ikon tempat sampah untuk menghapus.

> Saat ini Member baru berupa **pendataan**. Potongan harga **belum diterapkan otomatis** saat pembayaran. Gunakan Diskon Billing secara manual.

## 9. Pengaturan

### Tambah Menu

Isi nama, harga jual, kategori, dan modal. **Keuntungan** dihitung otomatis dari harga jual dikurangi modal. Pilih **Kirim ke Dapur: Iya** untuk menu yang perlu disiapkan dapur. Klik nama menu pada daftar untuk mengubahnya.

### Kategori Menu

Kelompok menu seperti Makanan, Minuman, atau Camilan. Buat kategori **sebelum** menambah menu.

### Jaringan

Menghubungkan komputer kasir dengan komputer lain. Semua komputer harus berada di **jaringan WiFi/LAN yang sama**.

- **Jaringan Dapur**: pilih alamat IP komputer dapur, lalu Simpan.
- **Jaringan Kasir**: tambah komputer kasir lain agar mejanya terlihat dan bisa bertukar pesan. Saat ini hanya bisa menyimpan **satu** kasir lain.

### API

| Bagian | Kegunaan |
| --- | --- |
| **Nama Kasir** | Nama komputer kasir ini. **Wajib diisi** agar status dapur dan pesan berfungsi. |
| **Server** | Cadangan data, sinkronisasi, dan pemantauan jarak jauh (lihat di bawah). |
| **Printer** | Memilih printer struk. |
| **Hardware** | Memilih COM Port, yaitu colokan tempat Box terhubung. Saat disimpan, aplikasi dimulai ulang dan **lampu mati sesaat**. |
| **Pengaturan Lainnya** | Tombol uji coba suara pesan, struk, dan dapur. Tombol **Migrate Database** hanya untuk teknisi. |
| **Log** | Catatan kejadian di aplikasi, berguna saat mencari penyebab masalah. |

**Fitur pada bagian Server:**

- **Auto Backup**: mengirim salinan data ke server secara berkala, bawaannya setiap 2 menit. Bisa dihentikan, dinyalakan, atau dijalankan langsung lewat **Backup Data**. Tidak ada tombol untuk mengembalikan data; pemulihan dilakukan oleh teknisi.
- **Sync Master**: mengambil daftar menu, kategori, harga, dan shift dari server pusat setiap 1 menit. Jika aktif, perubahan di komputer kasir **bisa tertimpa** data pusat.
- **WebSocket Table Status**: mengirim keadaan meja ke server agar bisa dipantau, sekaligus menerima perintah lampu jarak jauh.

### Tentang Aplikasi

Menampilkan versi aplikasi dan pembaruan. Setelah alamat repository GitHub diisi, aplikasi memeriksa versi baru setiap 30 menit, mengunduhnya otomatis, dan memasangnya saat aplikasi ditutup.

## 10. Pengaturan Admin

Buka lewat menu di pojok kiri atas: **File → Pengaturan Admin**.

| Tab | Kegunaan |
| --- | --- |
| **User** | Menambah, mengubah, dan menghapus akun. |
| **Harga** | Mengatur harga per jam serta jam berlakunya untuk tiap tipe harga. |
| **Shift** | Mengatur jam mulai dan berakhir tiap shift. |
| **Paket** | Membuat kelompok paket (Paket Segment), lalu mengisi paket di dalamnya: nama, durasi, harga, dan jam *last call* jika ada. |
| **Pengaturan Umum** | Mengatur tarif Loss siang dan malam: setiap berapa menit biaya bertambah, dan berapa rupiah. |

> - Pastikan jam pada **Harga** dan **Shift** mencakup seluruh jam buka tanpa celah. Jam yang tidak punya harga tidak akan ikut dihitung.
> - Jam pada paket hanya sebagai keterangan. Aplikasi tidak melarang kasir memilih paket di luar jamnya.
> - Password disimpan **tanpa pengamanan khusus** di komputer. Jangan gunakan password yang sama dengan email atau rekening Anda.

## 11. Pesan Antar Kasir

Klik **Pesan** di bagian bawah layar untuk mengobrol dengan kasir lain yang terhubung. Pesan masuk disertai suara dan pemberitahuan. Riwayat pesan hilang saat aplikasi ditutup.

Di sebelahnya, tombol **Jaringan** menunjukkan komputer kasir dan dapur yang sedang terhubung.

---

## Fitur yang Belum Aktif

Bagian berikut sudah ada sebagian di dalam program, tetapi **belum bisa digunakan**:

- **Order Masuk / pesan lewat QR**: baru tampilan contoh.
- **Stok barang**: halaman masih kosong.
- **Voucher**: disembunyikan dari pengaturan.
- **Split bill** (bayar terpisah): dinonaktifkan.
- **Booking dengan kode member** dan diskon member otomatis.
- **Hak akses berbeda** untuk admin dan kasir.

## Masalah yang Sering Terjadi

| Masalah | Yang perlu dilakukan |
| --- | --- |
| **"Box Tidak Tersambung"** | Periksa kabel USB dan listrik Box. Aplikasi mencoba menyambung ulang sendiri. Jika tetap gagal, periksa COM Port di Pengaturan → API → Hardware. |
| **Lampu tidak menyala** | Pastikan status Box tersambung, lalu coba lewat **Manual Lampu**. |
| **"Dapur Tidak Terkoneksi"** | Pastikan aplikasi dapur menyala dan berada di jaringan yang sama, lalu pilih ulang IP di Pengaturan → Jaringan. |
| **"Nama kasir belum dikonfigurasi!"** | Isi Nama Kasir di Pengaturan → API. |
| **Struk tidak tercetak** | Pastikan printer menyala, ada kertas, dan sudah dipilih di Pengaturan → API → Printer. Coba **Test Struk** (perlu minimal satu transaksi). |
| **"Item Tidak Ditemukan" saat mengisi durasi** | Harga untuk jam tersebut belum diatur. Lengkapi di Pengaturan Admin → Harga. |
| **Meja tidak bisa direset** | Kurangi pesanan cafe di meja itu sampai habis terlebih dahulu. |
| **"Update Error"** | Periksa internet dan alamat repository di Tentang Aplikasi. Aplikasi tetap bisa dipakai. |
| **Layar "ACCESS DENIED"** | Aplikasi dikunci dari jarak jauh oleh pengelola. Hubungi pengembang. |

---

## Kebutuhan Perangkat

| Komponen | Minimum | Disarankan |
| --- | --- | --- |
| Sistem operasi | Windows 10/11 (64-bit) | Windows 10/11 (64-bit) |
| Prosesor | Dual Core 2.0 GHz | Intel Core i3 / Ryzen 3 atau lebih baik |
| RAM | 4 GB | 8 GB |
| Ruang kosong | 500 MB | SSD 1 GB |
| Layar | 1366 x 768 | 1920 x 1080 |

**Perangkat tambahan:**

- **Box Billing** yang terhubung lewat USB/serial, untuk mengatur lampu.
- **Printer struk** (thermal 58 mm atau 80 mm) yang sudah terpasang di Windows.
- **Jaringan WiFi/LAN**, jika memakai komputer dapur atau lebih dari satu kasir.

## Pengaturan Pertama Kali

Setelah aplikasi terpasang dan data awal terisi, ikuti urutan ini:

1. **Pengaturan Admin → User**: buat akun untuk setiap kasir.
2. **Pengaturan Admin → Shift**: sesuaikan jam kerja.
3. **Pengaturan Admin → Harga**: isi harga **beserta jam berlakunya**.
4. **Pengaturan Admin → Pengaturan Umum** dan **Paket**: isi tarif Loss dan paket.
5. **Pengaturan → API**: isi Nama Kasir, lalu pilih Printer dan COM Port.
6. **Pengaturan → Kategori Menu**, kemudian **Tambah Menu**.
7. **Pengaturan → Jaringan**: hubungkan dapur dan kasir lain jika ada.
8. Coba **Manual Lampu**, lalu lakukan satu transaksi percobaan sampai struk tercetak.

---

## Panduan Teknis

> Bagian ini untuk pengembang. Pengguna biasa boleh melewatinya.

### Teknologi

Electron 34, React 19, Vite, HeroUI, Tailwind CSS, SQLite + Prisma, Socket.IO / WebSocket, dan SerialPort.

### Menjalankan dari kode sumber

Membutuhkan Node.js, npm, dan Git.

```bash
git clone https://github.com/rizuji23/kasir-billing.git
cd kasir-billing
npm install
npx prisma generate
npm run migrate      # membuat database di folder data aplikasi
npm run dev          # menjalankan aplikasi
```

### Lokasi database

| Sistem | Lokasi |
| --- | --- |
| Windows | `%APPDATA%\kasir-billing\kasir.sqlite` |
| macOS | `~/Library/Application Support/kasir-billing/kasir.sqlite` |
| Linux | `~/.config/kasir-billing/kasir.sqlite` |

Salin file ini saat aplikasi tertutup untuk membuat cadangan manual.

### Mengisi data awal

Perintah `seed` memakai `DATABASE_URL`, yang bawaannya **bukan** database aplikasi. Arahkan dahulu ke lokasi di atas. `node set-db-path.cjs` melakukannya dengan menimpa file `.env`.

```bash
node set-db-path.cjs
npm run seed:user
npm run seed:machine
npm run seed:table
npm run seed:shift
npm run seed:price_billing
npm run seed:member_price
```

Jalankan setiap perintah **satu kali** pada database kosong. Perintah selain `seed:user` dapat membuat data ganda atau gagal jika diulang.

> **Masalah yang diketahui:** `seed:user` menyimpan password dalam bentuk hash, sedangkan proses login membandingkan teks biasa. Akibatnya `admin` / `admin123` ditolak. Untuk sementara, jalankan `npx prisma studio`, buka tabel `User`, lalu ganti isi kolom `password` dengan password yang diinginkan.

### Port jaringan

| Port | Kegunaan |
| --- | --- |
| 3321 | Status meja antar kasir |
| 5321 | Pesan antar kasir |
| 4321 | Aplikasi dapur |

Izinkan port ini di firewall jika komputer tidak saling terhubung.

### Perintah lain

| Perintah | Kegunaan |
| --- | --- |
| `npm run dist:win` | Membuat installer Windows (hasil di folder `release`) |
| `npm run dist:mac` / `npm run dist:linux` | Membuat versi macOS / Linux |
| `npm run lint` | Memeriksa kualitas kode |
| `npm run test:table-wss` | Menguji perintah lampu jarak jauh |
| `npm run db:reset` | **Menghapus seluruh isi database** pada `DATABASE_URL` |

### Yang perlu diganti sebelum dipakai di tempat Anda

Beberapa bagian masih mengarah ke tempat usaha dan server pengembang asli:

| Lokasi | Isi |
| --- | --- |
| `src/ui/app/struk/Struk.tsx` | Nama, alamat, telepon, dan logo pada struk. |
| `src/ui/components/context/EtcContext.tsx` | Koneksi ke server pengembang yang **dapat mengunci layar aplikasi dari jarak jauh**. Hapus atau ganti dengan server Anda. |
| `src/ui/app/settings/sections/api/ServerApi.tsx` | Alamat server pemantauan meja yang sudah terisi di form Pengaturan → API → Server. Belum aktif sampai **Simpan Perubahan** ditekan; setelah itu data meja, termasuk nama pemesan, dikirim ke sana. |
| `electron-builder.json` dan `dev-app-update.yml` | Alamat server pembaruan. |

## Berkontribusi

Laporan masalah, saran, perbaikan dokumentasi, dan kode sangat diterima.

- **Menemukan masalah atau punya ide?** Buat *issue* di [halaman Issues](https://github.com/rizuji23/kasir-billing/issues). Sebutkan versi aplikasi, langkah kejadian, dan tangkapan layar. Tutupi data pelanggan terlebih dahulu.
- **Ingin mengubah kode?**
  1. *Fork* repository ini dan buat *branch* baru.
  2. Lakukan perubahan, lalu jalankan `npm run lint`.
  3. Kirim *pull request* dengan penjelasan singkat tentang perubahan Anda.

Daftar [fitur yang belum aktif](#fitur-yang-belum-aktif) bisa menjadi titik awal yang baik. Jangan pernah menyertakan file database (`*.sqlite`) atau `.env` berisi data asli.

## Lisensi

MIT License.
