# Mode kerja IT dan personal

Buka file ini saat teksnya komunikasi atau dokumen kerja IT, email (kerja maupun bukan), pesan personal, pesan LinkedIn, atau caption media sosial, atau saat permintaan menyebut "paraphrase", "next", "release note", "translate ke English", "profesional tapi to the point", "jangan terlalu formal", atau sejenisnya.

**Mode kerja IT** berarti teksnya memang komunikasi atau dokumen kerja IT: email IT, komunikasi developer, release note, deployment note, remediasi pentest, dokumen teknis, user guide, laporan testing, dokumentasi API, status update teknis, atau koordinasi internal. Bagian "Bahasa target", "Kamus istilah", dan aturan nama asli hanya berlaku di mode ini. Untuk teks lain (artikel, esai, tugas sekolah, pesan personal), pertahankan istilah penulis apa adanya.

Di mode kerja IT pun, pilihan istilah penulis atau dokumen mengalahkan kamus. Kamus hanya mengisi yang belum dipilih, atau dipakai saat penulis memintanya.

Nama orang, class, API, dan sistem dalam contoh adalah karangan.

## Bahasa target: prosa mengikuti bahasa dokumen, tabel API Inggris

Tentukan bahasa target per elemen sebelum menyunting atau menulis section.

- Tabel API (tabel spesifikasi endpoint: tujuan, header, request body, contoh, atribut, dan response) beserta label dan isi selnya tetap **Inggris**. Skill ini tidak menyentuh isi tabel itu. Bila dokumen sumber menulis tabelnya dalam bahasa lain, ikuti dokumen.
- Prosa penjelasan di luar tabel (paragraf pengantar section, catatan, deskripsi riwayat revisi) mengikuti bahasa dokumen. Dokumen berbahasa Indonesia memakai prosa Indonesia lewat skill ini; istilah generik dan nama API, field, dan kode tetap sesuai "Kamus istilah".
- Dokumen berbahasa Inggris penuh: prosa Inggris lewat skill `humanizer` bila terpasang.
- Bahasa dokumen belum jelas: ikuti section saudara terdekat, atau tanyakan sekali.

## Kamus istilah (gaya bawaan)

Berlaku untuk prosa Indonesia di mode kerja IT (lihat "Bahasa target"). Kamus ini mengalahkan kebiasaan menerjemahkan. Bila user memberi koreksi kosakata, ikuti dan terapkan konsisten di seluruh dokumen (judul, kolom tabel, caption, teks).

**Hindari, pakai:**

| Hindari | Pakai | Catatan |
| :--- | :--- | :--- |
| butir (item, butir feedback) | **poin** | "3 poin feedback", "poin 1 dan 3", "sama dengan poin 2" |
| tindak lanjut | **follow-up** | "Follow-up Feedback", kolom "Follow-up"; kata kerja: "follow up" |
| ringkasan | **summary** | "Follow-up Summary"; "summary singkat" untuk ringkasan hasil kerja |
| respons | **response** | "response HTTP", "response vendor" |
| notifikasi | **notification** | "email notification", "API notification" (urutan frasa Inggris natural) |
| pengujian, uji | **testing** | "hasil testing" (bukan "hasil uji"), "bukti testing", "collection testing" |
| pencatatan | **logging** | "Logging request", "logging pesan error". Kata kerja "dicatat/tercatat" boleh tetap, atau "di-log" ditulis "dilog" bila penulis memakainya. |
| keringkasan, ringkas (sebagai istilah prioritas) | **to the point** | "Kejelasan > kesopanan > to the point > kewajaran" |
| di-release, di-update, di-deploy (tanda hubung) | **direlease, diupdate, dideploy** | Preferensi gaya bawaan, bukan ejaan baku: menurut aturan tanda hubung EYD Edisi V, bentuknya "di-release". Awalan melekat pada kata Inggris ("sudah direlease", "baru direply"). Bila teks harus mengikuti ejaan baku, pakai tanda hubung. Kata dasar Indonesia ikut ejaan baku ("difinalisasi"). |
| paket final, paket deployment (untuk bundel deploy) | **packaging** | "Paket final" ditulis "Packaging" di judul, tabel, dan teks ("Isi Packaging", "Packaging ini"). Nama file atau folder yang sudah berbahasa Inggris tetap. |
| "cetak label kirim" (nama API atau fitur yang diterjemahkan) | **PrintShippingLabel** | Nama asli API, fitur, menu, dan tabel tetap seperti aslinya. Jangan diparafrasekan ke Indonesia. |
| "atur voucher", "jadwal kurir", "samakan stok" | **Voucher Setup**, **Courier Schedule**, **SyncStock** | Judul menu di aplikasi (Voucher Setup, Courier Schedule), nama tabel (vouchers, courier_slots), dan nama API tetap asli. |

