# Kebijakan Privasi Milli

**Tanggal berlaku:** 1 Agustus 2026
**Terakhir diperbarui:** 6 Desember 2026

## Versi singkat

Milli tidak mengumpulkan data Anda. Tidak ada server Milli, tidak ada analitik,
tidak ada iklan, tidak ada pelacakan, dan tidak ada SDK pihak ketiga. Semua yang
Anda masukkan tetap di perangkat Anda, dan — hanya jika Anda mengaktifkan
sinkronisasi iCloud — di akun iCloud pribadi Anda sendiri, yang tidak dapat kami
akses. Satu-satunya permintaan jaringan yang dibuat Milli dengan sendirinya
adalah pemeriksaan ke App Store milik Apple untuk mencari versi aplikasi yang
lebih baru, dan permintaan itu tidak membawa data Anda sama sekali.

## Siapa kami

Milli ("aplikasi ini") dikembangkan oleh **IVAN CAYABYAB** ("kami").

Untuk pertanyaan apa pun tentang kebijakan ini atau privasi Anda, hubungi kami di
**ivnsjdev@gmail.com**.

## Apa yang disimpan Milli, dan di mana

Milli adalah aplikasi keuangan pribadi. Informasi yang Anda masukkan disimpan di
perangkat Anda dalam database lokal. Kami tidak pernah menerimanya.

| Apa yang Anda masukkan | Di mana disimpan | Apakah kami melihatnya? |
| --- | --- | --- |
| Transaksi, jumlah, catatan, tanggal | Di perangkat Anda | Tidak |
| Akun dan buku besar | Di perangkat Anda | Tidak |
| Kategori dan anggaran | Di perangkat Anda | Tidak |
| Pembayaran berulang dan pengingat | Di perangkat Anda | Tidak |
| Angka acuan gaji yang Anda masukkan | Di perangkat Anda | Tidak |
| Foto profil | Di perangkat Anda | Tidak |
| Pengaturan dan preferensi aplikasi | Di perangkat Anda | Tidak |
| Kata-kata yang dipelajari Milli dari koreksi obrolan Anda | Di perangkat Anda | Tidak |
| Transaksi yang Anda masukkan di Apple Watch | Di Apple Watch Anda, lalu di iPhone Anda | Tidak |
| Versi Milli terbaru yang dilaporkan App Store | Di perangkat Anda | Tidak |

Kami tidak mengumpulkan, mengirimkan, menjual, menyewakan, atau membagikan salah
satu di antaranya, karena aplikasi ini tidak memiliki kemampuan untuk
mengirimkannya ke mana pun. Milli tidak membuat permintaan jaringan ke server
mana pun yang dioperasikan oleh kami. Satu-satunya permintaan yang dibuatnya —
pemeriksaan pembaruan yang dijelaskan di bawah — dikirim ke Apple dan tidak
berisi data Anda sama sekali.

## Smart Chat dan kecerdasan di perangkat

**Smart Chat** milik Milli memungkinkan Anda mencatat transaksi dengan
mengetiknya dalam bahasa sehari-hari — "kopi 4,50", atau "belanja 62 kemarin" —
dan Milli menghitung jumlah, kategori, dan tanggalnya untuk Anda.

Semua ini terjadi **di perangkat Anda**. Milli menggunakan kecerdasan di
perangkat milik Apple dan fitur teks di perangkat yang terpasang di iOS, dengan
pembaca berbasis aturan sederhana sebagai cadangan saat fitur itu tidak
tersedia. Tidak ada server AI: pesan Anda dibaca di perangkat dan tidak pernah
dikirim kepada kami atau pihak ketiga mana pun.

Saat Anda memilih atau mengoreksi kategori untuk sebuah catatan, Milli mengingat
kata tersebut sehingga catatan yang sama mengarsipkan dirinya sendiri di lain
waktu. Asosiasi kata-ke-kategori yang dipelajari ini disimpan hanya di perangkat
Anda, bersama data Anda yang lain, dan tidak pernah dikirimkan. Anda dapat
meninjaunya, dan menghapus salah satunya, di aplikasi. Milli tidak menggunakan
apa yang Anda ketik, atau apa pun yang Anda masukkan, untuk melatih model
pembelajaran mesin apa pun.

## Memeriksa pembaruan

Paling banyak sekali sehari, saat Anda membuka Milli, aplikasi ini menanyakan
kepada layanan pencarian App Store publik milik Apple (`itunes.apple.com`) versi
Milli mana yang saat ini tersedia. Permintaan ini hanya berisi ID App Store
milik Milli sendiri — tanpa akun, tanpa pengenal perangkat, dan tanpa apa pun
yang telah Anda masukkan. Balasan Apple berupa nomor versi.

