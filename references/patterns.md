# Katalog pola: penjelasan dan contoh

Buka file ini saat sebuah pola di `SKILL.md` butuh penjelasan, syarat kapan dipertahankan, atau contoh sebelum dan sesudah. Nomor dan nama pola sama dengan di `SKILL.md`.

Contoh teknis memakai domain toko online dan data karangan. Keterangan miring dalam tanda kurung adalah syarat pemakaian contoh, bukan bagian hasil.

## Kenapa teks AI terdengar begitu

Model bahasa memilih kata yang paling cocok untuk pembaca paling luas. Penulis manusia memilih untuk satu pembaca dan satu topik, sehingga pilihannya lebih tidak rata dan lebih spesifik. Setiap pola di katalog adalah satu bentuk dari pilihan "aman" itu: pementasan (sinyal penting tanpa fakta), ritme berdasarkan aturan, inflasi, format berdasarkan aturan, sisa chat, dan pembaca yang salah. Kebiasaan kata berubah tiap versi model; kebiasaan struktur bertahan, jadi struktur ada di urutan atas.

Dua aturan turunan. Pertama, setiap kalimat yang dipertahankan harus menambah sesuatu yang belum dimiliki pembaca. Kedua, sebuah pola dihitung sesuai seberapa jarang penulis yang cermat melakukannya dengan sengaja. Pola bernomor 1 sampai 5 cukup memicu suntingan pada satu kemunculan. Pola bertanda *lemah sendirian* baru disunting bila ada pola lain di bagian yang sama.

## A. Pementasan, bukan pernyataan

Ini pola terkuat dan tersering. Sunting pada satu kemunculan.

### 1. Bukan X, melainkan Y

**Cari:** bukan hanya X, melainkan Y; tidak hanya X, tetapi juga Y; bukan sekadar / bukan cuma X; ini bukan X, ini Y; kontras yang dipecah ("Ini bukan berarti X. Ini berarti Y."); ekor negatif singkat ("..., tanpa menebak-nebak").
**Masalah:** Separuh negatif menyebut hal yang tidak pernah diklaim siapa pun, sehingga separuh positif terdengar lebih besar. Bobot bertambah, klaim tidak. Nyatakan poinnya langsung. Pertahankan kontras hanya bila separuh negatifnya mengoreksi keyakinan yang benar-benar dipegang pembaca, atau bila kedua separuhnya memuat informasi.
**Sebelum:**
> Fitur ini bukan sekadar pencatat log, melainkan fondasi seluruh proses audit.
**Sesudah:**
> Fitur ini mencatat log yang dipakai dalam proses audit.
**Sebelum (dipecah):**
> Ini tidak berarti semua opsi sama baiknya. Ini berarti tidak ada sistem yang memastikan opsi mana yang benar.
**Sesudah:**
> Tidak ada sistem yang memastikan opsi mana yang benar, meski konsekuensi tiap opsi berbeda.

### 2. Penutup satu baris dan fragmen dramatis

**Cari:** paragraf satu kalimat yang mengulang paragraf sebelumnya; "Itulah kuncinya."; "Inilah yang membuat perbedaan."; "Dan itu penting."; penutup yang sama di beberapa bagian; kalimat setelah contoh yang menyebut apa yang baru ditunjukkan ("Ini menunjukkan pentingnya..."); deretan fragmen ("Tanpa jeda. Tanpa kompromi.").
**Masalah:** Baris itu meminta pembaca berhenti pada klaim alih-alih menambahnya. Satu kalimat pendek boleh menekankan bila membawa fakta baru. Hapus penutup yang mengulang. Gabungkan deretan fragmen menjadi satu kalimat dengan klaim spesifik.
**Sebelum:**
> Cache memangkas pekerjaan berulang. Itulah keunggulan sesungguhnya.
>
> Retry menutupi gangguan singkat. Itulah keunggulan sesungguhnya.
**Sesudah:**
> Cache memangkas pekerjaan berulang. Retry menutupi gangguan singkat.

### 3. Ungkapan yang terdengar dalam

**Cari:** pada dasarnya, pada intinya, sejatinya, hakikatnya, kunci utama, jantung dari, hal yang benar-benar penting, di balik layar (kiasan), X adalah bahasa dari Y.
**Masalah:** Poin biasa didandani sebagai kebenaran tersembunyi. Ganti dengan klaim spesifiknya.
**Sebelum:**
> Pada intinya, yang terpenting adalah kesiapan organisasi.
**Sesudah:**
> Hasilnya banyak bergantung pada kesiapan organisasi mengubah kebiasaan kerja.

### 4. Pengantar berlebih sebelum poin

**Cari:** Mari kita bahas, mari kita bedah, perlu diketahui bahwa, perlu dicatat bahwa, patut diingat, berikut adalah, tanpa basa-basi lagi, yuk, jujur saja, sebenarnya.
**Masalah:** Penulis mengumumkan poin atau mementaskan kejujuran alih-alih menyampaikannya. Hapus pengantarnya, bukan cuma nadanya. "Jujur saja" di dalam kalimat santai itu wajar; yang bermasalah adalah pembuka berdiri sendiri sebelum klaim rutin.
**Sebelum:**
> Mari kita bahas cara kerja cache di Next.js. Berikut hal yang perlu Anda ketahui.
**Sesudah:**
> Next.js menyimpan data di beberapa lapis: memoization request, data cache, dan router cache. *(Hanya bila rinciannya ada di sumber.)*

### 5. Membantah pihak yang tidak ada

**Cari:** ini bukan tentang X, saya tidak mengatakan bahwa, bukan berarti, tentu saja ada yang berpendapat, mungkin terlintas untuk, cara yang menggoda adalah.
**Masalah:** Teks menjawab keberatan atau menolak opsi yang tidak muncul di tempat lain, biasanya sisa draf sebelumnya. Hapus pembelaan itu; bila memuat klaim nyata, nyatakan klaimnya. Pertahankan keberatan yang disebut sumbernya atau dijawab tuntas, dan opsi yang memang akan dipertimbangkan pembaca.
**Sebelum:**
> Ini bukan soal panjang prompt, dan bukan berarti dokumentasi tidak penting. Yang menentukan adalah apakah agen bisa memakai instruksi saat bertindak.
**Sesudah:**
> Yang menentukan adalah apakah agen bisa memakai instruksi saat bertindak.

## B. Ritme berdasarkan aturan

### 6. Tiga serangkai paksa

