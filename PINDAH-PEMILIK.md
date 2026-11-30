# Serah terima ke pemilik: GitHub dan Hostinger milik pemilik

Permintaan pemilik (akhir November 2026): repo website pindah ke akun GitHub pemilik, website pindah ke akun Hostinger pemilik, dan deploy otomatis tetap berjalan seperti sekarang. Setelah serah terima, pemilik mengelola website sendiri.

Caranya:

- **Repo**: *transfer kepemilikan* di GitHub. Riwayat, PR, dan workflow ikut pindah, dan alamat lama `github.com/yudventure/dragonetdivers` dialihkan otomatis ke repo baru.
- **Website**: dibuat ulang di akun Hostinger pemilik dari repo itu, dengan **salinan database**. Paket, pesanan, formulir selam (beserta tanda tangan), foto dan klip galeri, buku kas, dan semua pengaturan admin tersimpan di database, bukan di repo.

Siapa mengerjakan apa:

- **Developer**: pemegang akun GitHub `yudventure` dan akun Hostinger tempat website berjalan sekarang.
- **Pemilik**: pemilik Dragonet Divers, dengan akun GitHub dan akun Hostinger sendiri.

Website lama tetap melayani tamu sampai domain dipindah di langkah 5. Tamu hanya melihat halaman perawatan sebentar saat perpindahan terakhir.

## Urutan singkat

| # | Langkah | Dikerjakan | Website untuk tamu |
| --- | --- | --- | --- |
| 1 | Persiapan akun | Pemilik | Website lama jalan |
| 2 | Amankan lalu transfer repo | Developer, pemilik menerima | Website lama jalan |
| 3 | Atur repo di akun pemilik | Pemilik | Website lama jalan |
| 4 | Siapkan website baru di domain sementara | Pemilik, data dari developer | Website lama jalan |
| 5 | Pindah data terakhir dan domain (sekitar 1 jam, pilih jam sepi) | Developer dan pemilik bersama | Ditutup sebentar, lalu website baru |
| 6 | Periksa lalu bersihkan | Pemilik, lalu developer | Website baru |

## 1. Persiapan (pemilik)

1. **Akun GitHub** (paket gratis cukup). Catat username-nya untuk langkah 2. Nyalakan verifikasi dua langkah (Settings → Password and authentication), karena siapa pun yang memegang akun ini bisa mengubah website.
2. **Akun Hostinger** dengan paket yang menyediakan **Node.js Web App** (website sekarang memakai paket Business). Bila ragu, tanyakan ke live chat Hostinger sebelum membeli.
3. **Domain**: `dragonetdiversrajaampat.com` (domain utama) dan `dragonetdivers.com` (Parked Domain sampai 2027-10-20). Menurut [HOSTINGER-DEPLOY.md](./HOSTINGER-DEPLOY.md) bagian 3, keduanya terdaftar di akun Hostinger yang terpisah dari akun hosting dan diarahkan lewat DNS. Pastikan pemilik bisa masuk ke akun domain itu.
4. **Email**: catat di mana kotak email `halo@dragonetdiversrajaampat.com` dibuat. Bila ada di akun hosting developer, siapkan kotak yang sama di akun pemilik (langkah 5.6).

## 2. Amankan lalu transfer repo (developer)

Sebelum transfer, hapus semua kunci milik developer dari repo. Yang paling penting adalah token API Hostinger, karena token itu bisa mengatur **seluruh akun Hostinger developer**, termasuk website lain di dalamnya.

1. github.com/yudventure/dragonetdivers → **Settings → Secrets and variables → Actions**:
   - tab **Secrets**: hapus `HOSTINGER_API_TOKEN` dan secret lain bila ada;
   - tab **Variables**: hapus `HOSTINGER_DOMAIN` dan `AUTO_MERGE` bila ada.
2. hPanel developer → ikon profil → **Profile → API**: hapus token yang dipakai repo ini (mis. `github-dragonetdivers`).
3. Repo → **Settings**: periksa **Collaborators**, **Deploy keys**, dan **Webhooks**. Hapus yang tidak perlu ikut pindah.
4. **Settings → General → Danger Zone → Transfer ownership**: isi username GitHub pemilik, ketik nama repo untuk konfirmasi, lalu **Transfer**.
5. Pemilik membuka email dari GitHub dan **menerima transfer** secepatnya, karena permintaan transfer punya batas waktu.

