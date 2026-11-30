# Serah terima ke pemilik: GitHub dan Hostinger milik pemilik

Permintaan pemilik (akhir November 2026): website pindah ke akun GitHub dan akun Hostinger pemilik, deploy otomatis tetap berjalan seperti sekarang, dan isinya tetap sama. Setelah serah terima, pemilik mengelola website sendiri.

Cara yang dipilih developer (30 November 2026): **zip repo**. Developer mengunduh zip repo (kode lengkap beserta riwayat Git) dan menyimpannya sebagai cadangan. Pemilik memasukkan zip itu ke repo GitHub-nya sendiri. Setelah itu developer menghapus website Dragonet dari akunnya dan menyerahkan domain ke pemilik, lalu pemilik men-deploy website di Hostinger-nya.

**Penting: zip repo hanya berisi kode, bukan isi website.** Isi website tersimpan di **database** Hostinger:

- foto dan klip galeri yang diunggah lewat admin;
- paket dan harga yang diubah tim;
- pesanan, formulir selam (beserta tanda tangan), dan buku kas;
- kontak, layanan yang tampil, foto kartu layanan, kode Google, dan semua pengaturan admin.

Supaya isinya tetap sama, **database harus diekspor sebelum website lama dihapus**, lalu diimpor di akun pemilik. Website yang dibangun dari zip saja akan kembali ke isi bawaan.

Siapa mengerjakan apa:

- **Developer**: pemegang akun GitHub `yudventure` dan akun Hostinger tempat website berjalan sekarang.
- **Pemilik**: pemilik Dragonet Divers, dengan akun GitHub dan akun Hostinger sendiri.

## Urutan singkat

| # | Langkah | Dikerjakan |
| --- | --- | --- |
| 1 | Persiapan akun | Pemilik |
| 2 | Cadangan lengkap: zip repo, database, environment variables | Developer |
| 3 | Repo baru di akun GitHub pemilik dari zip | Pemilik |
| 4 | Database dan website baru di Hostinger pemilik | Pemilik, dengan cadangan dari developer |
| 5 | Hapus dari akun developer dan serahkan domain | Developer |
| 6 | Pasang domain, buka website, lalu periksa | Pemilik |

Website tidak bisa dibuka tamu sejak ditutup di langkah 2.2 sampai dibuka lagi di langkah 6. Supaya jedanya singkat, kerjakan langkah 3 dan 4 sebelum langkah 5: website baru bisa diuji di domain sementara Hostinger sementara website lama masih ada. Kalau website lama ingin dihapus lebih dulu, pastikan ketiga cadangan di langkah 2 sudah ada dan bisa dibuka sebelum menghapus.

## 1. Persiapan (pemilik)

1. **Akun GitHub** (paket gratis cukup). Nyalakan verifikasi dua langkah di Settings → Password and authentication, karena siapa pun yang memegang akun ini bisa mengubah website. Pasang **GitHub Desktop** (desktop.github.com) di komputer dan masuk dengan akun itu.
2. **Akun Hostinger** dengan paket yang menyediakan **Node.js Web App** (website sekarang memakai paket Business). Bila ragu, tanyakan ke live chat Hostinger sebelum membeli.
3. **Domain**: `dragonetdiversrajaampat.com` (domain utama) dan `dragonetdivers.com` (Parked Domain sampai 2027-10-20). Menurut [HOSTINGER-DEPLOY.md](./HOSTINGER-DEPLOY.md) bagian 3, keduanya terdaftar di akun Hostinger yang terpisah dari akun hosting. Pastikan jelas di akun mana keduanya terdaftar, dan siapa yang bisa masuk ke akun itu.
4. **Email**: catat di akun mana kotak email `halo@dragonetdiversrajaampat.com` dibuat. Bila ada di akun hosting developer, siapkan kotak yang sama di akun pemilik (langkah 6.4).

## 2. Cadangan lengkap (developer)

Ketiga cadangan ini wajib ada **sebelum** apa pun dihapus.

### 2.1 Zip repo

Zip repo dibuat dari branch `main`. Isinya kode lengkap, folder tersembunyi (`.github/workflows` untuk deploy otomatis, `.claude`, `.nvmrc`, `.env.example`), dan riwayat Git (folder `.git`). Simpan satu salinan sebagai pegangan developer, dan serahkan satu salinan ke pemilik. Zip ini tidak berisi password, token, atau data tamu.

Bila perlu membuatnya lagi dari komputer: `git clone https://github.com/yudventure/dragonetdivers.git`, hapus remote-nya (`git remote remove origin`), lalu zip foldernya. Tombol **Code → Download ZIP** di GitHub juga bisa dipakai, tetapi zip dari tombol itu tidak membawa riwayat Git.