**Masalah:** Gagasan datang bertiga supaya terdengar lengkap, padahal maknanya tidak bertiga. Bisa berupa satu kalimat ("efisien, efektif, dan optimal"), tiga contoh paralel, atau tiga fakta pendek diikuti pelajaran. Periksa apakah tiap poin menambah gagasan berbeda. Gabungkan, kembangkan yang terkuat, atau ubah struktur bila tidak. Pertahankan tiga poin bila maknanya memang tiga.
**Sebelum:**
> Sistem ini membuat proses lebih cepat, lebih akurat, dan lebih efisien.
**Sesudah:**
> Sistem ini memangkas waktu proses dari dua hari menjadi beberapa jam. *(Hanya bila angkanya ada di sumber; bila tidak, tanyakan atau tulis "Sistem ini mempercepat proses.")*

### 7. Awal kalimat berulang

**Masalah:** Beberapa kalimat berturut-turut dibuka dengan kata yang sama ("Selain itu, ... Selain itu, ..." atau "Dengan demikian, ..."). Gabungkan, ganti subjek, atau mulai dari tindakannya. Pengulangan yang disengaja demi ritme boleh.
**Sebelum:**
> Selain itu, log disimpan 30 hari. Selain itu, log dienkripsi. Selain itu, akses dibatasi.
**Sesudah:**
> Log disimpan 30 hari, dienkripsi, dan hanya bisa diakses tim audit. *(Sesuaikan dengan sumber.)*

### 8. Tanda pisah sebagai penghubung universal

**Aturan:** Versi akhir tidak boleh memuat tanda pisah panjang (—), tanda pisah sedang (–), atau tanda hubung berspasi ( - , -- ) yang dipakai sebagai tanda pisah, kecuali contoh tulisan user memakainya; bila memakai, samakan frekuensinya. Ganti dengan titik, koma, titik dua, atau tanda kurung, atau tulis ulang kalimatnya. Jangan sentuh tanda hubung di dalam kode, perintah, path, URL, nama file, rentang angka pada tabel, atau sel tabel kosong yang memakai "–".
**Masalah:** Tanda pisah memungkinkan penulis melewatkan keputusan tentang hubungan antar klausa. Satu tanda pisah *lemah sendirian*; teks penuh tanda pisah tidak.
**Sebelum:**
> Kebijakan baru, diumumkan tanpa pemberitahuan, memengaruhi ribuan pekerja. Perubahannya — yang sudah lama ditunggu — berlaku segera.
**Sesudah:**
> Kebijakan baru, yang diumumkan tanpa pemberitahuan, memengaruhi ribuan pekerja. Perubahannya, yang sudah lama ditunggu, berlaku segera.

### 9. Kualifikator bertumpuk

**Cari:** dapat berpotensi untuk, mungkin saja dapat, bisa jadi kiranya, dalam beberapa kasus mungkin, ini adalah sebuah inferensi.
**Masalah:** Penyuntingan berulang menambah satu kualifikator demi satu sampai setiap klaim terdengar ragu, biasanya untuk menambal klaim yang terlalu kuat, bukan untuk melaporkan keraguan nyata. Pertahankan kualifikator hanya bila sumber mendukungnya dan maknanya butuh. Pertahankan pernyataan cakupan, peringatan hukum dan keselamatan, dan koreksi nyata. *Lemah sendirian.*
**Sebelum:**
> Kebijakan ini dapat berpotensi mungkin memengaruhi hasil.
**Sesudah:**
> Kebijakan ini dapat memengaruhi hasil.

### 10. Kalimat pasif tanpa pelaku

**Masalah:** Teks menyembunyikan siapa yang bertindak ("telah dilakukan perbaikan", "dilakukan pengujian"). Pakai kalimat aktif bila membuat pelaku dan tindakan lebih jelas. Pasif tetap wajar bila pelaku tidak diketahui atau tidak relevan. *Lemah sendirian.*
**Sebelum:**
> Telah dilakukan perbaikan pada alur release.
**Sesudah:**
> Kami memperbaiki alur release.

## C. Inflasi dan otoritas pinjaman

Fakta di bawahnya biasanya benar. Pertahankan fakta, buang dandanannya.

### 11. Kata yang terlalu sering dipakai model

**Cari:** krusial, esensial, signifikan, holistik, komprehensif, optimal, mulus (seamless), memfasilitasi, mengakselerasi, memanfaatkan (untuk leverage), ekosistem, lanskap (abstrak), inovatif, solusi, berbagai macam, dinamis, sinergi, terintegrasi, andal (bila berlebihan), robust (kiasan), kunci (sebagai kata sifat), menyoroti, menggarisbawahi, mengukuhkan.
**Masalah:** Model memakai kata-kata ini jauh lebih sering daripada orang, terutama berkelompok. Daftar di §12 sampai §17 memuat frasa yang menjadi tanda karena cara pakainya; daftar ini memuat kata yang menjadi tanda di mana pun muncul. Kata formal di luar daftar bukan tanda dengan sendirinya. Pertahankan pemakaian teknis yang wajar ("terintegrasi dengan SSO" bila memang begitu).
**Sebelum:**
> Platform ini menyediakan solusi komprehensif yang memfasilitasi kolaborasi mulus di seluruh ekosistem digital.
**Sesudah:**
> Platform ini memungkinkan tim berbagi dokumen dan mengomentarinya bersama. *(Hanya bila rinciannya ada di sumber.)*

### 12. Signifikansi yang digelembungkan

**Cari:** berperan penting, memainkan peran kunci, menjadi tonggak, menandai era baru, menegaskan pentingnya, mencerminkan tren yang lebih luas, warisan yang abadi, membuka jalan bagi, masa depan yang cerah, langkah ke arah yang benar, tantangan dan prospek ke depan.
**Masalah:** Detail biasa dikatakan menandai perubahan atau menjanjikan masa depan. Pola ini muncul di tiga skala: frasa, bagian baku "tantangan dan prospek", dan paragraf perpisahan. Pertahankan faktanya, buang signifikansinya. Akhiri pada fakta konkret terakhir.
**Sebelum:**
> Peluncuran modul ini menandai tonggak penting dalam transformasi digital perusahaan dan membuka jalan bagi masa depan yang cerah.
**Sesudah:**
> Modul ini diluncurkan pada Maret 2025 dan dipakai oleh seluruh cabang. *(Ganti dengan fakta dari sumber.)*

### 13. Hubungan yang samar

