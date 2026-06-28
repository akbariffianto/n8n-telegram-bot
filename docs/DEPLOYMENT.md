# DEPLOYMENT.md — Setup Render.com Step by Step

---

## Prasyarat (Kumpulkan Dulu Sebelum Mulai)

Sebelum deploy, pastikan semua ini sudah ada di tangan:

- [ ] Akun GitHub (untuk connect ke Render)
- [ ] Akun Render.com (daftar di render.com, gratis)
- [ ] Telegram Bot Token dari @BotFather
- [ ] Google Cloud project dengan:
  - [ ] Google Sheets API aktif
  - [ ] Google Drive API aktif
  - [ ] OAuth 2.0 Client ID + Client Secret
- [ ] Google AI Studio API key untuk Gemini
- [ ] Dokumen Google Sheets "catatan belanja" sudah dibuat dengan header

---

## Langkah 1 — Siapkan Repository GitHub

1. Buat repo baru di GitHub: `n8n-telegram-bot` (public atau private, bebas)
2. Clone ke lokal atau buat file langsung di GitHub UI
3. Upload file-file berikut:
   - `docker-compose.yml`
   - `.env.example`
   - `.gitignore`
   - Folder `docs/`
   - `AGENT.md`

**PENTING:** Jangan upload file `.env` ke GitHub. Hanya `.env.example`.

---

## Langkah 2 — Setup Google Sheets

1. Buka Google Sheets, buat dokumen baru
2. Beri nama: `catatan belanja`
3. Di Sheet1, buat header di row 1:

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| tanggal | toko | item | total | sumber | catatan |

4. Catat ID dokumen dari URL:
   `https://docs.google.com/spreadsheets/d/**ID_INI**/edit`
5. Simpan ID ini sebagai `GOOGLE_SHEETS_ID`

---

## Langkah 3 — Setup Google Cloud Console

1. Buka console.cloud.google.com
2. Buat project baru (atau pakai yang sudah ada)
3. Aktifkan API:
   - Cari "Google Sheets API" → Enable
   - Cari "Google Drive API" → Enable
4. Buat OAuth credentials:
   - Menu: APIs & Services → Credentials → Create Credentials → OAuth 2.0 Client IDs
   - Application type: Web application
   - Authorized redirect URIs: tambahkan `https://nama-service-anda.onrender.com/rest/oauth2-credential/callback`
     (URL ini baru diketahui setelah deploy Render, bisa diedit lagi nanti)
5. Download/catat Client ID dan Client Secret

---

## Langkah 4 — Setup Gemini API Key

1. Buka aistudio.google.com
2. Klik "Get API Key" → Create API key
3. Pilih project Google Cloud yang sama
4. Catat API key ini sebagai `GEMINI_API_KEY`

---

## Langkah 5 — Setup Telegram Bot

1. Buka Telegram, cari @BotFather
2. Ketik `/newbot`
3. Ikuti instruksi (beri nama dan username bot)
4. Catat token yang diberikan sebagai `TELEGRAM_BOT_TOKEN`
5. (Opsional) Set deskripsi bot via `/setdescription`

---

## Langkah 6 — Deploy ke Render.com

1. Login ke render.com dengan GitHub
2. Klik "New +" → "Web Service"
3. Connect GitHub repo `n8n-telegram-bot`
4. Konfigurasi service:
   - **Name:** `n8n-bot` (atau bebas)
   - **Region:** Singapore (paling dekat dari Indonesia)
   - **Branch:** `main`
   - **Runtime:** Docker
   - **Dockerfile path:** (kosong, auto-detect docker-compose)

   > Catatan: Render free tier menggunakan Docker dari docker-compose.yml secara otomatis.

5. Scroll ke bagian **Environment Variables**, tambahkan satu per satu:

```
WEBHOOK_URL              = https://nama-service-anda.onrender.com
N8N_SECURE_COOKIE        = false
N8N_ENCRYPTION_KEY       = (generate: buka terminal, ketik: openssl rand -hex 32)
N8N_BASIC_AUTH_USER      = admin
N8N_BASIC_AUTH_PASSWORD  = (buat password kuat)
TELEGRAM_BOT_TOKEN       = (dari BotFather)
TELEGRAM_WEBHOOK_SECRET  = (random string 32+ char)
GEMINI_API_KEY           = (dari AI Studio)
GOOGLE_CLIENT_ID         = (dari Google Cloud)
GOOGLE_CLIENT_SECRET     = (dari Google Cloud)
GOOGLE_SHEETS_ID         = (ID dokumen Sheets)
```

6. Klik "Create Web Service"
7. Tunggu proses build selesai (5-10 menit pertama kali)
8. Status berubah menjadi "Live" = deploy berhasil
9. Catat URL Render (contoh: `https://n8n-bot-abc123.onrender.com`)

---

## Langkah 7 — Pertama Kali Setup n8n

1. Buka URL Render di browser
2. Login dengan username/password yang sudah diset di env vars
3. Setup Owner account (email + password untuk n8n internal)
4. Masuk ke n8n dashboard

### Tambah Google Credential di n8n

1. Menu kiri → Credentials → Add Credential
2. Pilih "Google Sheets OAuth2 API"
3. Masukkan Client ID dan Client Secret
4. Klik "Connect my account" → login dengan Google account yang punya akses ke Sheets
5. Authorize akses

### Tambah Telegram Credential di n8n

1. Credentials → Add Credential → Telegram API
2. Masukkan `TELEGRAM_BOT_TOKEN`
3. Save

---

## Langkah 8 — Set Webhook Telegram

Setelah n8n di-setup dan workflow pertama sudah dibuat dengan Telegram Trigger:

1. Buka node Telegram Trigger di n8n
2. Copy "Webhook URL" yang tertera di node tersebut
3. Buka browser, akses URL ini (ganti {TOKEN} dan {WEBHOOK_URL}):

```
https://api.telegram.org/bot{TELEGRAM_BOT_TOKEN}/setWebhook?url={WEBHOOK_URL_DARI_N8N}
```

4. Response berhasil: `{"ok":true,"result":true,"description":"Webhook was set"}`

### Verifikasi Webhook
```
https://api.telegram.org/bot{TOKEN}/getWebhookInfo
```

---

## Langkah 9 — Bangun Workflows di n8n

Ikuti panduan di `docs/WORKFLOWS.md`. Urutan yang disarankan:

1. Buat Switch Node (router utama)
2. Bangun Help Flow dulu (paling sederhana, tidak ada AI)
3. Bangun Manual Text Flow
4. Bangun Image Flow
5. Bangun Report Flow

Test setiap flow setelah selesai sebelum lanjut ke berikutnya.

---

## Maintenance & Update

### Update Kode
Setiap `git push` ke branch `main` akan trigger auto-redeploy di Render.
Tidak perlu action manual.

### Backup Workflows n8n
Export workflow secara berkala:
- Buka workflow → titik tiga (...) → Download
- Simpan file JSON di tempat aman

### Monitor Logs
- Render dashboard → pilih service → tab "Logs"
- Useful untuk debug error yang tidak tampil di n8n UI

### Catatan Free Tier Render
- Service akan spin down setelah 15 menit tidak ada request
- First request setelah idle akan ada cold start ~30 detik
- Telegram webhook akan retry otomatis jika bot tidak merespons
- Untuk meminimalisir cold start, bisa gunakan layanan uptime monitoring
  gratis seperti UptimeRobot (ping service setiap 14 menit)

---

## Troubleshooting Umum

| Masalah | Kemungkinan Penyebab | Solusi |
|---|---|---|
| Bot tidak merespons sama sekali | Webhook belum di-set atau salah URL | Cek via getWebhookInfo, reset webhook |
| n8n tidak bisa diakses | Service Render down | Cek Render dashboard + logs |
| Google Sheets tidak bisa ditulis | OAuth belum di-authorize | Re-connect credential di n8n |
| Gemini return error | API key salah atau quota habis | Cek di Google AI Studio |
| n8n restart terus | docker-compose config salah | Cek Render logs untuk error detail |
| Cold start terlalu lama | Free tier spin down | Setup UptimeRobot untuk ping berkala |