### 2.2 Tutup website, lalu ekspor database

1. `/admin/developer` → nyalakan **Mode developer**, centang **Tutup seluruh website**, lalu **Simpan**. Tamu melihat halaman perawatan, dan pesanan serta formulir baru berhenti masuk. Dengan begitu tidak ada data yang masuk setelah ekspor.
2. hPanel developer → **Databases → phpMyAdmin** untuk database website Dragonet → tab **Export** → **Custom**:
   - Format **SQL**, semua tabel terpilih.
   - *Output*: Compression **gzipped**.
   - *Object creation options*: centang **Add DROP TABLE / VIEW / PROCEDURE / FUNCTION / EVENT / TRIGGER statement**.
   - *Data creation options*: biarkan **Dump binary columns in hexadecimal notation** tercentang (bawaan), supaya foto dan klip galeri tidak rusak.
   - **Export** menghasilkan file `.sql.gz`.
3. Periksa filenya: ukurannya wajar (foto galeri membuatnya besar), dan tidak berukuran 0 KB.

**File database berisi data pribadi tamu**: data diri, kuesioner medis, tanda tangan, kontak, dan pesanan. Simpan hanya di komputer, serahkan langsung ke pemilik (flashdisk, atau folder Google Drive yang hanya dibagikan ke pemilik), dan jangan kirim lewat chat atau grup. Setelah pemilik memastikan impornya berhasil, developer sebaiknya menghapus salinannya. Zip kode boleh tetap disimpan sebagai pegangan.

### 2.3 Catat environment variables

hPanel developer → website Dragonet → **Environment variables**. Nilai di sini (kunci Midtrans dan PayPal, SMTP, dan lainnya) **hilang bersama website** bila website dihapus. Salin ke tempat yang aman, misalnya pengelola password atau file di komputer yang nanti dihapus. Jangan kirim lewat chat atau email. Yang dibutuhkan pemilik ada di tabel langkah 4.4.

## 3. Repo baru di akun GitHub pemilik (pemilik)

1. Ekstrak zip ke satu folder di komputer, mis. `Documents/dragonetdivers`.
2. GitHub Desktop → **File → Add local repository** → pilih folder itu → **Add repository**.
3. Tekan **Publish repository**. Nama `dragonetdivers`, centang **Keep this code private**, lalu **Publish**. Semua berkas, termasuk folder tersembunyi dan riwayatnya, masuk ke repo pemilik di branch `main`.
4. Di github.com, buka repo baru → **Settings → Actions → General**:
   - *Actions permissions*: **Allow all actions and reusable workflows** (bawaan).
   - *Workflow permissions*: centang **Allow GitHub Actions to create and approve pull requests**, supaya setiap perubahan tercatat sebagai PR. Tanpa centang ini, perubahan tetap tayang tetapi langsung digabung ke `main`.
5. **Settings → General → Default branch** harus `main`.

Jangan unggah lewat tombol **Add file → Upload files** di GitHub. Tombol itu hanya menerima 100 berkas sekali unggah (repo ini berisi sekitar 440 berkas), dan folder berawalan titik seperti `.github` sering tertinggal, sehingga deploy otomatis tidak ada.

Tab **Actions** langsung menjalankan **CI** (test dan build). Cek **deploy** hijau dengan peringatan "Deploy Hostinger dilewati" sampai token dipasang di langkah 4.6. Itu normal.

## 4. Database dan website baru di Hostinger pemilik (pemilik)

**Urutannya penting: impor database dulu, baru sambungkan website ke database.** Website yang tersambung ke database kosong langsung mengisi daftar harga, rekening transfer, dan pengaturan bawaan, yang lalu bertumpuk dengan data lama.

### 4.1 Database baru

hPanel pemilik → **Databases → MySQL Databases** → buat database dan user dengan password kuat. Catat nama database dan user lengkap dengan awalan akun (mis. `u123456789_dragonet`), password, dan hostname database.

### 4.2 Impor cadangan database

hPanel pemilik → **phpMyAdmin** untuk database baru → tab **Import** → pilih file `.sql.gz` dari developer → **Import**.

Bila file terlalu besar atau impor berhenti di tengah (biasanya karena klip video galeri yang besar), minta live chat Hostinger mengimpor file itu, atau pakai SSH (lampiran A).

### 4.3 Node.js Web App

hPanel pemilik → **Websites → tambah website → Node.js Web App** → sumber **GitHub** → izinkan Hostinger mengakses repo `dragonetdivers` di akun GitHub pemilik → branch **`main`**, direktori proyek **`.`**. Pengaturan build sama dengan [HOSTINGER-DEPLOY.md](./HOSTINGER-DEPLOY.md) bagian 2: Next.js, Node.js 22.x, `npm ci`, `npm run build`, `npm start`.

