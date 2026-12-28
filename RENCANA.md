# Catatan pekerjaan Once

## Belum dikerjakan (dicatat atas permintaan pemilik)
- **Notifikasi ke HP lain** (misalnya saat resi/DFOD baru ditambahkan atau DONE) — ditambahkan
  di tahap 2 bersama login dan sinkronisasi dua HP (perlu Supabase atau Firebase).
  Sampai saat itu nominal DFOD hanya tampil di Beranda dan daftar.
- Tahap 3: tampilan penyimpanan dan hapus otomatis (1/3/7 hari atau mati).

## Aturan resi
- 2 huruf dari JY, JX, JD, JO, JZ, JJ + 10 angka, atau 10 angka berawalan 13.
- Selain itu ditolak (dianggap salah baca barcode).

## Verifikasi saat scan
- QR + barcode 128 sama: pasti (tulisan di bawah barcode diabaikan).
- QR + barcode berbeda / dua resi: ditolak, foto ulang.
- Barcode 128 saja, QR saja, atau tulisan saja: dialog "cek nomor resi", tombol Sudah cocok / Foto ulang.
- Tulisan di bawah barcode tidak pernah menolak; hanya menguatkan di menu Cek.

## Gaya tampilan (minimalis)
- Satu baris atas di setiap menu: judul di kiri, tanggal ringkas dengan panah di kanan (`topBar` di MainActivity).
- Kartu datar abu sangat muda dengan garis tipis (`card()` di Ui.kt); nama warna GLASS_* dipertahankan tetapi isinya datar.
- Tombol dan pilihan pendek (tombol 38-44dp, Segmented 38dp). Pengaturan memakai baris: nama di kiri, pilihan di kanan (`settingRow`).
- Edit/Hapus berada di baris resi pada kartu Beranda; panah ‹ › di baris yang sama dengan tombol utama di menu Barcode dan Foto.

## Menu bawah (3 menu) dan Beranda
- Menu bawah: Beranda, Paket, Pengaturan. Ruang kosong disiapkan untuk menu baru.
- Paket = Resi (salin, edit, hapus) + Barcode + Foto + Cek, dipilih lewat baris pilihan di atas; COD | OG dipakai bersama semua bagian.
- Beranda: total uang, DONE, lalu tombol COD dan OG besar yang memenuhi sisa layar.
- Pembaruan: cek otomatis tiap aplikasi dibuka dengan jeda 10 menit (terpisah dari cek manual); rilis baru disimpan di pengaturan supaya bar hijau langsung muncul saat aplikasi dibuka lagi.

## Menu -H (paket COD tertunda)
- Menu bawah ke-4. Isinya: jumlah paket + DONE sendiri, pilihan -1H | -2H | -3H | -4H+, tombol "Ambil Gambar" besar (membuka kamera Foto COD), lalu Resi | Barcode | Foto | Cek (kode yang sama dengan menu Paket, hanya penyimpanannya berbeda).
- Menu -H hanya mencatat nomor resi dan foto: tanpa COD/NON COD, nominal, atau DFOD (`FormActivity.simple`). Daftar, Barcode, dan Foto menampilkan umur -H, bukan uang. Data -H lama yang punya nominal tetap aman; nominalnya hanya tidak ditampilkan.
- Penyimpanan terpisah: `data_h.json` (Space.H); folder foto dipakai bersama karena nama foto unik. Hanya di HP ini, tidak dikirim ke mana pun.
- Umur otomatis: tiap data menyimpan tanggal foto dan `hBase` (-H saat difoto). Umur pada hari D = hBase + selisih hari. Difoto -1H hari ini tampil -2H besok, dst. Kelompok -4H+ berisi umur 4 ke atas; saat memotret dari sana dipilih -4H sampai -7H.
- Tanggal di baris atas = tampilan pada hari itu (paket yang difoto sesudahnya tidak ikut).
- Cek resi kembar hanya di dalam -H. Paket di -H tidak masuk total, DONE, atau daftar Beranda/Paket.
- Paket tetap ada sampai dihapus (hapus otomatis menunggu tahap 3).

## Pengaturan dan pintasan layar utama
- Pengaturan terdiri dari tiga kartu (umum, pintasan, pembaruan) yang berbagi seluruh tinggi layar: kartu dan barisnya diberi `weight` sehingga melebar mengisi ruang kosong; bila layar pendek halaman tetap bisa digulir.
- Kartu "Pintasan layar utama": tombol -1H sampai -7H (empat di baris atas, tiga di bawah; tinggi tombol tetap, bloknya ditengahkan di kartu — jangan memakai tombol berbobot di dalam baris berbobot, baris atas sempat menghilang). Tiap ketukan memanggil `Shortcuts.pin` (ShortcutManagerCompat.requestPinShortcut); Android menampilkan pertanyaan "Tambahkan".
- Ikon pintasan digambar di kode (merah, tulisan "COD" dan -H). Membuka pintasan = MainActivity (launchMode singleTop) menerima aksi `id.once.app.action.H_PHOTO` dengan extra `h`, membuka menu -H lalu langsung kamera Foto COD dengan -H itu (`openFromShortcut`).
- Android sebelum 8.0 memakai izin INSTALL_SHORTCUT. Beberapa HP (Oppo/Realme/Xiaomi) menyaring pintasan lewat izin "Pintasan layar utama" di Info aplikasi.

