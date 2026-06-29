# JLPT N3 Resource

Kumpulan alat belajar mandiri untuk JLPT N3 — single-file HTML, vanilla JS, tanpa framework/build step.

## Isi
- **`jlpt-n3-bunpou.html`** — Referensi & tracker tata bahasa (bunpou) N3. 38 pola dalam 8 kelompok tema, dengan makna (Bahasa Indonesia), pola pembentukan, dan contoh kalimat Jepang (cara baca kana + terjemahan). Ada penanda "sudah dipelajari" (stempel hanko 未 → 済), ringkasan progress, filter, pencarian, navigasi antar-kelompok, dan panel "Tanya AI" per pola.
- **`jlpt-n3-simulator.html`** — Simulasi ujian N3: Mojigoi (文字・語彙, 40 soal) + Bunpou-dokkai (文法・読解, 40 soal), dengan timer per-section, soal teracak tiap mulai, blokir lanjut sebelum semua soal terisi, dan pembahasan jawaban (termasuk penjelasan AI per soal yang salah).

## Cara pakai
Buka file HTML-nya langsung di browser, atau jalankan sebagai artifact di Claude.ai.

- Penyimpanan progress memakai `window.storage`, dan fitur AI memakai `window.claude.complete` — keduanya **aktif penuh saat dijalankan sebagai artifact Claude.ai**. Saat dibuka sebagai file biasa di browser, fitur tersebut degrade dengan pesan yang jelas (untuk bunpou, progress jatuh ke localStorage sebagai cadangan lokal).
- Tema gelap hangat sebagai default (nyaman untuk belajar malam), dengan opsi mode terang.

## Status
Bank soal simulator masih terus diperbesar agar soal makin jarang berulang. Konten dibuat orisinal mengikuti pola N3 (bukan kutipan soal ujian asli).