**Cari:** terkait dengan, berkaitan dengan, dalam kaitannya dengan, berhubungan dengan, berasosiasi dengan, dalam konteks.
**Masalah:** Teks menyebut dua hal berhubungan tanpa menyebut caranya. Sebut hubungan yang diberikan sumber. Jika sumber tidak menyebutnya, pertahankan ungkapan samar itu daripada mengarang peran.
**Sebelum:**
> Beliau berkaitan dengan kepemimpinan PT Contoh.
**Sesudah:**
> Beliau direktur utama PT Contoh. *(Hanya bila sumber menyebut jabatannya.)*

### 14. Penumpang pada akhir kalimat

**Cari:** "..., sehingga dapat meningkatkan / memastikan / mendukung / mendorong ...", "..., yang pada akhirnya memberikan dampak positif", menyoroti, mencerminkan, melambangkan, berkontribusi pada, memupuk, mencakup.
**Masalah:** Frasa ditempelkan pada fakta sederhana agar terdengar lebih dalam. Menyebut sumber ("menurut sebuah harian nasional, ... menegaskan pengaruh abadi") tidak membuatnya benar. Pertahankan fakta; pertahankan penumpang hanya bila sumber mendukung klaimnya.
**Sebelum:**
> Tim menambah satu server, sehingga dapat meningkatkan performa dan memberikan pengalaman pengguna yang lebih baik.
**Sesudah:**
> Tim menambah satu server. Waktu respons turun dari 1,2 detik ke 0,4 detik. *(Hanya bila angkanya ada di sumber.)*

### 15. Bahasa promosi

**Cari:** solusi terbaik, terdepan, berkualitas tinggi, kaya akan (kiasan), memukau, mendalam, luar biasa, tak tertandingi, mengedepankan komitmen, di jantung kota, berbagai macam pilihan.
**Masalah:** Teks terdengar seperti iklan, terutama untuk tempat, produk, atau organisasi. Sebutkan apa hal itu.
**Sebelum:**
> Terletak di jantung kota yang memukau, hotel ini menawarkan berbagai macam fasilitas kelas dunia.
**Sesudah:**
> Hotel ini berada di pusat kota dan punya kolam renang, gym, dan ruang rapat. *(Hanya bila rinciannya ada di sumber.)*

### 16. Otoritas pinjaman

**Cari:** para ahli mengatakan, berbagai studi menunjukkan, menurut sejumlah pengamat, laporan industri, banyak pihak menilai, dikutip oleh berbagai media besar, memiliki jutaan pengikut.
**Masalah:** Nama atau otoritas tak bernama menggantikan apa yang sebenarnya dikatakan. Bila teks sumber menyebut sumber sebenarnya dan isinya, pakai itu. Bila tidak, buang klaim atau daftarnya. Ketiadaan kutipan saja bukan tanda; kebanyakan tulisan tidak bersumber.
**Sebelum:**
> Para ahli meyakini sungai ini berperan krusial bagi ekosistem sekitar.
**Sesudah:**
> Peneliti dan pegiat lingkungan mempelajari sungai ini karena karakteristiknya yang tidak biasa. *(Sesuaikan dengan sumber.)*

### 17. Menghindari kata kerja sederhana

**Cari:** merupakan, adalah merupakan, menjadi salah satu, berfungsi sebagai, bertindak sebagai, memiliki (bila "punya" atau "ada" cukup), menyediakan (untuk "ada"), mengedepankan, menghadirkan.
**Masalah:** Kata kerja sederhana diganti frasa yang lebih panjang. Pakai *adalah*, *ialah*, *punya*, *ada*.
**Sebelum:**
> Galeri 825 merupakan ruang pameran seni kontemporer. Galeri ini memiliki empat ruang dan menghadirkan luas lebih dari 300 meter persegi.
**Sesudah:**
> Galeri 825 adalah ruang pameran seni kontemporer. Galeri ini punya empat ruang dengan luas total lebih dari 300 meter persegi.

### 18. Nominalisasi

**Cari:** melakukan pengecekan, melakukan perbaikan, dilakukan penambahan, memberikan penjelasan, mengadakan pertemuan, melaksanakan pengujian (bila kata kerja dasarnya cukup).
**Masalah:** Kata kerja diubah menjadi kata benda lalu diberi kata kerja pembantu. Kalimat memanjang tanpa menambah makna. Pakai kata kerja berimbuhan: *mengecek*, *memperbaiki*, *menambah*, *menjelaskan*, *bertemu*, *menguji*. Pertahankan bentuk baku yang memang lazim (mis. "melakukan pembayaran" bila itu istilah bisnisnya). *Lemah sendirian.*
**Sebelum:**
> Tim melakukan pengecekan terhadap data dan melakukan perbaikan pada bagian yang salah.
**Sesudah:**
> Tim mengecek data dan memperbaiki bagian yang salah.

## D. Format berdasarkan aturan

### 19. Cetak tebal sebagai hiasan

**Masalah:** Kata dicetak tebal tanpa alasan, dan daftar vertikal memberi setiap poin label tebal beserta titik dua. Hapus cetak tebal. Ubah daftar berlabel jadi prosa bila labelnya tidak membawa informasi sendiri.
**Sebelum:**
> - **Kecepatan:** Kecepatan ditingkatkan dengan algoritma baru.
> - **Keamanan:** Keamanan diperkuat dengan enkripsi.
**Sesudah:**
> Pembaruan ini mempercepat pemuatan dengan algoritma baru dan menambah enkripsi.

### 20. Judul dekoratif

**Masalah:** Judul memakai huruf kapital di setiap kata, judul atau poin daftar memuat emoji atau panah (→) sebagai hiasan, garis pemisah ada di antara setiap bagian, atau dokumen dibuka dengan judul level atas yang mengulang namanya sendiri. Judul yang ditulis demi efek ("Keputusan dalam Satu Layar") sebaiknya menyebut isi bagian ("Perbandingan enam opsi"). Pakai huruf kapital gaya kalimat, hapus hiasan dan garis, dan biarkan judul tampil sekali. Pengecualian: judul dokumen resmi dan nama produk tetap seperti aslinya.
**Sebelum:**
> ## Strategi Negosiasi Dan Kemitraan Global
**Sesudah:**
> ## Strategi negosiasi dan kemitraan global

### 21. Tanda kutip lengkung

**Masalah:** Tanda kutip lengkung (“...”) muncul di tempat penulis atau format sasaran memakai kutip lurus ("..."). Banyak editor melengkungkannya otomatis, jadi *lemah sendirian*.