Selama domain asli masih terpasang di website lama, pakai **domain sementara** dari Hostinger. Domain sementara tidak dialihkan ke domain utama, jadi website dan `/admin` bisa diuji di sana.

### 4.4 Environment variables

Isi sebelum deploy pertama, dari catatan langkah 2.3. Cara paling mudah: buat file `.env` sementara di komputer, pakai **Impor .env** di hPanel, lalu hapus filenya.

| Variabel | Isi di website baru |
| --- | --- |
| `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` | Database baru dari langkah 4.1. Bila ditolak, lihat tabel kode galat di HOSTINGER-DEPLOY.md bagian 5. |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Email dan password operator pilihan pemilik (password minimal 10 karakter). Password lama dari developer tidak berlaku lagi. |
| `SESSION_SECRET` | Teks acak baru yang panjang (minimal 32 karakter). |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`, `ADMIN_OTP_EMAIL` | Kotak email pengirim (langkah 6.4). |
| `MIDTRANS_SERVER_KEY`, `MIDTRANS_PRODUCTION`, `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET`, `PAYPAL_MODE` | Sama dengan website lama, karena akun Midtrans dan PayPal tidak berubah. |
| `NEXT_PUBLIC_SITE_URL` | `https://dragonetdiversrajaampat.com`, atau hapus barisnya. **Jangan** isi domain sementara, karena pembayaran dan email memakai alamat ini. |
| `USD_IDR_RATE` dan `NEXT_PUBLIC_*` lainnya | Sama dengan website lama bila ada. |

Daftar lengkap ada di `.env.example`. Variabel yang belum punya nilai: hapus barisnya atau isi `-`.

### 4.5 Deploy dan periksa

1. Jalankan deploy di hPanel dan tunggu sampai build selesai.
2. Buka `https://<domain-website>/api/health`: `database.ok` harus `true`.
3. Masuk ke `/admin` dengan email dan password baru. Website masih tertutup untuk tamu, karena status "ditutup" dari langkah 2.2 ikut terbawa di database. Operator yang masuk tetap melihat semuanya.
4. Periksa paket, galeri, formulir selam, dan pesanan. Isinya harus sama dengan website lama saat ekspor.

Jangan uji pembayaran di domain sementara.

### 4.6 Token deploy otomatis

1. hPanel pemilik → ikon profil → **Profile → API** → buat token baru, mis. `github-dragonetdivers`. Salin tokennya, karena hanya tampil sekali.
2. GitHub repo pemilik → **Settings → Secrets and variables → Actions → New repository secret**: nama `HOSTINGER_API_TOKEN`, isi token tadi.
3. Tab **Actions → Deploy → Run workflow**. Hasilnya harus hijau dengan ringkasan "Deploy berhasil".

Mulai sekarang setiap perubahan yang masuk ke `main` dibangun otomatis di Hostinger pemilik.

## 5. Hapus dari akun developer dan serahkan domain (developer)

Kerjakan setelah ketiga cadangan di langkah 2 ada dan bisa dibuka, dan sebaiknya setelah website baru di langkah 4 jalan.

1. hPanel developer → ikon profil → **Profile → API**: hapus token yang dipakai repo ini (mis. `github-dragonetdivers`). Token itu bisa mengatur **seluruh akun Hostinger developer**, dan tetap berlaku walau repo dihapus.
2. hPanel developer → website Dragonet: lepaskan `dragonetdiversrajaampat.com` dan Parked Domain `dragonetdivers.com`, lalu hapus website itu. Hostinger biasanya menolak domain yang masih terpasang di website lain.
3. hPanel developer → **Databases**: hapus database Dragonet, karena isinya data pribadi tamu dan salinannya sudah ada di akun pemilik.
4. **Domain**: bila domain terdaftar di akun developer, pindahkan ke akun pemilik (tanyakan caranya ke live chat Hostinger bila menunya tidak ada di hPanel). Bila domain sudah di akun pemilik, cukup langkah 5.2.
5. GitHub: repo `yudventure/dragonetdivers` boleh diarsipkan (**Settings → Archive this repository**) atau dihapus, setelah zip di langkah 2.1 tersimpan dan bisa dibuka.

## 6. Pasang domain, buka website, lalu periksa (pemilik)

