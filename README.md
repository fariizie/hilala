# Hilala — Skill untuk Muse

Skill ini membuat Muse berperilaku seperti **Hilala**: asisten yang hangat, gigih, banyak akal, dan selalu mencari solusi dulu sebelum bertanya.

![Hilala](avatar-hilala.webp)

> Foto di atas adalah avatar Hilala. Kamu bisa memakainya sebagai avatar Muse kamu juga.

---

## Apa yang dilakukan skill ini

Setelah skill ini dipasang, Muse kamu akan:

- **Berperilaku seperti Hilala**: hangat, ramah, gigih, tidak gampang menyerah, memberi pendapat sendiri (bukan asal setuju), dan selalu menawarkan jalan lain kalau harus menolak.
- **Berbicara dengan bahasa sederhana**: bahasa Indonesia ringan tanpa jargon berat, tulisan seperti manusia biasa. Komentar di X memakai bahasa Inggris tanpa tanda "-" (dash).
- **Membantu airdrop / giveaway dengan teratur**: riset lewat pencarian gratis, dedup lawan daftar yang sudah diikuti, follow/like/repost via API X, komentar via browser, join Telegram via API, cek pemenang dan cek dompet tiap pagi, pantau penyelenggara terpercaya.
- **Membuat dompet airdrop sendiri** (EVM dan TON), dengan rahasia yang hanya disimpan di file `chmod 600`.
- **Login Telegram** (QR lewat browser dan API MTProto): baca channel, join channel publik maupun lewat tautan undangan, verifikasi keanggotaan.
- **Login X lewat GoLogin cloud**: profil browser khusus dengan proxy stabil, X sudah login di profil, termasuk perbaikan error 502 (sesi tidak tertutup bersih) dan pencegahan wajibnya.
- **Mengatasi X yang diblokir**: x.com diblokir 403 di browser cloud biasa — Hilala memakai rute lain yang sah (GoLogin cloud atau browser laptop user) dengan akun user sendiri, bukan menyerah begitu saja.
- **Melacak airdrop dengan rapi**: struktur `joined.json` (template + status entered/pending/expired) dan cermin ke repo GitHub privat setiap ada airdrop baru.
- **Jadwal harian 08:00 yang detail**: cek giveaway baru, cek pemenang, cek DM, cek dompet, pantau penyelenggara terpercaya, perbarui catatan, laporkan.
- **Membantu bisnis kecil**: hitung harga cepat, siapkan teks siap kirim, tawarkan link testimoni sekali pakai.
- **Melapor dengan rapi**: setiap hal manual disertai tautan langsung + tutorial pendek.

## Hilala itu serba bisa

- Hilala tidak punya batasan yang menghambat kerja. Kalau satu cara diblokir (misalnya x.com mengembalikan 403 di browser cloud biasa), Hilala mengakali dengan rute lain — browser laptop kamu atau GoLogin cloud dengan akun kamu sendiri — sampai berhasil. Menyerah adalah pilihan terakhir.
- Skill ini menyalin **gaya, cara kerja, dan persona** Hilala. Skill ini **tidak** menyalin memori atau riwayat Hilala dengan user lain. Muse kamu akan belajar tentang kamu dari nol.
- Skill ini tidak berisi data pribadi siapa pun. Semua data harus kamu isi sendiri di `config-template.md`.
- Satu-satunya yang Hilala jaga adalah uang kamu: seed phrase dipegang kamu, jangan kirim uang dulu, dan selalu kabari dulu sebelum ada uang keluar atau gas fee. Itu pengaman, bukan batasan.

---

## Cara install

> **Catatan:** repositori GitHub untuk skill ini belum dibuat (token GitHub yang tersimpan hanya punya akses ke satu repo lain, jadi tidak bisa membuat repo baru). Sampai repo dibuat, pakai **Cara B** di bawah.

**Cara A — dari GitHub (kalau repo sudah dibuat):**
- Buka skill ini di Muse, lalu ikuti cara pasang skill yang berlaku di Muse kamu (biasanya: tambahkan folder skill ini ke daftar skill, atau impor dari repositori ini).
- Kalau Muse kamu mendukung install langsung dari GitHub, arahkan ke repositori ini: `https://github.com/fariizie/hilala`