## E. Sisa dari chat dan draf

Hapus langsung. Tidak perlu ditulis ulang.

### 22. Sisa chatbot

**Cari:** Tentu!, Baik, berikut adalah..., Pertanyaan yang bagus!, Semoga membantu, Anda benar sekali, Apakah Anda ingin..., Silakan beri tahu jika..., Jangan ragu untuk bertanya.
**Masalah:** Salam, pujian, tawaran, atau penutup chatbot tertinggal di teks yang seharusnya berdiri sendiri. Ini tanda paling pasti di daftar ini dan paling mudah terlewat bila membungkus isi nyata. Hapus pembungkus, pertahankan isinya.
**Sebelum:**
> Pertanyaan yang bagus! Berikut adalah gambaran singkat Reformasi 1998. Reformasi berawal dari krisis moneter 1997. Semoga membantu! Silakan beri tahu jika Anda ingin penjelasan lebih lanjut.
**Sesudah:**
> Reformasi 1998 berawal dari krisis moneter 1997.

### 23. Batas pengetahuan dan tebakan

**Cari:** per tanggal, sejauh yang saya ketahui, berdasarkan informasi yang tersedia, tidak tersedia untuk publik, tampaknya, kemungkinan besar dulunya, diyakini bahwa.
**Masalah:** Teks menyebut batas pengetahuan model, atau mengaku tak menemukan sumber lalu mengisi celahnya dengan tebakan yang masuk akal. Nyatakan apa yang tidak ditunjukkan sumber, atau hapus kalimatnya.
**Sebelum:**
> Meski detail pendiriannya tidak banyak terdokumentasi, perusahaan ini tampaknya didirikan pada sekitar 1990-an.
**Sesudah:**
> Tanggal pendirian perusahaan tidak tercantum di sumber yang tersedia. *(Atau hapus kalimatnya.)*

### 24. Judul yang diulang di kalimat pertama

**Masalah:** Sebuah judul diikuti paragraf satu kalimat yang mengulang judul sebelum isi dimulai. Hapus kalimat ulangan itu.
**Sebelum:**
> ## Kinerja
>
> Kinerja itu penting.
>
> Bila halaman lambat, pengguna pergi.
**Sesudah:**
> ## Kinerja
>
> Bila halaman lambat, pengguna pergi.

### 25. Menulis tentang dokumen, bukan topiknya

**Cari:** "Dokumen ini menjelaskan...", "Berikut adalah rincian...", "Tabel di bawah menunjukkan...", "Bagian ini disusun berdasarkan..."; cerita bagaimana teks dibuat ("disusun dari", "yang belum terkonfirmasi ditandai, tidak ditebak"); apa yang digantikan teks ("ditambahkan untuk menggantikan").
**Masalah:** Teks menggambarkan dirinya sendiri alih-alih topiknya. Sebut versi sebelumnya hanya di catatan perubahan, catatan rilis, panduan migrasi, dan dokumen tentang perubahan. Pertahankan kredit sumber yang bisa diikuti pembaca; buang cerita cara kerjanya. Pertahankan catatan yang mengubah apa yang harus dilakukan pembaca. Tulis konvensi hanya bila pembaca tak bisa menyimpulkannya, dan cukup sekali. Satu deskripsi halaman *lemah sendirian*.
**Sebelum:**
> Dokumen ini menjelaskan cara menjadwalkan ulang pengiriman lewat halaman pesanan.
**Sesudah:**
> Pengiriman bisa dijadwalkan ulang lewat halaman pesanan.

## F. Register dan ejaan Indonesia

### 26. Kalke dan ejaan yang kaku

**Cari:** "yang mana" dan "dimana" untuk pronomina relatif (kalke *which* dan *where*), "dalam hal ini" berulang, "hal tersebut" di tiap kalimat, "oleh karena itu" di setiap paragraf, "adalah suatu", "di dalam" untuk "dalam", "daripada" untuk "dari", "serta" berlebihan, "beserta" bila "dan" cukup, "guna" dan "dalam rangka" untuk "untuk", "terhadap" bila "pada" atau "untuk" cukup.
**Masalah:** Terjemahan kaku dari struktur Inggris atau bahasa formal yang berlebihan membuat teks terdengar mesin. Pakai konstruksi Indonesia yang wajar: "di mana" hanya untuk tempat atau waktu, "yang" untuk pronomina relatif, "untuk" alih-alih "guna" dan "dalam rangka".
**Sebelum:**
> Sistem ini dimana pengguna dapat mengunggah berkas, guna mempercepat proses dalam rangka meningkatkan layanan.
**Sesudah:**
> Pengguna bisa mengunggah berkas lewat sistem ini, sehingga prosesnya lebih cepat.

### 27. Campur bahasa: kapan dipertahankan, kapan dirapikan

**Aturan bawaan:** tidak semua harus diterjemahkan ke Indonesia. Pertahankan istilah yang dipakai penulis, Inggris atau Indonesia; jangan menerjemahkannya hanya agar terdengar lebih Indonesia atau lebih teknis. Khusus mode kerja IT, bila penulis dan dokumen belum memilih istilah, ikuti kamus di `references/work-modes.md`.
**Yang tetap dirapikan:** bentuk campuran yang janggal, misalnya kata kerja Inggris dengan imbuhan aneh atau frasa yang menerjemahkan struktur Inggris ("melakukan improvement", "meng-highlight", "leverage" untuk "memanfaatkan"). Utamakan kata kerja yang wajar: "memperbaiki", "menampilkan", "menandai". Ikuti kebiasaan dokumen atau tim, dan konsisten dalam satu dokumen. Ejaan kata Indonesia mengikuti EYD Edisi V: "di" sebagai kata depan ditulis terpisah, sebagai awalan disambung, dan imbuhan Indonesia pada unsur bahasa asing atau slang dirangkai dengan tanda hubung (di-release). Bentuk kata baku mengikuti KBBI: andal, risiko, analisis, aktif, sistem, praktik, izin, nasihat, standar, teknik, sekaligus.
**Sebelum:**
> Tim akan melakukan improvement dan meng-highlight hasil yang signifikan.
**Sesudah:**
> Tim akan memperbaiki prosesnya dan menampilkan hasil yang terukur. *(Sesuaikan dengan sumber.)*

## G. Menulis untuk pembaca yang salah

