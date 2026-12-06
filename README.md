# syarh-raudhatu-nazhir

Skill untuk mempelajari *Raudhatun Nazhir wa Junnatul Munazhir* secara bertahap, mulai dari penyusunan matan hingga pembahasan syarah, dengan tetap berpegang pada teks aslinya.

Kitab ushul fikih klasik umumnya disusun dengan bahasa yang padat, struktur kalimat yang kompleks, serta penggunaan dhamir dan istilah mantiq yang tidak selalu mudah dipahami. Skill ini dirancang untuk membantu pembaca menguraikan materi tersebut secara sistematis, tahap demi tahap, sehingga proses memahami isi kitab berjalan seiring dengan pengembangan kemampuan membaca teks Arab.

Mendukung **Claude** dan **ChatGPT**. Dukungan untuk platform lain belum dikonfirmasi.

Disusun oleh **Fariq Sutikno** · Versi 1.0 · [CC BY-NC-SA 4.0](LICENSE.md)

## Daftar Isi

- [Instalasi](#instalasi)
- [Konfigurasi MCP](#konfigurasi-mcp)
- [Mulai Cepat](#mulai-cepat)
- [Cara Kerja](#cara-kerja)
- [Tips](#tips)
- [Masukan dan Kontribusi](#masukan-dan-kontribusi)
- [Changelog](#changelog)
- [Lisensi](#lisensi)

## Instalasi

Unduh file `syarh-raudhatu-nazhir.skill` melalui halaman **Releases**. Nama dan lokasi menu instalasi dapat berbeda mengikuti versi aplikasi.

### Claude

1. Buka pengaturan Skills.
2. Unggah file `syarh-raudhatu-nazhir.skill`.
3. Mulai percakapan baru untuk menggunakan skill.

### ChatGPT (Business, Enterprise, Healthcare, Edu)

1. Buka **Plugins > Skills > Create > Upload from your computer**.
2. Unggah folder skill. Jika format `.skill` tidak diterima, ubah ekstensinya menjadi `.zip`, kemudian ekstrak file tersebut.
3. Mulai percakapan baru untuk menggunakan skill.

Ketersediaan fitur dan menu mengikuti paket langganan serta pengaturan workspace.

### ChatGPT (Free, Plus)

Jika fitur Skills belum tersedia, gunakan alternatif melalui Projects:

1. Buat Project baru.
2. Unggah file `SKILL.md` sebagai file referensi Project.
3. Tambahkan instruksi berikut ke dalam Project:

   `Ikuti seluruh aturan yang tercantum dalam SKILL.md.`

## Konfigurasi MCP

Konektor MCP (Model Context Protocol) memungkinkan AI mengakses sumber rujukan secara langsung. Penggunaannya direkomendasikan, khususnya pada tahap syarah, agar pembahasan dapat merujuk pada sumber yang relevan dan tidak semata-mata mengandalkan pengetahuan internal model.

| Konektor | Fungsi | Alamat Server | Direktori Claude |
|---|---|---|---|
| Shamela | Akses kitab dan syarah | `https://mcp.shamela.ws` | [Buka](https://claude.ai/directory/d0712564-1690-4298-8166-60cdb5a22833) |
| Quran MCP | Akses ayat Al-Qur'an dan tafsir | `https://mcp.quran.ai/` | [Buka](https://claude.ai/directory/d98f7ecf-d669-4a22-b863-dee1d0844ecb) |
| Hadith MCP | Akses teks dan referensi hadis | `https://hadith-mcp.org` | [Buka](https://claude.ai/directory/358d56c7-c072-436d-ac6f-33a3f81ace38) |

**Claude**

Konektor dapat dipasang melalui tautan direktori di atas. Alternatifnya, buka **Customize > Connectors > + > Add custom connector**, kemudian masukkan alamat server MCP yang tersedia.

Perlu diperhatikan bahwa akun gratis memiliki batas satu custom connector.

**ChatGPT**

Shamela tersedia melalui Plugins Store dengan nama **المكتبة الشاملة**. Konektor lainnya dapat ditambahkan melalui **Plugins > + > Add custom MCP server**, bergantung pada paket langganan dan izin workspace.

**Tanpa konektor MCP**

Skill tetap dapat digunakan tanpa konektor MCP. Anda cukup menyediakan teks syarah beserta informasi judul kitab dan nomor halamannya. Dalam kondisi ini, skill diarahkan untuk tidak menyajikan kutipan sumber berdasarkan ingatan model semata.

## Mulai Cepat

Untuk memahami alur penggunaan dan kemampuan skill, mulailah dengan perintah berikut:

```text
Bagaimana cara kerja skill ini?
```

Jika ingin langsung mempelajari materi, kirimkan foto atau teks kitab dengan instruksi:

```text
Bedah bagian ini sampai tahap 3.
```

Pembahasan dilakukan secara bertahap, dengan satu tahap untuk setiap balasan. Setelah selesai membaca hasilnya, ketik `gas` untuk melanjutkan ke tahap berikutnya.

## Cara Kerja

Materi dipelajari melalui tiga tahap utama yang disusun secara berurutan. Setiap tahap diselesaikan dan dikonfirmasi terlebih dahulu sebelum pembahasan berlanjut ke tahap berikutnya.

| Tahap | Proses | Hasil |
|---|---|---|
| 1. Susun | Menata matan berdasarkan alur pembahasan dan hubungan antarkalimat | Peta konsep dan matan yang tersusun secara sistematis |
| 2. Sederhanakan | Menyederhanakan struktur bahasa tanpa mengubah kandungan makna | Teks Arab yang lebih mudah dipahami dengan rujukan dhamir yang diperjelas |
| 3. Syarah | Menguraikan kandungan materi secara bertahap, mulai dari konsep dasar | Penjelasan, dalil, dan contoh penerapan dalam konteks kontemporer |

Setelah ketiga tahap tersebut, tersedia dua fitur tambahan yang dapat digunakan sesuai kebutuhan:

- **Terjemah:** menerjemahkan teks dengan pilihan gaya bahasa formal atau santai.
- **Latihan:** menyusun soal untuk menguji pemahaman, dalam format pilihan ganda, esai, atau kombinasi keduanya.

### Penjagaan Teks

Ketiga tahap utama memiliki batasan yang berbeda untuk menjaga ketepatan materi terhadap teks aslinya.

- **Tahap 1 — Susun:** Tidak diperbolehkan mengganti, menambahkan, atau menghilangkan kata dalam matan. Penyesuaian hanya dilakukan pada urutan dan tarkib untuk memperjelas alur pembahasan.
- **Tahap 2 — Sederhanakan:** Struktur dan pilihan bahasa boleh disesuaikan, tetapi makna dan kandungan hukum harus tetap dipertahankan.
- **Tahap 3 — Syarah:** Setiap informasi atau penjelasan tambahan yang tidak berasal langsung dari kitab diberi penanda ⊕ agar dapat dibedakan dari kandungan teks asli.

Ketentuan lebih lengkap mengenai setiap tahap dapat dilihat dalam [`SKILL.md`](SKILL.md).

## Tips

### #1 Pilih Format Materi yang Tepat

Kualitas materi masukan berpengaruh langsung terhadap ketepatan hasil pembahasan.

| Pilihan | Format | Keterangan |
|---|---|---|
| **Direkomendasikan** | Teks Markdown yang telah dicocokkan dengan kitab | Lebih efisien dan memudahkan pemeriksaan ketepatan teks |
| **Alternatif** | Foto atau tangkapan layar yang jelas | Praktis digunakan, tetapi membutuhkan lebih banyak pemrosesan |
| **Hindari** | Unggahan PDF, terutama satu kitab secara utuh | Berpotensi menghabiskan kuota lebih banyak karena setiap halaman dapat diproses sebagai teks sekaligus gambar |

**Tips mengonversi materi ke Markdown:**

- Untuk materi berbentuk foto, gunakan Google Lens untuk mengekstrak teks.
- Untuk PDF, gunakan konverter PDF ke Markdown seperti `pdf2md` yang mendukung OCR, terutama jika dokumen berasal dari hasil pemindaian.
- Periksa kembali hasil konversi sebelum digunakan. Perhatikan khususnya harakat, catatan kaki, dan urutan baris.

### #2 Kirim Materi Secara Bertahap

Usahakan mengirim satu bab atau satu pembahasan dalam setiap percakapan. Materi yang lebih terfokus memungkinkan pembahasan dilakukan dengan lebih teliti dan efisien.

**Do:**
- Kirim bagian yang memang ingin dipelajari.
- Pastikan batas awal dan akhir teks jelas.

**Don't:**
- Mengirim banyak bab sekaligus.
- Mengunggah satu kitab secara utuh untuk langsung dibahas.

### #3 Jaga Percakapan Tetap Ringkas

Percakapan yang terlalu panjang dapat meningkatkan penggunaan kuota karena riwayat percakapan turut menjadi konteks pemrosesan setiap kali pesan baru dikirim.

Untuk memulai pembahasan pada bagian baru, pertimbangkan untuk membuka percakapan baru dan membawa hasil tahap terakhir yang masih relevan.

**Do:**
- Gabungkan pertanyaan yang saling berkaitan dalam satu pesan.
- Gunakan percakapan baru untuk pembahasan materi yang berbeda.

**Don't:**
- Mengulang pertanyaan yang sudah terjawab.
- Mengunggah kembali foto atau teks yang sama tanpa kebutuhan.

### #4 Gunakan Fitur Sesuai Kebutuhan

Tentukan sejak awal sejauh mana pembahasan ingin dilakukan. Tidak semua materi harus diproses hingga tahap syarah, dan tidak semua pembahasan membutuhkan terjemah atau latihan.

**Do:**
- Tentukan tahap akhir yang ingin dicapai.
- Minta perbaikan hanya pada bagian yang perlu direvisi.

**Don't:**
- Meminta seluruh hasil dibuat ulang untuk perubahan kecil.
- Mengaktifkan atau meminta fitur tambahan jika belum diperlukan.

### #5 Tetap Merujuk pada Kitab dan Guru

AI dapat melakukan kesalahan, termasuk dalam membaca harakat, menentukan rujukan dhamir, memahami struktur kalimat, maupun menjelaskan suatu pendapat. Karena itu, hasil pembahasan tetap perlu diperiksa dengan merujuk pada kitab asli dan dikonsultasikan kepada guru apabila ditemukan keraguan.

**Do:**
- Cocokkan hasil pembahasan dengan teks asli.
- Periksa kembali dalil dan referensi yang digunakan.
- Tanyakan kepada guru jika terdapat bagian yang belum jelas.

**Don't:**
- Menganggap seluruh hasil AI pasti benar.
- Menjadikan hasil pembahasan sebagai dasar penetapan fatwa.

Skill ini merupakan alat bantu pembelajaran, bukan pengganti kitab, guru, maupun proses talaqqi.

## Masukan dan Kontribusi

Masukan, laporan kesalahan, dan usulan pengembangan dapat disampaikan melalui tab **Issues** pada repositori.

Untuk mempermudah proses peninjauan, gunakan format berikut. AI juga dapat membantu menyusun laporan dengan format ini.

```text
Judul     : [RN-Skill][Jenis] Ringkasan singkat
Versi     : 1.0
Tanggal   :
Jenis     : Matan / Bahasa / Syarah / Sumber / Alur / Usulan fitur
Prioritas : Tinggi / Sedang / Rendah
Tahap     :
Halaman   :
Sekarang  :
Harusnya  :
Alasan atau rujukan :
```

Pastikan laporan disertai konteks yang cukup agar masalah dapat ditelusuri dan diperbaiki. Karena Issues bersifat publik, hindari mencantumkan informasi pribadi atau data sensitif.

## Changelog

### 1.0

- Rilis awal.
- Implementasi alur pembelajaran tiga tahap: Susun, Sederhanakan, dan Syarah.
- Penambahan fitur terjemah dan latihan.
- Dukungan integrasi sumber rujukan melalui MCP.

## Lisensi

© 2026 Fariq Sutikno.

Proyek ini dilisensikan di bawah [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](LICENSE.md).

Anda diperbolehkan untuk membagikan dan mengadaptasi materi ini dengan ketentuan:

- **Attribution:** mencantumkan atribusi kepada pembuat asli.
- **NonCommercial:** tidak menggunakannya untuk tujuan komersial.
- **ShareAlike:** mendistribusikan karya turunan dengan lisensi yang sama.

Selengkapnya dapat dibaca dalam file [`LICENSE.md`](LICENSE.md).
