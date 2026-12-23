# Rencana Once: daftar keinginan yang menunggu "iya"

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

### 1. Hapus semua (COD, OG, dan -H)
- Tiga aksi, karena barcode ikut resi: (a) hapus semua foto saja: berkas foto dihapus, nama foto tetap di data, tampilan memakai keadaan "Foto tidak ditemukan" yang sudah ada; `Sync` melihat berkas hilang, `photoWanted` salah, jadi salinan cloud ikut dihapus dan `photo_ok=false`. (b) hapus semuanya (resi + barcode + foto), lewat Sampah bila poin 4 sudah ada, dikirim ke cloud sebagai tombstone. (c) reset tanda "sudah discan" (`scanned=false`).
- Tombol "Hapus…" di bagian Resi untuk COD, OG, dan -H. Cakupan: tanggal yang dibuka atau semua tanggal (untuk -H: kelompok yang dibuka atau semua -H).
- Dua kali konfirmasi, menampilkan jumlah dan cakupan persis.
- Siapa: COD/OG hanya akun yang boleh menulis (`Account.canEdit`, akun pengirim); -H selalu (lokal; saat ini menu -H hanya tampil di akun penerima). Akun penerima sudah punya "Hapus foto di HP ini".
- Peringatkan: menghapus COD/OG di akun pengirim ikut menghapusnya di cloud dan di HP penerima.
- Teknis: `Store.deleteMany`, `Store.clearPhotos`, `Store.resetScanned`, masing-masing satu kali tulis dan satu `Sync.kick`. Saat membangun, periksa menu Cek dan `Stamp` tahan terhadap berkas foto yang hilang.

### 2. Bersihkan foto lama di HP + pemakaian memori
- Kartu baru "Foto di HP" di Pengaturan: baris "Foto di HP: X MB (N foto)" (ukuran folder `foto/` dihitung di latar), pilihan hapus otomatis Mati / 14 / 30 / 60 hari (? nilai awal), dan tombol hapus manual.
- Hanya berkas foto yang lebih tua dari N hari (menurut `entry.date`) dihapus; data paket tetap. Dijalankan saat aplikasi dibuka, paling sering sekali sehari, di thread latar. Berlaku untuk COD/OG dan -H.
- Tulis di kartu: foto di cloud hanya bertahan sampai 7 hari, jadi setelah dibersihkan dari HP foto itu tidak ada lagi di mana pun.

### 3. Cadangkan dan pulihkan
- Ekspor satu berkas zip: data utama, data -H, hari DONE; foto opsional (? dua pilihan: "tanpa foto" kecil, "lengkap dengan foto" besar). Simpan lewat Storage Access Framework (`ACTION_CREATE_DOCUMENT`, tanpa izin penyimpanan) dan/atau Bagikan.
- Pulihkan lewat `ACTION_OPEN_DOCUMENT` dengan konfirmasi (? gabung berdasarkan id tanpa menimpa yang lebih baru, atau ganti semua).
- Akun pengirim: tombol "Pulihkan dari cloud" menarik barisnya sendiri dengan kode `Replica` yang sama (RLS mengizinkan courier membaca); foto hanya yang masih ada di cloud.
- Setelah pulih, `Sync` mengirim selisihnya.

### 4. Sampah 7 hari + Batalkan hapus
- Hapus (satu atau banyak, COD/OG/-H) memindahkan ke `sampah.json` (data, ruang, waktu hapus); foto dipindah ke `foto_sampah/`. Setelah 7 hari dihapus permanen saat aplikasi dibuka.
- Layar "Sampah (N)": Pulihkan, Hapus permanen, Kosongkan (? di kartu Pengaturan atau tombol di daftar). Tulisan "Batalkan" beberapa detik setelah menghapus satu paket.
- Cloud: hapus = tombstone; pulihkan = upsert lagi dengan `deleted=false`. Saat membangun, periksa `RowState` agar id yang muncul kembali setelah tombstone terkirim ulang, dan foto diunggah ulang.
- HP penerima tidak punya sampah: yang dihapus di cloud langsung hilang di sana.