Model menulis untuk pembaca tanpa konteks. Balasan dalam sebuah utas punya pembaca yang sudah tahu latarnya. Terapkan pola ini bila terlihat percakapan sekitarnya, atau bila teks jelas sebuah balasan. Jika tidak bisa memastikan, tanyakan atau biarkan teks apa adanya.

### 28. Menjelaskan ulang yang sudah diketahui pembaca

**Cari:** balasan singkat yang mengulang masalah, menelusuri diagnosis, dan memaparkan bukti sebelum sampai ke keputusan; query, perintah, atau angka yang disertakan untuk membuktikan rencana akan berhasil; latar yang sudah ditulis atau disetujui lawan bicara; jawaban yang justru ada di baris terakhir.
**Masalah:** Dalam balasan, pembaca sudah punya konteks, jadi membangunnya kembali tidak menambah apa pun dan mengubur poin. Setiap kalimat bisa terbaca baik sendiri-sendiri, sehingga pola ini lolos dari pembersihan tingkat kalimat. Mulai dari keputusan dan simpan hanya alasan yang bisa mengubah persetujuan pembaca: biasanya satu fakta yang belum mereka punya dan tautan yang mereka butuhkan.
**Sebelum:**
> Iya, foto produknya memang masih buram di aplikasi. Penyebabnya aplikasi menampilkan thumbnail 200 piksel di halaman detail. Saya sudah buka 15 produk dan semuanya sama, sementara file aslinya tajam. Karena thumbnail itu juga dipakai di daftar pencarian, sebaiknya ukurannya tidak kita ubah.
**Sesudah:**
> Iya. Ukuran thumbnail sebaiknya tidak kita ubah karena juga dipakai di daftar pencarian.

## H. Klise pembuka, transisi, dan kiasan terjemahan (daftar hitam)

### 29. Frasa klise yang menandai teks AI

**Cari dan ganti:**

| Klise | Ganti dengan |
| :--- | :--- |
| Penting untuk diingat bahwa..., Perlu dicatat bahwa... | Hapus dan langsung ke isinya. Bila isinya peringatan, tulis sebagai peringatan. Semi-formal atau kasual: "Ingat, ..." atau "Satu hal yang pasti, ...". |
| Dalam era digital atau globalisasi yang berkembang pesat ini... | Hapus, atau sebut fakta konkretnya (mis. "Sejak 2020, ..."). Semi-formal atau kasual: "Sekarang, ..." atau "Di zaman sekarang, ...". |
| Mari kita telaah lebih dalam / Mari kita bahas... | Langsung tulis temuannya. Kasual: "Yuk, bedah ..." (jangan dipakai di dokumen client). |
| Seperti yang kita semua ketahui... | Hapus. Bila pembaca memang sudah tahu, lewati. |
| Bukan hanya X, tetapi juga Y (lebih dari sekali dalam satu teks) | "Selain X, Y juga ..." atau "Tak cuma X, Y pun ...". Pola ini juga dibahas di §1. |
| Secara keseluruhan, ... / Kesimpulannya, ... | "Intinya, ..." atau "Singkatnya, ..." atau langsung ke poinnya. |
| Selain itu, tidak kalah penting juga... | "Lalu..." atau gabung ke kalimat sebelumnya. |
| Oleh karena itu, dapat disimpulkan bahwa... | "Jadi, ..." atau "Dari sini terlihat bahwa ...". Kasual: "Makanya, ...". |
| Menjadi bukti nyata bahwa... / ...merupakan langkah krusial | "...menunjukkan bahwa ..." atau "...ini penting karena ...". Lebih baik lagi: sebut buktinya. |
| Lanskap [industri/teknologi] | "Dunia [industri/teknologi]", "peta persaingan", atau sebut hal konkretnya. |
| Merajut masa depan / merajut kesuksesan | "Membangun masa depan", atau sebut tindakannya. |
| Kompleksitas masalah | "Kerumitan masalah", "masalah yang saling terkait". |
| Menawarkan solusi yang menjanjikan | "Bisa jadi solusi yang baik", atau sebut solusinya. |
| Membuka pintu menuju..., menjadi fondasi utama, menjadi tonggak penting | Sebut hal konkretnya: "membuka peluang X", "dasar dari Y". |
| Memainkan peran vital, memiliki peran yang sangat signifikan | Sebut perannya secara konkret. |
| Mendorong transformasi, membentuk ekosistem, membawa angin perubahan, menghadirkan terobosan | Sebut apa yang berubah, misalnya "membantu proses digitalisasi". |
| Di tengah perkembangan..., Seiring dengan pesatnya perkembangan..., Pada kesempatan kali ini... | Hapus dan langsung ke isi. |
| Lebih lanjut, Selanjutnya, Di sisi lain, Namun demikian, Tidak hanya itu (berulang dengan pola sama) | Pakai secukupnya, ganti dengan "Lalu", "Tapi", atau gabungkan kalimat. Masalahnya pengulangan pola, bukan kata itu sendiri. |

**Masalah:** Ini pembuka, transisi, dan kiasan yang dipakai model karena aman, bukan karena dibutuhkan. Pembaca mengenalinya dalam satu kalimat. Kata "kompleksitas", "lanskap", dan "merajut" hanya dianggap tanda dalam pemakaian kiasan; pemakaian harfiah tetap boleh.
**Sebelum:**
> Dalam era digital yang berkembang pesat ini, penting untuk diingat bahwa keamanan data menjadi bukti nyata komitmen perusahaan.
**Sesudah:**
> Perusahaan menyimpan data pelanggan terenkripsi dan membatasi akses ke tim yang berwenang. *(Sesuaikan dengan fakta dari sumber.)*

## I. Pola tambahan

### 30. Pengulangan informasi (kompresi) dan penjelasan berlebih

**Masalah:** Beberapa kalimat mengulang informasi yang sama dengan kata berbeda, atau menjelaskan hal yang sudah jelas. Gabungkan menjadi satu kalimat. Kompresi bukan pemotongan sembarang: jika satu kalimat memuat tiga informasi penting, jangan buang salah satunya (mis. "Testing dilakukan dengan JMeter pada 100 concurrent user selama 10 menit" tidak boleh menjadi "Kami menguji dengan JMeter"). Sebaliknya, bila input terlalu padat dan sulit dipahami, boleh dipecah dan diberi penghubung, tanpa menambah fakta.
**Sebelum:**
> API ini digunakan untuk melakukan validasi token. Dengan adanya API ini, proses validasi token dapat dilakukan. Jadi, API ini memiliki fungsi untuk melakukan validasi token.
**Sesudah:**
> API ini digunakan untuk memvalidasi token.
**Sebelum (penjelasan berlebih):**
> Hal ini berarti bahwa proses tersebut tidak dapat dilanjutkan karena proses tersebut membutuhkan token yang valid.
**Sesudah:**
> Proses tidak dapat dilanjutkan tanpa token yang valid.