Setelah transfer, website lama tetap berjalan dengan versi terakhirnya, tetapi tidak dibangun ulang lagi karena akses Hostinger developer ke repo ikut hilang. **Jangan push perubahan kode** sampai website baru di langkah 4 jalan.

## 3. Atur repo di akun pemilik (pemilik)

1. **Settings → Actions → General**:
   - *Actions permissions*: **Allow all actions and reusable workflows** (bawaan).
   - *Workflow permissions*: centang **Allow GitHub Actions to create and approve pull requests**, supaya setiap perubahan tercatat sebagai PR. Tanpa centang ini, perubahan tetap tayang tetapi langsung digabung ke `main`.
2. **Settings → General → Default branch** = `main`.
3. Buka tab **Actions**. Bila GitHub menampilkan tombol untuk menyalakan workflow, tekan tombolnya.
4. **Settings → Collaborators**: periksa daftar akses dan hapus akun yang tidak lagi perlu ikut mengubah website.

Token Hostinger pemilik dipasang di langkah 4.8, setelah website baru ada.

## 4. Website baru di akun Hostinger pemilik

**Urutannya penting: impor database dulu, baru sambungkan website ke database.** Website yang tersambung ke database kosong langsung mengisi daftar harga, rekening transfer, dan pengaturan bawaan, yang lalu bertumpuk dengan data lama.

### 4.1 Database baru (pemilik)

hPanel pemilik → **Databases → MySQL Databases** → buat database dan user dengan password kuat. Catat nama database dan user lengkap dengan awalan akun (mis. `u123456789_dragonet`), password, dan hostname database.

### 4.2 Ekspor database lama (developer)

hPanel developer → **Databases → phpMyAdmin** untuk database website Dragonet → tab **Export** → **Custom**:

- Format **SQL**, semua tabel terpilih.
- *Output*: Compression **gzipped**.
- *Object creation options*: centang **Add DROP TABLE / VIEW / PROCEDURE / FUNCTION / EVENT / TRIGGER statement**, supaya impor mengganti isi tabel yang sudah ada.
- *Data creation options*: biarkan **Dump binary columns in hexadecimal notation** tercentang (bawaan), supaya foto dan klip galeri tidak rusak.
- **Export** menghasilkan file `.sql.gz`.

**File ini berisi data pribadi tamu**: data diri, kuesioner medis, tanda tangan, kontak, dan pesanan. Simpan hanya di komputer sendiri, serahkan langsung (flashdisk, atau folder Google Drive yang hanya dibagikan ke pemilik), jangan kirim lewat chat atau grup, dan hapus semua salinannya setelah impor berhasil.

### 4.3 Impor ke database baru (pemilik)

hPanel pemilik → **phpMyAdmin** untuk database baru → tab **Import** → pilih file `.sql.gz` → **Import**.

Bila file terlalu besar atau impor berhenti di tengah (biasanya karena klip video galeri yang besar), minta live chat Hostinger mengimpor file itu, atau pindahkan lewat SSH (lampiran A).

### 4.4 Node.js Web App (pemilik)

hPanel pemilik → **Websites → tambah website → Node.js Web App** → sumber **GitHub** → izinkan Hostinger mengakses repo `dragonetdivers` di akun GitHub pemilik → branch **`main`**, direktori proyek **`.`**. Pengaturan build sama dengan [HOSTINGER-DEPLOY.md](./HOSTINGER-DEPLOY.md) bagian 2: Next.js, Node.js 22.x, `npm ci`, `npm run build`, `npm start`.

Pakai **domain sementara** dari Hostinger dulu. Domain asli disambungkan di langkah 5.

### 4.5 Environment variables (developer dan pemilik bersama)

Isi sebelum deploy pertama. Nilai lama ada di hPanel developer → website Dragonet → **Environment variables**. Cara paling aman: berdua di depan satu layar dan menyalin nilainya langsung ke hPanel pemilik. Cara lain: buat file `.env` sementara di komputer, pakai **Impor .env** di hPanel pemilik, lalu hapus filenya. Jangan kirim nilai-nilai ini lewat chat atau email.