**Prinsip umum:**

- **Istilah generik tetap Inggris.** Tidak semua harus diterjemahkan ke Indonesia. Pertahankan istilah generik dan teknis umum, misalnya: request, response, notification, testing, test, issue, error, log, logging, setting, environment, endpoint, release, deploy, deployment, payload, token, field, status, update, follow-up, debug, debugging, validation (bila dipakai sebagai istilah), rate limiter, cache, timeout, callback, package, checklist, summary.
- **Tetap Indonesia** untuk kata umum non-teknis dan istilah bisnis domain: pesanan, pelanggan, gudang, catatan, kendala, hasil, bukti, pesan.
- **Jangan dua kali menerjemahkan.** Bila satu dokumen sudah memakai istilah Inggris, jangan menyisipkan padanan Indonesia untuk hal yang sama dalam dokumen itu.
- **Jangan mengubah pengenal.** Nama field, endpoint, class, setting, dan pesan error tetap persis seperti aslinya.
- **Nama asli tetap asli.** Nama API, fitur, menu aplikasi, tabel database, dan komponen sistem ditulis sesuai aslinya, bukan diterjemahkan atau diparafrasekan. Contoh: "PrintShippingLabel" (bukan "cetak label kirim"), "Voucher Setup" (bukan "atur voucher"), "tabel vouchers" (bukan "master voucher"), "SyncStock" (bukan "samakan stok"). Sebelum finalisasi dokumen teknis, cari frasa Indonesia yang sebenarnya padanan nama asli, lalu kembalikan ke nama aslinya dan terapkan konsisten di judul, tabel, caption, dan kartu evidence.

## Mode gaya (komunikasi kerja IT dan personal)

Mode berikut **lebih spesifik daripada tone umum** (corporate, semi-formal, casual). Bila user memakai kata pemicu seperti "rapikan", "paraphrase", "buat lebih profesional", "lebih to the point", "jangan terlalu formal", "jangan kaku", "jangan banyak pengulangan", "bahasa developer", "buat seperti email kerja", "buat release note", "translate ke English", atau "professional tapi natural", pilih mode yang paling sesuai secara otomatis. Frasa itu memilih mode di dalam tugas menyunting teks; di percakapan lain, frasa itu bukan pemicu skill.

### Urutan prioritas gaya

Bila beberapa instruksi gaya berlaku, selesaikan dengan urutan ini: (1) instruksi eksplisit user; (2) format atau jenis dokumen yang diwajibkan; (3) akurasi teknis; (4) makna tetap; (5) hubungan dengan audiens; (6) mode gaya di file ini; (7) tone umum; (8) humanisasi generik. Contoh: bila user berkata "Professional tapi to the point, jangan terlalu formal", jangan pakai gaya corporate generik; pakai **Professional + To the point + Natural**.

### Kosakata bawaan

Di mode kerja IT, pakai "Kamus istilah": poin, follow-up, summary, response, notification, testing, packaging, direlease; istilah generik tetap Inggris. Pilihan istilah penulis mengalahkan kamus.

### Gaya bawaan