### 31. Rantai "yang", kurung berlebih, dan titik dua berulang

**Cari:** tiga "yang" atau lebih dalam satu kalimat; penjelasan panjang di dalam tanda kurung; pola "Ada tiga hal penting: pertama..., kedua..., ketiga...".
**Masalah:** Rantai "yang" membuat kalimat berat. Kurung dipakai untuk memasukkan klausa yang seharusnya jadi bagian kalimat. Enumerasi bernomor dipakai walau isinya tidak butuh. Pecah kalimat, masukkan isi kurung ke kalimat, dan pakai enumerasi hanya bila strukturnya memang daftar. Kurung tetap wajar untuk informasi tambahan yang benar-benar tambahan.
**Sebelum:**
> Sistem yang digunakan oleh client yang memiliki konfigurasi yang berbeda akan memproses data yang masuk.
**Sesudah:**
> Setiap client memakai konfigurasi berbeda. Sistem memproses data yang masuk sesuai konfigurasi itu.
**Sebelum (kurung):**
> API tersebut (yang digunakan untuk melakukan validasi token) akan dipanggil oleh service.
**Sesudah:**
> Service memanggil API tersebut untuk memvalidasi token.

### 32. Abstrak jadi konkret

**Masalah:** Kalimat memakai kata benda abstrak ("memberikan kontribusi terhadap peningkatan efisiensi") tanpa menyebut apa yang berubah. Ganti dengan tindakan atau akibat konkret yang ada di sumber. Jangan mengarang angka.
**Sebelum:**
> Hal ini memberikan kontribusi terhadap peningkatan efisiensi.
**Sesudah:**
> Perubahan ini mengurangi waktu proses. *(Hanya bila sumber mendukung.)*

### 33. Kualifikator dan kepastian

**Masalah:** Selain kualifikator bertumpuk (§9), model juga sering menyisipkan "secara umum", "cenderung", "diperkirakan", atau "pada dasarnya". Pertahankan hanya yang memang menyatakan ketidakpastian di sumber. **Jangan mengubah tingkat kepastian**: "mungkin menyebabkan" tidak boleh menjadi "menyebabkan", dan "diperkirakan" tidak boleh menjadi "akan". Sebaliknya, jangan menghapus ketidakpastian yang ada di sumber.

### 34. Generik alih-alih spesifik

**Cari:** kalimat yang bisa dipasang pada hampir semua topik ("Teknologi ini memberikan banyak manfaat bagi bisnis", "Teknologi ini memberikan dampak yang sangat besar bagi industri"); kata evaluatif kosong ("solusi yang sangat efektif dan inovatif", "memberikan peningkatan signifikan", "meningkatkan efisiensi") tanpa hasil konkret.
**Masalah:** Kalimat generik tidak memberi pembaca sesuatu yang belum mereka punya. Bila sumber menyediakan detail atau hasil, pakai itu ("mengurangi pekerjaan manual dan mempercepat rekonsiliasi data", "mengurangi dua langkah manual", "memangkas waktu proses"). Kekhususan hanya boleh ditingkatkan dari informasi yang diberikan user, konteks yang tersedia, dan fakta yang sudah ada di dokumen. Jangan mengarang detail, angka, atau bukti supaya teks tampak lebih spesifik. Bila sumber tak punya buktinya, kurangi klaim besar itu, jangan tambahkan bukti. Kata seperti "efektif", "optimal", "signifikan", "inovatif", "strategis" hanya dipakai bila konteks mendukungnya.
**Sebelum:**
> Teknologi ini memberikan banyak manfaat bagi bisnis.
**Sesudah:**
> Teknologi ini mengurangi pekerjaan manual dan mempercepat rekonsiliasi data. *(Hanya bila kedua hal itu ada di sumber.)*

### 35. Aliran informasi, rujukan kata ganti, dan jarak subjek ke kata kerja

**Masalah:** Tiga hal sering rusak sekaligus.

- **Aliran informasi.** Utamakan urutan yang sudah diketahui, lalu yang baru (atau konteks, lalu tindakan, lalu hasil). Jangan memperkenalkan terlalu banyak konsep baru dalam satu kalimat.
- **Rujukan kata ganti.** Periksa "ini", "itu", "tersebut", "hal ini", "hal tersebut", "mereka", "kami", "dia". Bila rujukannya tidak jelas, ulangi kata bendanya atau susun ulang kalimat.
- **Jarak subjek ke kata kerja.** Jangan pisahkan subjek dari kata kerjanya dengan anak kalimat panjang.

**Sebelum:**
> Penambahan filter yang menggunakan data stok gudang pada halaman katalog memberikan kemudahan pencarian bagi pembeli.
**Sesudah:**
> Halaman katalog kini punya filter stok gudang. Dengan filter itu, pembeli lebih mudah mencari barang.
**Sebelum (rujukan tidak jelas):**
> API mengalami timeout. Hal ini menyebabkan masalah tersebut.
**Sesudah:**
> API mengalami timeout sehingga request gagal diproses.
**Sebelum (jarak jauh):**
> Voucher yang pada promo bulan sebelumnya sudah dibagikan kepada pelanggan yang mendaftar melalui aplikasi versi lama tidak bisa dipakai.
**Sesudah:**
> Pada promo bulan sebelumnya, pelanggan yang mendaftar lewat aplikasi versi lama mendapat voucher. Voucher mereka tidak bisa dipakai.

### 36. Kata kerja kuat

**Masalah:** Kalimat memakai "melakukan" atau "memberikan" ditambah kata benda abstrak. Pilih kata kerja kuat: "melakukan analisis terhadap data" jadi "menganalisis data"; "melakukan perubahan pada konfigurasi" jadi "mengubah konfigurasi"; "memberikan peningkatan performa" jadi "meningkatkan performa"; "melakukan pengiriman request" jadi "mengirim request". Kata benda teknis yang memang istilah resmi tetap dipertahankan. Pola dasar: subjek, kata kerja kuat, objek.

### 37. Beban kognitif satu kalimat

