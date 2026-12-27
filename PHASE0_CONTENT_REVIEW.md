# HASIL PEMERIKSAAN ISI AWAL — FASE 0

Tanggal pemeriksaan: 2026-12-27  
Repository: `koenbroto25/pajak_arsila_2025`  
Branch: `main`  
Snapshot sebelum pembaruan hasil: `db7114aacf2cbe2bc56539714200c4105840a061`

## 1. Cakupan yang benar-benar diperiksa

| Sumber | Hasil |
|---|---|
| 12 PDF SPT Masa 2025 | Semua berhasil diekstrak secara lokal dengan `pdftotext -layout`; masing-masing 2 halaman. Masa pajak, status normal/pembetulan, angka utama bagian I–III diperiksa. |
| `Data Surat Jalan PT Bakrie Metal Industries.xlsx` | 16 sheet berhasil dibaca. Sheet `Data Total` dan sheet pendukung diperiksa untuk struktur kolom dan isi. |
| Duplikasi biner | Ditemukan satu pasangan file dengan blob SHA identik: faktur pajak SAMI 18 Februari 2026 berada di dua folder. |
| Sumber lainnya | Belum dilakukan pemeriksaan isi satu per satu. |

## 2. Temuan SPT Masa PPN 2025

Register per bulan tersedia di `SPT_REGISTER_2025.csv`. Semua angka berikut merupakan angka yang terbaca pada formulir, bukan hasil asumsi.

- 12 dari 12 PDF SPT dapat dibaca dan masing-masing berisi 2 halaman.
- Januari dan Februari 2025 bertanda **PEMBETULAN**. Keduanya menampilkan nilai kurang bayar yang sama dengan SPT sebelumnya dan nilai akibat pembetulan sebesar 0. Status ini penting: jangan memperlakukan keduanya sebagai SPT normal tanpa memeriksa riwayat pelaporan.
- Maret, April, Mei, Juni, Juli, Agustus, September, Oktober, November, dan Desember bertanda **NORMAL**.
- Nilai PPN keluaran terbesar yang tercatat pada formulir ada di Oktober: Rp29.568.000; DPP penyerahan Rp268.800.000.
- September mencatat PPN keluaran Rp19.974.625, PPN masukan yang dapat diperhitungkan Rp2.070.750, dan kompensasi Rp286.000; kurang bayar tercantum Rp17.903.875.
- Mei–Agustus masing-masing menunjukkan PPN keluaran Rp0, PPN masukan Rp286.000, dan posisi lebih bayar Rp286.000. Pada September terdapat baris kompensasi Rp286.000. Rangkaian ini perlu ditelusuri terhadap SPT dan bukti kompensasi yang sah; jangan menjumlahkan empat nilai lebih bayar itu sebagai empat kredit terpisah.
- November menunjukkan angka nol pada keluaran, masukan, dan kurang/lebih bayar.
- SPT hanya menunjukkan angka pelaporan. Dokumen ini sendiri tidak membuktikan bahwa kurang bayar telah disetor. Register sengaja menandai status pembayaran sebagai tidak dibuktikan oleh SPT.

**Penting:** nilai kurang/lebih bayar per masa tidak boleh dijumlahkan begitu saja menjadi kewajiban kas tahunan. Januari–Februari adalah pembetulan; Mei–Agustus memiliki saldo lebih bayar; kompensasi lintas masa harus ditelusuri sebelum konsolidasi.

## 3. Temuan spreadsheet Bakrie

Workbook memiliki 16 sheet. Sheet `Data Total` memuat antara lain nomor PO, tanggal, nama barang, jumlah/satuan, keterangan bayar, referensi PO, dan referensi faktur. Sheet lainnya terutama memuat rincian surat jalan/kuantitas.

Dalam pemeriksaan struktur workbook, **tidak ditemukan kolom nominal rupiah** seperti harga, DPP, PPN, total tagihan, atau nilai pembayaran. Karena itu:
- workbook ini bukan ledger moneter;
- label `LUNAS` atau `TERBAYAR` tidak diperlakukan sebagai bukti pembayaran;
- data kuantitas tidak dijadikan fokus rekonstruksi;
- workbook hanya dipakai sebagai indeks penghubung PO/dokumen, bukan dasar total rupiah.

## 4. Duplikasi dan kualitas sumber

Dua path berikut mempunyai blob SHA yang sama (`2c076af07433cded9863806f10546ecc9ab6ca7a`):
- `PT SAMI-20261227T140103Z-1-001/PT SAMI/FAKTUR/FAKTUR PAJAK SAMI INVOICE 18 FEBRUARI 2026.pdf`
- `SAMI/FAKTUR PAJAK SAMI INVOICE 18 FEBRUARI 2026.pdf`