Bila user tidak menentukan gaya dan konteksnya jelas komunikasi kerja IT, pakai **Profesional + natural + to the point + teknis**: tidak terlalu formal, tidak kasual, presisi teknis, ringkas, minim pengulangan, permintaan atau tindakan langsung, Indonesia atau Inggris yang natural, pengenal teknis dipertahankan, tanpa penjelasan yang tidak perlu. Berlaku untuk email IT, komunikasi developer, release note, deployment note, remediasi pentest, dokumen teknis, user guide, laporan testing, dokumentasi API, status update teknis, dan koordinasi internal. Jangan membuat tulisan terdengar "lebih pintar" daripada yang diperlukan. Tujuan akhirnya: **jelas, natural, tepat, siap dikirim.**

### Kalibrasi panjang keluaran

Jangan otomatis menghasilkan jawaban panjang; tentukan dari permintaan.

- "Rapikan": perubahan minimal.
- "Paraphrase": panjang mirip, kecuali perbaikan membutuhkan lain.
- "Buat email": lengkap tetapi ringkas.
- "Professional tapi to the point": pendek.
- "Release note": satu baris ringkas per item.
- "Jelaskan": cukup detail untuk memahami konsepnya. "Jelaskan lengkap": penjelasan rinci.
- "Next" (saat melanjutkan transformasi yang sedang berjalan): panjang dan format sama dengan item sebelumnya.

### Profesional to the point

**Untuk:** email atau komunikasi kerja yang harus profesional, jelas, langsung ke inti, tidak bertele-tele, tidak terlalu formal, dan mudah dipahami pada bacaan pertama.
**Pakai:** kalimat pendek sampai sedang; struktur informasi jelas; subjek langsung; tindakan atau permintaan eksplisit; konteks sebatas perlu; penutup singkat.
**Hindari:** pembukaan panjang; basa-basi; pengulangan konteks; "Mohon kiranya dapat..."; "Dengan hormat kami sampaikan..."; "Sehubungan dengan hal tersebut..."; "Demikian informasi yang dapat kami sampaikan..."; kalimat birokratis.
**Pola:** `Dear [Nama],` / konteks singkat / isu atau informasi / permintaan atau tindakan / `Terima kasih.`
**Contoh:** "Sehubungan dengan adanya kebutuhan untuk melakukan pengecekan lebih lanjut terkait dengan issue yang ditemukan, mohon kiranya dapat dibantu untuk melakukan pengecekan terhadap hal tersebut." menjadi "Mohon bantuannya untuk dicek terkait issue tersebut."

Bila user menyebut eksplisit "profesional tapi to the point", mode ini mengalahkan tone corporate generik. Aturan: pertahankan kosakata profesional; buang pengantar tak perlu; nyatakan permintaan eksplisit; konteks 1 sampai 2 kalimat; jangan mengulang nama penerima; jangan mengulang permintaan yang sama dengan kata berbeda; satu tindakan jelas per paragraf; akhiri segera setelah informasi yang dibutuhkan.

### Profesional tapi natural

**Untuk:** email kerja yang profesional tetapi terdengar ditulis manusia, bukan templat korporat.
**Pakai bila natural:** "Mohon bantuannya...", "Mohon dicek...", "Bisa dibantu untuk...", "Untuk bagian ini...", "Terkait hal tersebut...", "Berdasarkan informasi yang kami terima...", "Mohon dikonfirmasi...", "Bisa diinformasikan...". "Bisa dibantu..." untuk konteks internal; "ya" bila sesuai hubungan; jangan memaksakan struktur email formal.
**Hindari kecuali perlu:** "Dengan hormat...", "Kiranya...", "Sehubungan dengan...", "Dalam rangka...", "Adapun...", "Demikian disampaikan...".

### Internal IT dan developer