### 5. Cari resi
- Ikon kaca pembesar di baris atas menu Paket dan -H (dan admin juga). Ketik minimal 4 karakter (mis. 4 angka terakhir), cocok di bagian mana pun dari resi, semua tanggal.
- Hasil: resi, tanggal, jenis, pembayaran/nominal. Ketuk = pindah ke tanggal dan jenis itu dan sorot resinya.

### 6. Riwayat dan laporan
- Layar "Riwayat" dari Beranda: 7 hari / 30 hari / bulan ini. Per hari: jumlah COD dan OG, uang menurut pilihan jumlah yang sama (`SumChoice`), tanda DONE; total periode. Ketuk hari = buka Beranda tanggal itu.
- Tombol "Bagikan ringkasan" sebagai teks siap tempel (tanggal, jumlah dan uang per bagian, daftar resi per jenis) lewat Bagikan Android. PDF/CSV (Excel) dipertimbangkan setelahnya. Admin juga bisa.

### 7. Formulir Tambah | Unggah + rapikan teks
- Sesuai "Rencana berikutnya" (9 Des) di atas: Batal | Unggah | Tambah, mode edit satu tombol Simpan, bunyi kecil saat Tambah dan saat scan otomatis mengambil foto (? ikut "Suara dan getar" atau tidak).
- Daftar teks tidak rapi (peringatan ⚠ ganda, "COD — -1H" menjadi "COD · -1H", teks bantu terpotong, label kecil kartu uang Beranda, ikon tidak seragam, keterangan menu Foto): pengguna belum memilih butirnya (?).

### 8. Status cloud di layar + pengingat DONE
- Penanda kecil di baris atas: ✔ terkirim / ⟳ menunggu / ⚠ gagal (dari `Sync.status()`); di HP penerima "diperbarui hh:mm" (dari `Replica.status()`). Ketuk = buka Pengaturan.
- Pengingat DONE: notifikasi lokal (tanpa Firebase) pada jam pilihan di Pengaturan (? nilai awal; usulan Mati). Tidak muncul bila hari itu sudah DONE (dicek saat alarm berbunyi). Teknis: AlarmManager tak-tepat + BroadcastReceiver, izin POST_NOTIFICATIONS (Android 13 ke atas) dan RECEIVE_BOOT_COMPLETED agar jadwal pulih setelah HP restart. (? pengingat untuk DONE -H juga atau tidak)
- Notifikasi push Firebase (tahap 2b: paket baru + DONE) tetap terpisah dan masih menunggu proyek Firebase.

### 9. Ide besar: "Perlu foto ulang" dari penerima ke pengirim (DISIMPAN; pengguna: "sangat bagus")
- Tujuan: menggantikan bolak-balik WhatsApp. Akun penerima (hanya-lihat) menandai satu paket "Perlu foto ulang" dengan catatan singkat opsional ("buram", "resi terpotong"). Akun pengirim langsung melihat tanda merah di paket itu dan jumlahnya di Beranda. Memotret ulang (Edit, ganti foto) menutup tanda otomatis (nama foto berubah), atau ditutup manual. Riwayat tanda tersimpan.
- Server: tabel baru `flags` (parcel_id, note, created_at_ms, created_by, resolved_at_ms) dengan RLS: admin insert dan ubah catatan miliknya; courier select dan ubah hanya kolom resolved. Pengguna menjalankan SQL satu kali di Supabase; `supabase/schema.sql` diperbarui (aman dijalankan ulang).
- Aplikasi: `Replica` menarik `flags`, `Sync` menutup tanda, UI di kartu daftar dan tampilan Foto. Nanti bisa dipasangkan dengan push (FCM) agar pengirim langsung diberi tahu.
- Pertanyaan terbuka (?): apakah penerima juga bisa menandai "perlu cek nominal", apakah ada balasan dari pengirim, dan apakah tanda hilang otomatis saat DONE.