| Variabel | Isi di website baru |
| --- | --- |
| `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` | Database baru dari langkah 4.1. Bila ditolak, lihat tabel kode galat di HOSTINGER-DEPLOY.md bagian 5. |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Email dan password operator pilihan pemilik (password minimal 10 karakter). Password lama dari developer tidak berlaku lagi. |
| `SESSION_SECRET` | Teks acak baru yang panjang (minimal 32 karakter). |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`, `ADMIN_OTP_EMAIL` | Kotak email pengirim (lihat langkah 5.6). |
| `MIDTRANS_SERVER_KEY`, `MIDTRANS_PRODUCTION`, `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET`, `PAYPAL_MODE` | Sama dengan website lama, karena akun Midtrans dan PayPal tidak berubah. |
| `NEXT_PUBLIC_SITE_URL` | `https://dragonetdiversrajaampat.com`, atau hapus barisnya. **Jangan** isi domain sementara, karena pembayaran dan email memakai alamat ini. |
| `USD_IDR_RATE` dan `NEXT_PUBLIC_*` lainnya | Sama dengan website lama bila ada. |

Daftar lengkap ada di `.env.example`. Variabel yang belum punya nilai: hapus barisnya atau isi `-`.

### 4.6 Deploy dan periksa di domain sementara (pemilik)

1. Jalankan deploy di hPanel dan tunggu sampai build selesai.
2. Buka `https://<domain-sementara>/api/health`: `database.ok` harus `true`.
3. Masuk ke `https://<domain-sementara>/admin` dengan email dan password baru. Domain sementara tidak dialihkan ke domain utama, jadi admin bisa dicoba di sini.
4. Periksa paket, galeri, formulir selam, dan pesanan. Isinya harus sama dengan website lama saat ekspor.

Data yang dibuat di website baru sebelum langkah 5 akan **tertimpa** impor terakhir. Jangan pakai website baru untuk pesanan sungguhan dulu, dan jangan uji pembayaran di domain sementara.

### 4.7 Website lama tetap jalan

Sampai langkah 5, tamu masih memesan dan mengisi formulir di website lama. Data itu ikut terbawa lewat ekspor terakhir.

### 4.8 Token deploy otomatis (pemilik)

1. hPanel pemilik → ikon profil → **Profile → API** → buat token baru, mis. `github-dragonetdivers`. Salin tokennya, karena hanya tampil sekali.
2. GitHub repo pemilik → **Settings → Secrets and variables → Actions → New repository secret**: nama `HOSTINGER_API_TOKEN`, isi token tadi.
3. Tab **Actions → Deploy → Run workflow**. Hasilnya harus hijau dengan ringkasan "Deploy berhasil".

Mulai sekarang setiap perubahan yang masuk ke `main` dibangun otomatis di Hostinger pemilik.

## 5. Pindah data terakhir dan domain (developer dan pemilik bersama)

Pilih jam sepi. Pesanan dan formulir yang masuk ke website lama setelah ekspor pertama belum ada di website baru, jadi data dipindah sekali lagi tepat sebelum domain pindah.

1. **Tutup website lama**: `/admin/developer` di website lama → nyalakan **Mode developer**, centang **Tutup seluruh website**, lalu **Simpan**. Tamu melihat halaman perawatan, dan pesanan serta formulir baru berhenti masuk.
2. **Ekspor terakhir** (developer): ulangi langkah 4.2.
3. **Impor terakhir** (pemilik): ulangi langkah 4.3. Karena ada DROP TABLE, isi database baru diganti seluruhnya dengan data terbaru.
4. **Buka website baru**: masuk `/admin` di domain sementara → `/admin/developer` → matikan **Mode developer** lalu **Simpan**. Status "ditutup" ikut terbawa dari database lama, jadi harus dibuka di sini. Lalu tekan **Redeploy** di hPanel pemilik supaya website membaca data baru dari awal.
5. **Domain**:
   1. Developer: hPanel developer → website Dragonet → lepaskan `dragonetdiversrajaampat.com` dan Parked Domain `dragonetdivers.com` (ganti ke domain sementara, atau hapus website lama setelah ekspor terakhir aman tersimpan). Hostinger biasanya menolak domain yang masih terpasang di website lain.
   2. Pemilik: hPanel pemilik → website baru → ganti domain ke `dragonetdiversrajaampat.com`, lalu tambahkan `dragonetdivers.com` sebagai **Parked Domain**. Ikuti arahan DNS yang ditampilkan hPanel. Bila domainnya ada di akun pemilik, Hostinger biasanya mengatur DNS sendiri. SSL dipasang otomatis dan bisa butuh beberapa menit.
   3. Jangan buat aturan di menu **Domain → Pengalihan** (lihat HOSTINGER-DEPLOY.md bagian 3).