Ini adalah duplikasi biner persis. Perlakukan sebagai satu dokumen sumber untuk penghitungan, sambil mempertahankan kedua lokasi sebagai jejak asal file.

## 5. Batasan dan pekerjaan tersisa

Fase 0 **belum lulus**. Pemeriksaan ini hanya mencakup 12 SPT dan 1 workbook, bukan seluruh file. Belum ada kesimpulan lengkap tentang:
- keterbacaan seluruh invoice, faktur pajak, PO, penawaran, NPWP, DOCX, TXT, dan gambar;
- duplikasi konten selain pasangan biner yang ditemukan;
- validasi periode seluruh dokumen dari tanggal/isi internal;
- ada/tidaknya bukti pembayaran bank/kas di seluruh arsip;
- kelengkapan bukti transaksi dan keterkaitan invoice–faktur pajak–PO.

Akses GitHub binary melalui konektor tidak memberikan file biner langsung ke lingkungan pemeriksaan lokal pada sesi ini, sedangkan salinan lokal yang tersedia hanya mencakup SPT dan workbook Bakrie. Karena itu pemeriksaan tidak boleh diklaim meliputi semua 90 blob. Tidak ada layanan OCR berbayar yang digunakan.

## 6. Arahan fase berikutnya

1. Lanjutkan Fase 0 pada dokumen moneter 2025: invoice dan faktur pajak, lalu PO sebagai referensi nilai pesanan.
2. Pisahkan dokumen 2024/2026 dan tandai transaksi lintas periode untuk penilaian cut-off.
3. Identifikasi bukti bank/kas secara eksplisit; bila tidak ada dalam arsip, catat sebagai gap, bukan menyimpulkan sudah dibayar.
4. Setelah register SPT diverifikasi lengkap terhadap halaman PDF, lanjutkan rekonsiliasi SPT dengan faktur pajak/invoice. Jangan menyatakan pajak lunas tanpa NTPN/bukti setor.


## 7. Pemeriksaan lanjutan workbook Bakrie — catatan cut-off

Pemeriksaan lanjutan dilakukan pada salinan workbook lokal yang sama. Fokus tetap pada identifikasi risiko periode transaksi; rincian kuantitas tidak direkonstruksi sebagai tujuan tersendiri.

Temuan tambahan:
- Sheet `Data Total` dan sheet rincian mengandung tanggal penyerahan yang melintasi 2024, 2025, dan 2026. Karena itu tanggal PO tidak cukup untuk menentukan periode pengakuan transaksi.
- Pada sheet `SOLAR PO1125148`, baris surat jalan `000092` tertulis tanggal **4 Desember 2026**, sementara PO bernomor `PO/1125/148` dan baris lain pada kelompok yang sama memuat tanggal November–Desember 2025. Ini adalah **anomali tanggal yang perlu dikonfirmasi dari dokumen primer**; tidak boleh otomatis dikoreksi menjadi 2025.
- Pada sheet `SOLAR PO1125214`, terdapat beberapa tanggal penyerahan Januari 2026 yang terkait kelompok PO Desember 2025. Perlakuan periode dan nilai rupiahnya belum dapat diputuskan hanya dari workbook.
- Pada sheet `GAS O2 CO2 PO1225223`, terdapat tanggal 23 dan 29 Desember 2025 serta 5 Januari 2026. Ini juga merupakan konteks lintas-periode yang perlu diuji terhadap invoice/faktur pajak dan ketentuan saat transaksi.
- Workbook memuat label `LUNAS` dan `TERBAYAR`, tetapi tidak memuat bukti arus kas maupun nominal pembayaran yang dapat diverifikasi. Status tersebut tetap **bukan bukti pelunasan**.

Tidak ada nominal rupiah baru yang dapat diekstrak dari workbook ini. Semua temuan di atas merupakan petunjuk cut-off/rujukan dokumen, bukan dasar menghitung pendapatan, biaya, atau pembayaran.

## 8. Batas pemeriksaan dokumen moneter dan blocker akses

Pemeriksaan lanjutan invoice/faktur pajak belum dapat dilaksanakan secara sahih dari file yang tersedia di lingkungan kerja saat ini. Konektor GitHub dapat mengembalikan metadata/path dan teks file, tetapi tidak menyediakan konten PDF/XLSX biner langsung ke alat ekstraksi lokal. Salinan lokal yang ditemukan saat pemeriksaan ini hanya mencakup 12 SPT dan workbook Bakrie.

Konsekuensi:
- Belum ada nilai invoice/faktur pajak Bakrie, SAMI, atau Korindo yang boleh dinyatakan telah diekstrak pada pembaruan ini.
- Belum ada kesimpulan apakah arsip mengandung rekening koran, bukti transfer, kuitansi, atau NTPN selain yang telah teridentifikasi dari metadata.
- Fase 0 dan fase 2–4 tetap terbuka.
- Tidak digunakan OCR berbayar, layanan berbayar, atau metode yang menimbulkan biaya.