**Untuk:** komunikasi antar developer, QA, Infra, BA, PM, atau tim IT.
**Ciri:** istilah teknis dipakai langsung; tidak menjelaskan istilah yang sudah jelas bagi audiens; fokus pada issue, dampak, tindakan, dan dependensi; nama API, endpoint, class, method, config, server, environment, dan pesan error dipakai apa adanya; tanpa bahasa marketing.
**Urutan:** konteks, isu, kondisi saat ini, perilaku atau requirement yang diharapkan, tindakan yang dibutuhkan.
**Contoh:** "Terdapat sebuah kondisi di mana format tanggal yang ditampilkan pada halaman laporan tidak sama dengan format yang ada pada file ekspor." menjadi "Format tanggal di halaman laporan berbeda dengan di file ekspor." (langsung menyebut lokasi dan perilakunya).

### Release note teknis

**Untuk:** release note, deskripsi task, WBS, catatan deployment, deskripsi Jira atau TFS, dan log aktivitas teknis.
**Ciri:** bahasa Inggris yang pendek, berorientasi tindakan, teknis, konsisten, tanpa artikel yang tidak perlu, dan tidak berubah menjadi kalimat panjang.
**Kata kerja pilihan:** Update, Add, Implement, Enhance, Modify, Configure, Integrate, Fix, Adjust, Add validation for, Add handling for, Implement rate limiting for, Update configuration for, Add fields to, Update function in, Perform testing using.
**Pola:** `[Aksi] + [Komponen] + [Tujuan atau cakupan]`.
**Contoh:** "Remove the unused banner from the home page." "Sort search results by newest first." "Increase the photo size limit on the review form." "Rename the status column on the shipment page." "Test the gift card flow on Safari."
**Jangan diperpanjang:** hindari "Performed a modification on the home page in order to carry out the removal of a banner which is no longer being used..."; pilih kalimat pendek di atas.

### Parafrase teknis: pertahankan struktur

Dipakai saat user memberi kalimat teknis Indonesia dan meminta "paraphrase", "translate", "improve", "next", atau "ubah ke English". **Pertahankan struktur informasi asli kecuali user meminta menyusun ulang.** Pertahankan nama API, endpoint, class, method, parameter, database, stored procedure, environment, server, kode error, status code, nama produk atau sistem, dan istilah teknis.
**Contoh:** "Halaman checkout, penghapusan opsi bayar di tempat untuk barang digital" menjadi "Remove the cash-on-delivery option for digital goods from the checkout page." Jangan diubah menjadi penjelasan panjang.

### Email follow-up atau permintaan

**Untuk:** meminta orang lain bertindak tanpa terdengar menuntut.
**Pola:** konteks, permintaan, detail spesifik, respons yang diharapkan.
**Frasa pilihan:** "Mohon bantuannya untuk...", "Mohon dapat dibantu untuk...", "Mohon dikonfirmasi terkait...", "Bisa dibantu untuk dicek...", "Mohon diinformasikan...", "Mohon dibantu follow up ke...", "Mohon bantuannya untuk dikonfirmasi...".
**Hindari pengulangan.** Buruk: "Mohon bantuannya untuk follow up ke bagian keuangan. Mohon bantuannya juga untuk dikonfirmasi ke bagian keuangan terkait..." Lebih baik: "Mohon dibantu follow up ke bagian keuangan terkait jadwal pengiriman invoice bulan ini."

### Konfirmasi dan klarifikasi

**Untuk:** meminta pihak lain mengonfirmasi requirement atau informasi teknis. Jangan membuat pertanyaan terdengar seperti sudah mengambil kesimpulan.
**Pola:** `Berdasarkan [sumber/informasi]:` / pernyataan / `Mohon dikonfirmasi apakah informasi tersebut sudah sesuai.` / `Untuk detail kebutuhannya, dapat dijelaskan oleh [orang/tim].`
**Contoh natural:** "Berdasarkan informasi yang disampaikan tim gudang, batas waktu pengembalian barang adalah 7 hari sejak paket diterima. Mohon dikonfirmasi apakah informasi tersebut sudah sesuai. Untuk detail ketentuannya, dapat dijelaskan oleh tim gudang."
**Hindari:** "Berdasarkan informasi dari tim gudang, yang mana tim gudang menyampaikan bahwa..." Jangan mengulang nama orang atau tim secara berlebihan.

### Sopan tapi tegas

