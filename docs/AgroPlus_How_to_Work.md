# AgroPlus - How to Work

AGROPLUS HOW TO WORK Panduan pelaksanaan kerja kelompok untuk membangun
prototipe AgroPlus di Figma

Versi: 1.1 Tanggal: 26 November 2026 Status: Dokumen acuan prototipe
Figma

Dokumen ini disusun sebagai pegangan kerja kelompok untuk menerjemahkan
hasil riset dan laporan AgroPlus menjadi prototipe antarmuka. Data
contoh, aturan simulasi, dan keputusan desain yang belum ditetapkan
dalam laporan diberi label sebagai asumsi prototipe.

## 1. Tujuan Panduan

Dokumen ini menjelaskan cara kelompok menerjemahkan PRD AgroPlus menjadi
file Figma yang rapi, konsisten, dapat diklik, dan siap dipresentasikan.
PRD menjelaskan apa yang harus dibuat; How to Work menjelaskan bagaimana
kelompok mengerjakannya.

## 2. Prinsip Kerja

-   Jadikan PRD sebagai sumber keputusan utama. Jangan menambah fitur
    besar tanpa persetujuan kelompok.

-   Kerjakan mobile terlebih dahulu sebagai acuan komponen, lalu
    adaptasikan ke desktop.

-   Bangun design system dan komponen bersama sebelum setiap anggota
    membuat banyak halaman.

-   Gunakan design system dan frame yang sudah disetujui sebagai acuan.
    Jangan membuat arah visual, warna, tipografi, spacing, navigasi, atau
    komponen baru per layar; gunakan komponen/variant yang tersedia.

-   Utamakan alur demo P1--P3. Halaman lain harus mendukung alur
    tersebut.

-   Gunakan data dummy secara konsisten dan beri label demo.

-   Semua interaksi hanya simulasi Figma; jangan menjanjikan fungsi
    backend yang belum dibuat.

## 3. Struktur File Figma

Buat satu file Figma tim dengan nama: AgroPlus -- Prototype. Buat
halaman (Pages) berikut:

| Urutan | Nama Page | Isi |
|---|---|---|
| 00 | 00 – Cover & Notes | Nama proyek, anggota, versi, catatan keputusan. |
| 01 | 01 – Design System | Warna, tipografi, grid, spacing, ikon, komponen. |
| 02 | 02 – Mobile – Shared | Splash, pilih peran, login, profil/pengaturan. |
| 03 | 03 – Mobile – Pelaku Usaha | Dashboard dan fitur pelaku usaha sesuai scope Gerbang A–C. |
| 04 | 04 – Mobile – Mitra | Dashboard dan pengelolaan mitra sesuai scope Gerbang A–B. |
| 05 | 05 – Mobile – Pemerintah | Dashboard dan pengelolaan informasi sesuai scope Gerbang A–B. |
| 06 | 06 – Desktop – Pelaku Usaha | Adaptasi desktop untuk alur prioritas yang disepakati. |
| 07 | 07 – Desktop – Mitra | Adaptasi desktop untuk alur pendukung yang disepakati. |
| 08 | 08 – Desktop – Pemerintah | Adaptasi desktop untuk alur pendukung yang disepakati. |
| 09 | 09 – Prototype Flow | Peta alur, catatan pengujian, dan frame presentasi. |

## 4. Penamaan Frame dan Layer

Gunakan pola nama konsisten: \[ROLE\] / \[FEATURE\] / \[PAGE\] /
\[STATE\]. Contoh: PU / Price / List / Default, PU / Calculator / Result
/ Filled, MI / Facility / Form / Empty.

Kode peran: SH = shared, PU = pelaku usaha, MI = mitra, PM =
pemerintah/lembaga. Nama layer gunakan istilah fungsional seperti
Header, Search Bar, Price Card, Primary Button, Bottom Navigation.
Hindari nama seperti Rectangle 42 atau Frame 19.

## 5. Ukuran Frame dan Grid