## Kamera
- Kamera HP mengukur cahaya supaya bagian paling terang tidak terbakar, jadi ruangan gelap tampak gelap. `brighten()` di CameraActivity menaikkan kompensasi eksposur tetap 1 EV (`Exposure.DEFAULT_EV`) untuk pratinjau, scan, dan foto; bila HP tidak mendukung, kecerahan bawaan dipakai.
- Geseran "Kecerahan" sempat ada (v19-v20) lalu DIHAPUS atas permintaan pengguna ("tidak ada gunanya"): jangan ditambahkan lagi. Kecerahan maksimal tetap (v18) membuat gambar silau.
- Layar kamera disusun dari tiga bagian berurutan di satu kolom: bar atas, bingkai bidik (`FrameCorners`, bertinggi sisa), bar bawah. Empat sudut bingkai putih membulat (dengan bayangan tipis) selalu berada di ruang bidik yang kosong, tidak bertabrakan dengan tombol kembali atau tombol potret. Bar atas/bawah hitam 33% dengan sudut dalam membulat.
- PELAJARAN PENTING: `View(this)` kosong dengan tinggi WRAP memenuhi seluruh tinggi yang tersedia (perilaku bawaan `View.getDefaultSize`). Pengisi/spacer harus diberi `height = 0`. Pengisi di baris pilihan kamera yang bertinggi WRAP membuat bar atas setinggi layar: seluruh pratinjau tertutup lapisan hitam transparan (kamera tampak gelap) dan saklar "Scan Langsung Foto" tampil di tengah layar. Hal yang sama sempat menghilangkan baris -1H..-4H di Pengaturan.
- Untuk ruangan sangat gelap ada tombol Senter.

## Aturan kerja dengan pengguna
- Sejak 9 Des 2026: untuk setiap revisi atau tambahan berikutnya, TANYA DULU apakah mau dibuat dan apakah ada tambahan; jangan langsung membangun. Perintah eksplisit yang jelas (mis. "hapus bar ini") boleh langsung dikerjakan.
- Kata "iya" dari pengguna = izin membangun setelah pembahasan; selain itu jangan.

## Rencana berikutnya (diputuskan pengguna 9 Des 2026 21:20, BELUM dibangun; tunggu kata "iya")
Formulir paket (FormActivity), mode tambah baru:
- Tombol bawah satu baris: **Batal | Unggah | Tambah**. Tambah tetap merah dan paling besar.
- **Tambah** = simpan paket lalu langsung buka kamera lagi untuk paket berikutnya (menu -H: -H yang sama; menu Paket: jenis COD/OG yang sama). Bila data belum lengkap atau resi kembar, tetap ditolak dan tidak lanjut ke kamera. Tombol kembali di kamera = pulang ke daftar (paket yang sudah tersimpan tetap ada).
- **Unggah** = perilaku Tambah yang lama: simpan lalu kembali ke daftar.
- Mode edit (tombol Edit): cukup satu tombol "Simpan", tanpa Tambah dan Unggah.
- Bunyi kecil tanda berhasil: saat Tambah menyimpan, dan setiap kali scan otomatis berhasil mengambil foto di kamera. Mengikuti pengaturan "Suara dan getar"? (belum ditanyakan; tanya sebelum membangun).

## Rencana Fase 2: login, sinkron cloud, notifikasi (diputuskan pengguna 10-11 Des 2026, BELUM dibangun; tunggu kata "iya")
- Server: **Supabase gratis** (login, database, foto). Daftar dengan akun GitHub yang sudah ada. Proyek gratis dijeda bila 7 hari tidak dipakai (bisa dipulihkan 90 hari). Batas gratis: database 500 MB, foto 1 GB.
- Pemakai: 1 kurir (mengisi/mengedit/menghapus di cloud) + 1 admin (HANYA MELIHAT, dijaga di server lewat aturan akses, bukan hanya tombol). Kurir lain di masa depan hanya memakai menu -H (lokal), tanpa cloud.
- Login: **username = nomor induk karyawan + kata sandi buatan sendiri**, tanpa Gmail/email. Aplikasi menambahkan alamat tersembunyi di belakang username (Supabase hanya mengenal email/HP). Akun dibuat sendiri oleh pengguna di dasbor Supabase (tidak ada layar daftar); lupa kata sandi = diganti di dasbor. Perlu diuji apakah Supabase menerima bentuk alamat tersembunyinya; cadangan disiapkan.
- Tampilan: belum login = hanya menu **-H** dan **Pengaturan** (tombol Masuk di Pengaturan). Setelah login: Beranda, Paket, -H, Pengaturan. Data lokal lama tidak dihapus, hanya tersembunyi sampai login. Tetap masuk sampai Keluar; tetap bisa dipakai tanpa sinyal.
- Disinkronkan: resi, nominal, foto, DONE. Menu -H TIDAK disinkronkan (tetap lokal per HP).
- Foto: **unggah file persis seperti di HP, tanpa dikompres/dikecilkan lagi** (sudah JPEG q90 bercap dari Stamp.kt). Foto asli tetap di HP. Salinan di cloud dihapus otomatis setelah N hari oleh aplikasi kurir saat dibuka (tanpa penjadwal server). Perkiraan: maksimal 20 paket/hari (COD+OG) x 2-5 MB = 40-100 MB/hari; N=7 hari = 280-700 MB (di bawah 1 GB). Ukuran foto sebenarnya BELUM diukur: ukur saat tes pertama dan sesuaikan N.
- Tanpa sinyal: paket disimpan di HP dulu lalu diunggah otomatis (antrean).
- Notifikasi ke HP admin (langkah terpisah setelah sinkron berjalan): push langsung (Firebase Cloud Messaging, gratis), paket baru digabung + satu notifikasi saat DONE (usulan, menunggu konfirmasi).
- Urutan: 2a masuk/keluar + tampilan bertahap + unggah + tampilan admin + pembersihan foto lama; 2b notifikasi.
- (11 Des 2026 07:34) Jawaban pengguna: nomor induk karyawan = nomor pegawai kantor (BUKAN KTP); notifikasi memakai usulan di atas; Pengaturan harus punya **hapus otomatis** dan **hapus manual** untuk foto di cloud (hanya akun kurir; admin tidak melihat kartu ini). Hapus hanya salinan cloud; foto asli di HP kurir dan data resi/nominal tetap. Usulan rinci (menunggu konfirmasi): hapus otomatis Hidup/Mati (awal Hidup), setelah 3/5/7 hari (awal 7, maksimal 7 karena batas 1 GB), tombol "Hapus foto di cloud sekarang" (lebih dari X hari atau semua, dengan konfirmasi), dan baris "Terpakai: ... dari 1 GB".