Jika versi tersebut lebih baru daripada yang sedang Anda gunakan, pengaturan
Milli menampilkan "Versi … tersedia" beserta tautan ke App Store, dan sebuah
titik kecil muncul di tombol pengaturan hingga Anda membuka pengaturan. Milli
menyimpan nomor versi yang diberitahukan kepadanya, serta tanggal pemeriksaan
terakhir, hanya di perangkat Anda.

Seperti koneksi apa pun ke internet, permintaan ini sampai ke Apple dari alamat
jaringan perangkat Anda, dan Apple menanganinya berdasarkan
[Apple Privacy Policy](https://www.apple.com/legal/privacy/). Tidak ada apa pun
tentang permintaan atau jawabannya yang dikirim kepada kami. Jika perangkat Anda
sedang offline, pemeriksaan tidak dilakukan dan akan dicoba lagi nanti; bagian
lain aplikasi tidak terpengaruh.

## Sinkronisasi iCloud (opsional)

Jika Anda mengaktifkan sinkronisasi iCloud, Milli menggunakan CloudKit milik
Apple untuk menyalin data Anda ke **database pribadi akun iCloud Anda sendiri**,
sehingga dapat muncul di perangkat lain Anda yang masuk dengan Akun Apple yang
sama.

- Data ini disimpan di bawah Akun Apple Anda, bukan milik kami.
- Kami tidak memiliki akses ke sana dan tidak dapat membaca, mengekspor, atau
  memulihkannya.
- Apple memproses data ini sebagaimana dijelaskan dalam
  [Apple Privacy Policy](https://www.apple.com/legal/privacy/).

Anda dapat menonaktifkan sinkronisasi iCloud kapan saja di pengaturan aplikasi,
atau menonaktifkannya di seluruh sistem di **Pengaturan → nama Anda → iCloud**
pada perangkat Anda.

## Apple Watch

Milli menyertakan aplikasi Apple Watch, tersedia sebagai bagian dari fitur
premium, untuk melihat angka hari ini dan menambahkan transaksi dari
pergelangan tangan Anda.

**Bagaimana data sampai ke sana.** Aplikasi jam tangan tidak memiliki database,
akun, atau akses jaringannya sendiri. Semua yang ditampilkannya datang langsung
dari iPhone Anda yang dipasangkan melalui **WatchConnectivity** milik Apple,
tautan sistem antara iPhone dan Apple Watch yang dipasangkan dengannya. Tautan
itu bersifat perangkat-ke-perangkat, ditangani oleh iOS dan watchOS; tidak
melewati server kami mana pun, dan tidak ada data Milli yang dikirim kepada
kami kapan pun.

**Apa yang melewati tautan itu.** Hanya yang dibutuhkan layar jam tangan: akun
Anda dan nama, ikon, warna, serta mata uangnya; transaksi hari ini dan angka
bersih hari ini untuk akun-akun tersebut; nama dan ikon kategori Anda;
preferensi bahasa dan format angka Anda; serta apakah fitur premium telah
dibuka. Riwayat transaksi lengkap Anda, catatan, anggaran, dan foto profil
tetap berada di iPhone. Sebaliknya, transaksi yang Anda masukkan di jam tangan
berpindah ke iPhone sebagai jumlah, kategori, dan akun, lalu disimpan ke buku
besar Anda di sana.

**Apa yang disimpan jam tangan.** Jam tangan menyimpan cuplikan terbaru yang
diterimanya, ditambah transaksi apa pun yang telah Anda masukkan yang belum
dikonfirmasi oleh iPhone, di penyimpanan privat milik aplikasi itu sendiri di
jam tangan. Inilah yang memungkinkan aplikasi terbuka dengan angka nyata, dan
memungkinkan Anda mencatat pengeluaran, saat iPhone Anda berada di luar
jangkauan. Apa pun yang dimasukkan saat keduanya terpisah akan disimpan di jam
tangan hingga iPhone dapat dijangkau kembali, lalu dikirimkan kepadanya.

- Aplikasi jam tangan **tidak** menggunakan iCloud, dan tidak menyimpan salinan
  data Anda di luar jam tangan.
- Aplikasi jam tangan **tidak** membuat permintaan jaringan.
- Aplikasi ini **tidak** mengakses data kesehatan, kebugaran, detak jantung,
  latihan, atau lokasi, dan tidak meminta izin semacam itu.

**Untuk menghapus salinan di jam tangan,** hapus instalan Milli dari jam
tangan — di jam tangan, tekan dan tahan ikon aplikasi lalu hapus, atau di
iPhone buka aplikasi **Watch**, pilih Milli, dan nonaktifkan *Show App on
Apple Watch*. Melepas pasangan jam tangan juga menghapus aplikasi dan datanya.

## Face ID, Touch ID, dan kunci kode sandi

Jika Anda mengaktifkan kunci aplikasi, Milli meminta iOS untuk mengautentikasi
Anda. Data biometrik Anda ditangani sepenuhnya oleh Secure Enclave milik Apple
dan **tidak pernah dibagikan dengan aplikasi** — iOS hanya memberi tahu Milli
apakah autentikasi berhasil atau gagal. Jika Anda menetapkan kode sandi
aplikasi, kode itu disimpan hanya di perangkat Anda.

## Kamera dan galeri foto

Milli meminta akses kamera atau galeri foto hanya saat Anda memilih untuk
menetapkan foto profil. Gambar tersebut disimpan di perangkat Anda (dan di
iCloud Anda sendiri, jika sinkronisasi diaktifkan). Milli tidak mengunggah foto
ke mana pun dan tidak mengakses galeri Anda di latar belakang.

## Notifikasi

Jika Anda mengaktifkan pengingat untuk pembayaran berulang, Milli menjadwalkan
**notifikasi lokal** di perangkat Anda. Notifikasi ini dibuat di perangkat oleh
iOS. Tidak ada server push yang terlibat dan tidak ada konten pengingat yang
keluar dari perangkat Anda.

Setelah notifikasi diizinkan, Milli juga menjadwalkan dua pengingat ringan agar
catatan Anda tetap mutakhir: satu jika Anda belum membuka aplikasi selama tiga
hari, dan satu lagi setelah tujuh hari. Membuka Milli akan mengatur ulang
keduanya, jadi jika Anda menggunakannya secara rutin, Anda tidak akan pernah
melihatnya. Pengingat ini juga merupakan notifikasi lokal yang dijadwalkan di
perangkat Anda, dan tidak berisi jumlah, saldo, atau detail keuangan lainnya,
karena notifikasi dapat muncul di layar terkunci Anda. Milli tidak pernah
meminta izin notifikasi hanya untuk pengingat ini. Anda dapat menonaktifkan
semua notifikasi Milli kapan saja di **Pengaturan → Notifikasi → Milli** pada
perangkat Anda.

## Pembelian

Milli menawarkan pembelian dalam aplikasi satu kali untuk membuka fitur
premium. Pembelian ini diproses sepenuhnya oleh **Apple** melalui App Store.
Kami tidak pernah menerima detail pembayaran, nomor kartu, atau alamat
penagihan Anda. Milli hanya menanyakan kepada Apple apakah Akun Apple saat ini
memiliki pembelian tersebut, sehingga aplikasi tahu apakah harus membuka fitur
premium. Aplikasi Apple Watch tidak dapat bertanya ke App Store sendiri, jadi
iPhone memberi tahunya melalui tautan pribadi yang sama apakah pembelian sudah
dibuka — satu nilai ya-atau-tidak saja, tanpa informasi pembayaran di
dalamnya. Pembelian diatur oleh
[Apple Media Services Terms and Conditions](https://www.apple.com/legal/internet-services/itunes/).

## Cadangan yang Anda ekspor

Milli memungkinkan Anda mengekspor file cadangan data Anda. Setelah Anda
mengekspornya, file tersebut berada di bawah kendali Anda dan kebijakan ini
tidak lagi melindunginya — di mana pun Anda menyimpan atau mengirimkannya
(Files, iCloud Drive, email, aplikasi lain) diatur oleh persyaratan layanan
tersebut. Perlakukan file cadangan seperti Anda memperlakukan laporan rekening
bank.

## Widget

Widget layar utama Milli membaca sejumlah kecil data Anda dari area
penyimpanan privat yang dibagikan antara aplikasi dan ekstensi widget miliknya
sendiri di perangkat Anda. Tidak ada apa pun di area bersama itu yang
dikirimkan keluar dari perangkat.

## Apa yang TIDAK dilakukan Milli

Agar jelas, Milli **tidak**:

- mengumpulkan atau mengirimkan data pribadi atau keuangan Anda kepada kami
- menggunakan layanan analitik, pelaporan kerusakan, atau telemetri
- menyertakan iklan atau pengenal iklan
- melacak Anda di berbagai aplikasi atau situs web, atau membagikan data dengan
  pialang data
- membuat akun pengguna, atau mewajibkan alamat email, nomor telepon, atau
  login
- membaca data kesehatan, kebugaran, atau lokasi dari iPhone atau Apple Watch
  Anda
- mengirim data Anda ke layanan AI apa pun, atau menggunakannya untuk melatih
  model pembelajaran mesin — Smart Chat berjalan sepenuhnya di perangkat Anda

Label privasi App Store milik Milli mencerminkan hal ini: **Data Not Collected
(data tidak dikumpulkan)**.

## Komunikasi dukungan

Jika Anda mengirim email kepada kami untuk dukungan, kami menerima alamat email
Anda, pesan Anda, dan informasi apa pun tentang perangkat, versi aplikasi,
tangkapan layar, atau data lain yang Anda pilih untuk disertakan. Kami
menggunakannya hanya untuk menanggapi, menyelidiki masalah, dan meningkatkan
Milli. Jangan kirimkan buku besar, laporan, atau catatan keuangan lain Anda
kepada kami — kami tidak memerlukannya untuk menjawab pertanyaan dukungan.

Jika GDPR atau UK GDPR berlaku, kami menangani email dukungan berdasarkan
kepentingan sah kami untuk menanggapi orang-orang yang menulis kepada kami dan
memperbaiki masalah yang mereka laporkan. Tidak ada pemrosesan lain yang
memerlukan dasar hukum, karena Milli tidak mengirimkan apa pun kepada kami
dengan sendirinya.

Email dukungan bersifat opsional dan terjadi di luar Milli. Email tersebut
diproses oleh penyedia email Anda dan oleh Google, yang menghosting kotak
surat dukungan kami, sesuai
[Google Privacy Policy](https://policies.google.com/privacy). Server email
Google berlokasi di Amerika Serikat, sehingga pesan dukungan yang Anda kirimkan
kepada kami diproses di sana. Kami menyimpan pesan dukungan hingga 24 bulan,
dan lebih lama hanya jika kewajiban hukum, keamanan, atau pencatatan
mengharuskannya. Anda dapat meminta kami menghapus korespondensi dukungan Anda
dengan mengirim email ke alamat di bawah ini.

## Retensi dan penghapusan data

Milli tidak mengirimkan apa pun kepada kami, sehingga kami tidak menyimpan data
keuangan Anda dan tidak memiliki apa pun untuk disimpan atau dihapus.
Satu-satunya pengecualian adalah email dukungan yang Anda pilih untuk kirimkan
kepada kami, dibahas di atas.

- **Untuk menghapus data lokal:** hapus aplikasi dari perangkat Anda, atau
  gunakan opsi reset/hapus milik aplikasi itu sendiri.
- **Untuk menghapus data di Apple Watch Anda:** hapus Milli dari jam tangan,
  seperti dijelaskan di bagian Apple Watch di atas.
- **Untuk menghapus data yang disinkronkan:** nonaktifkan sinkronisasi iCloud
  dan hapus data aplikasi di **Pengaturan → nama Anda → iCloud → Kelola
  Penyimpanan Akun**.

Menghapus aplikasi tidak secara otomatis menghapus data yang sudah
disinkronkan ke akun iCloud Anda; gunakan langkah di atas untuk itu. Menghapus
aplikasi iPhone juga menghapus aplikasi pendamping Apple Watch-nya.

## Hak Anda

Bergantung di mana Anda tinggal, Anda mungkin memiliki hak berdasarkan GDPR, UK
GDPR, CCPA/CPRA, atau hukum serupa — termasuk hak untuk mengakses, mengoreksi,
mengekspor, atau menghapus data pribadi Anda, dan hak untuk tidak didiskriminasi
karena menggunakan hak tersebut.

Milli dirancang agar Anda dapat menggunakan hak-hak ini secara langsung: data
Anda berada di perangkat Anda sendiri dan di akun iCloud Anda sendiri, di bawah
kendali Anda setiap saat. Kami tidak menyimpan salinan apa pun, sehingga kami
tidak dapat menghasilkan, mengubah, atau menghapusnya atas nama Anda. Kami
tidak menjual atau membagikan informasi pribadi, dan kami tidak pernah
melakukannya.

Jika Anda merasa kami tidak memenuhi kewajiban kami, Anda dapat menghubungi
kami di alamat di atas, dan Anda berhak mengajukan pengaduan kepada otoritas
perlindungan data setempat.

## Anak-anak

Milli tidak ditujukan untuk anak-anak dan tidak dengan sengaja mengumpulkan
informasi apa pun dari siapa pun, termasuk anak-anak di bawah usia 13 tahun
(atau usia minimum setara di negara Anda). Karena aplikasi ini tidak
mengumpulkan data sama sekali, tidak ada informasi semacam itu yang dapat
dikirimkan kepada kami.

## Perubahan pada kebijakan ini

Jika kebijakan ini berubah, kami akan memperbarui halaman ini dan merevisi
tanggal "Terakhir diperbarui" di atas. Perubahan material juga akan dicatat
dalam catatan rilis aplikasi. Kami mendorong Anda untuk meninjau halaman ini
secara berkala.

## Kontak

Pertanyaan, kekhawatiran, atau permintaan:

**ivnsjdev@gmail.com**