Langkah teknis berikutnya adalah memperoleh salinan biner dokumen moneter dari sumber repo ke lingkungan pemeriksaan dengan cara yang tersedia dan tanpa biaya; setelah itu ekstraksi dilakukan per file, bukan berdasarkan nama file. Jika akses biner tetap tidak tersedia, blocker harus dicatat dan pekerjaan tidak boleh digantikan dengan perkiraan nominal.


## 9. Verifikasi ulang angka SPT dan koreksi definisi kolom register

Pada pemeriksaan ulang terhadap teks hasil ekstraksi lokal seluruh 12 PDF, ditemukan kelemahan pada versi awal `SPT_REGISTER_2025.csv`: kolom bernama `dpp_penyerahan_ppn` sebelumnya diisi dengan angka kolom pertama pada formulir (Harga Jual/Ekspor/DPP), padahal untuk beberapa masa formulir juga menampilkan DPP Nilai Lain/DPP pada kolom kedua. Contohnya April 2025: Harga Jual Rp66.000.000, DPP Rp60.500.000, dan PPN keluaran Rp7.260.000. Register telah dikoreksi agar Harga Jual dan DPP menjadi dua kolom terpisah.

### Angka yang dibaca dari tabel penyerahan pada halaman 1

| Masa | Harga Jual/Penyerahan (Rp) | DPP yang ditampilkan (Rp) | PPN Keluaran (Rp) |
|---|---:|---:|---:|
| Januari | 62.000.000 | 56.833.333 | 6.820.000 |
| Februari | 109.469.440 | 100.346.986 | 12.041.638 |
| Maret | 86.364.060 | 79.167.055 | 9.500.047 |
| April | 66.000.000 | 60.500.000 | 7.260.000 |
| Mei | 0 | 0 | 0 |
| Juni | 0 | 0 | 0 |
| Juli | 0 | 0 | 0 |
| Agustus | 0 | 0 | 0 |
| September | 181.587.500 | 166.455.208 | 19.974.625 |
| Oktober | 268.800.000 | 246.400.000 | 29.568.000 |
| November | 0 | 0 | 0 |
| Desember | 19.800.000 | 18.150.000 | 2.178.000 |

Angka di atas adalah angka formulir yang terbaca, bukan rekonsiliasi dengan invoice atau pembukuan. Jumlah nilai Harga Jual/Penyerahan pada 12 SPT adalah Rp794.021.000; jumlah kolom DPP yang ditampilkan adalah Rp727.852.582; jumlah PPN keluaran yang tercantum adalah Rp87.342.310. Jumlah-jumlah ini hanya agregat aritmetis dari angka bulanan SPT, bukan kesimpulan omzet final atau pajak kas tahunan.

### Angka masukan dan saldo

- PPN masukan yang dapat diperhitungkan: Januari Rp1.331.000; Februari Rp2.098.800; Maret–April Rp0; Mei–Agustus masing-masing Rp286.000; September Rp2.070.750; Oktober–Desember Rp0.
- Pada September, angka Rp2.070.750 termasuk kompensasi kelebihan PPN masukan Rp286.000 sebagaimana tercantum di SPT.
- Mei–Agustus masing-masing menunjukkan posisi lebih bayar Rp286.000. Saldo-saldo tersebut tidak dijumlahkan sebagai empat kredit yang terpisah untuk kesimpulan tahunan; alur kompensasinya harus ditelusuri.
- Januari dan Februari bertanda PEMBETULAN. Status dan angka tersebut tetap harus diperlakukan sebagai angka pada dokumen pembetulan yang tersedia, bukan digabung dengan versi SPT lain yang belum ditemukan.
- Semua kolom pembayaran tetap tidak dibuktikan oleh SPT.

### Output diperbarui

`SPT_REGISTER_2025.csv` telah diperbarui dengan kolom:
- `harga_jual_penyerahan_rp`
- `dpp_penyerahan_rp`
- `ppn_keluaran_rp`
- `ppn_masukan_dapat_diperhitungkan_rp`
- `kompensasi_kelebihan_ppn_masukan_rp`
- `ppn_disetor_dimuka_rp`
- `ppn_kurang_lebih_bayar_rp`

Ini merupakan koreksi definisi kolom untuk mencegah angka Harga Jual dibaca keliru sebagai DPP. Pemeriksaan silang ke invoice/faktur pajak belum dilakukan.


## 10. Klarifikasi kompensasi PPN Mei–September 2025