- (11 Des 2026) Skema server ada di `supabase/schema.sql` (aman dijalankan ulang; sudah diuji di Postgres 16 dengan peran tiruan: admin tidak bisa tulis/ubah/hapus, tanpa profil tidak bisa apa-apa, anon ditolak). Tabel `profiles` (peran courier/admin), `parcels` (kolom utama + `extra` jsonb + tanda `deleted` + `photo_ok`), `days` (DONE), bucket pribadi `photos` (JPEG, maks 20 MB), fungsi `my_role()` dan `photo_usage()`. Perubahan paket dari HP kurir memakai upsert `POST /rest/v1/parcels?on_conflict=id` (Prefer: resolution=merge-duplicates); `updated_at` diisi server (trigger), HP admin menarik `updated_at > terakhir`.
- Alamat email tersembunyi: `NIK@once.test` (`.test` = TLD cadangan RFC 2606, tidak pernah ada, jadi tidak ada surat nyasar). Supabase hanya memeriksa domain saat mengirim email; akun buatan dasbor dengan "Auto Confirm User" tidak mengirim email. Bila dasbor menolak, cadangan: `namagmail+NIK@gmail.com`; karena itu pola alamat dibuat sebagai konfigurasi (`{u}` diganti username).
- Kunci: URL proyek dan kunci publik (anon/publishable) memang publik; rahasia sejati (secret/service_role, kata sandi database, kata sandi akun) TIDAK PERNAH dikirim ke saya dan tidak masuk repo. Kunci publik dengan format baru `sb_publishable_...` bukan JWT: kirim hanya di header `apikey`, jangan di `Authorization` (yang itu hanya untuk token pengguna).
- Pendaftaran bebas dimatikan di Supabase (Authentication > Sign In / Providers > Allow new users to sign up = mati), karena kunci publik ada di APK.
- (20 Des 2026) Kode login (2a-1) sudah ditulis dan lolos pemeriksaan (31 tes): `CloudConfig.kt` (URL/kunci/pola alamat, KOSONG sampai pengguna mengirim nilainya), `Account.kt` (Role, Session, menu yang boleh dibuka), `Cloud.kt` (HTTP ke Supabase: masuk, ambil peran dari `profiles`, keluar), `AccountUi.kt` (kartu Akun di Pengaturan). Pengaman: selama `CloudConfig.ready()` salah (URL/kunci kosong) menu TIDAK dikunci dan kartu Akun tidak tampil, jadi build tanpa nilai server tidak mengunci pengguna dari Beranda/Paket. Belum dirilis; menunggu Project URL + kunci publik dari pengguna, lalu tes masuk sungguhan.
- (20 Des 2026) Tahap 2a-2 (kirim ke cloud) ditulis: `Sync.kt` (aturan murni di `SyncRules`, pelaksana di `Sync`), `SyncJobService.kt`, hook `Sync.kick` di `Store.save` (hanya ruang MAIN) dan di `MainActivity.onResume`. Cara kerja: bandingkan isi HP dengan catatan `sync.json` (id → sidik data + kunci foto "nama:stamp" + hari + jenis; hari DONE yang sudah terkirim; pemilik akun; terakhir sukses; kode galat) dan kirim selisihnya, jadi tidak ada tempat lain yang perlu diubah. Urutan per paket: buang foto lama/kedaluwarsa, unggah foto (POST /storage/v1/object/photos/NAMA, x-upsert), lalu upsert baris (POST /rest/v1/parcels?on_conflict=id, batch 50, semua objek satu batch HARUS berkunci sama). Paket terhapus = baris "tombstone" (deleted=true) + hapus foto. "Sudah discan" tidak dikirim (urusan tiap HP). Foto hanya di cloud bila umur < N hari (Prefs `cloudPhotoAuto` default hidup, `cloudPhotoDays` default 7); logika kedaluwarsa ini sekaligus menjadi "hapus otomatis" tahap 2a-4 (tinggal UI + hapus manual + baris pemakaian). Gagal sinyal: `Outcome.OFFLINE`, dijadwalkan ulang lewat JobScheduler (butuh jaringan, backoff eksponensial). Berganti akun (userId beda) = catatan dimulai dari awal. Belum diuji terhadap server sungguhan (sandbox tidak bisa menjangkau Supabase); pengujian pertama di HP pengguna.
- (21 Des 2026) Tahap 2a-3 (HP admin hanya lihat) ditulis: `Replica.kt` menarik `parcels` dan `days` (urut `updated_at`, `gt.<since>` di-URL-encode, halaman 500) ke penyimpanan lokal MAIN lewat `Store.applyReplica` (satu kali tulis), lalu mengunduh foto (`/storage/v1/object/authenticated/photos/NAMA`, tanpa kompres, lewat berkas `.part`). Catatan di `replica.json` (since, daysSince, known = id yang pernah datang dari cloud, want/have = foto). Foto 404 = sudah dihapus di cloud, dilepas dari daftar. `CloudRows.kt` = bentuk baris cloud (dua arah, ada uji bolak-balik dengan org.json sungguhan di gen.py). Admin: `Account.canEdit` menyembunyikan DONE, tombol tambah COD/OG (diganti pembuka daftar Paket), Edit dan Hapus; di server admin memang tidak boleh menulis (RLS). Penanda "sudah discan" tetap milik tiap HP (dipertahankan selama resi sama). Pemicu tarik: onResume, pindah ke Beranda/Paket (jeda 15 dtk), tombol "Segarkan sekarang"; tombol "Hapus N paket sisa percobaan" membersihkan paket lokal yang tidak pernah ada di cloud (hati-hati: HP kurir yang dipakai masuk sebagai admin akan kehilangan paket yang belum terkirim; ada dialog konfirmasi). `Cloud.authed` (perbarui token sekali bila kedaluwarsa) dipakai bersama oleh Sync dan Replica.
- (21 Des 2026) Masuk memakai NAMA, bukan NIK: `Account.PEOPLE` memetakan "Arif Sholihin" (pengirim, who044058) dan "Ade Haryanto" (penerima, 01070638) ke akun tersembunyi di Supabase; kartu akun hanya menulis nama (label Kurir/Admin dihilangkan dari tampilan). Peran di server sudah ditukar: who044058 = courier (menulis), 01070638 = admin (melihat). Orang baru perlu ditambahkan ke `Account.PEOPLE`.
- (22 Des 2026) Tahap 2a-4 kartu "Foto di cloud" (Pengaturan, untuk kedua akun): hapus otomatis hidup/mati + 3/5/7 hari (Prefs `cloudPhotoAuto/Days`, awal hidup 7 hari), pemakaian dari RPC `photo_usage` ("Terpakai: … dari 1 GB"), hapus manual. Pengirim (kurir): hanya salinan cloud; "Hapus semua foto di cloud" menghapus lewat daftar storage lalu mencatat `cloudPhotoCutoff` supaya foto lama tidak diunggah lagi. Penerima (admin): hapus otomatis membuang foto yang umurnya >= N hari dari cloud DAN dari HP (`Replica.cleanExpired`; foto kedaluwarsa tidak diunduh lagi), plus tombol "Hapus foto di cloud" dan "Hapus foto di HP ini". Admin menghapus di cloud butuh kebijakan `photos_delete` untuk peran admin (schema.sql sudah diubah; di proyek yang berjalan dijalankan sekali lewat SQL Editor).
- (22 Des 2026) Menu -H disembunyikan untuk akun Arif Sholihin (`Account.WITHOUT_H`, who044058): bilah bawah hanya Beranda, Paket, Pengaturan; pintasan layar utama -H juga tidak membuka menu itu. Data -H di HP tidak dihapus.
- (22 Des 2026) Bagikan dan Unduh (`Export.kt`): untuk foto (tampilan Foto, layar penuh, pratinjau di formulir) dan gambar barcode/QR dengan nomor resi (tampilan Barcode). Bagikan = pilihan bagikan Android lewat FileProvider (`cache/share/`, dibersihkan tiap kali). Unduh = galeri, folder Pictures/Once, lewat MediaStore (Android 10 ke atas; di bawah itu muncul pesan "pakai Bagikan"). Foto dibagikan apa adanya (sudah bercap).
- (22 Des 2026) Tombol "Unduh semua foto hari ini (N)" di tampilan Foto: menyimpan semua foto pada daftar (jenis dan tanggal yang sedang dibuka) ke galeri/Once lewat `saveAllPhotos`; foto yang hilang dilewati dan dihitung di pesan hasil.
- (22 Des 2026) Tombol "Unduh semua barcode hari ini (N)" di tampilan Barcode (`saveAllBarcodes`): menyimpan gambar barcode/QR + nomor resi untuk semua resi pada daftar yang sedang dibuka ke galeri/Once.

