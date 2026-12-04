---
name: elaborate
description: Baca dan bedah inti sari dari artikel, thread Twitter/X, post Threads, teks mentah, PDF, atau screenshot menjadi ringkasan Bahasa Indonesia yang terstruktur (bullet points + tabel adaptif). Trigger saat user meminta baca, rangkum, ambil inti sari, TL;DR, atau memanggil /elaborate / $elaborate. JANGAN auto-trigger untuk link dokumentasi teknis, issue, atau GitHub yang diberikan untuk keperluan coding/debugging.
---

# Elaborate — Bedah Inti Sari Artikel

Ekstrak inti sari dari artikel, thread, atau dokumen apa pun menjadi ringkasan Bahasa Indonesia yang tajam, mudah discan, dan tidak kehilangan detail penting.

## Input yang Didukung

- **URL web biasa:** blog, Substack, Medium, berita, newsletter, esai.
- **Twitter / X:** tweet tunggal, thread panjang, X Article, atau tweet teaser yang mengarah ke artikel eksternal.
- **Threads:** post atau rangkaian reply dari `threads.net` / `threads.com`.
- **Teks mentah:** teks yang langsung di-paste oleh user.
- **File lokal:** PDF, Markdown, atau gambar/screenshot artikel (baca langsung dengan file reader).

## Strategi Ambil Konten (Fallback Berjenjang)

Selalu mulai dari cara paling ringan dan silent sebelum membuka browser.

### 1. Web Biasa
1. **Silent fetch:** jalankan `curl -sL "https://r.jina.ai/<url>"` (atau `search_web` jika perlu konteks tambahan).
2. **Fallback browser:** jika hasilnya kosong, terpotong, atau butuh render JS, buka lewat preview browser (`preview_open` → `preview_snapshot`), lalu **tutup tab** (`t3_preview_close`) begitu konten selesai diambil.
3. **Jika terblokir:** kalau kena paywall keras, login wall, atau CAPTCHA, **jangan pernah bypass** — jelaskan kendalanya singkat dan minta user paste teks atau kirim screenshot.

### 2. Twitter / X (`x.com`, `twitter.com`)
1. **Silent fetch:** ambil JSON lewat `curl -sL "https://api.fxtwitter.com/<username>/status/<tweet_id>"` (mendukung tweet panjang, X Article, quote tweet, dan link eksternal).
2. **Thread panjang:** jika tweet adalah bagian dari thread penulis yang sama, kumpulkan seluruh rangkaian thread dari penulis tersebut (cek via `r.jina.ai` atau preview browser jika API hanya mengembalikan satu tweet) sebelum merangkum.
3. **Tweet teaser:** jika tweet pendek dan isinya terutama mengarah ke artikel eksternal (atau X Article), **otomatis ikuti dan bedah artikel tujuannya juga** — jangan berhenti di satu kalimat teaser.
4. **Fallback:** preview browser (tutup tab setelah selesai) → minta paste/screenshot jika kena login wall atau CAPTCHA.

### 3. Threads (`threads.net`, `threads.com`)
1. **Silent fetch:** coba `curl -sL "https://r.jina.ai/<url>"` atau `search_web`.
2. **Fallback:** preview browser (`preview_open` → `preview_snapshot`, lalu tutup tab) → minta paste/screenshot jika kena login wall atau CAPTCHA.

### 4. Prinsip Kejujuran Sumber
- Jika sebagian konten terpotong atau tidak bisa diakses, sebutkan secara eksplisit bagian mana yang berhasil dibaca dan mana yang tidak. Jangan mengarang isi yang tidak ada di sumber.

---

## Mode Kedalaman

Pilih mode sesuai permintaan user; jika tidak disebutkan, gunakan **`balanced`**.