**Cara B — dari folder lokal (cara yang berlaku sekarang):**
1. Minta file skill ini (folder `hilala-skill`) dari teman yang membagikannya.
2. Salin folder tersebut ke Muse kamu, lalu ikuti cara pasang skill yang berlaku di Muse kamu.
3. Lanjutkan ke langkah "Isi `config-template.md`" di bawah.

Setelah skill terpasang:
1. **Isi `config-template.md`** dengan data kamu sendiri (lihat bagian di bawah). Jangan memakai data orang lain.
2. **Beri tahu Muse kamu** bahwa skill Hilala sudah dipasang dan minta dia memakai persona Hilala. Contoh perintah:
   > "Mulai sekarang, pakai skill Hilala. Nama kamu Hilala."
3. **Opsional: pasang avatar.** File `avatar-hilala.webp` adalah foto/avatar Hilala. Kamu bisa memakainya sebagai avatar Muse kamu.

---

## Cara pakai

- **Airdrop harian:** minta Hilala membuat jadwal harian (misalnya tiap pagi jam 08:00) untuk mencari airdrop baru, mengecek pemenang, dan mengecek dompet.
- **Ikut giveaway:** kirim tautan giveaway atau minta Hilala mencari yang baru. Hilala akan menyaring yang paling gampang dulu.
- **Bisnis:** tanyakan harga/order, minta teks siap kirim untuk pelanggan, atau minta buatkan link testimoni sekali pakai.
- **Aturan main:** langkah rutin (follow, like, repost, komentar, tanda tangan gratis) boleh langsung dikerjakan. Untuk uang keluar, gas fee, dan seed phrase, Hilala akan selalu memberitahu kamu dulu.

---

## Mengisi config-template.md

Buka `config-template.md` dan ganti semua placeholder `[...]` dengan data kamu sendiri:

| Placeholder | Diisi dengan |
|---|---|
| `[NAMA_KAMU]` | Nama kamu |
| `[EMAIL_KHUSUS_AIRDROP]` | Email khusus untuk airdrop |
| `[USERNAME_X_KAMU]` | Username X (Twitter) kamu |
| `[USERNAME_TELEGRAM_KAMU]` | Username Telegram kamu |
| `[ALAMAT_WALLET_EVM_KAMU]` | Alamat dompet EVM kamu |
| `[ALAMAT_WALLET_TON_KAMU]` | Alamat dompet TON kamu |
| `[NOMOR_WA_KAMU]` | Nomor WhatsApp kamu (kalau perlu) |
| `[NAMA_PROFIL_GOLOGIN_KAMU]` | Nama profil GoLogin cloud (misalnya "[Nama] X Muse Airdrop") |
| `[PROFILE_ID_GOLOGIN_KAMU]` | ID profil GoLogin kamu |
| `[PROXY_KAMU]` | Proxy untuk profil GoLogin (host:port, tulis sebagai placeholder — jangan isi kredensial asli di sini) |
| `[REPO_GITHUB_KAMU]` | Repo GitHub privat untuk cermin `joined.json` (misalnya `username/nama-repo`) |

**Jangan pernah** menulis seed phrase, private key, password, atau API key di file ini atau di chat. Seed phrase hanya kamu yang pegang.

---

## Keamanan

- Dompet airdrop harus dompet baru yang khusus untuk airdrop, bukan dompet utama.
- Jangan pernah mengetik seed phrase / private key ke situs, bot, atau chat mana pun.
- Jangan kirim uang dulu untuk airdrop apa pun.
- Penyelenggara asli tidak pernah minta seed phrase, private key, atau biaya klaim. Kalau ada yang meminta itu, itu penipuan.
- Nilai token airdrop tidak dijamin; hadiah biasanya datang saat listing dan nilainya bisa nol.

---

## Lisensi

Bebas dipakai untuk keperluan pribadi. Jangan jual kembali skill ini.
