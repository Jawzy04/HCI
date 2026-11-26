# AgroPlus - Product Requirements Document (PRD)

AGROPLUS PRODUCT REQUIREMENTS DOCUMENT (PRD) Spesifikasi kebutuhan
produk dan ruang lingkup prototipe antarmuka AgroPlus

Versi: 1.1 Tanggal: 26 November 2026 Status: Dokumen acuan prototipe
Figma

Dokumen ini disusun sebagai pegangan kerja kelompok untuk menerjemahkan
hasil riset dan laporan AgroPlus menjadi prototipe antarmuka. Data
contoh, aturan simulasi, dan keputusan desain yang belum ditetapkan
dalam laporan diberi label sebagai asumsi prototipe. Keputusan v1.1
ditetapkan untuk menjaga scope dan konsistensi demo; keputusan tersebut
bukan klaim data pasar atau aturan usaha yang tervalidasi.

## Kontrol Dokumen

| Elemen | Keterangan |
|---|---|
| Nama produk | AgroPlus |
| Jenis keluaran | Prototipe interaktif high-fidelity di Figma |
| Platform desain | Mobile dan desktop |
| Pengguna utama | Pelaku usaha perikanan; mitra; pemerintah/lembaga pendukung |
| Tujuan dokumen | Menjadi acuan fitur, alur, konten, dan kriteria penerimaan prototipe |
| Batas teknis | Tidak membangun backend, database, API, autentikasi sungguhan, atau integrasi eksternal |

## 1. Ringkasan Produk

AgroPlus adalah rancangan platform informasi dan alat bantu keputusan
untuk pelaku usaha perikanan skala kecil. Produk dirancang untuk
membantu pengguna melihat referensi harga ikan lokal, memeriksa
indikator kesegaran secara sederhana, membandingkan potensi penjualan
ikan mentah dan produk olahan, serta menemukan fasilitas pengolahan
maupun calon pembeli/agen.

Prototipe juga memperlihatkan area kerja mitra dan pemerintah/lembaga
pendukung. Mitra dapat melihat rancangan pengelolaan profil, fasilitas,
dan kebutuhan pembelian. Pemerintah/lembaga pendukung dapat melihat
rancangan pengelolaan referensi harga, bantuan, pendanaan, dan
pelatihan. Seluruh aktivitas tersebut hanya disimulasikan pada Figma.

## 2. Latar Belakang dan Masalah

Berdasarkan temuan laporan kelompok dari wawancara di TPI Lampulo dan
Pasar Rukoh, permasalahan yang hendak dijawab mencakup:

-   Informasi harga ikan berubah-ubah dan informasi pembanding antar
    lokasi belum mudah diakses.

-   Pelaku usaha menilai kesegaran ikan secara manual, misalnya melalui
    kondisi mata, insang, dan tekstur tubuh.

-   Pelaku usaha perlu mempertimbangkan biaya, tempat, alat, dan
    keterampilan sebelum mengolah ikan.

-   Pencatatan keuangan usaha belum selalu dilakukan secara tertulis
    atau terstruktur.

-   Informasi fasilitas pengolahan, calon pembeli/agen, bantuan, dan
    pelatihan belum terpusat.

## 3. Visi, Tujuan, dan Nilai Produk

Visi: Menyediakan satu tempat informasi dan alat bantu sederhana agar
pelaku usaha perikanan dapat mengambil keputusan usaha dengan lebih
terarah.

Tujuan prototipe:

-   Memperlihatkan informasi referensi harga ikan berdasarkan lokasi.

-   Mendemonstrasikan simulasi perubahan harga untuk membantu pengguna
    memahami kemungkinan skenario.

-   Mendemonstrasikan checklist indikator kesegaran ikan yang mudah
    dipahami.

-   Membantu pengguna membandingkan usaha menjual ikan mentah dengan
    mengolahnya menjadi produk.

-   Menyediakan katalog produk olahan serta direktori fasilitas dan
    calon pembeli/agen.

-   Memperlihatkan bagaimana mitra dan lembaga pendukung dapat mengelola
    informasi di dalam platform.

Nilai utama: informasi lebih terpusat, perhitungan usaha lebih mudah
dipahami, dan akses ke peluang pengolahan maupun pemasaran lebih
terarah.