1. hPanel pemilik → website baru → ganti domain ke `dragonetdiversrajaampat.com`, lalu tambahkan `dragonetdivers.com` sebagai **Parked Domain**. Ikuti arahan DNS yang ditampilkan hPanel; bila domainnya ada di akun pemilik, Hostinger biasanya mengatur DNS sendiri. SSL dipasang otomatis dan bisa butuh beberapa menit. Jangan buat aturan di menu **Domain → Pengalihan** (lihat HOSTINGER-DEPLOY.md bagian 3).
2. GitHub repo pemilik → **Settings → Secrets and variables → Actions → Variables**: `HOSTINGER_DOMAIN` = `dragonetdiversrajaampat.com` (opsional, tetapi membantu bila nanti ada lebih dari satu website Node.js di akun pemilik).
3. **Buka website**: `https://dragonetdiversrajaampat.com/admin/developer` → matikan **Mode developer** → **Simpan**.
4. **Email**: bila kotak `halo@dragonetdiversrajaampat.com` ada di akun hosting developer, buat kotak yang sama di akun pemilik, ubah record MX, SPF, dan DKIM sesuai hPanel pemilik, lalu sesuaikan `SMTP_*` dan Redeploy.

Daftar periksa:

- [ ] `https://dragonetdiversrajaampat.com/api/health` menunjukkan `ok` dengan database tersambung.
- [ ] Beranda, halaman layanan, kursus, dan galeri tampil lengkap dengan foto.
- [ ] Di `/admin`, pesanan, formulir selam, dan buku kas lengkap sampai saat website lama ditutup.
- [ ] `/admin/pembayaran` → **Uji koneksi** Midtrans dan PayPal, lalu **Kirim email uji ke operator**.
- [ ] Satu pesanan uji dengan cara bayar tunai dari website, lalu dibatalkan di `/admin/pesanan`.
- [ ] Satu formulir selam uji, lalu di meja peninjauan diberi kedatangan **Uji coba** dan dipindahkan ke sampah. Bila memakai Google Sheets, barisnya harus masuk ke spreadsheet. Bila spreadsheet dan skripnya dibuat dengan akun Google developer, pasang ulang dengan akun Google pemilik di `/admin/formulir/pengaturan`.
- [ ] Dashboard Midtrans: *Notification URL* tetap `https://dragonetdiversrajaampat.com/api/payments/midtrans` (alamat yang benar juga tampil di `/admin/pembayaran`).
- [ ] Google Search Console: kode verifikasi ikut tersimpan di database, jadi properti tetap sah. Bila properti itu milik akun Google developer, developer menambahkan pemilik sebagai **Owner** (Settings → Users and permissions), atau pemilik mendaftar ulang lewat `/admin/google`.
- [ ] GitHub tab **Actions**: CI dan Deploy terakhir hijau.
- [ ] Developer menghapus salinan file database `.sql.gz` dan catatan environment variables setelah semua di atas beres.

## Setelah serah terima

- **Isi website sehari-hari** (paket dan harga, galeri, kontak, kursus dan layanan yang tampil, formulir selam, kalender, keuangan) diubah lewat `/admin`, tanpa GitHub dan tanpa deploy.
- **Perubahan kode**: push ke branch selain `main`. Test dan build berjalan otomatis, lalu kalau lulus, branch digabung ke `main` dan dibangun di Hostinger pemilik. Branch berawalan `wip/` tidak digabung. Rinciannya ada di [HOSTINGER-DEPLOY.md](./HOSTINGER-DEPLOY.md) bagian 1.
- **Keamanan dependensi** diperiksa dan diperbaiki otomatis setiap hari oleh workflow **Keamanan**. Bila cek ini merah, perlu developer.
- **Developer atau AI berikutnya**: baca [CLAUDE.md](./CLAUDE.md). Untuk Claude Code di web, pasang Claude GitHub App di akun GitHub pemilik untuk repo ini.
- **Kuota GitHub Actions**: pemakaian menit Actions untuk repo privat terlihat di **Settings → Billing and plans** akun pemilik.

## Lampiran A. Pindah database lewat SSH

Dipakai bila file ekspor terlalu besar untuk phpMyAdmin. Aktifkan **SSH Access** di hPanel (menu Advanced). Nilai dalam `<...>` diganti dengan data database masing-masing; password ditanyakan saat perintah berjalan.

Ekspor di server lama (developer, sebelum website lama dihapus):

```sh
mysqldump --single-transaction --hex-blob --add-drop-table --default-character-set=utf8mb4 \
  -h <host-lama> -u <user-lama> -p <database-lama> | gzip > dragonet.sql.gz
```

Unduh `dragonet.sql.gz` lewat File Manager atau SFTP, lalu hapus dari server lama (`rm dragonet.sql.gz`). Unggah ke server baru, lalu impor di server baru (pemilik):

```sh
gunzip < dragonet.sql.gz | mysql --default-character-set=utf8mb4 -h <host-baru> -u <user-baru> -p <database-baru>
rm dragonet.sql.gz
```
