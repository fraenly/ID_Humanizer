# Register dan teks teknis

Buka file ini saat memilih atau mengganti tone (professional, semi-formal, casual, social), saat jenis teksnya perlu prioritas tersendiri (email, dokumentasi, chat, release note, catatan meeting), saat teks berisi kode, API, database, dan istilah teknis, atau saat ada terjemahan literal, frasa mubazir, atau pola kaku yang butuh padanan cepat.

## Lapisan humanisasi

Humanisasi dilakukan pada beberapa lapisan, bukan hanya kosakata: kosakata; struktur kalimat; aliran informasi; struktur paragraf; pola wacana (pembuka, transisi, penutup); register; formalitas; kekhususan; suara penulis; konteks; istilah teknis; dan kewajaran budaya Indonesia. Tulisan manusia tetap punya struktur, tata bahasa, repetisi, istilah baku, dan pola. Bedanya, pola itu muncul karena konteks dan kebutuhan komunikasi, bukan karena templat yang berulang.

## Matriks gaya bahasa

| Parameter | Corporate / professional | Semi-formal / populer | Casual / sosial |
| :--- | :--- | :--- | :--- |
| Audiens | Client, manajemen, auditor | Pembaca umum, blog, edukasi | Teman, komunitas, media sosial |
| Kata ganti | Saya, kami, Anda, Bapak/Ibu, tim | Saya, kita, Anda atau kamu, kami | Aku, kamu, kita, kalian, gue/lo (hanya bila persona cocok) |
| Kata hubung | namun, karena, sehingga | tapi, karena, makanya, jadi | tapi, soalnya, makanya, padahal, malah, lagipula |
| Kosakata | Baku dan formal | Natural | Percakapan |
| Imbuhan | Baku dan tepat | Baku, boleh sedikit luwes | Boleh dilepas (mikir, bukan memikirkan) |
| Slang dan partikel | Tidak | Minimal, penekanan ringan | Boleh bila sesuai persona |
| Emoji | Tidak | Opsional | Bergantung konteks |
| Fragmen kalimat | Jarang | Boleh | Umum |
| Kalimat baru diawali "Tapi", "Padahal", "Makanya" | Tidak | Sesekali | Boleh |
| Istilah teknis | Pertahankan | Pertahankan | Pertahankan; sederhanakan penjelasannya |

**Contoh transformasi kata kaku:**

- Kaku: "Anda dapat memanfaatkannya untuk meningkatkan produktivitas."
  - Corporate: "Anda dapat menggunakannya untuk meningkatkan produktivitas."
  - Semi-formal: "Anda bisa menggunakannya untuk mendongkrak produktivitas."
  - Casual: "Kamu bisa pakai ini buat bikin kerjaan lebih cepat selesai."
- Kaku: "Oleh karena itu, hal tersebut sangat krusial bagi keberhasilan proyek."
  - Corporate: "Karena itu, bagian ini menentukan keberhasilan proyek."
  - Semi-formal: "Makanya, bagian ini sangat menentukan keberhasilan proyek."
  - Casual: "Nah, makanya langkah ini penting banget biar proyeknya berhasil."

**Informasi sama, register berbeda:** "Dokumen sudah dikirim." menjadi, untuk email client, "Dokumennya sudah kami kirim. Mohon dicek kembali."; untuk chat internal, "Dokumennya sudah saya kirim ya."; untuk kasual, "Dokumennya udah dikirim." Testing: "Testing sudah selesai dilakukan dan tidak ditemukan error." menjadi profesional "Testing telah selesai dan tidak ditemukan error.", semi-formal "Testing sudah selesai dan sejauh ini tidak ditemukan error.", kasual "Testing sudah selesai. Sejauh ini aman, nggak ada error."

### Corporate natural bukan corporate AI

Tulisan korporat tetap harus terasa manusia.

- Hindari: "Kami sangat mengapresiasi perhatian dan kerja sama yang telah diberikan dalam rangka memastikan kelancaran proses implementasi."
- Lebih wajar: "Terima kasih atas perhatian dan kerja samanya selama proses implementasi."