## 4. Pengguna dan Kebutuhan

| Peran | Kebutuhan utama | Fokus tampilan |
|---|---|---|
| Pelaku usaha | Harga, simulasi, pemeriksaan indikator kesegaran, kalkulator, katalog, fasilitas, pembeli, bantuan | Dashboard operasional dan alat bantu keputusan |
| Mitra | Mengelola profil, informasi fasilitas, kapasitas, alat, atau kebutuhan pembelian | Dashboard dan formulir pengelolaan |
| Pemerintah/lembaga pendukung | Mengelola referensi harga serta informasi bantuan, pendanaan, dan pelatihan | Dashboard pengelolaan informasi |

## 5. Ruang Lingkup Prototipe

### 5.1 Termasuk dalam prototipe

**Gerbang A - wajib untuk demo**

- Halaman pembuka, pemilihan peran, login visual, dan dashboard untuk ketiga peran.
- Alur P1: referensi harga, perbandingan lokasi, simulasi, dan hasil simulasi.
- Alur P2: kalkulator perbandingan penjualan ikan mentah dan produk olahan.
- Alur P3: checklist kesegaran berbasis mata, insang, dan tekstur beserta hasil dan saran.
- Tautan prototype untuk menjalankan ketiga alur dari awal sampai hasil.

**Gerbang B - fitur peran dan pendukung**

- Satu alur kelola fasilitas untuk Mitra, termasuk form dan konfirmasi simpan.
- Satu alur kelola referensi harga untuk Pemerintah/Lembaga, termasuk form dan konfirmasi simpan.
- Contoh daftar dan detail katalog produk serta direktori fasilitas/pembeli.
- Pencarian/filter sederhana dengan contoh hasil dan keadaan tanpa hasil bila waktu memungkinkan.

**Gerbang C - penyempurnaan**

- Riwayat perhitungan, pencatatan kas sederhana, bantuan/pelatihan, dan state error/empty tambahan.
- Adaptasi desktop untuk layar Gerbang A dan alur Gerbang B yang selesai; tidak perlu menggandakan seluruh inventaris mobile.

Gerbang A adalah acceptance gate presentasi. Gerbang B dan C dapat disederhanakan atau ditunda bila waktu terbatas, dengan keputusan dicatat pada cover/notes Figma.

### 5.2 Tidak termasuk dalam prototipe

- Database, backend, API, autentikasi dan otorisasi sungguhan.
- Pengambilan harga pasar secara real-time atau sinkronisasi data otomatis.
- Penyimpanan riwayat/formulir secara permanen.
- Integrasi WhatsApp/telepon, pembayaran, GPS, peta langsung, dan notifikasi.
- Verifikasi identitas mitra atau sertifikasi mutu/kesegaran ikan.
- Model prediksi harga, rekomendasi berbasis machine learning, atau validasi ilmiah keamanan pangan.

## 6. Arsitektur Informasi (Sitemap)

| Area | Halaman/fitur |
|---|---|
| Umum | Splash; pilih peran; login; profil dan pengaturan |
| Pelaku usaha | Dashboard; daftar harga; detail harga; perbandingan lokasi; simulasi harga; checklist kesegaran; kalkulator; hasil kalkulasi; riwayat; pencatatan sederhana; katalog; direktori fasilitas; direktori pembeli/agen; bantuan/pelatihan; pencarian |
| Mitra | Dashboard; profil mitra; kelola fasilitas; formulir fasilitas; kelola kebutuhan pembeli; formulir kebutuhan; status verifikasi |
| Pemerintah/lembaga | Dashboard; kelola referensi harga; formulir harga; kelola bantuan; formulir bantuan; kelola pelatihan; formulir pelatihan |

## 7. Kebutuhan Fungsional

Kode berikut menjadi checklist implementasi. Semua interaksi bersifat
simulasi Figma, kecuali disebutkan sebagai konten statis.

