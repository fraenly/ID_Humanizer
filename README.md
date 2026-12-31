# id-humanizer

Skill untuk agen AI yang memperbaiki teks bahasa Indonesia yang terdengar seperti buatan AI. Isinya tetap: fakta, angka, negasi, tingkat kepastian, kode, dan nama teknis tidak diubah.

[English](README.en.md)

```bash
npx skills add fraenly/id-humanizer
```

## Manfaat

- Membuang pembuka klise, kontras yang dipentaskan, tiga serangkai paksa, kata inflasi, nominalisasi, dan sisa chatbot.
- Menyesuaikan gaya dengan tempatnya: email, laporan, dokumentasi, chat, release note, atau media sosial.
- Membiarkan kalimat yang sudah wajar.
- Mengikuti suara penulis bila Anda memberi contoh tulisan.
- Punya mode kerja IT: istilah teknis tetap Inggris, nama API, menu, dan tabel tetap seperti aslinya.

## Cara meminta

Setelah terpasang, tulis permintaan biasa lalu tempel teksnya.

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

Level berjalan dari 0 (hampir tidak diubah) sampai 4 (ditulis ulang secara mendalam). Tone yang tersedia: professional, semi-formal, casual, dan social.

## Contoh

| Sebelum | Sesudah |
|---|---|
| Perlu diketahui bahwa toko tutup pada hari Jumat. Semoga membantu! | Toko tutup pada hari Jumat. |
| Kami telah melakukan pengecekan terhadap data pesanan. | Kami sudah mengecek data pesanan. |
| Perlu dicatat bahwa penyebabnya mungkin antrean email, namun demikian hal tersebut belum dapat kami pastikan. | Penyebabnya mungkin antrean email, tetapi belum bisa kami pastikan. |

Teks yang sudah wajar tidak diubah:

> Mohon dicek kembali dan diinformasikan jika masih ada kendala.

## Mode kerja IT

Untuk email IT, release note, dokumen teknis, laporan testing, dan komunikasi developer, skill ini memakai gaya bawaan:

- Istilah seperti `response`, `testing`, `follow-up`, dan `summary` tetap Inggris.
- Release note ditulis dalam bahasa Inggris, satu baris per item.
- Tabel spesifikasi API tetap Inggris.
- Bentuk seperti "direlease" adalah preferensi gaya, bukan ejaan baku.

Pilihan istilah Anda atau dokumen Anda selalu menang. Artikel, esai, tugas sekolah, dan pesan pribadi tidak diganti kosakatanya.

## Pemasangan

Semua perintah di bawah memasang skill yang sama.

### Claude Code

```text
/plugin marketplace add fraenly/id-humanizer
/plugin install id-humanizer@id-humanizer
```

Plugin memerlukan Claude Code 2.1.142 atau lebih baru. Untuk versi lama: `npx skills add fraenly/id-humanizer --global --agent claude-code`.

### Codex

```bash
npx skills add fraenly/id-humanizer --global --agent codex
```

Atau lewat plugin marketplace Codex:

```bash
codex plugin marketplace add fraenly/id-humanizer
codex plugin add id-humanizer@id-humanizer
```

### Cursor

```bash
npx skills add fraenly/id-humanizer --global --agent cursor
```

### GitHub CLI

```bash
gh skill preview fraenly/id-humanizer id-humanizer
gh skill install fraenly/id-humanizer id-humanizer
```

Tambahkan `--scope user` agar tersedia di semua proyek.

### pi

```bash
pi install git:github.com/fraenly/id-humanizer
```

Tambahkan `-l` untuk proyek ini saja. Perbarui dengan `pi update --extensions`.

### Claude.ai dan Claude Desktop

[Unduh ZIP](https://github.com/fraenly/id-humanizer/archive/refs/heads/main.zip), lalu unggah sebagai skill di Settings.

### Agen lain

```bash
npx skills add fraenly/id-humanizer --global --agent '*'
```

Perintah ini memasang untuk semua agen yang didukung Skills CLI. Tanpa `--global`, skill dipasang di proyek saat ini. Anda juga bisa menyalin seluruh folder [`skills/id-humanizer/`](skills/id-humanizer/) ke folder skill agen Anda. Salin juga folder `references/` di dalamnya. Dari ZIP, salin `SKILL.md` dan folder `references/` di root.

Tanpa terminal, tempel isi [SKILL.md](SKILL.md) ke chat lalu tempel draf Anda di bawahnya. Cara ini cukup untuk suntingan dasar, karena file referensi tidak ikut terbaca.

## Isi skill

| File | Isi |
|---|---|
| [SKILL.md](SKILL.md) | Prinsip, batasan, level, tone, dan 43 pola |
| [references/patterns.md](references/patterns.md) | Penjelasan dan contoh tiap pola |
| [references/register.md](references/register.md) | Gaya per jenis teks dan aturan teks teknis |
| [references/work-modes.md](references/work-modes.md) | Mode kerja IT dan personal, pola email, kamus istilah |

## Hubungan dengan humanizer

Proyek ini adalah fork dari [blader/humanizer](https://github.com/blader/humanizer), skill untuk teks bahasa Inggris. Kerangka dan struktur polanya mengikuti proyek itu, sedangkan contoh, daftar kata, dan pola Indonesia ditulis untuk bahasa Indonesia. Untuk teks Inggris, pakai humanizer. Cara kami mengambil perubahan dari upstream ada di [UPSTREAM.md](UPSTREAM.md).

## Batasan

Skill ini memperbaiki tulisan untuk pembaca manusia. Lolos detektor AI tidak dijanjikan dan bukan tujuannya. Periksa hasilnya sebelum dikirim, terutama angka, nama, dan kalimat yang menyangkut hukum atau keselamatan.

## Riwayat versi dan lisensi

[Changelog](CHANGELOG.md) · [Lisensi MIT](LICENSE)