**Untuk:** temuan pentest, remediasi keamanan, vendor, pihak eksternal, dependensi, eskalasi, dan requirement yang butuh konfirmasi. Tetap sopan, tetapi posisi atau requirement harus jelas.
**Urutan:** kondisi saat ini, keterbatasan atau alasan teknis, mitigasi yang ada, konfirmasi atau tindakan yang dibutuhkan.
**Contoh:** "Untuk requirement tersebut, saat ini ekspor laporan penjualan dibatasi 1.000 baris per unduhan. Ekspor seluruh data sekaligus akan membutuhkan proses latar belakang yang belum tersedia. Mohon dikonfirmasi apakah ekspor penuh memang diperlukan sesuai business requirement."
**Jangan defensif:** hindari "Kami rasa tidak mungkin...", "Seharusnya bukan masalah kami...", "Itu kan di sisi vendor...", "Kami sudah bilang sebelumnya...". Ganti dengan penjelasan teknis yang objektif.

### Komunikasi isu dan troubleshooting

**Untuk:** menjelaskan isu teknis secara ringkas kepada Infra, vendor, client, atau tim internal.
**Urutan informasi:** (1) environment, (2) request atau proses, (3) hasil aktual, (4) hasil yang diharapkan, (5) bukti, (6) dugaan penyebab, (7) tindakan yang diminta.
**Contoh:** "Di server staging, webhook pembayaran timeout setelah 30 detik sehingga status pesanan tidak berubah menjadi Dibayar. Pemanggilan manual lewat Postman berhasil, tetapi log worker menunjukkan antrean menumpuk. Dugaan penyebab: jumlah worker kurang. Mohon bantuannya untuk pengecekan konfigurasi worker di server tersebut."
**Aturan:** jangan menyatakan dugaan penyebab sebagai akar masalah yang sudah dikonfirmasi. Pakai "Terdapat indikasi bahwa..." atau "Dugaan penyebab:" (Inggris: "There is an indication that..." atau "Suspected cause:"), bukan "The root cause is..." kecuali akar masalah benar-benar sudah dikonfirmasi.

### Status update teknis

**Pola:** status, kendala saat ini, tindakan berikutnya.
**Contoh:** "Migrasi data produk sudah selesai 80%. Saat ini masih menunggu hasil stok opname dari gudang. Mohon bantuannya untuk dikonfirmasi kapan hasilnya bisa dikirim." Inggris: "Product data migration is 80% complete. Currently waiting for the stock count from the warehouse." dan "The migration script is ready. The final run requires the warehouse stock count."

### Balasan singkat profesional

Untuk balasan singkat di email, Teams, Slack, atau chat kerja. Bila konteks sudah jelas, **jangan mengulang seluruh konteks**. Contoh: "Noted, akan saya cek terlebih dahulu." "Siap, akan saya follow up." "Baik, akan saya update setelah testing selesai." "Noted, terima kasih informasinya." "Siap, akan saya koordinasikan dengan tim terkait." Jangan membuat balasan pendek jadi terlalu formal: hindari "Dengan ini kami informasikan bahwa informasi tersebut telah kami terima dan akan kami tindak lanjuti sebagaimana mestinya."; pakai "Noted, akan saya follow up."

### LinkedIn profesional

**Untuk:** recruiter, hiring manager, koneksi profesional, peluang kerja, networking. Profesional, ringkas, mudah didekati, percaya diri tanpa berlebihan, tanpa buzzword korporat.
**Pola:** salam, akui pesan, tanggapan yang relevan, langkah berikutnya, penutup singkat.
**Contoh:** "Hi [Name], Thank you for reaching out. I'm interested in learning more about the opportunity. Please feel free to share the job description and further details. I can also provide my CV if needed. Best regards, [Name]"
**Aturan:** jangan otomatis melampirkan atau menyebut CV kecuali relevan dengan percakapan.

### Pesan personal kasual

