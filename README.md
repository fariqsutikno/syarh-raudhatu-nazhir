# syarh-raudhatu-nazhir

Skill untuk mempelajari *Raudhatun Nazhir wa Junnatul Munazhir* secara bertahap, dari penyusunan matan hingga syarah, dengan tetap berpijak pada teks aslinya.

Kitab ushul fikih klasik umumnya ditulis padat, dengan rujukan dhamir dan istilah mantiq yang tidak selalu mudah diikuti. Skill ini membantu pembaca menguraikannya setahap demi setahap, sehingga pemahaman tumbuh bersama kemampuan membaca kitab.

Mendukung **Claude** dan **ChatGPT**. Dukungan untuk platform lain belum dipastikan.

Versi 1.1 · [CC BY-NC-SA 4.0](LICENSE.md)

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

Unduh `syarh-raudhatu-nazhir.skill` dari halaman Releases. Nama menu dapat berubah mengikuti pembaruan aplikasi.

### Claude

1. Buka pengaturan skill.
2. Unggah `syarh-raudhatu-nazhir.skill`.
3. Mulai percakapan baru.

### ChatGPT (Business, Enterprise, Healthcare, Edu)

1. Buka **Plugins > Skills > Create > Upload from your computer**.
2. Unggah folder skill. Jika file `.skill` tidak diterima, ubah ekstensinya menjadi `.zip`, lalu ekstrak.
3. Mulai percakapan baru.

Ketersediaan menu mengikuti pengaturan workspace.

### ChatGPT (Free, Plus)

Jika menu Skills tidak tersedia, gunakan Project:

1. Buat Project baru.
2. Lampirkan `SKILL.md` sebagai file project.
3. Isi instruksi project: `Ikuti seluruh aturan di SKILL.md.`

## Konfigurasi MCP

Konektor MCP memungkinkan AI membuka sumber rujukan secara langsung. Pemasangannya disarankan, terutama untuk tahap syarah.