## Daftar keinginan yang menunggu kata "iya" (diminta pengguna 23 Des 2026, BELUM dibangun)
Pengguna menyetujui SEMUA 8 poin dan ide besar di bawah sebagai rencana, tetapi minta dibangun NANTI, setelah ia berkata "iya".
Jangan membangun apa pun sebelum itu. Boleh per poin: bila ia menyebut nomor ("iya 1 4"), kerjakan nomor itu saja.
Urutan usulan: 1, 4, 2, 3, lalu 5, 6, 7, 8, terakhir ide besar (butuh SQL di Supabase).
Butir bertanda (?) ditanyakan dulu sebelum membangun. Salinan daftar ini ada di RENCANA.md di akar repo (berkas itu tidak memicu build).

Hasil pemeriksaan aplikasi (23 Des) yang mendasari daftar ini:
- Foto asli di HP tidak pernah dihapus otomatis (hanya foto yatim lebih dari sehari: `Store.removeOrphanPhotos`).
- `allowBackup=false`; data -H hanya ada di HP; HP pengirim tidak pernah menarik data dari cloud (hanya HP penerima).
- Tidak ada pencarian; pindah tanggal hanya satu hari per ketukan (`dateControl`).
- Hapus sekarang permanen (`Store.delete`; dialog "tidak bisa dikembalikan").
- Resi kembar SUDAH diperiksa lintas tanggal di penyimpanan yang sama (`FormActivity.trySave`): jangan dibuat lagi.
- Belum ada notifikasi apa pun, lokal maupun push.
- Barcode digambar dari nomor resi (`createBarcode`): tidak ada data barcode yang terpisah dari resi.

### 1. Hapus semua (COD, OG, dan -H) [DIBANGUN v32]
- Tiga aksi, karena barcode ikut resi: (a) hapus semua foto saja: berkas foto dihapus, nama foto tetap di data, tampilan memakai keadaan "Foto tidak ditemukan" yang sudah ada; `Sync` melihat berkas hilang, `photoWanted` salah, jadi salinan cloud ikut dihapus dan `photo_ok=false`. (b) hapus semuanya (resi + barcode + foto), lewat Sampah bila poin 4 sudah ada, dikirim ke cloud sebagai tombstone. (c) reset tanda "sudah discan" (`scanned=false`).
- Tombol "Hapus…" di bagian Resi untuk COD, OG, dan -H. Cakupan: tanggal yang dibuka atau semua tanggal (untuk -H: kelompok yang dibuka atau semua -H).
- Dua kali konfirmasi, menampilkan jumlah dan cakupan persis.
- Siapa: COD/OG hanya akun yang boleh menulis (`Account.canEdit`, akun pengirim); -H selalu (lokal; saat ini menu -H hanya tampil di akun penerima). Akun penerima sudah punya "Hapus foto di HP ini".
- Peringatkan: menghapus COD/OG di akun pengirim ikut menghapusnya di cloud dan di HP penerima.
- Teknis: `Store.deleteMany`, `Store.clearPhotos`, `Store.resetScanned`, masing-masing satu kali tulis dan satu `Sync.kick`. Saat membangun, periksa menu Cek dan `Stamp` tahan terhadap berkas foto yang hilang.

### 2. Bersihkan foto lama di HP + pemakaian memori [DIBANGUN v33]
- Kartu baru "Foto di HP" di Pengaturan: baris "Foto di HP: X MB (N foto)" (ukuran folder `foto/` dihitung di latar), pilihan hapus otomatis Mati / 14 / 30 / 60 hari (? nilai awal), dan tombol hapus manual.
- Hanya berkas foto yang lebih tua dari N hari (menurut `entry.date`) dihapus; data paket tetap. Dijalankan saat aplikasi dibuka, paling sering sekali sehari, di thread latar. Berlaku untuk COD/OG dan -H.
- Tulis di kartu: foto di cloud hanya bertahan sampai 7 hari, jadi setelah dibersihkan dari HP foto itu tidak ada lagi di mana pun.

