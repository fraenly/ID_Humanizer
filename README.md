<div align="center">

# id-humanizer

**Sunting teks Indonesia yang berbau AI tanpa mengubah isinya.**

Skill penyunting bahasa Indonesia untuk Claude Code, Codex, Cursor, dan agen AI lainnya.

[![Release](https://img.shields.io/github/v/release/fraenly/id-humanizer)](https://github.com/fraenly/id-humanizer/releases)
[![Check package](https://github.com/fraenly/id-humanizer/actions/workflows/validate.yml/badge.svg)](https://github.com/fraenly/id-humanizer/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Bahasa Indonesia** · [English](README.en.md)

[Coba sekarang](#coba-sekarang) · [Contoh](#contoh) · [Cara pakai](#cara-pakai) · [Pemasangan](#pemasangan) · [Batasan](#batasan)

</div>

## Coba sekarang

```bash
npx skills add fraenly/id-humanizer
```

Lalu tulis ke agen Anda: `Hilangkan bau AI di teks ini:`, diikuti teksnya.

**Sebelum**

> Dalam era digital yang berkembang pesat ini, penting untuk diingat bahwa toko online kami bukan sekadar tempat berbelanja, melainkan solusi komprehensif bagi kebutuhan Anda. Kami telah melakukan peningkatan pada fitur pencarian sehingga dapat memberikan pengalaman yang lebih cepat, lebih mudah, dan lebih efisien. Namun demikian, fitur pembayaran cicilan belum tersedia. Semoga informasi ini membantu!

**Sesudah**

> Kami sudah meningkatkan fitur pencarian di toko online kami agar pencarian lebih cepat, mudah, dan efisien. Namun, pembayaran cicilan belum tersedia.

Pembuka klise, kontras "bukan sekadar", nominalisasi, dan penutup ala chatbot hilang. Informasi bahwa cicilan **belum** tersedia tetap ada.

## Contoh

| Sebelum | Sesudah | Yang diperbaiki |
|---|---|---|
| Perlu diketahui bahwa toko tutup pada hari Jumat. Semoga membantu! | Toko tutup pada hari Jumat. | Pembuka klise dan sisa chatbot |
| Kami telah melakukan pengecekan terhadap data pesanan. | Kami sudah mengecek data pesanan. | Nominalisasi |
| Perlu dicatat bahwa penyebabnya mungkin antrean email, namun demikian hal tersebut belum dapat kami pastikan. | Penyebabnya mungkin antrean email, tetapi belum bisa kami pastikan. | Pengantar berlebih. Keraguan ("mungkin") dan negasi ("belum") tetap |

Teks yang sudah wajar dibiarkan:

> Mohon dicek kembali dan diinformasikan jika masih ada kendala.

## Kenapa id-humanizer

- **Fakta tidak berubah.** Angka, negasi, tingkat kepastian, kode, dan nama teknis tidak diubah.
- **Sesuai tempatnya.** Email, laporan, dokumentasi, chat, release note, dan media sosial punya gaya masing-masing.
- **Tidak asal ubah.** Kalimat yang sudah wajar dibiarkan.
- **Mengikuti suara Anda** bila Anda memberi contoh tulisan.
- **Paham kerja IT.** Istilah teknis tetap Inggris, nama API, menu, dan tabel tetap seperti aslinya.

## Yang diperbaiki

43 pola dalam sembilan kelompok. Penjelasan dan contoh tiap pola ada di [references/patterns.md](references/patterns.md).

| Kelompok | Pola | Contohnya |
|---|---|---|
| A. Gaya yang dibuat-buat | 1–5 | "Bukan X, melainkan Y", penutup satu baris |
| B. Irama yang seragam | 6–10 | Tiga serangkai paksa, tanda pisah di mana-mana |
| C. Kata yang dibesar-besarkan | 11–18 | Kata berlebihan, bahasa promosi, nominalisasi |
| D. Format berlebihan | 19–21 | Cetak tebal hiasan, judul dekoratif |
| E. Sisa chat dan draf | 22–25 | "Semoga membantu!" |
| F. Register dan ejaan | 26–27 | Terjemahan kaku, campur bahasa |
| G. Lupa siapa pembacanya | 28 | Menjelaskan ulang yang sudah diketahui |
| H. Klise | 29 | "Di era digital yang berkembang pesat ini" |
| I. Pola tambahan | 30–43 | Pengulangan, rantai "yang", aliran informasi |

## Cara pakai

Anda tidak perlu menghafal perintah. Tulis permintaan biasa lalu tempel teksnya.

| Yang Anda mau | Contoh permintaan |
|---|---|
| Hasil jadi saja | `Hilangkan bau AI di teks ini: ...` |
| Perubahan seminimal mungkin | `Rapikan kalimat ini: ...` |
| Email kerja | `Profesional tapi to the point: ...` |
| Gaya santai | `Bikin lebih natural, jangan terlalu formal: ...` |
| Pilih level dan tone | `Humanize teks ini, level 2, tone semi-formal: ...` |
| Alasan perubahannya | `Perbaiki bahasanya dan sebutkan pola yang kamu ubah: ...` |
| Edit file | `Perbaiki prosa di docs/panduan.md.` |
| Meniru gaya Anda | `Tulis ulang seperti gaya contoh ini: [contoh]. Draf: [teks]` |

### Level dan tone

| Level | Perubahan | Cocok untuk |
|---|---|---|
| 0 | Hampir tidak ada | Teks yang sudah wajar |
| 1 | Filler, tata bahasa, repetisi | Email formal, dokumentasi, release note |
| 2 (bawaan) | Struktur kalimat, ritme, kosakata | Artikel, komunikasi bisnis |
| 3 | Alur paragraf dan pilihan kata | Media sosial, cerita personal |
| 4 | Tulis ulang mendalam, makna tetap | Teks panjang yang sangat berbau AI |

Tone yang tersedia: professional, semi-formal, casual, dan social.

### Mode kerja IT

Untuk email IT, release note, dokumen teknis, laporan testing, dan komunikasi developer:

- Istilah seperti `response`, `testing`, `follow-up`, dan `summary` tetap Inggris.
- Release note ditulis dalam bahasa Inggris, satu baris per item.
- Tabel spesifikasi API tetap Inggris.
- Bentuk seperti "direlease" adalah preferensi gaya, bukan ejaan baku.

Pilihan istilah Anda atau dokumen Anda selalu menang. Artikel, esai, tugas sekolah, dan pesan pribadi tidak diganti kosakatanya.

## Pemasangan

| Agen atau alat | Perintah |
|---|---|
| Semua agen yang didukung Skills CLI | `npx skills add fraenly/id-humanizer --global --agent '*'` |
| Claude Code | `npx skills add fraenly/id-humanizer --global --agent claude-code` |
| Codex | `npx skills add fraenly/id-humanizer --global --agent codex` |
| Cursor | `npx skills add fraenly/id-humanizer --global --agent cursor` |
| GitHub CLI | `gh skill install fraenly/id-humanizer id-humanizer` |

Tanpa `--global`, skill dipasang di proyek saat ini.

<details>
<summary><b>Plugin marketplace (Claude Code dan Codex)</b></summary>

Claude Code 2.1.142 atau lebih baru:

```text
/plugin marketplace add fraenly/id-humanizer
/plugin install id-humanizer@id-humanizer
```

Codex:

```bash
codex plugin marketplace add fraenly/id-humanizer
codex plugin add id-humanizer@id-humanizer
```

</details>

<details>
<summary><b>GitHub CLI dan pi</b></summary>

```bash
gh skill preview fraenly/id-humanizer id-humanizer
gh skill install fraenly/id-humanizer id-humanizer --scope user
```

```bash
pi install git:github.com/fraenly/id-humanizer
```

Untuk pi, tambahkan `-l` untuk proyek ini saja, dan perbarui dengan `pi update --extensions`.

</details>

<details>
<summary><b>Claude.ai, Claude Desktop, atau tanpa terminal</b></summary>

[Unduh ZIP](https://github.com/fraenly/id-humanizer/archive/refs/heads/main.zip), lalu unggah sebagai skill di Settings.

Tanpa pemasangan, tempel isi [SKILL.md](SKILL.md) ke chat lalu tempel draf Anda di bawahnya. Cara ini cukup untuk suntingan dasar, karena file referensi tidak ikut terbaca.

</details>

<details>
<summary><b>Salin manual</b></summary>

Salin seluruh folder [`skills/id-humanizer/`](skills/id-humanizer/), termasuk `references/`, ke folder skill agen Anda. Dari ZIP, salin `SKILL.md` dan folder `references/` di root.

</details>

## Isi skill

| File | Isi |
|---|---|
| [SKILL.md](SKILL.md) | Prinsip, batasan, level, tone, dan 43 pola |
| [references/patterns.md](references/patterns.md) | Penjelasan dan contoh tiap pola |
| [references/register.md](references/register.md) | Gaya per jenis teks dan aturan teks teknis |
| [references/work-modes.md](references/work-modes.md) | Mode kerja IT dan personal, pola email, kamus istilah |

Sebelum mengembalikan hasil, skill memeriksa ulang bahwa makna, angka, nama, negasi, dan tingkat kepastian tidak berubah.

## Batasan

Skill ini memperbaiki tulisan untuk pembaca manusia. Lolos detektor AI tidak dijanjikan dan bukan tujuannya. Periksa hasilnya sebelum dikirim, terutama angka, nama, dan kalimat yang menyangkut hukum atau keselamatan.

## Berkontribusi

Ada pola yang terlewat atau hasil yang mengubah makna? Buka [issue](https://github.com/fraenly/id-humanizer/issues/new/choose) dengan contoh teksnya. Jangan sertakan data pribadi atau rahasia. Aturan mengubah skill ada di [AGENTS.md](AGENTS.md).

## Kredit dan lisensi

Fork dari [blader/humanizer](https://github.com/blader/humanizer), skill untuk teks bahasa Inggris. Kerangka dan struktur polanya mengikuti proyek itu, sedangkan contoh, daftar kata, dan pola Indonesia ditulis untuk bahasa Indonesia. Untuk teks Inggris, pakai humanizer. Cara mengambil perubahan dari upstream ada di [UPSTREAM.md](UPSTREAM.md).

[Changelog](CHANGELOG.md) · [Lisensi MIT](LICENSE)