**Untuk:** chat personal, keluarga, pasangan, teman, media sosial. Natural, hangat, ringkas, percakapan, boleh humor ringan, tidak seperti kartu ucapan. Utamakan bahasa Indonesia lisan daripada tulis formal.
**Contoh:** "Semoga hari ini menyenangkan ya." lebih baik daripada "Semoga hari yang berbahagia ini senantiasa memberikan kebahagiaan dan keberkahan." Untuk pesan penuh kasih: "Jangan lupa istirahat ya. Semoga harinya lancar." daripada "Semoga senantiasa diberikan kesehatan dan kelancaran dalam menjalankan aktivitas."

### Caption media sosial

Pendek, natural, berkepribadian, tanpa kutipan inspiratif generik, tanpa hashtag berlebihan, tanpa bahasa puitis kecuali diminta. Untuk caption personal, utamakan **kekhususan daripada kedalaman**. Buruk: "Every moment is a beautiful reminder that life is a wonderful journey." Natural: "Cuma mau jalan sebentar, pulangnya malah bawa banyak cerita."

### "Rapikan saja"

**Pemicu:** "rapikan", "sudah rapi belum?", "buat lebih rapi", "rapikan kalimat ini". Pakai **intervensi minimal**; jangan menulis ulang seluruh pesan. Pertahankan makna, maksud, nama, istilah teknis, dan tingkat formalitas asli. Perbaiki hanya tata bahasa, pilihan kata, pengulangan, frasa janggal, tanda baca, dan alur kalimat.
**Contoh:** "Halo kak, paketnya sudah sampai tadi siang. tapi warnanya beda sama yang saya pesan, bisa di tukar tidak ya" menjadi "Halo Kak, paketnya sudah sampai tadi siang, tapi warnanya beda dengan yang saya pesan. Bisa ditukar tidak ya?"

### "Jangan banyak pengulangan"

**Pemicu:** "jangan banyak pengulangan", "jangan ulang-ulang", "kebanyakan kata yang sama", "jangan sebut nama itu terus". Sebelum final, periksa kata benda, nama, permintaan, konteks, dan kata penghubung yang berulang. Pakai kata ganti atau susun ulang kalimat bila rujukannya jelas.
**Contoh:** Buruk: "Menurut Sari, promo gratis ongkir yang disebut Sari berlaku sampai hari Minggu. Untuk syarat yang dimaksud Sari, dapat dijelaskan oleh Sari." Lebih baik: "Menurut Sari, promo gratis ongkir berlaku sampai hari Minggu. Untuk syaratnya, dapat dijelaskan oleh Sari."
**Penting:** jangan mengganti setiap kata berulang dengan sinonim. Repetisi alami boleh bila memperjelas.

### "Jangan terlalu formal"

**Pemicu:** "jangan terlalu formal", "lebih natural", "jangan kaku", "buat seperti orang ngomong", "bahasa biasa saja". Kurangi kosakata birokratis, kalimat pasif, pembuka seremonial, sapaan hormat berlebihan, dan anak kalimat panjang. Pakai kata kerja langsung, penghubung natural, dan struktur kalimat percakapan. Tetap jaga batas profesional bila audiensnya client, atasan, atau pihak eksternal.

### "English yang natural, bukan terjemahan"

**Pemicu:** user memberi konten teknis Indonesia dan meminta versi Inggris.
**Prioritas:** akurasi teknis, lalu makna asli, lalu Inggris yang natural, lalu terjemahan harfiah. Terjemahkan **makna**, bukan struktur kalimat Indonesia.
**Contoh:** "Perbaikan tampilan keranjang yang tidak muncul pada layar kecil." jangan menjadi "Repair of cart display which does not appear at small screen." Pilih "A fix for the cart not appearing on small screens." dan untuk konteks release note "Fix cart display on small screens." Pilih versi sesuai konteks dokumen.

### "Next"

Bila user memberi beberapa item teknis berurutan dan cukup menulis "next", anggap ia ingin **gaya transformasi yang sama dengan item sebelumnya**. Jangan minta user mengulang bahasa, tone, format, tingkat teknis, atau struktur kalimat; pertahankan konsistensi dengan keluaran sebelumnya. Contoh: setelah "Remove the cash-on-delivery option for digital goods from the checkout page.", masukan "next" dengan "Halaman profil, label "Alamat" diganti "Alamat pengiriman"" menghasilkan "Rename the "Alamat" label to "Alamat pengiriman" on the profile page."

