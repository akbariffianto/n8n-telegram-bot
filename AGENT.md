# AGENT.md — Bot Catatan Keuangan Telegram

## Ringkasan Proyek

Bot Telegram pencatat pengeluaran otomatis. User bisa kirim foto struk atau teks manual,
data tersimpan ke Google Sheets. Seluruh logika dijalankan oleh n8n yang di-host di Render.com
via Docker.

**Stack:**
- Orchestration : n8n (self-hosted, Docker)
- Hosting       : Render.com (free tier)
- Frontend      : Telegram Bot API
- AI            : Google Gemini API (gemini-2.5-flash, temperature 0.1)
- Database      : Google Sheets
- Auth          : Google OAuth 2.0

---

## Arsitektur Sistem

```
User (Telegram)
      │
      ▼
Telegram Webhook (POST ke n8n)
      │
      ▼
[Switch Node] ─── message_type == photo ──────► IMAGE FLOW
      │
      ├─── text starts with "laporan" ─────────► REPORT FLOW
      │
      ├─── text starts with "help" ────────────► HELP FLOW
      │
      └─── text (else) ────────────────────────► MANUAL TEXT FLOW

Semua flow berakhir di:
  Google Sheets (append/read) → Telegram Send Message (konfirmasi)
```

---

## Alur Detail Tiap Flow

### 1. Image Flow (Foto Struk)
```
Telegram Trigger
  → Code Node: ambil photo ID index terakhir (resolusi tertinggi)
  → HTTP Request: GET https://api.telegram.org/bot{TOKEN}/getFile?file_id={ID}
  → HTTP Request: GET https://api.telegram.org/file/bot{TOKEN}/{file_path}
  → Code Node: convert binary response → base64 string
  → HTTP Request: POST Gemini API (model: gemini-2.5-flash)
      body: { contents: [{ parts: [{ inline_data: {mime_type, data: base64} }, { text: PROMPT_STRUK }] }] }
  → If Node: cek apakah Gemini return JSON valid (bukan error)
      TRUE  → Code Node: parse JSON → Google Sheets Append Row → Telegram "berhasil dicatat"
      FALSE → Telegram "maaf struk tidak terbaca, coba foto lebih jelas"
```

### 2. Manual Text Flow
```
Telegram Trigger (type: text, bukan laporan/help)
  → AI Agent Node (system prompt: PROMPT_MANUAL)
  → If Node: cek apakah output punya field toko + total (bukan error)
      TRUE  → Code Node: format tanggal → Google Sheets Append Row → Telegram konfirmasi
      FALSE → Telegram "format tidak dikenali, contoh: makan siang di warteg Rp15.000"
```

### 3. Report Flow
```
Telegram Trigger (text starts with "laporan")
  → AI Agent Node: parse rentang waktu dari teks user
      output JSON: { dari: "YYYY-MM-DD", sampai: "YYYY-MM-DD" }
  → Google Sheets Read (filter by date range)
  → AI Agent Node (system prompt: PROMPT_LAPORAN)
      input: data rows dari Sheets
      output: teks laporan yang rapi
  → Telegram Send Message (laporan)
```

### 4. Help Flow
```
Telegram Trigger (text starts with "help")
  → Telegram Send Message (hardcoded HELP_TEXT, lihat docs/PROMPTS.md)
```

---

## Schema Google Sheets

**Nama dokumen:** `catatan belanja`
**Sheet aktif:** `Sheet1`

| Kolom | Header    | Tipe Data      | Contoh             | Catatan                     |
|-------|-----------|----------------|--------------------|-----------------------------|
| A     | tanggal   | string YYYY-MM-DD | 2025-06-21      | Wajib format ISO             |
| B     | toko      | string         | Warung Arif        | Nama toko/tempat beli        |
| C     | item      | string         | Telur ayam 1 kg    | Nama barang/jasa             |
| D     | total     | number         | 30000              | Angka saja, tanpa Rp/titik   |
| E     | sumber    | string (enum)  | manual / struk     | Asal input                   |
| F     | catatan   | string         | promo diskon 10%   | Opsional, dari Gemini        |

**Row 1 adalah header. Data mulai dari row 2.**

---

## Environment Variables

Semua disimpan di Render dashboard → Environment. Tidak ada yang di-hardcode.