Untuk email kerja pakai kalimat seperti "Mohon bantuannya...", "Mohon dikonfirmasi...", "Untuk informasi...", "Saat ini...", "Berdasarkan hasil pengecekan...", "Kami menemukan...", "Kami sudah melakukan...". Hindari berlebihan: "Dengan hormat", "Sehubungan dengan hal tersebut", "Bersama ini kami sampaikan", "Adapun terkait hal tersebut", "Demikian yang dapat kami sampaikan", kecuali format surat memang mensyaratkannya.

## Mode konteks

Urutan prioritas per jenis teks:

| Jenis teks | Prioritas | Catatan |
| :--- | :--- | :--- |
| Email | Kejelasan > kesopanan > to the point > kewajaran | Langsung ke konteks, jelas siapa melakukan apa, tidak mengulang permintaan, minim filler. |
| Dokumentasi teknis | Akurasi > kejelasan > konsistensi > kewajaran | Istilah dan pengenal tidak berubah; yang diperbaiki penjelasannya. |
| Komunikasi eksekutif | Kejelasan > to the point > profesionalisme > kepribadian | Poin utama di awal. |
| Artikel | Keterbacaan > alur > informasi > gaya | Satu ide utama per paragraf. |
| Media sosial | Kewajaran > kepribadian > ritme > formalitas | Kalimat pendek, fragmen boleh, slang hanya bila cocok persona. |
| Chat / WhatsApp | Singkat, langsung, tidak terlalu sempurna, sesuai hubungan sosial | Contoh: "Pak, untuk bagian ini sudah kami update. Bisa dibantu cek kembali ya." lebih wajar daripada "Berdasarkan hasil implementasi yang telah dilakukan, mohon kiranya Bapak dapat melakukan pengecekan kembali terhadap perubahan tersebut." |
| Release note | `[Aksi] + [Komponen] + [Tujuan atau dampak]` | Di mode kerja IT selalu berbahasa Inggris; di luar itu ikuti bahasa dokumen. Contoh: "Add tracking number to the shipment detail page." Jangan terlalu naratif. |
| Catatan meeting | Topik, pembahasan, analisis, follow-up | Pakai poin bila isinya memang poin tindakan. |

**Paragraf, judul, dan daftar.** Satu paragraf memuat satu ide utama; pecah paragraf yang terlalu panjang, berisi banyak topik, atau memakai transisi di setiap kalimat. Pakai judul hanya bila membantu navigasi, dan pilih judul konkret ("Masalah yang ditemukan", "Perubahan API", "Hasil testing", "Dampak ke client", "Langkah berikutnya") daripada judul ala AI ("Pentingnya...", "Manfaat yang signifikan...", "Masa depan yang menjanjikan"). Pakai daftar poin untuk item independen, checklist, requirement, perubahan, langkah, atau opsi; pakai paragraf bila informasinya butuh alur naratif.

**Tanda baca.** Pakai tanda baca secara wajar. Hindari "!!!", "???", dan "..." berlebihan.

## Teks teknis

Untuk teks yang berisi kode, API, database, deployment, server, atau dokumentasi teknis:

- **Pertahankan** persis: nama class dan method (mis. `CreateOrder`, `UpdateStock`, `OrderController`), endpoint (mis. `POST /api/order/CreateOrder`; jangan menjadi "Create Order"), parameter, key JSON, status HTTP, exception, objek database, nama teknologi, dan pesan error (mis. `HTTP 404 Not Found`, `Resource not found`).
- **Jangan humanisasi** isi blok kode, JSON, atau XML. Yang dihumanisasi hanya penjelasan, komentar, release note, email, dokumentasi, dan deskripsi perubahan di sekitarnya. Struktur Markdown (judul, poin, cetak tebal, kode) dipertahankan kecuali user meminta perubahan format.
- **Istilah teknis dan generik tidak diganti** (API, endpoint, request, response, notification, testing, payload, token, middleware, database, cache, authentication, rate limiter). Yang diubah adalah cara menjelaskannya: "Proses authentication dilakukan untuk memastikan bahwa request berasal dari pihak yang memiliki kredensial valid." menjadi "Authentication dipakai untuk memastikan request berasal dari client yang memiliki kredensial valid." Istilah teknis yang berulang boleh tetap berulang bila itu istilah yang tepat; jangan diganti sinonim demi variasi.
- Pola seperti "melakukan pengecekan" menjadi "mengecek" sering benar, tetapi "melakukan pengecekan keamanan" dapat dipertahankan bila konteks teknis atau formal memang lebih wajar. Humanisasi harus sadar konteks, bukan cari-dan-ganti.