### 3. Cadangkan dan pulihkan [DIBANGUN v33]
- Ekspor satu berkas zip: data utama, data -H, hari DONE; foto opsional (? dua pilihan: "tanpa foto" kecil, "lengkap dengan foto" besar). Simpan lewat Storage Access Framework (`ACTION_CREATE_DOCUMENT`, tanpa izin penyimpanan) dan/atau Bagikan.
- Pulihkan lewat `ACTION_OPEN_DOCUMENT` dengan konfirmasi (? gabung berdasarkan id tanpa menimpa yang lebih baru, atau ganti semua).
- Akun pengirim: tombol "Pulihkan dari cloud" menarik barisnya sendiri dengan kode `Replica` yang sama (RLS mengizinkan courier membaca); foto hanya yang masih ada di cloud.
- Setelah pulih, `Sync` mengirim selisihnya.

### 4. Sampah 7 hari + Batalkan hapus [DIBANGUN v32]
- Hapus (satu atau banyak, COD/OG/-H) memindahkan ke `sampah.json` (data, ruang, waktu hapus); foto dipindah ke `foto_sampah/`. Setelah 7 hari dihapus permanen saat aplikasi dibuka.
- Layar "Sampah (N)": Pulihkan, Hapus permanen, Kosongkan (? di kartu Pengaturan atau tombol di daftar). Tulisan "Batalkan" beberapa detik setelah menghapus satu paket.
- Cloud: hapus = tombstone; pulihkan = upsert lagi dengan `deleted=false`. Saat membangun, periksa `RowState` agar id yang muncul kembali setelah tombstone terkirim ulang, dan foto diunggah ulang.
- HP penerima tidak punya sampah: yang dihapus di cloud langsung hilang di sana.

### 5. Cari resi [DIBANGUN v34]
- Ikon kaca pembesar di baris atas menu Paket dan -H (dan admin juga). Ketik minimal 4 karakter (mis. 4 angka terakhir), cocok di bagian mana pun dari resi, semua tanggal.
- Hasil: resi, tanggal, jenis, pembayaran/nominal. Ketuk = pindah ke tanggal dan jenis itu dan sorot resinya.

### 6. Riwayat dan laporan [DIBANGUN v34]
- Layar "Riwayat" dari Beranda: 7 hari / 30 hari / bulan ini. Per hari: jumlah COD dan OG, uang menurut pilihan jumlah yang sama (`SumChoice`), tanda DONE; total periode. Ketuk hari = buka Beranda tanggal itu.
- Tombol "Bagikan ringkasan" sebagai teks siap tempel (tanggal, jumlah dan uang per bagian, daftar resi per jenis) lewat Bagikan Android. PDF/CSV (Excel) dipertimbangkan setelahnya. Admin juga bisa.

### 7. Formulir Tambah | Unggah + rapikan teks [DIBANGUN v35]
- Sesuai "Rencana berikutnya" (9 Des) di atas: Batal | Unggah | Tambah, mode edit satu tombol Simpan, bunyi kecil saat Tambah dan saat scan otomatis mengambil foto (? ikut "Suara dan getar" atau tidak).
- Daftar teks tidak rapi (peringatan ⚠ ganda, "COD — -1H" menjadi "COD · -1H", teks bantu terpotong, label kecil kartu uang Beranda, ikon tidak seragam, keterangan menu Foto): pengguna belum memilih butirnya (?).

### 8. Status cloud di layar + pengingat DONE [DIBANGUN v35]
- Penanda kecil di baris atas: ✔ terkirim / ⟳ menunggu / ⚠ gagal (dari `Sync.status()`); di HP penerima "diperbarui hh:mm" (dari `Replica.status()`). Ketuk = buka Pengaturan.
- Pengingat DONE: notifikasi lokal (tanpa Firebase) pada jam pilihan di Pengaturan (? nilai awal; usulan Mati). Tidak muncul bila hari itu sudah DONE (dicek saat alarm berbunyi). Teknis: AlarmManager tak-tepat + BroadcastReceiver, izin POST_NOTIFICATIONS (Android 13 ke atas) dan RECEIVE_BOOT_COMPLETED agar jadwal pulih setelah HP restart. (? pengingat untuk DONE -H juga atau tidak)
- Notifikasi push Firebase (tahap 2b: paket baru + DONE) tetap terpisah dan masih menunggu proyek Firebase.

### 9. Ide besar: "Perlu foto ulang" dari penerima ke pengirim (DISIMPAN; pengguna: "sangat bagus")
- Tujuan: menggantikan bolak-balik WhatsApp. Akun penerima (hanya-lihat) menandai satu paket "Perlu foto ulang" dengan catatan singkat opsional ("buram", "resi terpotong"). Akun pengirim langsung melihat tanda merah di paket itu dan jumlahnya di Beranda. Memotret ulang (Edit, ganti foto) menutup tanda otomatis (nama foto berubah), atau ditutup manual. Riwayat tanda tersimpan.
- Server: tabel baru `flags` (parcel_id, note, created_at_ms, created_by, resolved_at_ms) dengan RLS: admin insert dan ubah catatan miliknya; courier select dan ubah hanya kolom resolved. Pengguna menjalankan SQL satu kali di Supabase; `supabase/schema.sql` diperbarui (aman dijalankan ulang).
- Aplikasi: `Replica` menarik `flags`, `Sync` menutup tanda, UI di kartu daftar dan tampilan Foto. Nanti bisa dipasangkan dengan push (FCM) agar pengirim langsung diberi tahu.
- Pertanyaan terbuka (?): apakah penerima juga bisa menandai "perlu cek nominal", apakah ada balasan dari pengirim, dan apakah tanda hilang otomatis saat DONE.