| Variable                | Keterangan                                      |
|-------------------------|-------------------------------------------------|
| WEBHOOK_URL             | URL Render service (dapat setelah deploy)        |
| N8N_SECURE_COOKIE       | Set `false` (Render handle HTTPS-nya)            |
| N8N_ENCRYPTION_KEY      | Random 32 char, generate: `openssl rand -hex 32`|
| N8N_BASIC_AUTH_USER     | Username login UI n8n                           |
| N8N_BASIC_AUTH_PASSWORD | Password login UI n8n (gunakan yang kuat)        |
| TELEGRAM_BOT_TOKEN      | Dari @BotFather                                 |
| TELEGRAM_WEBHOOK_SECRET | Random string min 32 char untuk validasi hook   |
| GEMINI_API_KEY          | Dari Google AI Studio                           |
| GOOGLE_CLIENT_ID        | Dari Google Cloud Console (OAuth)               |
| GOOGLE_CLIENT_SECRET    | Dari Google Cloud Console (OAuth)               |
| GOOGLE_SHEETS_ID        | ID dari URL Google Sheets dokumen               |

Di dalam n8n workflow, akses via: `{{ $env.VARIABLE_NAME }}`

---

## Aturan Wajib (Jangan Sampai Terlewat)

1. **n8n Attribution** — Setiap node "Telegram → Send Message":
   Additional Fields → set "Append n8n Attribution" = `false`

2. **Format Tanggal** — Selalu gunakan:
   ```javascript
   $now.format('YYYY-MM-DD')
   // atau dari input:
   DateTime.fromISO(inputDate).toFormat('yyyy-MM-dd')
   ```

3. **Gemini Config** — Model: `gemini-2.5-flash`, temperature: `0.1`

4. **Foto Telegram** — Array `photo[]` dari Telegram diurutkan resolusi naik.
   Ambil index TERAKHIR untuk resolusi tertinggi:
   ```javascript
   const photos = $json.message.photo;
   const bestPhoto = photos[photos.length - 1];
   ```

5. **Error Handling** — Setiap node AI/HTTP wajib ada If node downstream.
   Jangan biarkan raw error sampai ke user.

6. **Webhook Setup** — Setelah deploy Render, set webhook Telegram sekali:
   ```
   GET https://api.telegram.org/bot{TOKEN}/setWebhook
     ?url={RENDER_URL}/webhook/{WEBHOOK_PATH}
     &secret_token={TELEGRAM_WEBHOOK_SECRET}
   ```

---

## Struktur File Proyek

```
n8n-telegram-bot/
├── AGENT.md                  ← Konteks utama (file ini)
├── docker-compose.yml        ← Deploy config untuk Render
├── .env.example              ← Template env vars
├── .gitignore
├── docs/
│   ├── PRD.md                ← Product requirements
│   ├── WORKFLOWS.md          ← Detail n8n workflow per flow
│   ├── PROMPTS.md            ← Semua AI system prompts
│   ├── GOOGLE_SHEETS.md      ← Setup & schema Sheets
│   └── DEPLOYMENT.md         ← Step-by-step Render setup
└── .opencode/
    └── context.md            ← Konteks sesi OpenCode
```

---

## Checklist Sebelum Go Live

### Setup Awal
- [ ] Buat Telegram bot via @BotFather, simpan token
- [ ] Buat Google Cloud project, aktifkan Google Sheets API + Google Drive API
- [ ] Buat OAuth 2.0 credentials di Google Cloud Console
- [ ] Buat API key di Google AI Studio untuk Gemini
- [ ] Buat dokumen Google Sheets "catatan belanja" dengan header kolom (A-F)

### Render Deployment
- [ ] Repo GitHub sudah ada docker-compose.yml
- [ ] Semua env vars sudah diset di Render dashboard
- [ ] Service berhasil deploy, status "Live"
- [ ] Catat public URL Render

### n8n Configuration
- [ ] Akses n8n UI via Render URL, setup Owner account
- [ ] Tambahkan Google credentials (OAuth) di n8n Credentials
- [ ] Tambahkan Telegram credentials di n8n Credentials
- [ ] Import/buat 4 workflow (Image, Manual, Report, Help)
- [ ] Semua workflow di-toggle ON (aktif)
- [ ] n8n Attribution dimatikan di semua node send message

### Testing
- [ ] Kirim foto struk → cek data masuk ke Sheets
- [ ] Kirim teks manual ("beli aqua Rp5000 di alfamart") → cek Sheets
- [ ] Kirim "laporan 1 hari terakhir" → cek balasan bot
- [ ] Kirim "help" → cek balasan panduan
- [ ] Kirim teks tidak relevan ("halo apa kabar") → cek error handling
- [ ] Kirim foto buram → cek pesan error Gemini