| Mode | Trigger | Isi Output |
| --- | --- | --- |
| **`singkat`** | User bilang `singkat`, `ringkas`, `tldr`, `cepat` | Header singkat + **Inti Sari** + **5–7 Bullet Points padat** + **Tabel ringkas** |
| **`balanced`** *(default)* | Tanpa instruksi mode | Header + **Inti Sari** + **Poin-Poin Utama** (terkelompok per tema) + **Tabel Adaptif** + **Takeaway Praktis** (2–3 poin) |
| **`deep`** | User bilang `deep`, `detail`, `mendalam`, `bedah` | Semua isi `balanced` + **Data & Kutipan Kunci** + **Catatan Kritis** (bias, asumsi, atau limitasi argumen penulis) |

---

## Struktur Output

```markdown
### <Judul Artikel / Topik Thread>
**Sumber:** <Penulis / @handle> · <Platform/Media> · <Tanggal jika ada> · [Link](<url>)

#### Inti Sari
<2–3 kalimat langsung menjawab: artikel ini ngomongin apa, klaim utamanya apa, dan kenapa penting.>

#### Poin-Poin Utama
**<Tema / Sub-argumen 1>**
- ...
- ...

**<Tema / Sub-argumen 2>**
- ...

#### Ringkasan Tabel
| <Kolom 1> | <Kolom 2> | <Kolom 3> |
| --- | --- | --- |
| ... | ... | ... |

#### Takeaway Praktis
- ...
- ...
```

*(Khusus mode `deep`, tambahkan di bawah `Takeaway Praktis`:)*
```markdown
#### Data & Kutipan Kunci
- "<Kutipan asli jika berbahasa asing>" — <konteks/makna singkat dalam Bahasa Indonesia>
- <Angka / temuan spesifik penting>

#### Catatan Kritis
- **Asumsi / Bias:** ...
- **Limitasi / Yang Perlu Diverifikasi:** ...
```

### Aturan Tabel Adaptif
- **Wajib ada** untuk artikel, esai, laporan, atau thread multi-poin.
- **Otomatis di-skip** jika input sangat pendek (misal 1 tweet tunggal 1–2 kalimat tanpa argumen berlapis) agar tidak terkesan dipaksakan.
- Sesuaikan kolom dengan tipe artikel:
  - **Opini / Esai / Analisis:** `Argumen / Topik | Penjelasan & Bukti | Implikasi`
  - **Perbandingan / Review / Tools:** `Opsi / Tool | Kelebihan | Kekurangan | Cocok Untuk`
  - **Tutorial / Framework / Playbook:** `Tahap / Konsep | Inti | Contoh / Actionable`
  - **Thread / Listicle / Tips:** `Poin | Ringkasan | Catatan`

---

## Gaya Bahasa & Kualitas

- **Bahasa Indonesia santai-profesional:** lugas, enak dibaca, langsung ke pokok masalah. Hindari pembuka/penutup klise AI (*"Artikel ini secara komprehensif membahas..."*, *"Secara keseluruhan, dapat disimpulkan..."*).
- **Istilah teknis/bisnis tetap Inggris** jika lebih natural dan akurat (*trade-off, leverage, bottleneck, retention, latency, compounding, moat*, dll.).
- **Pertahankan substansi:** angka spesifik, metrik, nama studi/framework, dan contoh konkret harus ikut terbawa — jangan diperhalus jadi kalimat generik.
- **Kutipan langsung (mode `deep`):** boleh pertahankan bahasa aslinya disertai konteks singkat dalam Bahasa Indonesia.

---

## Opsi Simpan (Hanya Jika Diminta)

Secara default, tampilkan hasil langsung di chat tanpa membuat file.

1. **Simpan ke Markdown:** jika user minta "simpan" / "save":
   - Jika user menyebut path, simpan ke path tersebut.
   - Jika tidak menyebut path, simpan ke `~/Documents/reading-notes/YYYY-MM-DD-<slug>.md` dengan YAML frontmatter:
     ```yaml
     ---
     title: "<Judul>"
     author: "<Penulis / @handle>"
     source: "<URL atau tipe input>"
     date: YYYY-MM-DD
     mode: balanced
     tags: []
     ---
     ```
2. **Simpan ke Reflect Journal:** jika user minta "simpan ke journal" / "masukin ke Reflect" dan MCP `reflect` tersedia, gunakan tool `append_journal` untuk menaruh ringkasannya di daily journal.
