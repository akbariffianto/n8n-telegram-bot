# context.md — Konteks Sesi OpenCode

File ini dibaca OpenCode setiap sesi untuk menjaga konteks proyek tetap konsisten.

---

## Apa yang Sedang Dibangun

Bot Telegram pencatat pengeluaran dengan n8n sebagai orkestrator, hosted di Render.com.
Ini adalah proyek no-code (n8n) yang HANYA membutuhkan kode di Code Nodes dalam workflow n8n.

**Tidak ada aplikasi backend custom.** Semua logika ada di n8n workflow.

---

## File yang Paling Sering Dibutuhkan

Saat debug atau build workflow, referensi utama:

1. `AGENT.md` — arsitektur sistem, constraints, schema
2. `docs/WORKFLOWS.md` — kode JavaScript tiap Code Node
3. `docs/PROMPTS.md` — semua system prompt untuk Gemini
4. `docs/GOOGLE_SHEETS.md` — schema kolom yang harus konsisten
5. `docs/DEPLOYMENT.md` — jika ada masalah hosting/env vars

---

## Hal yang Sering Lupa dan Sering Jadi Bug

### 1. n8n Attribution Watermark
Setiap kali buat node "Telegram → Send Message" baru:
Additional Fields → Append n8n Attribution → set `false`
Kalau lupa, pesan Telegram akan ada footer iklan n8n.

### 2. Timezone Default n8n adalah UTC
`$now` di n8n default ke UTC. Karena ada env var `GENERIC_TIMEZONE=Asia/Jakarta`,
seharusnya sudah WIB. Tapi selalu verifikasi dengan test: kirim pesan dan cek tanggal
yang tersimpan di Sheets apakah sudah WIB.

### 3. Gemini Kadang Return Markdown di JSON
Meski prompt sudah bilang "jangan pakai markdown", Gemini kadang tetap membungkus
JSON dalam ```json ... ```. Selalu bersihkan sebelum JSON.parse:
```javascript
const cleaned = raw.replace(/```json\n?/g, '').replace(/```\n?/g, '').trim();
```

### 4. Array Foto Telegram
`$json.message.photo` adalah array terurut dari resolusi terkecil ke terbesar.
Ambil index TERAKHIR, bukan pertama:
```javascript
const photos = $json.message.photo;
const best = photos[photos.length - 1]; // BENAR
const wrong = photos[0]; // SALAH (resolusi terkecil)
```

### 5. Render Cold Start
Service gratis Render spin down setelah 15 menit idle. Request pertama setelah idle
akan timeout karena container belum ready. Telegram akan retry otomatis.
Tidak perlu panik, ini expected behavior. Untuk meminimalisir, setup UptimeRobot.

### 6. WEBHOOK_URL Harus Diset Setelah Deploy
Env var `WEBHOOK_URL` tidak bisa diisi sebelum tahu URL Render-nya.
Workflow:
1. Deploy dulu dengan WEBHOOK_URL dikosongkan
2. Catat URL yang Render berikan
3. Update env var WEBHOOK_URL di Render dashboard
4. Redeploy (Render auto-redeploy saat env var berubah)

---

## JavaScript Snippets yang Sering Dipakai

### Format tanggal WIB
```javascript
const tanggal = $now.format('YYYY-MM-DD');
```

### Parse Gemini response
```javascript
const raw = $json.candidates[0].content.parts[0].text;
const cleaned = raw.replace(/```json\n?/g, '').replace(/```\n?/g, '').trim();
const parsed = JSON.parse(cleaned);
```

### Format angka ke Rupiah (untuk laporan)
```javascript
const formatted = Number(angka).toLocaleString('id-ID');
// 30000 → "30.000"
```

### Ambil chat_id dari Telegram message
```javascript
const chatId = $json.message.chat.id;
```

### Cek apakah field ada dan tidak kosong
```javascript
// Di If Node expression:
{{ $json.error === undefined && $json.toko !== '' && $json.total > 0 }}
```

---

## Status Development

Tandai progress di sini:

- [ ] docker-compose.yml
- [ ] Render deploy berhasil
- [ ] n8n bisa diakses via URL Render
- [ ] Google credential terhubung
- [ ] Telegram credential terhubung
- [ ] Help Flow selesai dan tested
- [ ] Manual Text Flow selesai dan tested
- [ ] Image Flow selesai dan tested
- [ ] Report Flow selesai dan tested
- [ ] End-to-end test semua flow
- [ ] Webhook Telegram aktif
- [ ] UptimeRobot ping setup (opsional)

---

## Kontak & Resources

- n8n docs: https://docs.n8n.io
- Telegram Bot API: https://core.telegram.org/bots/api
- Gemini API docs: https://ai.google.dev/docs
- Google Sheets API: https://developers.google.com/sheets/api
- Render docs: https://render.com/docs