| Konektor | Fungsi | Alamat server | Direktori Claude |
|---|---|---|---|
| Shamela | Kitab dan syarah | `https://mcp.shamela.ws` | [Buka](https://claude.ai/directory/d0712564-1690-4298-8166-60cdb5a22833) |
| Quran MCP | Ayat dan tafsir | `https://mcp.quran.ai/` | [Buka](https://claude.ai/directory/d98f7ecf-d669-4a22-b863-dee1d0844ecb) |
| Hadith MCP | Teks dan nomor hadis | `https://hadith-mcp.org` | [Buka](https://claude.ai/directory/358d56c7-c072-436d-ac6f-33a3f81ace38) |

**Claude.** Pasang melalui tautan direktori, atau buka **Customize > Connectors > + > Add custom connector** dan isi alamat server. Akun gratis dibatasi satu custom connector.

**ChatGPT.** Shamela tersedia di Plugins store dengan nama **المكتبة الشاملة**. Konektor lain ditambahkan melalui **Plugins > + > Add custom MCP server**, bergantung pada paket dan izin workspace.

Tanpa konektor, Anda tetap dapat menempelkan teks syarah beserta judul kitab dan halamannya. Skill ini diarahkan untuk tidak mengutip dari ingatan.

## Mulai Cepat

Pahami alurnya terlebih dahulu:

```text
Bagaimana cara kerja skill ini?
```

Atau langsung kirim foto maupun teks kitab:

```text
Bedah bagian ini sampai tahap 3.
```

Setiap balasan mengerjakan satu tahap. Ketik `gas` untuk melanjutkan.

## Cara Kerja

Materi diproses dalam tiga tahap berurutan. Setiap tahap diselesaikan dan dikonfirmasi sebelum berlanjut.

| Tahap | Proses | Hasil |
|---|---|---|
| 1. Susun | Matan ditata mengikuti alur berpikir | Peta konsep dan matan tersusun |
| 2. Sederhanakan | Bahasa dimudahkan tanpa mengubah makna | Teks Arab yang ringan, rujukan dhamir diperjelas |
| 3. Syarah | Isi dijelaskan dari dasar | Penjelasan, dalil, dan contoh kontemporer |

Peta konsep di tahap 1 dapat ditampilkan sebagai diagram visual bila platform mendukung artifact atau kanvas.

Setelah syarah, tersedia **terjemah** (gaya formal atau santai) dan **latihan** (pilihan ganda, esai, atau campuran) sesuai permintaan.

### Penjagaan teks

- **Tahap 1:** kata dalam matan tidak diganti, ditambah, atau dibuang. Hanya urutan dan tarkib yang boleh disesuaikan.
- **Tahap 2:** bahasa boleh diganti, tetapi makna dan hukum tetap.
- **Tahap 3:** setiap tambahan di luar kitab diberi tanda ➕.

Aturan selengkapnya tersedia di [`SKILL.md`](SKILL.md).

## Tips

### #1 Pilih format materi

| Pilihan | Format | Keterangan |
|---|---|---|
| **Terbaik** | Teks Markdown yang sudah dicocokkan dengan kitab | Paling hemat kuota dan paling akurat |
| **Alternatif** | Foto atau tangkapan layar yang jelas | Paling praktis, tetapi lebih boros |
| **Hindari** | Unggahan PDF, apalagi satu kitab utuh | Setiap halaman diproses sebagai teks sekaligus gambar, sehingga kuota cepat habis |

**Tips mengubah ke Markdown:** untuk foto, gunakan Google Lens lalu salin teks hasilnya. Untuk PDF, gunakan konverter PDF ke Markdown (pdf2md) yang mendukung OCR, terutama bila PDF berasal dari pindaian. Setelah itu, pastikan Anda sudah memeriksa hasilnya, khususnya harakat, catatan kaki, dan urutan baris, sebelum mengirimkannya.

### #2 Kirim per bagian

Kirim satu bab atau satu masalah dalam sekali percakapan. Bagian yang lebih pendek membuat pembahasan lebih teliti dan hemat kuota.

**Do:** kirim bagian yang ingin dibahas saja.
**Don't:** mengirim banyak bab atau satu kitab sekaligus.

### #3 Jaga percakapan tetap ringkas

Percakapan yang panjang menghabiskan kuota lebih cepat, karena seluruh riwayat ikut diproses setiap kali Anda mengirim pesan. Untuk bagian baru, buka percakapan baru dan tempelkan hasil tahap terakhir saja.

**Do:** gabungkan beberapa pertanyaan dalam satu pesan.
**Don't:** mengunggah ulang foto yang sama.

### #4 Minta seperlunya

Tentukan sejak awal sampai tahap berapa Anda ingin dibantu. Terjemah, latihan, dan konektor sebaiknya diminta atau diaktifkan hanya saat dibutuhkan.

**Do:** minta perbaikan pada bagian yang berubah saja.
**Don't:** meminta ulang seluruh hasil untuk perubahan kecil.

### #5 Tetap rujuk kitab dan guru

AI dapat keliru, termasuk pada harakat dan rujukan dhamir. Skill ini membantu belajar, bukan menggantikan kitab asli dan guru.

**Do:** cocokkan hasil dengan kitab, dan tanyakan kepada guru bila ragu.
**Don't:** menjadikan hasilnya sebagai fatwa.

## Masukan dan Kontribusi

Temuan dan usulan disampaikan melalui [GitHub Issues](https://github.com/fariqsutikno/syarh-raudhatu-nazhir/issues/new). AI dapat membantu mengisi format berikut:

```text
Judul     : [RN-Skill][Jenis] ringkasan singkat
Versi     : 1.1
Tanggal   :
Jenis     : Matan / Bahasa / Syarah / Sumber / Alur / Usulan fitur
Prioritas : Tinggi / Sedang / Rendah
Tahap     :
Halaman   :
Sekarang  :
Harusnya  :
Alasan atau rujukan :
```

Issues bersifat publik, sehingga jangan mencantumkan data pribadi.

## Changelog

### 1.1

- Tahap 3 dirombak: syarah berbahasa Arab yang membangun pemahaman dari konsep dasar sampai matan.
- Tambah `contoh/tahap-3.md` sebagai acuan gaya.
- Tahap 1: perangkat susun matan sesuai kebutuhan dan peta konsep visual bila didukung.
- Panduan mengirim materi dan tips diperbarui.
- Lisensi CC BY-NC-SA 4.0 dan tautan issues.

### 1.0

- Rilis awal.

## Lisensi

Dilisensikan di bawah [CC BY-NC-SA 4.0](LICENSE.md): boleh dibagikan dan dikembangkan dengan mencantumkan sumber ([fariqsutikno/syarh-raudhatu-nazhir](https://github.com/fariqsutikno/syarh-raudhatu-nazhir)), bukan untuk tujuan komersial, dan turunannya memakai lisensi yang sama.