Pemeriksaan ulang Bagian II.E, II.G, dan III.E pada PDF SPT lokal menunjukkan alur yang lebih spesifik daripada catatan awal:

| Masa | Kompensasi II.E | Pajak Masukan dapat diperhitungkan II.G | PPN kurang/(lebih) bayar III.E |
|---|---:|---:|---:|
| Mei | Rp0 | Rp286.000 | (Rp286.000) |
| Juni | Rp286.000 | Rp286.000 | (Rp286.000) |
| Juli | Rp286.000 | Rp286.000 | (Rp286.000) |
| Agustus | Rp286.000 | Rp286.000 | (Rp286.000) |
| September | Rp286.000 | Rp2.070.750 | Rp17.903.875 |

Mei memilih opsi kompensasi pada Bagian III.H. Mulai Juni, Bagian II.E menunjukkan kompensasi Rp286.000 dari masa sebelumnya; nilai yang sama muncul berlanjut sampai September. Karena itu Rp286.000 adalah saldo bergulir, bukan empat kredit baru pada Juni–September. Untuk September, selisih aritmetis II.G dikurangi II.E adalah Rp1.784.750 sebagai Pajak Masukan selain kompensasi (bukan klasifikasi final atas invoice sumber).

SPT_REGISTER_2025.csv telah diperbarui: kolom kompensasi kini mencatat Rp286.000 pada Juni, Juli, Agustus, dan September, dengan catatan eksplisit bahwa kemunculan berulang adalah saldo yang sama. Nilai pada kolom Pajak Masukan yang dapat diperhitungkan tetap sesuai Bagian II.G. Jangan menjumlahkan kolom kompensasi antarbulan sebagai kredit baru.

## 11. Uji akses dokumen biner melalui GitHub — blocker masih terbuka

Konektor GitHub berhasil mengembalikan satu PDF invoice Bakrie dalam bentuk base64 dan metadata blob, sehingga akses ke byte biner di sisi konektor terbukti tersedia. Namun lingkungan eksekusi yang tersedia untuk sesi ini tidak menyediakan jalur untuk menulis/menyerahkan hasil base64 tersebut menjadi file lokal yang dapat dibaca pdftotext/parser XLSX, dan tidak memiliki fasilitas decoding/dekompresi yang diperlukan untuk mengekstrak konten dokumen secara andal. Percobaan ini tidak menghasilkan ekstraksi nominal.

Dengan demikian:
- Tidak ada nominal invoice/faktur pajak yang diklaim telah diperiksa.
- Status blocker berubah dari “konektor tidak dapat mengembalikan biner” menjadi “biner dapat diambil sebagai base64, tetapi belum dapat dipindahkan ke lingkungan ekstraksi lokal”.
- Tidak digunakan OCR/layanan berbayar dan tidak dilakukan deployment.


## 12. Pemeriksaan Bagian III.G pada SPT Pembetulan Januari–Februari

Teks SPT Januari dan Februari 2025 berstatus PEMBETULAN menunjukkan:

- Januari: Bagian III.E Rp5.489.000; Bagian III.F (SPT sebelumnya) Rp5.489.000; Bagian III.G Rp0.
- Februari: Bagian III.E Rp9.942.838; Bagian III.F (SPT sebelumnya) Rp9.942.838; Bagian III.G Rp0.

Jadi nilai kurang bayar pada III.E tidak boleh disebut sebagai tambahan pajak akibat pembetulan. Selisih pembetulan pada III.G adalah nol untuk kedua masa. Ini tidak membuktikan pembayaran atas kurang bayar tersebut; bukti setor/NTPN masih harus ditemukan. Kolom baru `ppn_selisih_akibat_pembetulan_spt_rp` ditambahkan ke register untuk memisahkan kedua konsep.


## 13. Antrean pemeriksaan dokumen moneter 2025

Berdasarkan 89 baris `SOURCE_INVENTORY.csv`, dibuat `MONETARY_DOCUMENT_QUEUE_2025.csv` dengan 41 kandidat: 14 faktur pajak, 12 invoice, dan 15 PO/pesanan. Kandidat meliputi dokumen yang nama filenya mengindikasikan 2025, lintas tahun, atau belum menyebut periode. Karena itu semua tanggal dan periode harus diverifikasi dari isi dokumen.

Kolom nominal invoice, DPP, PPN, total tagihan, dan tanggal terverifikasi sengaja kosong. Status setiap baris adalah BELUM DIEKSTRAK. Tidak ada nominal yang disimpulkan dari nama file, dan PO tidak disamakan dengan invoice atau bukti pembayaran.

