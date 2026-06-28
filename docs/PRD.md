# PRD.md — Product Requirements Document

## Ringkasan Produk

Bot Telegram pencatat pengeluaran otomatis yang memungkinkan user mencatat
transaksi keuangan harian dengan cara yang natural, baik via foto struk maupun
teks biasa. Semua data disimpan ke Google Sheets.

---

## Pengguna Target

Individu yang ingin mencatat pengeluaran harian tanpa ribet buka aplikasi khusus.
Cukup chat di Telegram yang sudah terbuka setiap hari.

---

## Fitur Utama

### F1 — Pencatatan via Foto Struk
- User mengirim foto struk ke bot
- AI (Gemini) membaca dan mengekstrak: nama toko, item, total bayar
- Data disimpan otomatis ke Google Sheets
- Bot membalas konfirmasi dengan ringkasan data yang dicatat
- Jika struk tidak terbaca: bot mengirim pesan error yang actionable

### F2 — Input Manual via Teks
- User mengetik pengeluaran dalam bahasa sehari-hari
- Contoh: "beli telur 1 kg di warung Arif 30rb"
- AI mengekstrak: toko, item, total
- Data disimpan ke Google Sheets
- Bot membalas konfirmasi
- Jika teks tidak relevan: bot meminta user untuk input ulang dengan contoh format

### F3 — Laporan Pengeluaran
- User mengetik "laporan" diikuti rentang waktu
- Contoh: "laporan hari ini", "laporan 1 minggu terakhir", "laporan bulan ini"
- Bot membalas dengan ringkasan: total pengeluaran, jumlah transaksi, detail per transaksi
- Data diambil langsung dari Google Sheets

### F4 — Menu Bantuan
- User mengetik "help"
- Bot membalas dengan panduan lengkap cara penggunaan
- Tidak melibatkan AI, respons hardcoded untuk kecepatan

---

## Spesifikasi Teknis

| Komponen | Teknologi | Keterangan |
|---|---|---|
| Orchestration | n8n | Node-based workflow, self-hosted |
| Hosting | Render.com | Free tier, Docker, auto-deploy dari GitHub |
| Frontend | Telegram Bot API | Webhook mode |
| AI | Google Gemini 2.5 Flash | Temperature 0.1, untuk structured extraction |
| Database | Google Sheets | Simple, shareable, no backend needed |
| Auth | Google OAuth 2.0 | Untuk akses Sheets dan Drive |

---

## Non-Functional Requirements

- Bot harus bisa diakses 24/7 (Render free tier + webhook retry)
- Respons konfirmasi dikirim dalam waktu < 10 detik untuk kondisi normal
- Tidak ada data credential yang di-hardcode di repository
- Semua error dari AI/external API harus di-handle dengan pesan yang user-friendly
- Format tanggal konsisten: YYYY-MM-DD (ISO 8601) di semua data tersimpan
- Timezone: WIB (Asia/Jakarta)

---

## Out of Scope (Tidak Dibangun di Versi Ini)

- Multi-user support (bot ini untuk personal use)
- Kategori pengeluaran (makanan, transport, dll)
- Budget tracking / alert ketika melebihi budget
- Export ke PDF atau format lain
- Web dashboard untuk melihat data
- Deduplikasi otomatis jika bot double-trigger
- Edit atau hapus data yang sudah dicatat

---

## Acceptance Criteria

| Scenario | Expected Result |
|---|---|
| User kirim foto struk yang jelas | Data tercatat di Sheets, bot balas konfirmasi dalam < 10 detik |
| User kirim foto buram/bukan struk | Bot balas pesan error yang helpful, tidak crash |
| User ketik "beli aqua Rp5000 di alfamart" | Data tercatat: toko=alfamart, item=aqua, total=5000 |
| User ketik "halo apa kabar" | Bot balas bahwa input tidak dikenali sebagai data pengeluaran |
| User ketik "laporan hari ini" | Bot balas ringkasan transaksi hari ini dari Sheets |
| User ketik "laporan bulan ini" tanpa data | Bot balas "tidak ada transaksi" |
| User ketik "help" | Bot balas panduan penggunaan |