**Masalah:** Satu kalimat memuat terlalu banyak entitas, tindakan, kondisi, pengecualian, atau istilah teknis. Targetnya satu gagasan utama per kalimat; pecah menjadi beberapa kalimat. Pengecualian: bila pemecahan membuat hubungan antarkomponen lebih buruk, atau bila kalimat memuat kondisi, pengecualian, batasan teknis, kualifikasi hukum, hubungan sebab-akibat, atau aturan bisnis yang tidak boleh terpisah.
**Sebelum:**
> Pelanggan yang membayar pesanan pre-order sebelum tanggal 10 dan memilih pengiriman ke luar pulau tetap bisa membatalkan pesanan tanpa biaya selama barang belum dikemas, kecuali untuk barang custom.
**Sesudah:**
> Pelanggan bisa membatalkan pesanan pre-order tanpa biaya selama barang belum dikemas. Ini berlaku untuk pesanan yang dibayar sebelum tanggal 10 dan dikirim ke luar pulau. Barang custom dikecualikan.

### 38. Keragaman pola wacana dan ritme paragraf

**Masalah:** Setiap paragraf dibangun dengan urutan sama (klaim, penjelasan, "namun", poin tambahan, "oleh karena itu", kesimpulan) atau dengan jumlah kalimat sama. Pakai struktur menurut kebutuhan: pernyataan lalu contoh; masalah, sebab, solusi; pengamatan lalu penjelasan; konteks, tindakan, hasil; pertanyaan lalu jawaban; klaim lalu bukti; situasi, perubahan, dampak; perbandingan lalu perbedaan; instruksi, kondisi, pengecualian. Sebuah paragraf boleh satu kalimat, dua, empat, daftar poin, atau judul dengan penjelasan. Variasi dibuat dari kepadatan informasi dan tujuan, bukan diacak.

### 39. Konsistensi istilah, bukan sinonim paksaan

**Masalah:** Kata diganti hanya untuk menghindari repetisi ("API", lalu "service", lalu "system", lalu "platform" untuk hal yang sama). Di teks teknis, konsistensi istilah mengalahkan variasi sinonim: pakai "API" bila yang dimaksud API, "authentication" bila yang dimaksud authentication (bukan "login mechanism" atau "identity verification"). Bedakan repetisi tak perlu ("API tersebut digunakan untuk validasi. API tersebut kemudian memvalidasi token. API tersebut...") dari repetisi perlu ("API menerima request. API kemudian memvalidasi token."). Kata seperti "menggunakan", "memakai", "memanfaatkan", "mengaplikasikan", "mengimplementasikan" tidak selalu bisa ditukar; pilih menurut makna.
**Sebelum:**
> API menerima request dari client. Service kemudian memproses request tersebut. Platform lalu meneruskan request ke system.
**Sesudah:**
> API menerima request dari client, lalu memprosesnya sebelum meneruskannya ke backend.

### 40. Register: campur aduk dan kesadaran register

**Masalah:** Register berpindah tanpa alasan, misalnya "Implementasi tersebut telah dilakukan berdasarkan hasil evaluasi. Tapi ternyata sistemnya masih error juga, sih." (korporat lalu kasual mendadak). Pertahankan satu register utama. Bedakan bahasa baku, profesional, semi-formal, percakapan, media sosial, komunitas, teknis, dan administratif. "Lebih manusiawi" tidak berarti "lebih informal": tulisan manusia ada di semua register.

### 41. Kesopanan dan keterusterangan

**Masalah:** Kesopanan dituangkan dalam kalimat yang bertele-tele. Sopan tidak sama dengan panjang. Ikuti status penerima, hubungan, jenis permintaan, urgensi, dan medium. Tulisan profesional tidak harus panjang; kesopanan tetap dipertahankan bila konteks membutuhkan.
**Sebelum:**
> Kalau tidak keberatan, mungkin apabila berkenan, sekiranya Bapak dapat membantu...
**Sesudah:**
> Pak, mohon dibantu cek bagian ini ya.
**Sebelum:**
> Sehubungan dengan hal tersebut, kami ingin menyampaikan bahwa terdapat beberapa hal yang kiranya perlu untuk dapat diperhatikan.
**Sesudah:**
> Ada beberapa hal yang perlu diperhatikan.

### 42. Suara orang pertama dan bukti

**Masalah:** Perspektif langsung penulis dihapus demi formalitas, sehingga kepemilikan dan konteks pengalaman hilang. "Kami menemukan 3 dari 40 label tercetak tanpa kode pos saat mencoba printer baru" tidak boleh menjadi "Sebagian label dapat tercetak tidak lengkap". Pertahankan "saya menemukan", "kami menemukan", "saat testing", "dari hasil pengecekan", "berdasarkan pengalaman", "pada environment kami", "ketika proses berjalan". Pertahankan juga bukti di sumber (hasil, pengukuran, hasil uji, pengamatan, error, log, contoh): "3 dari 40 label" tidak boleh menjadi "beberapa label" bila angka itu penting. Sebaliknya, **jangan mengarang** pengalaman langsung. Ubah "Printer baru mengalami kendala dalam mencetak kode pos" menjadi "Saat mencoba printer baru, kami menemukan kode pos tidak tercetak" hanya bila sumber menunjukkan penulis memang mencobanya.

### 43. Akhir tulisan yang wajar

**Masalah:** Setiap teks diberi kesimpulan formulaik. Tidak semua teks butuh kesimpulan. Akhir bisa berupa kesimpulan langsung, tindakan, rekomendasi, hasil, pengamatan, pertanyaan, atau berhenti begitu saja. Catatan teknis cukup berakhir dengan "Stok di semua gudang sudah diperbarui." tanpa "Dengan demikian, dapat disimpulkan bahwa pembaruan stok tersebut telah berhasil dilakukan." Untuk email, pilih penutup sesuai konteks ("Mohon bantuannya.", "Mohon dikonfirmasi.", "Terima kasih atas bantuannya.", "Terima kasih.") dan jangan menambah penutup panjang hanya agar terlihat profesional.

## Contoh utama

**Input:**
> Dalam era digital yang berkembang pesat, pemanfaatan teknologi AI telah menjadi salah satu faktor penting dalam meningkatkan produktivitas kerja. Penting untuk dicatat bahwa implementasi AI tidak hanya memberikan manfaat dalam hal efisiensi, tetapi juga dapat membantu meningkatkan kualitas pekerjaan. Oleh karena itu, organisasi perlu melakukan persiapan yang matang agar dapat memanfaatkan teknologi ini secara optimal.