Penyaringan metadata/path tidak menemukan nama file yang secara eksplisit menunjukkan rekening koran, bukti transfer, kuitansi, bukti bayar, NTPN, SSP, atau billing. Temuan ini terbatas pada metadata; belum membuktikan tidak adanya bukti pembayaran di dalam file lain. Pemeriksaan isi dokumen moneter masih terblokir oleh belum tersedianya file biner di lingkungan ekstraksi lokal.


## 14. Pemeriksaan tanggal tanda tangan SPT dan jatuh tempo tercetak

Halaman 2 dari seluruh 12 PDF diperiksa untuk tanggal tanda tangan dan baris jatuh tempo. Hasil ditambahkan ke `SPT_REGISTER_2025.csv` melalui tiga kolom: `tanggal_tanda_tangan_spt`, `jatuh_tempo_tercetak_spt`, dan `catatan_perbandingan_tanggal`.

Untuk SPT NORMAL, tanggal tanda tangan yang tercetak sesudah jatuh tempo formulir pada Maret (49 hari), April (18), Juni (7), Juli (37), Agustus (7), September (53), Oktober (23), dan November (19). Mei dan Desember tercetak sebelum jatuh tempo masing-masing 12 hari. Januari dan Februari bertanda PEMBETULAN; perbandingan ini tidak digunakan untuk menilai keterlambatan SPT awal.

**Peringatan:** tanggal tanda tangan dokumen tidak membuktikan tanggal SPT diterima DJP. Karena BPE/tanda terima elektronik belum tersedia dalam sumber yang diperiksa, temuan ini hanya indikator pemeriksaan lanjutan dan tidak boleh dipakai sebagai kesimpulan keterlambatan, sanksi, atau pembayaran.


## 15. Pemeriksaan bukti pelaporan dan pembayaran pada PDF SPT

Seluruh 12 PDF SPT (dua halaman per file) diperiksa teksnya untuk penanda NTPN, kode billing, tanggal bayar/setor, SSP, dan bukti penerimaan elektronik. Tidak ditemukan penanda atau nomor bukti tersebut pada PDF SPT yang diperiksa. Ini hanya menyatakan isi 12 PDF SPT; bukan kesimpulan bahwa bukti tidak ada di folder lain, dokumen lain, atau akun DJP.

Dibuat `SPT_EVIDENCE_GAP_2025.csv` sebagai daftar kendali bukti per masa. Seluruh 12 masa berstatus TERBUKA. Bukti yang diminta:
- BPE/tanda terima DJP untuk setiap masa; Januari dan Februari perlu BPE SPT awal serta pembetulannya.
- NTPN/bukti setor untuk masa dengan PPN kurang bayar yang tercantum pada register.
- Riwayat kompensasi Rp286.000 dari Mei sampai September agar saldo tidak dihitung ganda.
- Konfirmasi BPE untuk November yang angka SPT-nya nihil.

Tanggal tanda tangan pada PDF tetap bukan tanggal penerimaan DJP. Tanpa BPE, tidak dibuat kesimpulan keterlambatan. Tanpa NTPN/bukti setor, tidak dibuat kesimpulan pembayaran.


## 16. Pemeriksaan ulang seluruh worksheet workbook Bakrie

Pemeriksaan lokal lanjutan memuat seluruh 16 worksheet, termasuk 12 worksheet berstatus hidden. Tidak ditemukan kolom tersembunyi. Terdapat 47 formula, dan formula yang ditinjau mengolah jumlah/kuantitas PO dan surat jalan (contohnya penjumlahan kuantitas dan perbandingan jumlah), bukan nominal uang.

Nilai numerik pada worksheet yang diperiksa merupakan nomor urut atau jumlah/kuantitas. Tidak ditemukan kolom harga, DPP, PPN, total tagihan, atau nominal pembayaran. Sheet `Sheet6` memuat label status `TERBAYAR`; label tersebut tidak disertai bukti arus kas atau nilai pembayaran yang dapat diverifikasi, sehingga tidak boleh dipakai untuk menyatakan pelunasan.

**Kesimpulan:** pemeriksaan worksheet hidden dan formula tidak menghasilkan nominal rupiah. Workbook Bakrie tetap bukan ledger moneter dan hanya dapat dipakai sebagai indeks/konteks pendukung. Tidak ada angka transaksi yang ditambahkan berdasarkan workbook ini.


## 17. Audit kerangka workbook rekonstruksi dan pemeriksaan ulang SPT

File lokal `Kerangka_Rekonstruksi_Pajak_Arsila_2025.xlsx` diperiksa pada lima sheet: `Ringkasan`, `SPT Masa 2025`, `Matching Invoice`, `Temuan & Gap`, dan `Panduan & Sumber`.