6. **Email**: bila kotak `halo@dragonetdiversrajaampat.com` ada di akun hosting developer, buat kotak yang sama di akun pemilik, pindahkan isinya bila perlu, ubah record MX, SPF, dan DKIM sesuai hPanel pemilik, lalu sesuaikan `SMTP_*` dan Redeploy.
7. GitHub repo pemilik → **Settings → Secrets and variables → Actions → Variables**: `HOSTINGER_DOMAIN` = `dragonetdiversrajaampat.com` (opsional, tetapi membantu bila nanti ada lebih dari satu website Node.js di akun pemilik).
8. Buka `https://dragonetdiversrajaampat.com/api/health`: harus `ok` dengan database tersambung.

## 6. Periksa lalu bersihkan

Pemilik:

- [ ] Beranda, halaman layanan, kursus, dan galeri tampil lengkap dengan foto.
- [ ] `/admin` bisa dimasuki; pesanan, formulir selam, dan buku kas lengkap sampai saat website lama ditutup.
- [ ] `/admin/pembayaran` → **Uji koneksi** Midtrans dan PayPal, lalu **Kirim email uji ke operator**.
- [ ] Satu pesanan uji dengan cara bayar tunai dari website, lalu dibatalkan di `/admin/pesanan`.
- [ ] Satu formulir selam uji, lalu di meja peninjauan diberi kedatangan **Uji coba** dan dipindahkan ke sampah. Bila memakai Google Sheets, barisnya harus masuk ke spreadsheet. Bila spreadsheet dan skripnya dibuat dengan akun Google developer, pasang ulang dengan akun Google pemilik di `/admin/formulir/pengaturan`.
- [ ] Dashboard Midtrans: *Notification URL* tetap `https://dragonetdiversrajaampat.com/api/payments/midtrans` (alamat yang benar juga tampil di `/admin/pembayaran`).
- [ ] Google Search Console: kode verifikasi ikut tersimpan di database, jadi properti tetap sah. Bila properti itu milik akun Google developer, developer menambahkan pemilik sebagai **Owner** (Settings → Users and permissions), atau pemilik mendaftar ulang lewat `/admin/google`.
- [ ] GitHub tab **Actions**: CI dan Deploy terakhir hijau.

Developer, setelah website baru berjalan lancar satu sampai dua minggu:

- [ ] Hapus website lama **dan database lama** dari hPanel developer, karena database itu berisi data pribadi tamu.
- [ ] Hapus semua salinan file ekspor `.sql.gz`.
- [ ] Pastikan token API Hostinger untuk repo ini sudah terhapus (langkah 2.2).

## Setelah serah terima

- **Isi website sehari-hari** (paket dan harga, galeri, kontak, kursus dan layanan yang tampil, formulir selam, kalender, keuangan) diubah lewat `/admin`, tanpa GitHub dan tanpa deploy.
- **Perubahan kode**: push ke branch selain `main`. Test dan build berjalan otomatis, lalu kalau lulus, branch digabung ke `main` dan dibangun di Hostinger pemilik. Branch berawalan `wip/` tidak digabung. Rinciannya ada di [HOSTINGER-DEPLOY.md](./HOSTINGER-DEPLOY.md) bagian 1.
- **Keamanan dependensi** diperiksa dan diperbaiki otomatis setiap hari oleh workflow **Keamanan**. Bila cek ini merah, perlu developer.
- **Developer atau AI berikutnya**: baca [CLAUDE.md](./CLAUDE.md). Untuk Claude Code di web, pasang Claude GitHub App di akun GitHub pemilik untuk repo ini.
- **Kuota GitHub Actions**: pemakaian menit Actions untuk repo privat terlihat di **Settings → Billing and plans** akun pemilik.

## Lampiran A. Pindah database lewat SSH

Dipakai bila file ekspor terlalu besar untuk phpMyAdmin. Aktifkan **SSH Access** di hPanel (menu Advanced) di kedua akun. Nilai dalam `<...>` diganti dengan data database masing-masing; password ditanyakan saat perintah berjalan.

Di server lama (developer):

```sh
mysqldump --single-transaction --hex-blob --add-drop-table --default-character-set=utf8mb4 \
  -h <host-lama> -u <user-lama> -p <database-lama> | gzip > dragonet.sql.gz
```

Unduh `dragonet.sql.gz` lewat File Manager atau SFTP, lalu hapus dari server lama (`rm dragonet.sql.gz`). Unggah ke server baru, lalu di server baru (pemilik):

```sh
gunzip < dragonet.sql.gz | mysql --default-character-set=utf8mb4 -h <host-baru> -u <user-baru> -p <database-baru>
rm dragonet.sql.gz
```