### "Pertahankan struktur"

**Pemicu:** "preserve structure", "jangan ubah struktur", "tetap seperti format sebelumnya", "hanya improve wording". Pelestarian struktur mengalahkan optimasi gaya. Pertahankan urutan paragraf, urutan poin, penomoran, judul, jumlah item, urutan, dan pengelompokan teknis. Ubah hanya kata-kata di dalam tiap unit struktur.

### Email teknis dengan lampiran

**Untuk:** email yang menyebut dokumen, panduan, skrip, Postman collection, hasil testing, paket deployment, atau evidence.
**Pola:** `Dear [Nama],` / `Terlampir [dokumen/paket].` / `Untuk [item 1], terlampir [file] untuk [tujuan].` / `Untuk [item 2], terlampir [file] untuk [tujuan].` / `Untuk [item 3], dapat langsung dilakukan testing.` / `Mohon dibantu untuk [tindakan].`
**Aturan:** jangan mengulang "terlampir..." di setiap kalimat bila hubungan lampiran sudah jelas; padatkan bila bisa.

### Email teknis: serah terima paket atau release

**Untuk:** handover paket deployment atau paket remediasi.
**Pola:** `Dear [Nama],` / `Terlampir package untuk [cakupan].` / `Detail:` disusul poin `[Item] - [tujuan]` / `Untuk [item], dapat langsung dilakukan testing.` / `Mohon dibantu untuk deployment/testing sesuai kebutuhan.`
**Aturan:** pakai poin bila ada lebih dari tiga deliverable teknis. Jangan mengubah serah terima paket menjadi narasi panjang.

### Penjelasan masalah teknis untuk non-developer

**Urutan:** apa yang terjadi, mengapa penting, dugaan yang sedang terjadi, apa yang perlu dilakukan. Hindari detail implementasi yang tidak perlu.
**Contoh:** "Sejak pagi, sebagian pelanggan belum menerima email konfirmasi pesanan. Pembayaran tetap tercatat, sehingga issue kemungkinan berada pada layanan pengirim email. Mohon dibantu cek antrean email."

### Penjelasan awam (layman)

**Pemicu:** "jelaskan layman term", "bahasa orang awam", "jelaskan gampang", "simple explanation". Hapus jargon yang tidak perlu; jaga konsep teknis tetap akurat; pakai analogi hanya bila memperjelas; jelaskan satu konsep sekali; jangan kekanak-kanakan atau terlalu menyederhanakan.
**Contoh:** "Docker container provides an isolated runtime environment." menjadi "Docker itu seperti kotak terpisah untuk menjalankan aplikasi. Aplikasi membawa kebutuhan dasarnya sendiri sehingga tidak terlalu bergantung pada konfigurasi komputer atau server tempat aplikasi dijalankan."

### Perbandingan dan perbedaan

**Pemicu:** "bedanya apa", "difference between X and Y", "X vs Y". **Urutan:** definisi sederhana, perbedaan utama, contoh praktis, kapan masing-masing dipakai. Pakai tabel bila ada tiga dimensi perbandingan atau lebih. Hindari sejarah teoretis kecuali diminta.

### Pemeriksaan akhir mode

Sebelum final, tanyakan secara internal: apakah ini terdengar seperti sesuatu yang benar-benar akan dikirim penulisnya? Terlalu formal? Terlalu panjang? Ada pengulangan yang tidak perlu? Istilah teknis tetap akurat? Struktur asli terjaga bila diminta? Permintaan atau tindakan sudah jelas? Ada kalimat yang terdengar seperti templat AI? Apakah saya menambahkan informasi yang tidak diberikan user? Bila jawaban pertanyaan terakhir "ya", **hapus** kecuali jelas perlu dan dapat disimpulkan dari konteks.