Temuan:
- Sheet `SPT Masa 2025` masih berisi kerangka kosong dengan 12 baris bulan; kolom nomor bukti, tanggal lapor, tanggal bayar, nominal dibayar, dan NTPN belum terisi.
- Sheet `Matching Invoice` menyediakan 500 baris kerja dan rumus selisih invoice-vs-bayar serta jeda invoice-ke-pembayaran, tetapi belum ada transaksi yang diekstrak. Rumus bukan bukti bahwa nilai invoice atau pembayaran sudah tersedia.
- Sheet `Temuan & Gap` sudah mencatat isu lintas tahun, anomali tanggal, dokumen Korindo/SAMI yang belum dicocokkan, dan gap bukti bank/kas.
- Workbook adalah template kerja, bukan hasil rekonstruksi yang telah selesai. Angka SPT yang sudah diverifikasi berada di `SPT_REGISTER_2025.csv`; register tersebut tetap menjadi sumber angka SPT yang dipakai sampai workbook diisi dan diverifikasi.

Pemeriksaan ulang teks hasil ekstraksi lokal atas seluruh 12 PDF SPT juga memastikan kata yang muncul terkait "pembayaran" adalah judul bagian formulir `Pembayaran Kembali Pajak Masukan yang Tidak Dapat...`, bukan bukti setor. Tidak ditemukan nomor NTPN, kode billing, SSP, BPE, atau nomor tanda terima elektronik di dalam 12 PDF SPT yang diperiksa.

### Pembaruan inventaris repo

Tree GitHub pada HEAD `072b9b588dd1fe6bac2a9b2188471e60b6c37db7` diperiksa ulang secara rekursif dan tidak terpotong. Repo memuat dokumen moneter untuk tiga kelompok lawan transaksi: Bakrie Metal Industries, SAMI, dan Korindo. Kandidat transaksi 2025 yang sudah terdaftar di `MONETARY_DOCUMENT_QUEUE_2025.csv` tetap harus diekstrak dari isi biner; nama file saja belum cukup untuk menetapkan tanggal, nominal, atau masa pajak. Beberapa dokumen SAMI/Korindo 2026 dan dokumen 2024 tetap dipisahkan dari cakupan utama 2025 kecuali terbukti sebagai bukti lintas-periode.

**Status:** pemeriksaan kerangka kerja dan teks SPT selesai; pemeriksaan isi invoice/faktur pajak/PO serta bukti kas-bank masih terblokir. Tidak ada angka transaksi moneter yang ditambahkan dari nama file atau template.


## 18. Pemeriksaan arsip ZIP Bakrie — PO, invoice, dan faktur pajak (27 Desember 2026)

Pengguna menyerahkan tiga arsip ZIP dari folder Bakrie: `PO.zip`, `INVOICE.zip`, dan `FAKTUR PAJAK.zip`. Arsip berhasil dibuka lokal tanpa layanan OCR berbayar. Isi arsip:
- PO: 14 PDF.
- Invoice: 8 PDF.
- Faktur pajak: 12 PDF.

### Faktur pajak yang berhasil diekstrak

Dua belas PDF faktur pajak memiliki teks yang dapat diekstrak. Register rinci dibuat pada `BAKRIE_FAKTUR_PAJAK_REGISTER.csv`, termasuk NSFP, tanggal tanda tangan elektronik, harga jual, DPP, PPN, dan catatan periode.

Temuan utama:
- Delapan faktur menunjukkan tanggal tanda tangan elektronik pada 2025.
- Empat faktur menunjukkan tanggal tanda tangan elektronik 26–27 Januari 2026, walaupun nama file/referensi PO menunjukkan transaksi 2025. Keempatnya ditandai lintas tahun dan tidak otomatis dimasukkan ke angka 2025.
- Satu faktur mengacu PO bertanggal 24 Desember 2024, tetapi tanda tangan elektronik faktur tercetak 15 Juli 2025; periode transaksi perlu diklarifikasi.
- Satu faktur transportasi Rp8.000.000 dicatat sebagai jasa transportasi terpisah, bukan digabung diam-diam dengan penjualan solar.
- Angka yang diekstrak adalah nilai yang tercetak pada faktur; validitas, tanggal penyerahan, masa pajak, pembatalan/penggantian, dan pencocokan ke SPT masih perlu diperiksa.

### Batas pemeriksaan PO dan invoice

Sebagian besar PDF PO dan invoice berupa pindai/gambar. Ekstraksi teks langsung tidak menghasilkan teks yang cukup. OCR lokal telah dicoba tetapi tidak selesai dalam batas waktu eksekusi; karena itu **belum ada nominal PO/invoice yang dinyatakan terverifikasi**. Tidak ada nilai yang disimpulkan dari nama file. Dokumen tersebut tetap masuk antrean pemeriksaan isi.

### Status pembayaran