| Konteks | Rekomendasi awal | Catatan |
|---|---|---|
| Mobile | 390 × 844 px | Gunakan Auto Layout; periksa area aman atas/bawah. |
| Desktop | 1440 × 900 px | Gunakan sidebar atau top navigation sesuai rancangan. |
| Margin mobile | 20 px | Jaga jarak kiri dan kanan tetap konsisten. |
| Jarak antar elemen | 8 / 12 / 16 / 24 px | Gunakan skala spacing, bukan angka acak. |
| Radius kartu | 12–16 px | Konsisten di semua halaman. |
| Tombol utama | Tinggi sekitar 48 px | Area tekan cukup besar dan label jelas. |

Ini adalah ukuran awal yang direkomendasikan, bukan batas mutlak.
Sesuaikan jika konten membutuhkan ruang lebih besar.

## 6. Design System: Urutan Pembuatan

Sebelum menggambar semua halaman, buat komponen dasar berikut pada page
Design System:

-   Color styles: Primary, Secondary, Accent, Background, Surface, Text,
    Muted, Error, Warning, Success.

-   Text styles: Display/Heading, Section Heading, Body, Caption,
    Button.

-   Buttons: Primary, Secondary, Text/Ghost, Disabled.

-   Form controls: Text input, dropdown, search field, checkbox/radio,
    slider, helper/error text.

-   Cards: Price Card, Summary Card, Directory Card, Product Card,
    Result Card.

-   Navigation: Header, Bottom Navigation mobile, Sidebar/top navigation
    desktop.

-   Feedback: Badge status, toast/confirmation, empty state, error
    state, modal.

Gunakan warna dasar PRD: #164E63, #0F766E, #22A06B, #F5F7FA, #FFFFFF,
#172B35, #64748B. Gunakan font Inter. Buat komponen sebagai Figma
Components dan gunakan instances pada frame lain agar perubahan mudah
disebarkan.

## 7. Urutan Pengerjaan yang Disarankan

| Tahap | Pekerjaan | Hasil yang harus ada |
|---:|---|---|
| 1 | Buat file, pages, cover, dan aturan penamaan | Struktur file tim disepakati. |
| 2 | Buat design system dan komponen dasar | Warna, teks, tombol, input, kartu, navigasi siap dipakai. |
| 3 | Buat frame shared: splash, pilih peran, login | Alur masuk ke tiga peran berjalan. |
| 4 | Buat dashboard mobile tiga peran | Dashboard konsisten dan kontennya sesuai peran. |
| 5 | Buat alur P1: harga dan simulasi | Daftar → perbandingan → simulasi → hasil. |
| 6 | Buat alur P2: kalkulator | Form → hasil jual mentah vs olahan → perbandingan dan BEP. |
| 7 | Buat alur P3: checklist kesegaran | Pilih ikan → checklist → hasil dan disclaimer. |
| 8 | Buat fitur pendukung Gerbang B | Daftar/detail katalog atau direktori; satu form Mitra dan satu form Pemerintah. |
| 9 | Lengkapi Gerbang C bila waktu cukup | Riwayat, pencatatan kas, bantuan, state tambahan. |
| 10 | Adaptasi desktop sesuai scope | Layout desktop dibuat untuk layar yang disepakati, bukan sekadar diperbesar. |
| 11 | Hubungkan prototype dan uji | Tautan, tombol, dan skenario demo berfungsi. |

## 8. Inventaris Frame Acuan

Jumlah frame dapat disesuaikan setelah tim menyepakati kedalaman fitur.
Daftar berikut adalah inventaris kerja yang disarankan, bukan kewajiban
membuat setiap state sebagai halaman terpisah bila dapat ditangani
dengan overlay atau variant.

### 8.1 Shared / Mobile

- SH-01 Splash
- SH-02 Role Selection
- SH-03 Login
- SH-04 Login Error
- SH-05 Profile & Settings

### 8.2 Pelaku Usaha / Mobile

- PU-01 Dashboard
- PU-02 Price List; PU-03 Price Detail; PU-04 Price Comparison
- PU-05 Price Simulation; PU-06 Price Simulation Result
- PU-07 Freshness Selection; PU-08 Freshness Checklist; PU-09 Freshness Result
- PU-10 Calculator Form 1; PU-11 Calculator Form 2; PU-12 Calculator Result; PU-13 Business Comparison
- PU-14 Calculation History; PU-15 History Detail
- PU-16 Cash Record (opsional, Gerbang C)
- PU-17 Product Catalog; PU-18 Product Detail
- PU-19 Facility Directory; PU-20 Facility Detail
- PU-21 Buyer Directory; PU-22 Buyer Detail
- PU-23 Help & Training; PU-24 Help Detail
- PU-25 Search Results; PU-26 Empty / No Results

