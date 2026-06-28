# GOOGLE_SHEETS.md — Setup & Schema Google Sheets

---

## Struktur Dokumen

**Nama dokumen:** `catatan belanja`
**Sheet aktif:** `Sheet1`
**Row 1:** Header (jangan diubah, n8n mereferensikan nama kolom ini)

---

## Schema Kolom

| Kolom | Header  | Tipe       | Format           | Contoh              | Keterangan                        |
|-------|---------|------------|------------------|---------------------|-----------------------------------|
| A     | tanggal | string     | YYYY-MM-DD       | 2025-06-21          | Selalu ISO date, untuk sort/filter |
| B     | toko    | string     | bebas            | Warung Arif         | Nama tempat beli                  |
| C     | item    | string     | bebas            | Telur ayam 1 kg     | Nama barang/jasa                  |
| D     | total   | number     | integer          | 30000               | Tanpa Rp, titik, atau koma        |
| E     | sumber  | string     | manual / struk   | manual              | Asal input data                   |
| F     | catatan | string     | bebas / kosong   | promo 10%           | Opsional, dari Gemini             |

---

## Setup Awal (Sekali Saja)

1. Buka Google Sheets → Buat spreadsheet baru
2. Ganti nama dokumen menjadi `catatan belanja`
3. Di cell A1 ketik: `tanggal`
4. Di cell B1 ketik: `toko`
5. Di cell C1 ketik: `item`
6. Di cell D1 ketik: `total`
7. Di cell E1 ketik: `sumber`
8. Di cell F1 ketik: `catatan`
9. (Opsional) Bold row 1, freeze row 1 agar header tetap terlihat saat scroll
10. Format kolom D (total) sebagai Number agar Google Sheets tahu ini angka

---

## Cara Ambil Spreadsheet ID

Dari URL dokumen:
```
https://docs.google.com/spreadsheets/d/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms/edit#gid=0
                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                       Ini adalah GOOGLE_SHEETS_ID
```

---

## Aturan Penting di n8n

### Append Row (untuk Image dan Manual Flow)
- Operation: "Append Row" atau "Append or Update Row"
- Columns to match: gunakan header persis seperti di atas (case-sensitive)
- Mapping:
  ```
  tanggal → {{ $now.format('YYYY-MM-DD') }}
  toko    → {{ $json.toko }}
  item    → {{ $json.item }}
  total   → {{ $json.total }}
  sumber  → {{ $json.sumber }}    // "manual" atau "struk"
  catatan → {{ $json.catatan }}
  ```

### Read Rows (untuk Report Flow)
- Operation: "Get Many Rows"
- Ambil semua rows, filter berdasarkan tanggal di Code Node
- Jangan filter di Sheets langsung karena Sheets filter kurang fleksibel untuk date range

---

## Tips Tambahan

### Menghindari Duplikasi Data
Tidak ada mekanisme deduplikasi otomatis. Jika bot double-trigger karena
retry Telegram, data bisa masuk 2 kali. Untuk deteksi manual:
- Tambahkan kolom G: `message_id` (dari Telegram)
- Sebelum append, cek apakah message_id sudah ada
- Ini bisa ditambahkan sebagai improvement setelah versi pertama jalan

### Backup Otomatis
Google Sheets sudah punya version history bawaan.
File → Version History → See version history.

### Format Angka di Laporan
Saat Gemini generate laporan, angka dari Sheets adalah string atau number.
Format dengan:
```javascript
const formatted = Number(row.total).toLocaleString('id-ID');
// 30000 → "30.000"
```

### Timezone
Data tanggal di-generate dari n8n server. Pastikan env var `GENERIC_TIMEZONE=Asia/Jakarta`
sudah diset di docker-compose.yml agar tanggal sesuai WIB, bukan UTC.