Ketiga ZIP yang diserahkan berisi PO, invoice, dan faktur pajak. Tidak ada bukti transfer/rekening koran/kuitansi pembayaran yang teridentifikasi dari tiga arsip ini. Status pembayaran transaksi Bakrie tetap belum terbukti; invoice dan faktur pajak bukan bukti pelunasan.

**Status:** ekstraksi faktur pajak Bakrie sebagian selesai; pemeriksaan PO/invoice, pencocokan transaksi, rekonsiliasi SPT, dan bukti kas/bank masih terbuka.


### Koreksi hitungan arsip dan status ekstraksi — 28 Desember 2026

Daftar isi ketiga ZIP diperiksa ulang satu per satu. Jumlah PDF aktual adalah PO 14, invoice 8, dan faktur pajak 12. Catatan sebelumnya yang menyebut 14 PDF faktur pajak keliru karena entri direktori ikut dihitung. Semua 12 PDF faktur pajak berhasil diekstrak teksnya. Pada PO, 3/14 PDF menghasilkan teks langsung yang dapat dibaca dan 11/14 tidak; pada invoice, 0/8 menghasilkan teks langsung yang dapat dibaca. Percobaan OCR lokal belum selesai dalam batas waktu eksekusi sehingga nominal PO/invoice tetap BELUM TERVERIFIKASI.

Faktur pajak dalam arsip ini adalah faktur pajak keluaran PT Arsila kepada Bakrie, sehingga diperlakukan sebagai kandidat bukti penjualan dan PPN keluaran, bukan pembelian PT Arsila. Tidak ada bukti pembayaran bank/kas dalam ketiga ZIP tersebut. Jumlah nominal faktur tidak boleh dianggap sebagai omzet 2025 final sebelum matching ke invoice, tanggal penyerahan, status faktur, dan SPT.


## 19. Ekstraksi lanjutan invoice dan PO Bakrie — 28 Desember 2026

OCR lokal dan inspeksi visual berhasil membaca tiga invoice kandidat transaksi 2025. Nilai yang tampak pada dokumen:

| Invoice | Tanggal tercetak | PO pada isi | Subtotal Rp | PPN Rp | Total Rp |
|---|---|---|---:|---:|---:|
| Gas PO0525049 | 22-05-2025 | PO/0525/049; uraian menyebut 20-05-2025 | 8.652.500 | 951.775 | 9.604.275 |
| Gas CO2 (nama file PO0725015) | 06-08-2025 | PO/0725/154 tanggal 30-07-2025 | 31.587.500 | 3.474.625 | 35.062.125 |
| Gas PO0925078 | 22-09-2025 | PO/0925/078 | 22.770.000 | 2.504.700 | 25.274.700 |

Ketiga subtotal dan PPN cocok secara nominal dengan faktur pajak terkait pada register faktur. Matching ini masih sebatas nominal; belum membuktikan pembayaran dan belum menyelesaikan penentuan masa pajak. Perbedaan tanggal invoice 22 Mei versus uraian 20 Mei dan mismatch nama file invoice CO2 versus PO yang tertulis di isi dokumen dicatat sebagai anomali yang perlu ditelusuri.

Satu PO 2025 yang dapat dibaca langsung: PO/0125/212 tanggal 24 Januari 2025 untuk solar, subtotal Rp112.000.000, PPN Rp12.320.000, total Rp124.320.000. Nilai cocok dengan faktur pajak PO0125212. PO adalah dokumen pesanan, bukan bukti invoice final atau pembayaran. Dua PO lain yang teksnya terbaca langsung berasal dari 2024 dan tidak masuk periode utama.

Hasil ini telah dicatat di MONETARY_DOCUMENT_QUEUE_2025.csv. OCR batch dihentikan karena batas waktu; invoice dan PO scan lainnya masih belum terverifikasi. Belum ada bukti transfer/rekening koran/kuitansi pembayaran dari arsip Bakrie. Tahap berikutnya adalah menyelesaikan scan tersisa dan matching faktur–invoice–PO–SPT per masa, terutama dokumen dengan tanggal lintas tahun.


### Kemajuan ekstraksi PO Bakrie — 28 Desember 2026

OCR lokal pada gambar scan berhasil membaca 7 PO: PO/0525/049, PO/0725/154, PO/0925/076, PO/1125/148, PO/1225/223, PO/0225/124, dan PO/1224/096. Nilai yang terbaca dicatat di antrean moneter. Ini adalah transkripsi OCR, bukan verifikasi final terhadap dokumen asli.

Tiga anomali perlu pemeriksaan visual: PO/0925/076 memiliki perbedaan subtotal dengan baris perkalian; PO/1225/223 memiliki pembacaan PPN OCR yang tidak konsisten dengan grand total; PO/1224/096 memiliki selisih Rp5.000 antara subtotal + PPN dan grand total. PO tahun 2024 tetap dipisahkan dari transaksi 2025. Dari 14 PO, 7 belum diekstrak; invoice belum terverifikasi. Tidak ada bukti pembayaran yang diperoleh dari PO.