### 8.3 Mitra / Mobile

- MI-01 Dashboard; MI-02 Partner Profile; MI-03 Edit Partner Profile
- MI-04 Facility Management; MI-05 Facility Form; MI-06 Facility Detail Preview
- MI-07 Buyer Needs Management; MI-08 Buyer Needs Form
- MI-09 Verification Status; MI-10 Save Confirmation

### 8.4 Pemerintah/Lembaga / Mobile

- PM-01 Dashboard; PM-02 Reference Price Management; PM-03 Reference Price Form
- PM-04 Aid Management; PM-05 Aid Form
- PM-06 Training Management; PM-07 Training Form; PM-08 Save Confirmation

### 8.5 Desktop

Buat adaptasi desktop hanya untuk halaman yang masuk ke alur demo dan
navigasi utama sesuai scope Gerbang A–B. Jangan hanya meregangkan frame
mobile: gunakan ruang desktop untuk sidebar, area konten lebih lebar,
tabel/list yang lebih informatif, dan panel detail bila relevan.

Inventaris ini adalah daftar acuan, bukan kewajiban membuat semua frame.
Gerbang A pada PRD menentukan layar wajib; fitur Gerbang B/C dibuat
sesuai waktu dan dicatat jika disederhanakan atau ditunda.

## 9. Blueprint Pembuatan Dashboard Mobile

Mulai dari frame 390 × 844 px. Susun elemen dari atas ke bawah:

| Bagian | Isi | Panduan layout |
|---|---|---|
| Status/header | Sapaan singkat, nama/identitas demo, ikon profil/notifikasi bila digunakan | Tinggi secukupnya; jangan menghabiskan ruang layar. |
| Ringkasan harga | Judul "Harga Ikan Hari Ini" dan lokasi/tanggal update demo | Tampilkan 2–3 kartu ringkas atau satu kartu dengan dua lokasi. |
| Aksi cepat | Harga, Cek Kesegaran, Kalkulator | Gunakan 3 tombol/kartu yang mudah dikenali. |
| Rekomendasi/insight | Satu informasi singkat seperti perubahan skenario atau pengingat | Jangan memenuhi dashboard dengan paragraf panjang. |
| Navigasi bawah | Beranda, Harga, Kalkulator, Direktori, Profil | Gunakan label teks agar mudah dipahami. |

Prinsip visual: satu layar pertama harus menjawab tiga hal---pengguna
sedang berada di mana, informasi penting apa yang tersedia, dan tindakan
utama apa yang dapat dilakukan. Isi dashboard Pelaku Usaha berbeda dari
Mitra dan Pemerintah, tetapi pola header, kartu, jarak, dan navigasinya
tetap konsisten.

## 10. Cara Menghubungkan Prototype

-   Atur frame awal (starting point) pada halaman pilih peran atau
    splash.

-   Gunakan On click → Navigate to untuk perpindahan halaman utama.

-   Gunakan overlay untuk modal, konfirmasi, dropdown, atau toast jika
    sesuai.

-   Gunakan Change to untuk komponen yang memiliki variant, misalnya tab
    atau status pilihan.

-   Atur tombol Back agar kembali ke frame sebelumnya atau ke halaman
    induk yang logis.

-   Pastikan setiap CTA utama memiliki tujuan. Jika fitur hanya demo,
    arahkan ke layar keterangan demo, bukan dibiarkan mati.

## 11. Skenario Demo Utama

Skenario ini menjadi alur presentasi utama. Gunakan akun demo atau
tombol masuk visual; tidak perlu kredensial sungguhan.