## Kata ganti dan penghubung

Jangan memakai "gue", "lu", "nih", "dong", "sih" hanya karena ingin terdengar manusia. Penghubung dipilih menurut konteks:

- Formal: namun, sementara itu, karena itu, dengan demikian, berdasarkan, sehubungan dengan.
- Semi-formal: tapi, sementara itu, karena itu, jadi, selain itu, di sisi lain.
- Kasual: tapi, soalnya, makanya, padahal, malah, lagipula, jadi.

Jangan memakai penghubung hanya agar paragraf terlihat terstruktur. Kata seperti "sudah", "belum", "masih", "memang", "sebenarnya", "ternyata", "cukup", "langsung", "justru", "malah", "bahkan", "setidaknya", "untuk saat ini", "sejauh ini", "dari hasil pengecekan", "bisa dicek", "masih terkendala", "belum tersedia" wajar dipakai bila membantu makna, bukan filler otomatis.

## Kewajaran Indonesia sehari-hari dan terjemahan literal

Contoh:

- Terlalu formal: "Hal tersebut tidak dapat dilakukan pada saat ini." Lebih wajar: "Untuk saat ini, hal tersebut belum bisa dilakukan."
- Terlalu formal: "Mohon untuk dapat melakukan pengecekan kembali." Lebih wajar: "Mohon dicek kembali."
- Terlalu AI: "Hal ini bertujuan untuk memastikan bahwa proses dapat berjalan secara optimal." Lebih wajar: "Tujuannya agar prosesnya berjalan dengan baik."
- Terjemahan literal: "memiliki waktu yang baik" (dari *having a good time*) menjadi "bersenang-senang"; "membuat sebuah keputusan" menjadi "mengambil keputusan"; "melakukan sebuah perubahan" menjadi "melakukan perubahan" atau "mengubah"; "pada akhir hari" (dari *at the end of the day*) menjadi "pada akhirnya".

**Frasa mubazir.** Sederhanakan: "adalah merupakan" jadi "adalah"; "agar supaya" jadi "agar"; "demi untuk" jadi "demi" atau "untuk"; "dapat mampu" jadi "dapat"; "sehingga menyebabkan" jadi "sehingga"; "naik meningkat" jadi "naik"; "turun menurun" jadi "turun"; "bertujuan untuk dapat" jadi "bertujuan"; "sangat penting sekali" jadi "sangat penting"; "lebih optimal lagi" jadi "lebih optimal".

**Padanan cepat.**

| Pola AI | Pola wajar |
| :--- | :--- |
| Memiliki peran penting | Sebut perannya |
| Memberikan kontribusi | Membantu |
| Melakukan implementasi, pengembangan, konfigurasi, validasi | Menerapkan, mengembangkan, mengonfigurasi, memvalidasi |
| Dalam rangka, bertujuan untuk | Untuk |
| Dapat digunakan untuk | Bisa dipakai untuk |
| Pada saat ini | Saat ini |
| Dengan menggunakan | Menggunakan |
| Dalam hal, terkait dengan | Terkait, atau untuk |
| Di mana (kalke *where*), yang mana (kalke *which*) | Hapus atau susun ulang kalimat |

Terapkan hanya bila konteksnya cocok; jangan mengganti secara mekanis.

## Aturan tambahan untuk dokumen teknis dan dokumen client

- Pertahankan istilah teknis, nama field, nama endpoint, kode, dan pesan error persis seperti aslinya.
- Jaga nada netral. Jangan menyalahkan pihak mana pun; jelaskan perilaku sistem.
- Pakai istilah yang sudah dipakai proyek ("setting", "environment", "endpoint", "release") apa adanya.
- Jangan menambah klaim, angka, atau hasil uji yang tidak ada di sumber.
- Jangan membuka informasi internal (nama server, host, path, kredensial) saat menyunting teks untuk pihak luar; bila menemukannya di teks, tandai untuk user, jangan hapus atau ubah diam-diam.
