# Website Undangan Pernikahan — Hitam & Gold

Template website undangan digital satu halaman. Semua fitur berjalan di browser:
- Countdown menuju acara
- Tombol lokasi Google Maps
- RSVP melalui WhatsApp
- Amplop digital / salin nomor rekening
- Tombol musik (musik mulai setelah pengunjung menekan "Buka Undangan", mengikuti aturan autoplay browser)
- Galeri foto dengan tampilan pembesar

## 1. Edit data undangan
Buka `index.html` dengan Notepad atau editor kode. Cari bagian `const CONFIG = {` di dekat bagian paling bawah, lalu ubah:
- `groom`, `bride`, `groomShort`, `brideShort`
- `eventDate` (format ISO, contoh `2027-06-20T08:00:00+07:00`)
- tanggal, jam, dan alamat akad/resepsi
- `mapsUrl` dengan link Google Maps lokasi acara
- `whatsapp` dengan nomor WhatsApp tujuan, format 62xxxxxxxxxx
- `bank`, `account`, `accountOwner`
- `musicUrl` dengan URL MP3. Untuk file lokal, taruh MP3 di folder `assets`, lalu isi `assets/musik.mp3`.

Foto contoh menggunakan URL gambar online. Ganti URL `src` pada tag `<img>` dengan URL foto milik Anda. Untuk foto lokal, buat folder `assets` dan gunakan misalnya `assets/foto-pria.jpg`.

## 2. Upload ke GitHub
1. Login di https://github.com/
2. Klik `New repository`.
3. Isi nama repository, misalnya `undangan-pernikahan`, pilih `Public`, lalu `Create repository`.
4. Klik `Add file` > `Upload files`.
5. Upload `index.html` (dan folder `assets` jika Anda menambahkan foto/musik lokal).
6. Klik `Commit changes`.

## 3. Aktifkan GitHub Pages
1. Di repository, buka `Settings` > `Pages`.
2. Pada `Build and deployment`, pilih `Deploy from a branch`.
3. Pilih branch `main` dan folder `/(root)`, lalu klik `Save`.
4. Tunggu beberapa menit. Alamat website biasanya:
   `https://USERNAME.github.io/undangan-pernikahan/`
   Ganti `USERNAME` dengan username GitHub Anda.

## 4. Membuat link nama tamu
Anda bisa menambahkan nama tamu lewat parameter `to`:
`https://USERNAME.github.io/undangan-pernikahan/?to=Bapak%20Andi`
Untuk nama yang mengandung spasi, gunakan `%20`.

## Catatan
- GitHub Pages cocok untuk website statis seperti template ini.
- RSVP dikirim langsung ke WhatsApp, tidak disimpan sebagai database.
- Jangan unggah data rekening atau nomor pribadi jika repository Anda tidak ingin dilihat publik. File website pada repository Public dapat dibaca siapa pun.
- Musik tidak bisa dipaksa autoplay sebelum interaksi pengguna; tombol `Buka Undangan` memulai musik setelah diklik.
- Pastikan Anda memiliki izin untuk menggunakan foto dan musik yang dipasang.