### Catatan keamanan (23 Des)
- Repo GitHub bersifat publik. Nama dan nomor akun masuk (`Account.PEOPLE`), URL proyek, dan kunci publik ada di kode, jadi siapa pun bisa menebak alamat masuknya; yang melindungi data hanya kata sandi (dan pendaftaran bebas yang sudah dimatikan; pengguna menjawab "sudah" pada 22 Des). Ingatkan pengguna memakai kata sandi panjang dan sulit ditebak.
- (23 Des 2026) DIBANGUN poin 1 dan 4 (v32): `Trash.kt` (sampah.json + folder foto_sampah, 7 hari, pulihkan; resi yang sudah ada lagi dilewati), `BulkDelete.kt` ("Hapus…" di Resi: foto saja / semuanya / reset discan, cakupan tanggal ini atau semua tanggal, konfirmasi bertahap, bilah Batalkan 8 detik, layar Sampah, kartu Sampah di Pengaturan). Hapus satu paket kini ke Sampah (`MainActivity.trashOne`). `Store.entryToJson/entryFromJson` dipakai berkas data dan Sampah. Menu Cek melewati paket yang fotonya sudah dihapus.
- (24 Des 2026) DIBANGUN poin 2 dan 3 (v33): `LocalPhotos.kt` + kartu "Foto di HP" (pemakaian folder foto, hapus otomatis Mati/14/30/60 hari, awal Mati, "Bersihkan sekarang"; jalan paling sering sekali sehari dari `MainActivity.onResume`; COD/OG hanya dibersihkan akun yang boleh menulis, -H selalu). `Backup.kt` + kartu "Cadangan": zip (`info.json`, `data.json`, `data_h.json`, `foto/`) lewat Storage Access Framework (`MainActivity.onActivityResult`), pulihkan hanya menggabung (id baru dan resi belum ada = tambah; versi lebih baru menang; tidak ada yang dihapus), nama foto di zip divalidasi (`Backup.safePhotoName`), akun penerima tidak memasukkan data COD/OG; akun pengirim juga punya "Pulihkan dari cloud" (`Backup.restoreFromCloud`, foto hanya yang masih ada di cloud). Kartu Foto di HP, Cadangan, dan Sampah kini tampil juga sebelum masuk (untuk -H).
- (24 Des 2026) DIBANGUN poin 5 dan 6 (v34): `SearchUi.kt` (ikon kaca pembesar di bilah atas Paket dan -H; minimal 4 huruf/angka, potongan di mana pun dalam resi, semua tanggal pada menu itu; ketuk hasil = lompat ke tanggal dan jenis/kelompok -H, resi disorot dan digulir ke sana lewat `highlightId`/`highlightView`), `Report.kt` (`Finder`, `Report.range/days/dayText/periodText`), `HistoryUi.kt` (ikon jam di bilah atas Beranda: Riwayat 7 hari / 30 hari / bulan ini, jumlah paket dan uang menurut pilihan bagian uang, DONE, "Buka hari ini", "Bagikan" ringkasan harian + daftar resi, "Bagikan ringkasan" periode lewat menu bagikan teks). Admin bisa memakai keduanya.
- (24 Des 2026) DIBANGUN poin 7 dan 8 (v35): Formulir baru: Batal | Unggah | Tambah (Tambah = simpan lalu langsung kamera paket berikutnya dengan jenis/-H yang sama; Unggah = simpan lalu selesai; mode edit tetap satu tombol "Simpan perubahan"). Bunyi pendek (`Feedback.beep/success`, nada ACK) saat Tambah dan saat scan otomatis memotret; mengikuti pilihan "Suara dan getar". Teks dirapikan: "COD — -1H" jadi "COD · -1H", tanda ⚠ ganda pada catatan dihapus; butir pixel lain belum dipilih pengguna jadi tidak disentuh. `CloudStatusUi.kt`: penanda di bilah atas (pengirim ✔ Terkirim / ⟳ n / ⚠ Gagal dari `Sync.status`, penerima ✔ jam / ⟳ / ⚠ dari `Replica.status`; ketuk = Pengaturan; segar tanpa menggambar ulang layar). `Reminder.kt` + `ReminderUi.kt`: pengingat DONE (notifikasi lokal; AlarmManager `setAndAllowWhileIdle`, `ReminderReceiver` juga untuk BOOT_COMPLETED dan MY_PACKAGE_REPLACED, dipasang ulang saat aplikasi dibuka; awalnya Mati, jam awal 17:00; tidak muncul bila hari ini tak ada paket atau sudah DONE; akun pengirim yang masuk memeriksa DONE Beranda, selain itu DONE -H; izin POST_NOTIFICATIONS diminta saat dinyalakan di Android 13+, ditolak = dimatikan lagi). Firebase push (2b) masih terpisah. Ide besar (#9) tetap hanya disimpan.

## Daftar keinginan baru (25 Des 2026) — DICATAT, BELUM DIBANGUN (tunggu kata "iya")
### 10. Ketuk kartu resi = keterangan lengkap (menu Paket COD/OG dan -H) [DIBANGUN v36]
- Pengguna: "ketika saya mengetuk kartu resi maka akan muncul keterangan lagi seperti barcode dan foto asli". Pilihan pengguna: dua cara sekaligus; isi: barcode besar, foto asli, Bagikan/Unduh, Edit dan Hapus.
- Rencana yang disetujui pengguna ("bagus, catat itu"):
  - Ketuk kartu = kartu membuka ke bawah (accordion): barcode besar (Code 128/QR sesuai Pengaturan), foto asli (diketuk = diperbesar), Bagikan/Unduh foto dan barcode, Edit dan Hapus. Ketuk lagi = menutup. Satu kartu terbuka dalam satu waktu.
  - Tombol "Perbesar" di dalam kartu terbuka = jendela popup berisi hal yang sama, lebih besar, daftar tidak bergeser.
  - Tombol "Salin" di kanan kartu tetap seperti sekarang (tidak membuka kartu).
  - Menu -H sama, dengan keterangan -H saat difoto.
  - Akun Ade (hanya-lihat): barcode, foto, Bagikan, Unduh; tanpa Edit dan Hapus.
  - Foto yang sudah terhapus otomatis: tampil "Foto sudah dihapus".
- Teknis (perkiraan): ubah `listCard` di `ViewerTabs.kt`; pakai ulang `showPhoto`/`showBarcode`/`photoShareButtons`/`barcodeShareButtons`/`confirmDelete`/`edit`; state `openId` di MainActivity; render ulang hanya kartu terkait bila memungkinkan.

### 11. Desain ulang seluruh aplikasi [DIBANGUN v36]
- Sumber: empat gambar rancangan dari pengguna (Beranda, Paket, -H, Pengaturan; bergaya kepala merah). Pengguna memilih mengganti **seluruh aplikasi sekaligus**. Gambar contoh J&T hanya inspirasi susunan; ikon/logo/ilustrasi dibuat sendiri, tidak menyalin merek.
- Gaya umum: kepala layar merah (sudut bawah membulat, judul putih, penanda ✔ jam pil hijau muda, pilihan tanggal pil putih dengan panah merah, ikon cari putih); latar abu-abu muda; kartu putih bersudut bulat dengan bayangan tipis; ikon garis seragam (ganti emoji ✅/✔ dengan ikon centang; ikon salin di tombol Salin); tab bawah aktif merah (Paket memakai ikon kotak arsip); merah = warna utama pilihan aktif; Resi/Barcode/Foto/Cek tetap biru tua.
- Beranda: "Belum DONE" jadi pil kecil di bawah total uang (tetap bisa diketuk, area ketuk cukup besar); COD/DFOD/OG tiga kolom dengan pil berlabel (centang tetap pilihan jumlah); dua kotak besar dengan lingkaran putih berikon + pil putih "N paket →"; tulisan besar **AMBIL DI KANTOR** dan **KIRIM PAKET**, tulisan kecil dihapus (keputusan pengguna menggantikan COD/OG di rancangan). Ikon Riwayat tetap di kepala Beranda (putih).
- Paket dan -H: susunan tetap, gaya baru; -H kosong diberi ikon dan tulisan.
- Pengaturan: kepala merah + tombol Keluar putih; kartu akun dengan avatar bulat berinisial buatan sendiri; Foto di cloud dengan batang pemakaian; baris "judul kiri, pilihan kanan"; Cadangan + Sampah satu kartu; kartu "Preferensi & Sistem" (Pengingat DONE, Bahasa, Suara dan getar, Jenis barcode + contoh kecil); kartu lain (pintasan -1H..-7H, pembaruan aplikasi, cek otomatis) tetap ada di bawahnya.
- Layar lain (formulir, kamera, popup, Riwayat, Cari resi, Sampah, dialog): ikut gaya baru, isi dan fungsi tidak diubah.
- Urutan usulan: desain ulang (#11) dulu, lalu #10 (ketuk kartu membuka keterangan) karena #10 memakai kartu yang baru.

### 12. Ganti nama aplikasi menjadi "Mbei Paket" + logo baru [DIBANGUN v36]
- Permintaan pengguna: semua tulisan "Once" yang terlihat diganti "Mbei Paket"; ikon aplikasi diganti logo kiriman pengguna (tulisan putih miring "MBEI PAKET" dengan garis kecepatan di atas latar merah; karya pengguna sendiri).
- Yang terlihat dan akan diganti: nama di layar utama HP (`app_name`), judul Beranda ("Once"), teks pembaruan ("pembaruan Once"), izin pasang aplikasi, teks cadangan ("cadangan Once"), nama berkas cadangan (`Mbei-Paket-cadangan-…zip`), judul ringkasan yang dibagikan ("Mbei Paket · …"), folder galeri (Pictures/Mbei Paket; foto lama di folder Once dibiarkan), nama rilis dan berkas APK (`Mbei-Paket-vN.apk`), catatan rilis.
- Yang sengaja TIDAK diganti (agar HP yang sudah terpasang tetap bisa memperbarui dan data aman): `applicationId` `id.once.app` dan nama paket Kotlin, nama repositori GitHub `aLeMaX-bit/Once`, kunci tanda tangan, nama berkas data dalam aplikasi. Cadangan lama (`info.json` app=Once) tetap bisa dipulihkan.
- Ikon: dari gambar logo dibuat ikon adaptif (latar merah + tulisan putih dalam zona aman) dan ikon bulat/lama (`mipmap`), semua ukuran.
- Usulan: dikerjakan dalam rilis yang sama dengan #10 dan #11 (kata pengguna: "sekaligus"), setelah kata "iya".
- (25 Des 2026) DIBANGUN poin 10, 11, 12 sekaligus (v36). Desain: `Palette.BRAND/BRAND_DARK/BG`, `card()` putih + bayangan, `headerBand()/headerIcon()/headerPill()` (kepala merah sudut bawah membulat, bilah status ikut merah), `MainActivity.header` (kepala di luar ScrollView; `topBar(text, withDate, action, trailing, icon)`), tanggal pil putih, tab bawah aktif merah (Paket pakai `ic_archive`), Beranda (kartu Total uang dengan pil DONE + tiga kolom COD/DFOD/OG yang diketuk untuk dijumlahkan; kotak AMBIL DI KANTOR / KIRIM PAKET), Pengaturan (kepala merah + Keluar, avatar inisial, batang pemakaian cloud, Sampah di kartu Cadangan, kartu Preferensi & Sistem), layar popup (Cari, Riwayat, Sampah, Perbesar) berkepala merah, formulir berpita merah. Ketuk kartu resi: `openCardId`, `entryDetail()` (barcode, foto, Bagikan/Unduh, Perbesar, Edit/Hapus; tanpa Edit/Hapus untuk akun hanya-lihat) dan `showEntryPopup()`. Nama: "Mbei Paket" di teks yang terlihat, folder galeri Pictures/Mbei Paket, berkas cadangan `Mbei-Paket-cadangan-…`, APK rilis `Mbei-Paket-vN.apk`; `applicationId id.once.app`, repo `aLeMaX-bit/Once`, kunci tanda tangan TIDAK diganti. Ikon: `ic_foreground.png` (putih transparan) + `ic_launcher.png` dari logo kiriman pengguna, latar `icon_background` #E8171C. Belum dicoba di HP; kemungkinan perlu poles (ukuran judul di Beranda, tinggi kartu).

### 13. Poles tampilan v36 (26 Des 2026) [DIBANGUN v37]
- Masalah dari foto pengguna: judul "Mbei Paket" terpotong jadi "Mbe" oleh penanda cloud (✔ jam) di kepala layar.
- Keputusan pengguna: JAM TETAP ADA, dipindah ke bawah tulisan "Mbei Paket" atau di atas kartu Total uang; isi layar digeser ke bawah secukupnya agar rapi. Tulisan AMBIL DI KANTOR dan KIRIM PAKET digeser sedikit ke bawah di dalam kotaknya.
- Bug yang ditemukan di foto: pil "OG (PP_CASH)" terpotong di kolom uang Beranda ("OG (PP_") -> tulis "OG" di pil, "PP_CASH" di keterangan.

### 14. Tombol AMBIL DI KANTOR dibagi dua: paket satu pelanggan dan banyak paket (26 Des 2026) [DIBANGUN v37]
- Masalah: satu pelanggan mengambil 2-3+ paket sekaligus dan membayar COD satu kali (mis. 50.000 + 100.000 + 150.000 = Rp300.000), padahal tiap paket difoto sendiri.
- Keputusan pengguna: saran "dibagi dua" disetujui; harga cukup dimasukkan SATU KALI saja (total semua paket pelanggan itu).
- Rancangan: kolom merah dibagi dua tumpuk: atas "1 PAKET" (alur sekarang), bawah "BANYAK PAKET". Kolom hijau KIRIM PAKET utuh. Mode BANYAK PAKET: kamera berulang (tombol Tambah), nama pelanggan dan total diisi sekali pada paket pertama; paket berikutnya otomatis ikut kelompok, kolom harga tidak muncul. Unggah = paket terakhir, menutup kelompok. Daftar menampilkan kepala kelompok "Nama · n paket · Rp total"; paket anggota di bawahnya. Total uang Beranda menghitung total kelompok SEKALI; jumlah paket menghitung tiap paket.
- Belum dijawab pengguna (default yang diusulkan): angka di tombol atas = paket tunggal, tombol bawah = jumlah kelompok; kelompok ditutup dengan Unggah.
- Pertanyaan teknis untuk saat membangun: di mana total disimpan (disarankan: pada catatan kelompok/paket pertama; paket anggota amount 0 + `groupId`); sinkron cloud mungkin butuh kolom baru dan satu kali SQL dari pengguna; hapus/edit paket pertama tidak boleh menghilangkan total; Sampah dan Cadangan harus ikut membawa kelompok; Ade (hanya-lihat) melihat kelompok yang sama.

### 15. Laporan WhatsApp lebih rapi (27-28 Des 2026) [DIBANGUN v40, v41, v43]
- Bentuk akhir (`Report.dayText/periodText`): `*MBEI PAKET*`, tanggal, baris DONE; kotak huruf lebar-tetap jumlah AWB (COD, NON COD, DFOD, OG; OG sudah termasuk CC_CASH); daftar "AMBIL DI KANTOR (n)" dan "OG (n)" dengan baris `n. resi · Rp...` (NON COD tanpa nominal, CC_CASH ditulis Rp0, karena tanpa biaya); di bawah tiap daftar garis `───────────── +` lalu jumlahnya tebal; paket ber-DFOD punya blok sendiri "DFOD (n)" nomor mulai 1 (pilihan B pengguna) berisi `resi · DFOD Rp...`; paling bawah garis ganda dan `*TOTAL  Rp...*`.
- Laporan periode: kotak jumlah AWB, blok per hari dengan batang `▇` pembanding uang, lalu COD/OG dan TOTAL.
- Pengguna menguji dengan menyalin contoh ke WA lebih dulu; garis tebal "━" tampil seperti balok putih di WA-nya, jadi dipakai garis tipis "─".

### 16. Hitungan AWB: DFOD berdiri sendiri, kolom NON COD, kata "paket" jadi "AWB" (28 Des 2026) [DIBANGUN v42, v43]
- Aturan: paket yang punya DFOD (`dfod > 0`) HANYA dihitung sebagai DFOD, tidak lagi sebagai NON COD (sebelumnya terhitung dobel: 12 COD + 7 NON COD + 1 DFOD = 20 padahal 19). `totalsOf().nonCodCount` mengecualikan paket ber-DFOD. Jumlah keempat kolom = jumlah AWB hari itu.
- Kata "paket" untuk hitungan jadi "AWB" ("12 AWB", "19 AWB tercatat →", kotak "1 AWB" dan "BANYAK AWB"). Nama "Mbei Paket", menu "Paket", dan "KIRIM PAKET" tetap.

### 17. Beranda jadi tabel + Pengaturan dirapikan (29 Des 2026) [DIBANGUN v44]
- Kartu Total uang: judul + pil DONE sebaris, jumlah besar, tabel 4 baris (COD, NON COD, DFOD, OG): ikon centang di kiri (COD/DFOD/OG bisa diketuk untuk ikut dijumlahkan; NON COD tanpa centang dan tanpa tulisan uang), jumlah AWB, uang rata kanan. Chip biru "COD + DFOD + OG" dihapus.
- Kotak merah atas: lencana "N AWB tercatat →" agar tidak bertabrakan dengan judul "1 AWB".
- Pengaturan: judul bagian (AKUN, FOTO, CADANGAN & SAMPAH, PREFERENSI, LAINNYA); pilihan 2 opsi di kanan nama selebar 170 dp; pilihan 3-4 opsi ("Foto disimpan", "Hapus foto lama otomatis") ditumpuk di bawah nama (`stackedRow`); keterangan dipersingkat; tombol kecil "Segarkan"/"Kirim sekarang" di kartu akun; dua tombol hapus foto berdampingan; Sampah jadi baris dengan tombol "Buka" di kartu Cadangan; "Pintasan layar utama" dilipat (tertutup bawaan) di kartu Lainnya bersama Pembaruan aplikasi.
- Penyebab teks Pengaturan pecah huruf: pilihan 4 opsi memakai lebar tetap 250 dp (`settingRow`), tinggal sisa kecil untuk nama.
