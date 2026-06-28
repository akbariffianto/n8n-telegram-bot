# WORKFLOWS.md — Detail Node per Node untuk n8n

Dokumen ini adalah referensi teknis saat membangun workflow di n8n.
Ikuti urutan node dan konfigurasi persis seperti di sini.

---

## Workflow 1: Image Flow (Foto Struk)

### Node 1 — Telegram Trigger
- **Type:** Telegram Trigger
- **Config:**
  - Credential: (pilih Telegram credential yang sudah dibuat)
  - Updates: `message`
- **Output yang dipakai:** `$json.message`

### Node 2 — Switch (Router Utama)
- **Type:** Switch
- **Tujuan:** Memilah jenis pesan masuk
- **Rules:**
  1. Output 0 `photo`: `{{ $json.message.photo }}` exists
  2. Output 1 `laporan`: `{{ $json.message.text }}` starts with `laporan`
  3. Output 2 `help`: `{{ $json.message.text }}` starts with `help`
  4. Output 3 `manual`: (fallback, else)

> Switch ini adalah satu node yang terhubung ke semua 4 flow.
> Buat Switch ini PERTAMA sebelum node lainnya.

### Node 3 — Code: Ambil Photo ID Terbaik
- **Type:** Code
- **Language:** JavaScript
- **Code:**
```javascript
const message = $json.message;
const chatId = message.chat.id;
const photos = message.photo;

// Index terakhir = resolusi tertinggi
const bestPhoto = photos[photos.length - 1];
const fileId = bestPhoto.file_id;

return [{
  json: {
    chat_id: chatId,
    file_id: fileId,
    message_id: message.message_id
  }
}];
```

### Node 4 — HTTP Request: Get File Path
- **Type:** HTTP Request
- **Method:** GET
- **URL:** `https://api.telegram.org/bot{{ $env.TELEGRAM_BOT_TOKEN }}/getFile`
- **Query Parameters:**
  - `file_id`: `{{ $json.file_id }}`
- **Output yang dipakai:** `$json.result.file_path`

### Node 5 — HTTP Request: Download File
- **Type:** HTTP Request
- **Method:** GET
- **URL:** `https://api.telegram.org/file/bot{{ $env.TELEGRAM_BOT_TOKEN }}/{{ $json.result.file_path }}`
- **Response Format:** `File` (bukan JSON)
- **Output:** binary data

### Node 6 — Code: Convert ke Base64
- **Type:** Code
- **Language:** JavaScript
- **Code:**
```javascript
// Node sebelumnya (HTTP Request download) output binary
const binaryData = $binary.data;
const base64String = binaryData.toString('base64');
const mimeType = 'image/jpeg';

// Simpan chat_id dari node awal
const chatId = $('Code: Ambil Photo ID').first().json.chat_id;

return [{
  json: {
    chat_id: chatId,
    base64: base64String,
    mime_type: mimeType
  }
}];
```

### Node 7 — HTTP Request: Kirim ke Gemini
- **Type:** HTTP Request
- **Method:** POST
- **URL:** `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent`
- **Query Parameters:**
  - `key`: `{{ $env.GEMINI_API_KEY }}`
- **Headers:**
  - `Content-Type`: `application/json`
- **Body (JSON):**
```json
{
  "contents": [
    {
      "parts": [
        {
          "inline_data": {
            "mime_type": "{{ $json.mime_type }}",
            "data": "{{ $json.base64 }}"
          }
        },
        {
          "text": "PASTE PROMPT_STRUK DI SINI (dari docs/PROMPTS.md)"
        }
      ]
    }
  ],
  "generationConfig": {
    "temperature": 0.1
  }
}
```