| Langkah | Aksi presenter | Frame/hasil yang ditunjukkan |
|---:|---|---|
| 1 | Pilih peran Pelaku Usaha dan masuk | Dashboard Pelaku Usaha |
| 2 | Buka referensi harga | Daftar harga dengan lokasi dan tanggal demo |
| 3 | Bandingkan Lampulo dan Rukoh | Perbedaan harga antar lokasi |
| 4 | Ubah skenario harga | Simulasi turun/normal/naik dan hasilnya |
| 5 | Buka kalkulator | Isi input biaya dan produk sesuai data demo PRD |
| 6 | Lihat hasil kalkulator | Modal, pendapatan, laba, BEP estimasi, dan perbandingan |
| 7 | Buka checklist kesegaran | Pilih kondisi mata, insang, tekstur |
| 8 | Lihat hasil checklist | Ringkasan indikator dan disclaimer |
| 9 | Buka direktori bila Gerbang B selesai | Contoh fasilitas atau calon pembeli |

Skenario tambahan: masuk sebagai Mitra untuk memperlihatkan pengelolaan
fasilitas/kebutuhan pembeli; masuk sebagai Pemerintah/Lembaga untuk
memperlihatkan pengelolaan referensi harga, bantuan, dan pelatihan.

## 12. Pembagian Kerja Tim

Jika kelompok terdiri dari lima tim kecil, pembagian berikut dapat
digunakan. Jika jumlah anggota berbeda, gabungkan atau pecah kelompok
kerja tanpa mengubah urutan dependensi.

| Tim | Tanggung jawab | Dependensi |
|---|---|---|
| A – Design System & Shared | Cover, design system, komponen, splash, pilih peran, login | Dikerjakan paling awal; komponen dipakai semua tim. |
| B – Harga & Simulasi | Daftar/detail harga, perbandingan lokasi, simulasi, hasil | Gunakan komponen dari Tim A. |
| C – Kalkulator & Kesegaran | Kalkulator dan hasil P2, checklist dan hasil P3 | Gunakan angka demo dan rumus kalkulator dari PRD v1.1. |
| D – Katalog & Direktori | Katalog olahan, detail, fasilitas, pembeli/agen, pencarian | Gunakan format kartu dan detail yang seragam; Gerbang B/C. |
| E – Mitra & Pemerintah | Dashboard, satu form utama tiap peran, status, konfirmasi | Gunakan pola dashboard/form dari design system; Gerbang B. |

Satu orang koordinator desain sebaiknya menjaga konsistensi komponen,
penamaan, dan prototype flow. Hindari setiap tim membuat warna, tombol,
atau navigasi sendiri.

## 13. Aturan Data Demo

-   Tambahkan label "Data Demo" di area yang mudah terlihat.

-   Gunakan tanggal contoh yang sama dalam seluruh frame terkait.

-   Gunakan jenis ikan dan angka yang sama pada daftar harga, detail,
    simulasi, dan kalkulator bila saling terhubung.

-   Jangan mengarang klaim bahwa mitra sudah diverifikasi atau data
    harga diperbarui oleh instansi tertentu.

-   Jika foto hanya ilustrasi, gunakan gambar yang sesuai dan jangan
    menyebutnya foto dokumentasi lokasi.

## 14. Checklist Quality Assurance

| Area | Pemeriksaan |
|---|---|
| Visual | Warna, font, ukuran teks, radius, spacing, dan ikon konsisten. |
| Konten | Tidak ada typo; harga dan angka bertanda demo; istilah mudah dipahami. |
| Navigasi | Tidak ada halaman utama yang buntu; tombol Back dan CTA bekerja. |
| Form | Field memiliki label, contoh input, dan error/helper bila diperlukan. |
| Kalkulator | Hitung manual seluruh angka demo di PRD v1.1; pastikan laba dan BEP konsisten. |
| Checklist | Disclaimer terlihat; hasil mengikuti aturan demo yang disepakati. |
| Responsif | Tampilan mobile dan desktop yang termasuk scope terbaca dan tidak terpotong. |
| Presentasi | Starting point, alur utama P1–P3, dan alur peran Gerbang B yang selesai sudah diuji. |

## 15. Tata Cara Kolaborasi

-   Gunakan satu file Figma tim dan satu halaman Design System sebagai
    sumber komponen.

-   Setiap anggota mengerjakan page/area yang ditugaskan; jangan
    mengedit komponen global tanpa koordinasi.

