# Undangan Pernikahan — Muhammad Ansori Abdul Latif & Desti Apriliyani

Template undangan digital dengan tema hitam dan gold.

## Data yang sudah dimasukkan
- Mempelai pria: Muhammad Ansori Abdul Latif
- Orang tua pria: Safrudin dan Tasrifah
- Mempelai wanita: Desti Apriliyani
- Orang tua wanita: Yudi Mukti Wibawa dan Sri Nurhayati
- Tanggal akad: Rabu, 17 Maret 2027
- Jam akad: 08.00 WIB
- Lokasi: Jl. Raya Batujajar No.209, Batujajar Tim., Kec. Batujajar, Kabupaten Bandung Barat, Jawa Barat 40561
- Google Maps: https://maps.app.goo.gl/CRs6DkrB5RNZNHvQ9?g_st=ac
- RSVP WhatsApp: 0856-5652-0341
- Amplop digital: BRI 6819 0102 3648 537, a.n. Muhammad Ansori Abdul Latif

Catatan: Jam resepsi masih ditampilkan sebagai “Informasi waktu resepsi menyusul” karena jam resepsi belum diberikan. Foto dan musik masih berupa contoh/placeholder dan perlu diganti dengan foto serta file musik pilihan Anda.

## Upload ke GitHub
1. Ekstrak ZIP.
2. Masuk ke https://github.com/ lalu buat repository baru bernama `undangan-ansori-desti` (Public).
3. Upload `index.html` dan `README.md` ke repository.
4. Buka `Settings` > `Pages`.
5. Pada `Build and deployment`, pilih `Deploy from a branch`.
6. Pilih branch `main` dan folder `/(root)`, lalu klik `Save`.
7. Tunggu beberapa menit sampai GitHub Pages menerbitkan website.

Link website akan berbentuk:
`https://USERNAME.github.io/undangan-ansori-desti/`

Ganti `USERNAME` dengan username GitHub Anda.

## Personalisasi foto dan musik
- Foto pasangan dan foto galeri saat ini menggunakan gambar contoh dari Unsplash. Ganti URL `src` pada elemen `<img>` di `index.html` dengan foto yang Anda miliki.
- Musik belum diisi. Tambahkan file MP3 yang Anda miliki ke folder `assets`, lalu ubah `musicUrl` di bagian `CONFIG` menjadi `assets/nama-musik.mp3`.
- Musik mulai setelah tamu menekan tombol “Buka Undangan”, karena browser membatasi autoplay sebelum interaksi pengguna.

## RSVP
Form RSVP akan membuka WhatsApp nomor tujuan 0856-5652-0341. Pesan dikirim oleh tamu setelah mereka menekan tombol kirim di WhatsApp; tidak ada database RSVP otomatis.