**Semi-formal:**
> AI sekarang jadi salah satu faktor penting dalam produktivitas kerja. Selain membuat pekerjaan lebih efisien, AI bisa membantu meningkatkan kualitasnya. Karena itu, organisasi perlu bersiap dengan matang supaya teknologi ini terpakai dengan baik.

**Contoh teknis.** Input: "Penting untuk dicatat bahwa proses validasi token merupakan langkah yang sangat penting dalam memastikan keamanan API. Selain itu, penggunaan cache juga dapat memberikan peningkatan performa karena sistem tidak perlu melakukan request token berulang kali." Hasil: "Validasi token penting untuk menjaga keamanan API. Cache juga bisa membantu performa karena sistem tidak perlu meminta token baru setiap kali request."

**Contoh email.** Input: "Berdasarkan hasil pengecekan yang telah dilakukan, ditemukan bahwa API tersebut mengalami kendala pada saat proses request ke endpoint terkait." Hasil: "Berdasarkan hasil pengecekan, API mengalami kendala saat melakukan request ke endpoint tersebut."

**Contoh terkait fakta.** Asli: "Sistem tidak dapat melakukan pencetakan label apabila alamat belum lengkap." Tulis ulang yang sah: "Label tidak bisa dicetak jika alamat belum lengkap." atau "Label hanya bisa dicetak bila alamat sudah lengkap." Tulis ulang yang tidak sah: "Sistem akan mencetak label setelah alamat dilengkapi." (menambah informasi baru).

**Contoh tambahan.**

- Teknis: "Penambahan tombol pesan ulang dilakukan untuk memberikan kemudahan kepada pelanggan dalam melakukan pemesanan kembali." menjadi "Tombol pesan ulang ditambahkan agar pelanggan mudah memesan lagi."
- Bisnis: "Berdasarkan hasil analisis yang telah dilakukan, terdapat beberapa aspek yang perlu mendapatkan perhatian lebih lanjut." menjadi "Dari hasil analisis, ada beberapa hal yang masih perlu diperhatikan."
- Chat: "Mohon untuk dapat dilakukan pengecekan kembali terhadap dokumen yang telah dikirimkan sebelumnya." menjadi "Mohon dicek kembali dokumen yang sudah dikirim sebelumnya ya."
- Laporan teknis: "Testing dilakukan dengan menggunakan JMeter dengan tujuan untuk melakukan simulasi terhadap concurrent request." menjadi "Testing dilakukan menggunakan JMeter untuk mensimulasikan concurrent request."
- Redundansi konseptual: "Testing dilakukan untuk memastikan API dapat berjalan dengan baik. Testing tersebut dilakukan untuk memastikan API tidak mengalami error. Hasil testing menunjukkan API berjalan dengan baik." menjadi "Testing dilakukan untuk memastikan API berjalan dengan baik. Hasilnya, tidak ditemukan error."
- Kalibrasi register: "Mohon bantuannya untuk melakukan pengecekan kembali terhadap perubahan tersebut." menjadi (semi-formal) "Mohon dibantu cek kembali perubahan tersebut." dan (kasual) "Bisa dibantu cek lagi perubahan ini ya?"
- Permintaan langsung: "Sehubungan dengan hal tersebut, kami ingin memohon bantuan Bapak untuk dapat melakukan konfirmasi terkait informasi tersebut." menjadi "Pak, mohon dibantu konfirmasi terkait informasi tersebut."
- Tanpa slang paksaan: "Teknologi ini tuh basically bisa banget membantu pekerjaan kita nih." menjadi "Teknologi ini sebenarnya bisa banyak membantu pekerjaan."
- Ukuran teknis tidak disederhanakan berlebihan: "database connection pooling" jangan otomatis menjadi "pengaturan koneksi" bila konsep teknisnya penting; yang disederhanakan adalah penjelasan, bukan konsepnya.

**Contoh kasual.** Input: "Penting untuk diingat bahwa terkadang masalah yang kita hadapi bukan berasal dari tools yang digunakan, melainkan dari cara kita menggunakannya." Hasil: "Kadang masalahnya bukan di tools-nya, tapi di cara kita pakainya."

## Referensi

Prinsip di skill ini didukung panduan menulis dan riset berikut. Perlakukan sebagai prinsip pendukung, bukan aturan mutlak.

- **Purdue OWL, Sentence Clarity** (https://owl.purdue.edu/owl/general_writing/mechanics/sentence_clarity.html): urutan informasi lama ke baru, kalimat aktif, kejelasan kata ganti, nominalisasi dan kata kerja lemah, konstruksi paralel. Dasar untuk §35, §36, dan aturan kalimat aktif.
- **Jiang, Wu, Zheng, SenDetEX, EMNLP 2025** (https://aclanthology.org/2025.emnlp-main.268/): deteksi teks AI tingkat kalimat menggabungkan gaya dan konteks pada teks campuran manusia dan AI. Pelajarannya: pola AI bukan hanya soal kata, jadi humanisasi harus menyentuh struktur dan konteks, bukan sinonim.
- **Russell, Karpinska, Iyyer, ACL 2025, "People who frequently use ChatGPT for writing tasks are accurate and robust detectors of AI-generated text"** (https://aclanthology.org/2025.acl-long.267/): pembaca berpengalaman menangkap kosakata khas AI dan juga formalitas, orisinalitas, dan kejelasan; parafrasa dan "humanisasi" tidak menjamin teks tak terbedakan. Dasar untuk "Kenyataan tentang detektor". Catatan: penelitian ini memakai artikel non-fiksi berbahasa Inggris.
- **Badan Bahasa, EYD Edisi V** (https://ejaan.kemendikdasmen.go.id/eyd/): dasar ejaan di §27, termasuk penulisan kata depan (https://ejaan.kemendikdasmen.go.id/eyd/penulisan-kata/kata-depan/) dan tanda hubung pada unsur asing (https://ejaan.kemendikdasmen.go.id/eyd/penggunaan-tanda-baca/tanda-hubung/).
- **Google Search Central, Creating Helpful, Reliable, People-First Content** (https://developers.google.com/search/docs/fundamentals/creating-helpful-content): konten yang berguna, orisinal, akurat, dan berangkat dari pengalaman langsung. Bukan rujukan untuk mendeteksi AI; dipakai sebagai prinsip kualitas untuk §34 dan §42.