-   Berikan nama jelas pada frame dan tandai status kerja: Draft,
    Review, atau Final melalui section/label internal.

-   Saat meminta review, sertakan link frame dan pertanyaan spesifik
    yang perlu diperiksa.

-   Jika ada perubahan keputusan produk, tulis di catatan keputusan dan
    perbarui PRD sebelum mengubah banyak frame.

-   Sebelum presentasi, koordinator melakukan satu putaran uji prototype
    dari awal sampai akhir.

### Jejak progres dan pergantian alat AI

- Catat progres pada halaman `00 – Cover & Notes` di file Figma tim. Gunakan status `Draft`, `Review`, atau `Final` untuk frame/alur, serta cantumkan pemilik dan langkah berikutnya.
- Perbarui catatan setelah satu alur atau checkpoint penting selesai; tidak perlu mencatat setiap perubahan kecil atau memakai persentase progres.
- Saat berpindah antara Antigravity dan Kiro, sertakan link file Figma, PRD dan How to Work versi terbaru, serta ringkasan handoff berikut:

  ```text
  Terakhir diperbarui:
  Alat yang digunakan:
  Alur/frame yang selesai:
  Sedang dikerjakan:
  Langkah berikutnya:
  Keputusan dan data yang sudah dikunci:
  Hambatan atau keputusan yang masih terbuka:
  ```

- Jangan menyimpan status hanya di riwayat chat. Perbarui catatan Figma terlebih dahulu agar alat atau anggota tim lain dapat melanjutkan tanpa menebak konteks.
- Tetapkan satu alat sebagai editor untuk alur yang sedang dikerjakan. Alat lain dapat digunakan untuk review; hindari mengedit frame yang sama secara bersamaan.
- Saat membuat layar lanjutan, gunakan komponen dan pola dari design system serta frame yang sudah disetujui. Jika kebutuhan tidak tercakup, ajukan pola baru di catatan keputusan dan minta persetujuan koordinator sebelum menerapkannya.

## 16. Definition of Done

**Gerbang A siap dipresentasikan apabila:**

- Ketiga peran memiliki dashboard yang sesuai dan dapat dibuka dari alur masuk.
- Alur P1, P2, dan P3 dapat diperagakan dari awal sampai hasil tanpa tautan putus.
- Data demo, hasil kalkulator, serta disclaimer checklist konsisten dengan PRD.
- Komponen visual utama konsisten dan file Figma tertata.
- Prototype diuji oleh setidaknya satu anggota yang bukan pembuat alur.

**Gerbang B/C diselesaikan sesuai scope yang disepakati:**

- Fitur Gerbang B/C yang dipilih memiliki alur minimum dan tautan berfungsi.
- Versi desktop tersedia untuk layar yang disepakati; layar yang ditunda dicatat pada cover/notes Figma.
- Seluruh data demo dan asumsi yang ditampilkan diberi label.

## 17. Keputusan Konten yang Masih Perlu Dibuat

Keputusan berikut belum ditetapkan dalam PRD dan tidak boleh
disamarkan sebagai fakta:

- Harga demo untuk TPI Lampulo dan Pasar Rukoh serta tanggal contoh yang sama di seluruh layar terkait.
- Deskripsi visual indikator Baik/Perlu Diperhatikan/Buruk pada mata, insang, dan tekstur.
- Nama dan data dummy fasilitas serta calon pembeli/agen.
- Produk katalog yang akan ditampilkan dan konten detailnya.

Jangan menunda pembuatan frame inti karena konten pendukung belum final.
Gunakan placeholder berlabel demo dan ganti secara konsisten setelah tim
menyepakati datanya.

## Akhir Panduan

Ikuti urutan kerja dari design system dan shared flow, lanjutkan P1, P2,
P3, lalu fitur pendukung, adaptasi desktop sesuai scope, dan quality
assurance. Untuk kerja dengan AI, berikan PRD dan How to Work v1.1
sebagai konteks; minta AI mengerjakan satu alur pada satu waktu. Tetapkan
satu alat sebagai pelaksana untuk alur tersebut dan gunakan alat lain
untuk review, bukan mengedit frame yang sama bersamaan. Koordinator
menyetujui perubahan pada design system dan keputusan produk.