## 18. OCR lokal lanjutan — invoice dan PO Bakrie (2026-12-28)

### Invoice tambahan yang terbaca
1. `INVOICE SOLAR TAHAP 3 PO_0852_052.pdf`: invoice no. 121/AMS/INV/0825, tanggal 12-08-2025; subtotal Rp150.000.000, PPN Rp16.500.000, total Rp166.500.000. Referensi PO di OCR terbaca PO/0852/052; dokumen PO 12-08-2025 yang tersedia bernomor PO/0825/052. Kesesuaian nomor perlu pemeriksaan visual, meskipun nominalnya sama.
2. `INVOICE SOLAR TAHAP 4 PO 0925076.pdf`: invoice no. 222/AMS/INV/0925, tanggal 22-09-2025; subtotal Rp75.000.000, PPN Rp8.250.000, total Rp83.250.000; referensi PO/0925/076.

Kedua nominal invoice tersebut sama dengan faktur pajak terkait pada register. Ini adalah matching nominal, bukan bukti pembayaran atau keputusan masa pajak final.

### PO tambahan yang terbaca
- `GAS 0925_078 22 Sep 2025.pdf`: PO/0925/078, tanggal 22-09-2025; subtotal Rp22.770.000, PPN Rp2.504.700, grand total Rp25.274.700. Nilai total sama dengan invoice gas yang sudah diekstrak. OCR pada rincian baris barang perlu inspeksi visual.
- `PO SOLAR 0825_052 12 agus 2025.pdf`: tanggal 12-08-2025; subtotal Rp150.000.000, PPN Rp16.500.000, total Rp166.500.000.
- `PO JAMINAN TABUNG GAS 1225_225 23 Des 2025.pdf`: PO/1225/225, tanggal 23-12-2025; jaminan tabung, subtotal Rp30.000.000, PPN Rp0, grand total Rp30.000.000. Perlakuan sebagai deposit/jaminan perlu konfirmasi; tidak otomatis beban atau pembayaran.
- `PO SOLAR PO_0725_015 3 Juli 2025.pdf`: PO/0725/015 tanggal 03-07-2025 berstatus DRAFT; OCR membaca subtotal Rp150.000.000, PPN Rp16.500.000, total Rp166.500.000. Jangan gunakan sebagai PO final. Perlu klarifikasi apakah pesanan berbeda dari Solar tahap 3 Agustus 2025.

### Batasan dan koreksi status
OCR dilakukan lokal tanpa layanan berbayar. Hasil OCR adalah alat bantu dan tidak menggantikan inspeksi visual. Nomor PO tahap 3 masih ambigu antara PO/0852/052 dan PO/0825/052. Dokumen DRAFT dipisahkan dari PO final. Tidak ditemukan bukti pembayaran dari dokumen PO/invoice ini.

Status kerja invoice Bakrie: 5/8 PDF berhasil diekstrak lokal (tiga invoice gas dan dua invoice solar); sisa dokumen perlu pemeriksaan, termasuk pemisahan dokumen 2026. Status seluruh PO belum lulus verifikasi isi dan matching, sehingga angka PO tidak boleh dijumlahkan sebagai pembelian terealisasi.


## 19. Aturan PO Bakrie berstatus DRAFT — konfirmasi pemilik dokumen

Pemilik dokumen mengonfirmasi bahwa Bakrie kadang menerbitkan PO berstatus DRAFT tanpa menyusulkan PO asli. Oleh karena itu, PO DRAFT tetap diperlakukan sebagai PO/rujukan pesanan sepanjang tidak ditemukan PO lain dengan isi/transaksi yang sama sebagai pengganti.

Penerapan:
- Jangan menolak atau mengeluarkan PO hanya karena label DRAFT.
- Lakukan pencarian dokumen dengan isi/transaksi sama untuk mendeteksi duplikasi atau penggantian.
- Bila isi sama, tautkan sebagai satu transaksi pesanan dan jangan menggandakan nominal.
- Bila isi berbeda, catat selisih dan jangan menyatakan duplikat tanpa dasar.
- Tetap pisahkan fungsi PO dari invoice, bukti penyerahan, dan bukti pembayaran.

Implikasi untuk PO/0725/015 tanggal 03-07-2025: status DRAFT tidak lagi dianggap blocker validitas PO rujukan. PO tersebut tetap masuk register sebagai PO rujukan sementara; pencocokan isi dengan PO/0825/052 dan dokumen transaksi terkait masih harus dilakukan.