### Node 8 — Code: Parse Response Gemini
- **Type:** Code
- **Language:** JavaScript
- **Code:**
```javascript
const chatId = $('Code: Ambil Photo ID').first().json.chat_id;
const rawText = $json.candidates[0].content.parts[0].text;

// Bersihkan markdown code block jika ada
const cleaned = rawText
  .replace(/```json\n?/g, '')
  .replace(/```\n?/g, '')
  .trim();

let parsed;
try {
  parsed = JSON.parse(cleaned);
} catch (e) {
  parsed = { error: 'response tidak valid dari AI' };
}

return [{
  json: {
    chat_id: chatId,
    ...parsed,
    tanggal: $now.format('YYYY-MM-DD'),
    sumber: 'struk'
  }
}];
```

### Node 9 — If: Validasi Response
- **Type:** If
- **Condition:** `{{ $json.error }}` does not exist (atau isEmpty)
- **TRUE output** → lanjut ke Node 10 (Sheets)
- **FALSE output** → Node 11 (Kirim Error)

### Node 10 — Google Sheets: Append Row
- **Type:** Google Sheets
- **Operation:** Append Row
- **Credential:** (pilih Google credential)
- **Spreadsheet ID:** `{{ $env.GOOGLE_SHEETS_ID }}`
- **Sheet Name:** `Sheet1`
- **Columns:**
  - `tanggal` → `{{ $json.tanggal }}`
  - `toko` → `{{ $json.toko }}`
  - `item` → `{{ $json.item }}`
  - `total` → `{{ $json.total }}`
  - `sumber` → `{{ $json.sumber }}`
  - `catatan` → `{{ $json.catatan }}`

### Node 11 — Telegram: Kirim Konfirmasi Sukses
- **Type:** Telegram
- **Operation:** Send Message
- **Chat ID:** `{{ $json.chat_id }}`
- **Text:**
```
Berhasil dicatat!

Toko: {{ $json.toko }}
Item: {{ $json.item }}
Total: Rp{{ $json.total }}
Tanggal: {{ $json.tanggal }}
```
- **Additional Fields:** Append n8n Attribution = `false`

### Node 12 — Telegram: Kirim Pesan Error
- **Type:** Telegram
- **Operation:** Send Message
- **Chat ID:** `{{ $json.chat_id }}`
- **Text:**
```
Maaf, struk tidak dapat terbaca dengan jelas.

Coba tips berikut:
- Pastikan pencahayaan cukup
- Foto tegak lurus, tidak miring
- Seluruh struk masuk dalam frame

Atau kamu bisa input manual dengan mengetik langsung.
```
- **Additional Fields:** Append n8n Attribution = `false`

---

## Workflow 2: Manual Text Flow

### Node 1-2
Sama dengan Image Flow (Telegram Trigger + Switch Node).
Hubungkan output `manual` (output 3) dari Switch ke node berikut.

### Node 3 — Code: Simpan Chat ID
- **Type:** Code
```javascript
return [{
  json: {
    chat_id: $json.message.chat.id,
    text: $json.message.text
  }
}];
```

### Node 4 — HTTP Request: Kirim ke Gemini
- **Method:** POST
- **URL:** `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key={{ $env.GEMINI_API_KEY }}`
- **Body:**
```json
{
  "contents": [
    {
      "parts": [
        { "text": "PASTE PROMPT_MANUAL DI SINI\n\nInput user: {{ $json.text }}" }
      ]
    }
  ],
  "generationConfig": { "temperature": 0.1 }
}
```

### Node 5 — Code: Parse + Tambah Metadata
```javascript
const chatId = $('Code: Simpan Chat ID').first().json.chat_id;
const rawText = $json.candidates[0].content.parts[0].text;
const cleaned = rawText.replace(/```json\n?/g, '').replace(/```\n?/g, '').trim();

let parsed;
try {
  parsed = JSON.parse(cleaned);
} catch (e) {
  parsed = { error: 'gagal parse response AI' };
}

return [{
  json: {
    chat_id: chatId,
    ...parsed,
    tanggal: $now.format('YYYY-MM-DD'),
    sumber: 'manual'
  }
}];
```

### Node 6 — If: Validasi
- Sama dengan Image Flow Node 9

### Node 7 — Google Sheets Append Row
- Sama dengan Image Flow Node 10

### Node 8 — Telegram Konfirmasi / Error
- Sama polanya dengan Image Flow Node 11-12

---

## Workflow 3: Report Flow

### Node 3 — Code: Simpan Chat ID + Extract Query
```javascript
return [{
  json: {
    chat_id: $json.message.chat.id,
    query: $json.message.text
  }
}];
```

### Node 4 — HTTP Request: Parse Tanggal via Gemini
- Kirim `query` + `PROMPT_PARSE_TANGGAL` ke Gemini
- Output: `{ dari: "YYYY-MM-DD", sampai: "YYYY-MM-DD" }`

### Node 5 — Code: Parse Date Range
```javascript
const chatId = $('Code: Simpan Chat ID').first().json.chat_id;
const rawText = $json.candidates[0].content.parts[0].text;
const cleaned = rawText.replace(/```json\n?/g, '').replace(/```\n?/g, '').trim();
const parsed = JSON.parse(cleaned);

return [{
  json: {
    chat_id: chatId,
    dari: parsed.dari,
    sampai: parsed.sampai
  }
}];
```

### Node 6 — Google Sheets: Read All Rows
- **Operation:** Get Many Rows
- **Spreadsheet ID:** `{{ $env.GOOGLE_SHEETS_ID }}`
- **Sheet Name:** `Sheet1`
- **Filters:** (kosong, ambil semua, filter di Code Node)

### Node 7 — Code: Filter by Date Range
```javascript
const dari = $('Code: Parse Date Range').first().json.dari;
const sampai = $('Code: Parse Date Range').first().json.sampai;
const chatId = $('Code: Parse Date Range').first().json.chat_id;

const rows = $input.all().map(item => item.json);

const filtered = rows.filter(row => {
  if (!row.tanggal) return false;
  return row.tanggal >= dari && row.tanggal <= sampai;
});

return [{
  json: {
    chat_id: chatId,
    dari,
    sampai,
    data: filtered,
    jumlah: filtered.length,
    total: filtered.reduce((sum, r) => sum + (Number(r.total) || 0), 0)
  }
}];
```

### Node 8 — HTTP Request: Generate Laporan via Gemini
- Kirim `data` + `PROMPT_LAPORAN` ke Gemini
- Output: teks laporan yang sudah diformat

### Node 9 — Telegram: Kirim Laporan
- **Text:** output dari Gemini (teks langsung, bukan JSON)
- **Additional Fields:** Append n8n Attribution = `false`

---

## Workflow 4: Help Flow

### Node 3 — Telegram: Kirim Help Text
- **Chat ID:** `{{ $json.message.chat.id }}`
- **Text:** (paste HELP_TEXT dari docs/PROMPTS.md)
- **Parse Mode:** Markdown (opsional)
- **Additional Fields:** Append n8n Attribution = `false`

---

## Tips n8n Umum

### Cara Set Webhook Telegram
Setelah Render deploy, jalankan satu kali di browser:
```
https://api.telegram.org/bot{TOKEN}/setWebhook?url={RENDER_URL}/webhook/{N8N_WEBHOOK_PATH}
```
Path webhook n8n ada di node Telegram Trigger → copy dari sana.

### Cara Export/Import Workflow
- Export: buka workflow → menu (...) → Download
- Import: n8n homepage → Add Workflow → Import from File
- Simpan backup JSON di folder aman (jangan di repo publik jika ada credential)

### Urutan Membangun Workflow yang Benar
1. Buat Switch Node dulu sebagai router
2. Bangun satu flow selesai sampai test berhasil
3. Baru bangun flow berikutnya
4. Jangan coba bangun 4 flow sekaligus

### Debug Tips
- Gunakan "Test Workflow" di n8n untuk kirim sample data
- Setiap node bisa di-klik untuk lihat input/output-nya
- Cek Render logs jika n8n tidak merespons sama sekali