| Kode | Kebutuhan | Kriteria ringkas |
|---|---|---|
| FR-01 | Pemilihan peran | Pengguna dapat memilih Pelaku Usaha, Mitra, atau Pemerintah/Lembaga. |
| FR-02 | Login visual | Tombol masuk mengarahkan ke dashboard sesuai peran; tidak memvalidasi akun sungguhan. |
| FR-03 | Dashboard berbasis peran | Kerangka dashboard konsisten; konten dan navigasi sesuai peran. |
| FR-04 | Referensi harga | Menampilkan nama ikan, harga, lokasi, dan tanggal pembaruan. |
| FR-05 | Perbandingan harga | Pengguna dapat membandingkan harga TPI Lampulo dan Pasar Rukoh. |
| FR-06 | Simulasi harga | Pengguna memilih skenario naik/normal/turun dan persentase perubahan. |
| FR-07 | Hasil simulasi | Menampilkan harga hasil simulasi dan perbandingan dengan harga acuan. |
| FR-08 | Checklist kesegaran | Pengguna memilih kondisi mata, insang, dan tekstur. |
| FR-09 | Hasil checklist | Menampilkan ringkasan indikator dan saran; bukan sertifikasi keamanan pangan. |
| FR-10 | Kalkulator usaha | Pengguna mengisi input bahan baku, biaya, produk olahan, dan harga jual. |
| FR-11 | Perbandingan usaha | Menampilkan perbandingan hasil jual mentah dan hasil olahan. |
| FR-12 | Riwayat | Menampilkan contoh riwayat perhitungan statis dan detailnya. |
| FR-13 | Katalog produk | Menampilkan daftar produk olahan dan halaman detail. |
| FR-14 | Direktori fasilitas | Menampilkan pencarian/filter dan detail fasilitas. |
| FR-15 | Direktori pembeli | Menampilkan pencarian/filter dan detail kebutuhan pembeli/agen. |
| FR-16 | Kontak simulasi | Tombol kontak menampilkan konfirmasi atau pesan bahwa kontak hanya demo. |
| FR-17 | Bantuan/pelatihan | Menampilkan informasi contoh bantuan, pendanaan, dan pelatihan. |
| FR-18 | Pengelolaan mitra | Mitra dapat membuka form profil, fasilitas, dan kebutuhan pembeli. |
| FR-19 | Pengelolaan lembaga | Pemerintah/lembaga dapat membuka form harga, bantuan, dan pelatihan. |
| FR-20 | Konfirmasi form | Tombol simpan menampilkan toast/halaman konfirmasi; data tidak tersimpan permanen. |
| FR-21 | Pencarian dan filter | Konten direktori/katalog dapat diperagakan melalui frame hasil yang telah disiapkan. |
| FR-22 | Keadaan khusus | Tersedia contoh empty state, error input, dan petunjuk perbaikan. |

Prioritas layar dan acceptance gate mengikuti bagian 5: FR-01 sampai FR-11 membentuk Gerbang A; fitur pendukung diprioritaskan di Gerbang B/C sesuai scope. Semua fungsi tetap simulasi Figma.

## 8. Aturan dan Asumsi Perhitungan

Bagian ini merupakan aturan desain untuk mendemonstrasikan alur
kalkulator, bukan rumus baku yang dinyatakan oleh laporan. Kelompok
harus memakai satu set angka contoh yang konsisten pada semua frame.

### 8.1 Variabel yang disediakan

Gunakan variabel bahan baku, harga beli, produk olahan, biaya variabel,
biaya tetap, rendemen, dan harga jual. Untuk demo Gerbang A, gunakan
satu set angka yang konsisten berikut.

### 8.2 Set angka demo dan rumus

Semua nilai wajib diberi label **Data Demo**. Nilai ini adalah asumsi
prototipe, bukan rekomendasi harga atau kelayakan usaha.

| Variabel | Nilai demo |
|---|---:|
| Ikan tongkol sebagai bahan baku | 10 kg |
| Harga beli ikan | Rp25.000/kg |
| Harga jual ikan mentah | Rp30.000/kg |
| Rendemen produk olahan | 30% (10 kg menjadi 3 kg produk) |
| Harga jual produk olahan | Rp165.000/kg |
| Biaya variabel pengolahan selain bahan baku | Rp90.000 per batch |
| Biaya tetap per batch | Rp60.000 |

| Komponen | Perhitungan demo |
|---|---|
| Pendapatan jual mentah | 10 kg × Rp30.000 = **Rp300.000** |
| Laba jual mentah | Rp300.000 − (10 kg × Rp25.000) = **Rp50.000** |
| Pendapatan olahan | 3 kg × Rp165.000 = **Rp495.000** |
| Total biaya variabel olahan | Bahan baku Rp250.000 + biaya variabel pengolahan Rp90.000 = **Rp340.000** |
| Total biaya olahan | Rp340.000 + biaya tetap Rp60.000 = **Rp400.000** |
| Laba olahan | Rp495.000 − Rp400.000 = **Rp95.000** |
| Selisih laba | Rp95.000 − Rp50.000 = **Rp45.000 lebih tinggi pada skenario olahan** |
| BEP output | Rp60.000 ÷ (Rp165.000 − (Rp340.000 ÷ 3 kg)) = **sekitar 1,16 kg produk** |

BEP memakai biaya variabel per kg output, termasuk alokasi biaya bahan
baku. Jika angka input atau rendemen diubah, hitung ulang seluruh hasil
dan perbarui setiap layar terkait.

### 8.3 Rekomendasi hasil

Hasil kalkulator dapat memberi label "lebih menguntungkan menjual
mentah" atau "lebih menguntungkan mengolah" berdasarkan laba bersih
yang dihitung, disertai selisih nominal dan alasan. Untuk set data demo
di atas, skenario olahan menunjukkan laba Rp45.000 lebih tinggi.
Rekomendasi tidak boleh hanya berdasarkan harga jual tertinggi.

## 9. Aturan Checklist Kesegaran

Indikator yang digunakan: mata, insang, dan tekstur. Pilihan visual yang
direkomendasikan adalah Baik, Perlu Diperhatikan, dan Buruk, disertai
deskripsi singkat pada setiap indikator.

| Hasil indikator | Aturan demo |
|---|---|
| Semua indikator Baik | Kesimpulan demo: indikator tampak baik. |
| Minimal satu Perlu Diperhatikan dan tidak ada Buruk | Kesimpulan demo: perlu perhatian. |
| Minimal satu Buruk | Kesimpulan demo: indikator menunjukkan kondisi buruk. |

Aturan ini adalah penyederhanaan untuk interaksi prototipe, bukan
standar ilmiah, pemeriksaan laboratorium, atau jaminan bahwa ikan aman
dikonsumsi. Sertakan catatan tersebut di layar hasil.

## 10. Data Contoh dan Konten

Gunakan data dummy yang diberi label "Data Demo" atau "Contoh
Prototipe". Jangan menampilkan harga contoh seolah-olah harga pasar
aktual. Rekomendasi konten awal: 3--5 jenis ikan umum, dua lokasi
pembanding (TPI Lampulo dan Pasar Rukoh), serta contoh produk olahan
seperti keumamah, ikan asin, dan abon ikan. Jenis dan angka contoh harus
disepakati kelompok.

Untuk setiap produk katalog, siapkan nama, foto ilustratif, deskripsi,
bahan baku, alat, estimasi modal, estimasi hasil produksi, estimasi
harga jual, estimasi laba, dan langkah pengolahan. Semua estimasi diberi
label contoh.

Untuk fasilitas, siapkan nama, lokasi, jenis layanan, kapasitas,
peralatan, biaya layanan, dan kontak contoh. Untuk pembeli/agen, siapkan
nama, lokasi, jenis ikan/produk yang dibutuhkan, volume, kisaran harga
jika tersedia, dan kontak contoh. Status "Terverifikasi/Belum
Terverifikasi" hanya boleh ditampilkan sebagai contoh status UI, bukan
klaim verifikasi nyata.

## 11. Kebutuhan Nonfungsional dan UX

-   Navigasi sederhana, istilah familiar, ikon mudah dikenali, dan
    tombol utama terlihat jelas.

-   Alur penting dibuat bertahap; jangan memaksa pengguna mengisi
    terlalu banyak informasi dalam satu layar.

-   Informasi harga menampilkan lokasi dan tanggal pembaruan secara
    jelas.

-   Kontras teks dan latar cukup; ukuran teks nyaman dibaca pada ponsel.

-   Komponen dan pola visual konsisten di seluruh peran.

-   Layout desktop dan mobile disusun sesuai ukuran layar, bukan sekadar
    memperbesar frame mobile.

-   Prototype harus memiliki tautan antarhalaman untuk skenario demo
    utama.

## 12. Sistem Visual Awal

| Elemen | Rekomendasi |
|---|---|
| Warna utama | #164E63 |
| Warna sekunder | #0F766E |
| Aksen | #22A06B |
| Latar | #F5F7FA |
| Permukaan kartu | #FFFFFF |
| Teks utama | #172B35 |
| Teks sekunder | #64748B |
| Error / Warning / Success | #DC2626 / #D97706 / #16A34A |
| Font | Inter |
| Frame mobile awal | 390 × 844 px |
| Frame desktop awal | 1440 × 900 px |

Nilai warna dan ukuran di atas adalah rekomendasi sistem desain awal;
kelompok boleh menyempurnakannya selama konsistensi terjaga.

## 13. Prioritas Demo

| Prioritas | Alur yang harus paling matang | Alasan |
|---|---|---|
| P1 | Referensi harga → perbandingan lokasi → simulasi | Memperlihatkan nilai informasi harga lokal. |
| P2 | Kalkulator → hasil perbandingan mentah/olahan | Memperlihatkan alat bantu keputusan usaha. |
| P3 | Checklist kesegaran → hasil dan saran | Memperlihatkan pemeriksaan indikator sederhana. |

## 14. Kriteria Penerimaan

**Gerbang A - siap demo**

- Semua tiga peran dapat dipilih dan diarahkan ke dashboard yang benar; konten dashboard sesuai peran.
- Alur P1, P2, dan P3 dapat dijalankan dari frame awal sampai layar hasil tanpa tautan buntu.
- Angka kalkulator konsisten dengan set demo pada bagian 8; label Data Demo dan disclaimer checklist terlihat.
- Tombol utama, kembali, dan navigasi yang ditampilkan memiliki tujuan yang jelas.
- Satu anggota yang bukan pembuat alur mencoba demo; tautan atau instruksi yang membingungkan diperbaiki.

**Gerbang B/C - sesuai scope yang dikerjakan**

- Direktori, katalog, detail, dan pencarian memiliki tautan prototype yang berfungsi jika termasuk Gerbang B.
- Alur form Mitra dan Pemerintah/Lembaga mencakup input serta konfirmasi simulasi jika termasuk Gerbang B.
- Frame desktop yang disepakati terbaca dan diadaptasi untuk desktop, bukan sekadar diregangkan dari mobile.
- Seluruh data contoh diberi penanda demo; tidak ada klaim data real-time.

## 15. Risiko dan Mitigasi

| Risiko | Mitigasi |
|---|---|
| Pengguna mengira harga demo adalah harga aktual | Label "Data Demo", lokasi, dan tanggal contoh selalu terlihat. |
| Hasil checklist dianggap sertifikasi keamanan ikan | Tambahkan disclaimer pada layar checklist dan hasil. |
| Hasil kalkulator tidak konsisten | Kunci satu set angka, rendemen, dan rumus; uji hitung manual. |
| Terlalu banyak layar membuat pengerjaan melebar | Dahulukan tiga alur P1–P3; fitur lain dibuat cukup untuk navigasi demo. |
| Prototype berisi tombol mati | Buat daftar pemeriksaan seluruh tombol dan tautan sebelum presentasi. |

## 16. Batasan dan Pengembangan Lanjutan

Prototipe ini hanya memvalidasi struktur informasi, tampilan, dan alur
interaksi. Tahap produk berikutnya---di luar tugas prototipe---dapat
mempertimbangkan sumber data harga yang tepercaya, tata kelola
pembaruan, validasi formula kalkulator dengan pelaku usaha, proses
verifikasi mitra, keamanan data, dan pengujian usability langsung.

## 17. Glosarium

| Istilah | Makna dalam dokumen |
|---|---|
| TPI | Tempat Pelelangan Ikan. |
| BEP | Break-even point atau titik impas. |
| Rendemen | Perbandingan jumlah produk jadi terhadap bahan baku. |
| Data demo | Data contoh untuk kebutuhan tampilan dan simulasi, bukan data aktual. |
| Prototype flow | Rangkaian tautan antar-frame untuk memperagakan skenario penggunaan. |

## Akhir Dokumen

PRD ini menjadi acuan kebutuhan produk. Jika ada perubahan fitur atau
alur, perbarui dokumen ini sebelum seluruh frame dikerjakan agar tim
tidak membuat interpretasi yang berbeda.
