# ROADMAP — REKONSTRUKSI PAJAK & KEUANGAN PT ARSILA MAJU SEJAHTERA 2025

# **TUJUAN UTAMA PEKERJAAN INI ADALAH MEMBUAT LAPORAN PAJAK TAHUN 2025 SESUAI DENGAN DATA PAJAK 2025 YANG TERSIMPAN DI REPOSITORY.**

# **FOKUS UTAMA: MENYUSUN FILE EXCEL LAPORAN PAJAK 2025.**

> **KRITERIA KECUKUPAN:** JIKA ANGKA DALAM LAPORAN PAJAK SUDAH SESUAI DENGAN NILAI PADA INVOICE ATAU PO YANG MENJADI RUJUKANNYA, KESESUAIAN TERSEBUT SUDAH CUKUP UNTUK KEBUTUHAN LAPORAN INI. CATAT SUMBER REFERENSINYA; JANGAN MEMBUAT PEKERJAAN TAMBAHAN YANG TIDAK DIPERLUKAN UNTUK MENYUSUN EXCEL LAPORAN.

> **BATAS FOKUS:** JANGAN MENGALIHKAN PEKERJAAN KE SURAT JALAN, VOLUME, LITER, TONASE, LOGISTIK, REKONSTRUKSI KAS/BANK, ATAU AUDIT KEPATUHAN MENYELURUH. Gunakan informasi tersebut hanya jika secara langsung diperlukan untuk menjelaskan angka pajak yang tidak cocok. Jangan menahan penyusunan Excel hanya karena bukti yang bukan kebutuhan laporan belum tersedia.


> **Dokumen kendali utama (single source of truth) untuk pekerjaan rekonstruksi.**  
> Semua analisis, ekstraksi, rekonsiliasi, dan keputusan fase harus mengikuti dokumen ini. Perubahan ruang lingkup atau metode wajib dicatat di bagian *Change Log*.

- **Repository:** `koenbroto25/pajak_arsila_2025`
- **Branch kerja:** `main`
- **Periode utama:** 1 Januari–31 Desember 2025
- **Tujuan:** membuat laporan pajak tahun 2025 berdasarkan data pajak 2025 di repository, dengan hasil utama berupa workbook Excel laporan pajak.
- **Status awal dokumen:** BASELINE — pekerjaan rekonstruksi belum dinyatakan selesai.
- **Snapshot inventaris Fase 0:** Git tree SHA `d4c34654ed1cd403dded4a0b34ac17ac16a7bd6e` (89 blob terinventarisasi; snapshot sebelum penambahan SOURCE_INVENTORY.csv).

---

## 1. Mandat dan batas ruang lingkup

### 1.1 Tujuan utama — WAJIB MENJADI ARAH SELURUH PEKERJAAN

**Membuat laporan pajak PT Arsila Maju Sejahtera untuk Tahun Pajak 2025 sesuai data pajak 2025 yang tersimpan di repository. Output utama dan prioritas pekerjaan adalah satu workbook Excel laporan pajak 2025 yang terisi, rapi, dan dapat diperiksa.**

Aturan kerja:
1. Gunakan data SPT 2025 sebagai kerangka laporan per masa/bulan dan jenis pajak.
2. Isi serta cocokkan angka pajak dengan dokumen moneter yang tersedia di repo, terutama faktur pajak, invoice, dan PO.
3. Jika angka pada laporan pajak sudah sesuai dengan invoice atau PO yang menjadi referensinya, tandai **SESUAI** dan lanjutkan. Tidak perlu memperluas pemeriksaan ke surat jalan atau bukti operasional lain.
4. Jika belum cocok, catat angka laporan, angka dokumen pembanding, selisih, referensi file, dan status **PERLU CEK**. Jangan mengarang angka.
5. Pisahkan dokumen 2024, 2025, dan 2026 agar tidak salah masuk masa pajak.
6. Prioritaskan penyelesaian workbook Excel; narasi audit, pencarian bukti tambahan, dan pemeriksaan lain hanya dilakukan jika dibutuhkan untuk menyelesaikan angka laporan.

**Ukuran keberhasilan:** workbook Excel laporan pajak 2025 tersusun untuk 12 masa, angka-angka sumber tercatat, status cocok/tidak cocok terlihat, dan seluruh angka dapat ditelusuri ke file sumber di repository.

### 1.2 Yang menjadi prioritas

- Nilai rupiah pada PO, invoice, faktur pajak, kuitansi, bukti transfer, rekening koran, bukti potong, dan dokumen pajak lain.
- Tanggal dokumen, tanggal transaksi/penyerahan bila tersedia, masa pajak, tanggal pembayaran, dan identitas lawan transaksi.
- Rekonsiliasi penjualan, pembelian/beban, aset/uang muka, PPN, PPh, kas/bank, serta SPT.
- Pemisahan transaksi yang terjadi pada 2025 dari dokumen 2024 dan 2026.

### 1.3 Bukan fokus utama

- Pencocokan surat jalan, volume, liter, tonase, atau jumlah barang sebagai proyek tersendiri.
- Rekonstruksi operasional logistik.
- Membuat bukti transaksi baru atau mengubah dokumen sumber.
- Mengisi nilai yang hilang dengan perkiraan agar tabel terlihat lengkap.

Data kuantitas hanya boleh dipakai sebagai konteks atau pemeriksaan silang bila membantu menguji kewajaran nilai rupiah. Jangan menghabiskan fase kerja untuk mengejar surat jalan jika tidak berdampak langsung pada rekonstruksi nominal atau kewajiban pajak.

---

## 2. Aturan kerja wajib — anti-halusinasi

Aturan ini berlaku untuk semua fase dan semua orang/agen yang mengerjakan.

1. **Tidak ada angka tanpa sumber.** Setiap nominal harus memiliki referensi file, halaman/lembar, dan lokasi/kolom sumber.
2. **Jangan menyimpulkan pembayaran dari status administratif.** Tulisan “LUNAS” pada spreadsheet, PO, atau catatan internal bukan bukti arus kas. Pembayaran baru berstatus terbukti jika didukung bukti transfer, rekening koran, kuitansi yang dapat diverifikasi, atau bukti setara.
3. **PO bukan invoice dan bukan bukti pembayaran.** PO menunjukkan pesanan/komitmen; invoice menunjukkan penagihan; faktur pajak menunjukkan data perpajakan; bukti bank/kas menunjukkan pembayaran.
4. **Faktur pajak bukan bukti pembayaran.** Faktur pajak menjadi bukti data PPN sesuai isi dan validitasnya, bukan bukti uang telah diterima/dibayar.
5. **SPT bukan bukti setor.** Angka kurang bayar pada SPT tidak boleh dianggap sudah dibayar tanpa NTPN/bukti penerimaan negara atau bukti pembayaran yang sesuai.
6. **Jangan menggandakan transaksi.** Invoice dan faktur pajak yang merujuk transaksi sama adalah dua bukti atas transaksi yang sama, bukan dua transaksi terpisah.
7. **Jangan mencampur tahun.** Dokumen 2024/2026 dapat menjadi konteks atau bukti lintas-periode, tetapi tidak otomatis masuk total transaksi 2025. Catat alasan perlakuannya.
8. **Jangan menebak tanggal atau masa pajak.** Jika tanggal dokumen, tanggal transaksi, atau masa pajak tidak jelas, tandai untuk verifikasi.
9. **Jangan mengubah dokumen asli.** Simpan file sumber apa adanya. Koreksi hasil ekstraksi dilakukan di register dengan catatan, bukan dengan mengedit bukti.
10. **Pisahkan fakta, inferensi, dan pertanyaan.** Semua hasil diberi label: TERBUKTI, HASIL HITUNG, INFERENSI, atau BELUM DIKETAHUI.
11. **Tidak ada aturan pajak yang diasumsikan berlaku tanpa verifikasi.** Ketentuan tarif, objek, fasilitas, pengkreditan, saat terutang, dan perlakuan pajak harus diperiksa berdasarkan ketentuan yang berlaku untuk masa terkait.
12. **Tidak mengklaim selesai karena file berhasil dibaca.** Fase hanya lulus setelah kriteria penerimaan dipenuhi dan hasilnya dapat ditelusuri.

Jika dua dokumen bertentangan, jangan memilih salah satunya diam-diam. Catat keduanya, tampilkan selisih, dan buat item klarifikasi.

---

## 3. Hierarki bukti dan makna dokumen

| Jenis sumber | Kegunaan utama | Tidak boleh dianggap sebagai |
|---|---|---|
| PO/kontrak/pesanan | Nilai pesanan, syarat, pihak, tanggal, termin | Tagihan final atau pembayaran |
| Invoice/tagihan | Nilai yang ditagihkan, tanggal, rincian | Bukti pembayaran |
| Faktur pajak | Nomor/tanggal faktur, identitas, DPP, PPN, kode transaksi | Bukti pembayaran |
| Bukti transfer/rekening koran | Arus kas aktual, tanggal, rekening, penerima | Otomatis beban pajak atau biaya deductible |
| Kuitansi/tanda terima | Bukti penerimaan/pembayaran sesuai validitasnya | Bukti bank jika tidak ada dukungan |
| Bukti potong/setor/NTPN | Pemotongan atau pembayaran pajak sesuai dokumen | Bukti untuk masa/jenis pajak lain |
| SPT masa/tahunan | Angka yang dilaporkan dan status pelaporan | Bukti bahwa pajak telah dibayar |
| Spreadsheet internal | Indeks, catatan, status, referensi dokumen | Bukti primer jika tidak didukung dokumen |
| Surat jalan/dokumen kuantitas | Konteks penyerahan dan pemeriksaan silang | Fokus rekonstruksi nominal |

**Prinsip:** dokumen yang berbeda dapat saling mendukung, tetapi tidak saling menggantikan. Tingkat kepercayaan ditentukan oleh isi, keaslian/validitas, keterkaitan transaksi, dan kelengkapan bukti.

---

## 4. Inventaris sumber awal yang diketahui

Inventaris ini berasal dari snapshot repository yang tercatat pada saat dokumen dibuat. Fase 0 wajib memeriksa ulang isi `main`; jangan menganggap daftar ini selalu mutakhir.

| Area/folder | Isi yang telah teridentifikasi | Perlakuan awal |
|---|---|---|
| `SPT ARSILA/` | 12 PDF SPT bulanan Jan–Des 2025 | Sumber utama untuk register SPT masa; verifikasi halaman dan seluruh angka |
| `BAKRIE_METAL_INDUTRIES/INVOICE/` | Invoice PDF, termasuk beberapa transaksi 2025 dan dokumen 2026 | Ekstrak nominal dan tanggal; pisahkan tahun |
| `BAKRIE_METAL_INDUTRIES/FAKTUR PAJAK/` | Faktur pajak PDF untuk sejumlah transaksi | Cocokkan ke invoice/PO dan masa pajak |
| `BAKRIE_METAL_INDUTRIES/PO/` | PO PDF, beberapa tanggal 2024–2026 | Ekstrak nilai pesanan dan syarat; jangan masukkan otomatis sebagai realisasi |
| `Data Surat Jalan PT Bakrie Metal Industries.xlsx` | Spreadsheet 16 sheet; memuat PO, tanggal, barang, jumlah, referensi faktur, dan keterangan bayar | Hanya indeks/konteks; bukan ledger rupiah. Kolom yang telah diperiksa tidak menyediakan nilai rupiah |
| `PT SAMI-.../PT SAMI/` | Invoice, faktur pajak, PO, NPWP, dan dokumen lain; sebagian 2025 dan sebagian 2026 | Ekstrak dokumen moneter; pisahkan tahun dan jenis bukti |
| `SAMI/` | Invoice XLSX 19/22 Des 2025, invoice dan faktur 2026, PO Des 2025/Feb 2026 | Prioritaskan dua invoice Des 2025 dan PO Des 2025; jangan campur dokumen 2026 |
| `korindo/` | Invoice, faktur pajak, PO, penawaran, NPWP, XLSX; beberapa 2025 dan banyak dokumen 2026 | Identifikasi transaksi yang benar-benar berada pada periode 2025; dokumen 2026 hanya konteks |

### Catatan yang sudah diketahui — bukan kesimpulan final

- Repository pada snapshot awal berisi 88 blob: 70 PDF, 13 spreadsheet, dan 1 image; inventaris harus dihitung ulang karena repository dapat berubah.
- Folder SPT berisi 12 file PDF untuk Januari–Desember 2025.
- Spreadsheet Bakrie yang diperiksa bukan buku nominal rupiah. Jangan menggunakannya sebagai dasar total belanja.
- Label “LUNAS” di spreadsheet tidak membuktikan pembayaran aktual.
- Sebagian dokumen bernama 2026 dan sebagian bertanggal 2024. Keduanya harus dikarantina dari total periode 2025 sampai relevansinya dibuktikan.
- Ekstraksi otomatis berbasis layanan berbayar pernah gagal karena pembatasan billing. **Jangan mengaktifkan layanan berbayar, menambahkan kartu, atau menimbulkan biaya tanpa persetujuan eksplisit.** Gunakan cara lokal/gratis yang tersedia dan lakukan pemeriksaan manual untuk angka penting.

---

## 5. Alur fase dan gerbang penerimaan

Urutan fase tidak boleh dilompati. Pekerjaan paralel diperbolehkan hanya jika dependensinya jelas; hasil tetap masuk ke register bersama dan tidak boleh saling menduplikasi.

### FASE 0 — Baseline repository dan tata kelola data

**Tujuan:** memastikan sumber yang benar-benar tersedia dan mengunci daftar dokumen.

**Pekerjaan**
- [x] Periksa branch `main` dan tree terbaru melalui GitHub API. Default branch terkonfirmasi `main`; tree SHA saat inventarisasi: `d4c34654ed1cd403dded4a0b34ac17ac16a7bd6e`.
- [x] Inventarisasi seluruh 89 blob berdasarkan path, ekstensi, ukuran, dan blob SHA; tree tidak terpotong.
- [x] Buat `SOURCE_INVENTORY.csv` berisi 89 baris sumber dengan kategori awal, indikasi periode dari nama file, dan status pemeriksaan isi.
- [x] Kelompokkan awal berdasarkan nama/path: SPT, invoice, faktur pajak, PO/pesanan, penawaran, identitas perpajakan, spreadsheet, dan dokumen lain.
- [x] Tandai indikasi tahun dari nama file; penetapan periode final tetap menunggu pemeriksaan isi.
- [x] Periksa isi dan keterbacaan 12 PDF SPT Masa 2025 (masing-masing 2 halaman) menggunakan ekstraksi teks lokal; catat status NORMAL/PEMBETULAN dan angka utama.
- [x] Periksa struktur workbook `Data Surat Jalan PT Bakrie Metal Industries.xlsx` (16 sheet); tidak ditemukan kolom nominal rupiah pada workbook.
- [x] Temukan satu duplikasi biner persis: faktur pajak SAMI 18 Februari 2026 pada dua path dengan blob SHA sama.
- [ ] Periksa keterbacaan dan isi seluruh dokumen moneter lain (invoice, faktur pajak, PO, penawaran, dan lainnya).
- [ ] Periksa duplikasi konten/versi revisi dan file sementara pada seluruh arsip.
- [ ] Validasi klasifikasi dan periode seluruh dokumen dari isi dokumen, bukan hanya nama file.
- [ ] Identifikasi secara menyeluruh bukti pembayaran bank/kas dan bukti setor pajak.

**Output wajib**
- `SOURCE_INVENTORY.csv` — inventaris metadata dan status pemeriksaan parsial; 12 SPT + 1 workbook diperiksa, 1 file duplikat ditandai.
- `PHASE0_CONTENT_REVIEW.md` — temuan isi, batasan, dan pekerjaan tersisa.
- `SPT_REGISTER_2025.csv` — ekstraksi awal angka utama 12 SPT; bukan bukti pembayaran.
- Snapshot repository yang diverifikasi sebelum pembaruan ini: 92 blob (70 PDF, 14 XLSX, 2 TXT, 1 DOCX, 1 JPEG, 2 MD, 2 CSV) pada HEAD `4c6363bfd21da83b8f9be22bad8718220a3c426d`. Dua file tambahan adalah output kerja, bukan dokumen sumber eksternal.

**Gerbang lulus**
- Seluruh file sumber di `main` tercatat atau setiap pengecualian dijelaskan. **TERPENUHI untuk metadata snapshot; status inventaris isi masih parsial.**
- Tidak ada klaim bahwa dokumen tertentu tersedia jika belum diverifikasi. **TERPENUHI.**
- Keterbacaan, duplikasi konten, dan klasifikasi periode seluruh arsip telah diperiksa. **BELUM TERPENUHI.**
- Bukti pembayaran bank/kas telah diidentifikasi atau gap-nya dibuktikan. **BELUM TERPENUHI.**

**Status aktual (2026-12-27): IN PROGRESS.** Snapshot terbaru pada HEAD sebelum pembaruan ini berisi 92 blob. Pemeriksaan isi lokal mencakup 12 SPT dan 1 workbook Bakrie; seluruh 12 SPT dapat dibaca, Januari dan Februari bertanda PEMBETULAN, dan satu pasangan file identik secara biner ditemukan. Pemeriksaan lanjutan workbook menemukan risiko cut-off untuk penyerahan yang tercatat pada 2026 dan satu anomali tanggal 4 Desember 2026 pada kelompok PO 2025. Belum ada nominal rupiah invoice/faktur pajak yang diekstrak pada pembaruan ini karena salinan biner dokumen tersebut belum tersedia di lingkungan lokal. Validasi isi dokumen moneter, periode menyeluruh, serta bukti pembayaran tetap terbuka.

### FASE 1 — Ekstraksi SPT Masa 2025

**Tujuan:** membangun register angka yang benar-benar dilaporkan dalam 12 SPT masa.

**Pekerjaan**
- [ ] Baca seluruh halaman setiap PDF SPT, bukan hanya halaman pertama atau hasil regex mentah.
- [ ] Catat masa pajak, tanggal pelaporan, status normal/pembetulan, nomor bukti penerimaan bila ada.
- [ ] Catat nilai PPN keluaran, PPN masukan, kompensasi, kurang bayar/lebih bayar, dan angka relevan lain persis sesuai label formulir.
- [ ] Catat status pembayaran hanya jika bukti setor/NTPN ditemukan.
- [ ] Verifikasi silang hasil ekstraksi dengan tampilan PDF untuk angka yang ambigu.
- [ ] Simpan referensi file dan nomor halaman untuk setiap angka.

**Output wajib**
- Register 12 masa SPT 2025.
- Ringkasan per bulan dan total tahun.
- Daftar SPT yang belum terbaca/angka ambigu.
- Daftar pembayaran pajak yang belum terbukti.

**Gerbang lulus**
- 12 dari 12 masa memiliki status: terbaca lengkap, terbaca sebagian, atau tidak terbaca — tidak boleh ada bulan yang diam-diam kosong.
- Setiap nominal memiliki halaman sumber.
- Angka kurang/lebih bayar tidak diberi status lunas tanpa bukti pembayaran.

**Status aktual (2026-12-27): IN PROGRESS.** Semua 12 PDF (dua halaman per file) telah dibaca ulang. Register diperbaiki untuk memisahkan Harga Jual/Penyerahan dari DPP yang ditampilkan SPT; contoh April: Rp66.000.000 vs Rp60.500.000. Angka utama per masa dan status NORMAL/PEMBETULAN tercatat, tetapi nomor/tanda terima, tanggal lapor, bukti penerimaan, seluruh rincian lampiran, serta penelusuran kompensasi belum tuntas. SPT tidak membuktikan pembayaran.

### FASE 2 — Ekstraksi transaksi penjualan dan pendapatan

**Tujuan:** mengidentifikasi seluruh pendapatan 2025 berdasarkan bukti moneter.

**Pekerjaan**
- [ ] Telusuri invoice penjualan dan dokumen pendukung dari seluruh pelanggan.
- [ ] Ekstrak nomor invoice, pelanggan, tanggal invoice, tanggal transaksi/penyerahan bila tercantum, DPP, PPN, total, potongan, dan termin.
- [ ] Hubungkan faktur pajak ke invoice yang sesuai.
- [ ] Pisahkan invoice 2024/2026 dan transaksi lintas tahun.
- [ ] Tandai invoice tanpa faktur pajak, faktur tanpa invoice yang ditemukan, duplikasi, pembatalan, retur, atau koreksi.
- [ ] Cocokkan ke bukti penerimaan uang jika tersedia; jangan menyamakan nilai invoice dengan kas diterima.

**Output wajib**
- `Sales Register` dengan satu baris per transaksi/invoice.
- `Output Tax Invoice Register`.
- Daftar penerimaan kas/bank yang telah dicocokkan.
- Daftar selisih dan dokumen hilang.

**Gerbang lulus**
- Semua dokumen penjualan yang teridentifikasi sudah diberi hasil: masuk periode 2025, lintas periode, di luar periode, duplikat, atau perlu klarifikasi.
- Setiap transaksi memiliki sumber dan status bukti.
- Total penjualan tidak diklaim final jika cakupan sumber belum lengkap.

**Status awal:** NOT STARTED.

### FASE 3 — Ekstraksi pembelian dan pengeluaran

**Tujuan:** merekonstruksi pengeluaran perusahaan berdasarkan nominal dan klasifikasi yang dapat dipertanggungjawabkan.

**Pekerjaan**
- [ ] Ekstrak semua invoice pemasok 2025.
- [ ] Ekstrak PO terkait sebagai pembanding nilai pesanan, bukan sebagai bukti realisasi.
- [ ] Ekstrak faktur pajak masukan dan cocokkan dengan invoice pemasok.
- [ ] Catat DPP, PPN, total tagihan, potongan, uang muka, termin, dan tanggal.
- [ ] Klasifikasikan sementara: beban operasional, persediaan, aset tetap, uang muka, deposit/jaminan, biaya dibayar di muka, atau belum dapat diklasifikasikan.
- [ ] Jangan menganggap semua pembayaran sebagai beban; jangan menganggap semua PPN masukan otomatis dapat dikreditkan.
- [ ] Tandai pembelian yang invoice/faktur pajak/bukti pembayarannya tidak lengkap.

**Output wajib**
- `Purchase Register`.
- `Input Tax Invoice Register`.
- `PO Register`.
- Daftar pembelian dan pengeluaran yang belum terklasifikasi.
- Daftar bukti yang belum ditemukan.

**Gerbang lulus**
- Setiap nominal pembelian terhubung ke file dan halaman/lembar.
- PO, invoice, faktur pajak, dan pembayaran dibedakan.
- Pengeluaran yang belum jelas klasifikasinya tidak dipaksakan menjadi beban.

**Status awal:** NOT STARTED.

### FASE 4 — Rekonstruksi pembayaran, kas, dan bank

**Tujuan:** memisahkan tagihan, kewajiban, dan arus kas aktual.

**Pekerjaan**
- [ ] Inventarisasi rekening koran, bukti transfer, kuitansi, bukti penerimaan, dan bukti kas yang tersedia.
- [ ] Ekstrak tanggal, nominal, rekening/pihak, referensi, dan uraian transaksi.
- [ ] Cocokkan pembayaran dengan invoice/PO secara satu-ke-satu atau satu-ke-banyak dengan alasan yang terdokumentasi.
- [ ] Identifikasi pembayaran parsial, pembayaran gabungan, uang muka, pelunasan, refund, biaya bank, dan transaksi yang belum teridentifikasi.
- [ ] Catat tanggal invoice berbeda dari tanggal pembayaran.
- [ ] Status “LUNAS” dari spreadsheet hanya menjadi petunjuk untuk dicari bukti lanjut.

**Output wajib**
- `Payment Register`.
- `Bank & Cash Register`.
- Daftar invoice belum dibayar/terbayar sebagian/tidak dapat dicocokkan.
- Daftar arus kas tanpa dokumen pendukung yang cukup.

**Gerbang lulus**
- Tidak ada pembayaran yang dinyatakan terbukti hanya dari label internal.
- Seluruh transaksi bank yang tersedia sudah diklasifikasikan atau ditandai belum teridentifikasi.

**Status awal:** NOT STARTED — bukti pembayaran/bank harus diverifikasi dari inventaris.

### FASE 5 — Rekonsiliasi pajak per masa

**Tujuan:** membandingkan transaksi hasil rekonstruksi dengan angka yang dilaporkan pada SPT.

**Pekerjaan**
- [ ] Rekonsiliasi PPN keluaran terhadap register penjualan dan faktur pajak keluaran.
- [ ] Rekonsiliasi PPN masukan terhadap faktur pajak masukan dan status kelayakan pengkreditan yang perlu diverifikasi.
- [ ] Rekonsiliasi kompensasi lebih bayar antar masa sesuai SPT dan bukti yang tersedia.
- [ ] Rekonsiliasi kurang/lebih bayar dengan bukti pembayaran atau kompensasi.
- [ ] Identifikasi transaksi beda masa, faktur pengganti, pembatalan, retur, dan koreksi.
- [ ] Buat daftar isu PPh (misalnya bukti potong, setor, dan kewajiban terkait) hanya berdasarkan dokumen yang ditemukan; jangan menyatakan jenis PPh atau kewajiban final sebelum dasar transaksinya diperiksa.
- [ ] Tandai selisih yang belum dapat dijelaskan dan buat pertanyaan klarifikasi.

**Output wajib**
- `Tax Reconciliation` per masa pajak.
- `PPN Bridge`: transaksi → faktur pajak → SPT → pembayaran/kompensasi.
- `PPh Register` sesuai bukti yang ditemukan.
- Daftar selisih beserta nominal dan penyebab yang diketahui/tidak diketahui.

**Gerbang lulus**
- Setiap masa memiliki status rekonsiliasi.
- Selisih tidak dihapus dengan penyesuaian tanpa bukti.
- Status pelaporan dan status pembayaran dipisahkan.

**Status awal:** BLOCKED BY PHASES 1–4.

### FASE 6 — Rekonstruksi laporan keuangan pendukung

**Tujuan:** menyusun gambaran pendapatan, biaya, aset, kewajiban, piutang, utang, dan kas berdasarkan bukti yang cukup.

**Pekerjaan**
- [ ] Susun daftar transaksi yang dapat diklasifikasikan.
- [ ] Pisahkan beban, aset, uang muka, deposit/jaminan, utang, piutang, dan transaksi pemilik.
- [ ] Rekonsiliasi saldo awal/akhir hanya jika bukti saldo tersedia.
- [ ] Tandai akun yang belum memiliki saldo awal atau dokumen pendukung.
- [ ] Susun laporan laba rugi dan posisi keuangan sebagai draft dengan batasan yang eksplisit.
- [ ] Jangan membuat saldo pembuka, saldo bank, atau nilai penyusutan tanpa sumber/asumsi yang disetujui dan dicatat.

**Output wajib**
- Draft laporan laba rugi.
- Draft posisi keuangan/neraca bila data saldo memadai.
- Daftar akun dan saldo yang belum dapat diverifikasi.
- Catatan asumsi dan keterbatasan.

**Gerbang lulus**
- Semua angka laporan dapat ditelusuri ke register.
- Laporan diberi label DRAFT jika saldo awal/akhir atau cakupan transaksi belum lengkap.
- Tidak ada angka plug/balancing figure tanpa dasar yang diungkapkan.

**Status awal:** BLOCKED BY PHASES 2–4.

### FASE 7 — Analisis gap, keputusan, dan paket final

**Tujuan:** menutup pekerjaan dengan daftar fakta, selisih, dan pertanyaan yang transparan.

**Pekerjaan**
- [ ] Jalankan pemeriksaan duplikasi, tanggal, nomor dokumen, DPP/PPN/total, dan konsistensi antar-register.
- [ ] Buat daftar dokumen hilang per transaksi dan dampaknya.
- [ ] Pisahkan gap yang dapat ditutup dari arsip yang ada dengan gap yang memerlukan konfirmasi perusahaan/bank/vendor/pelanggan.
- [ ] Buat daftar keputusan perlakuan pajak yang perlu ditinjau akuntan/konsultan pajak.
- [ ] Siapkan ringkasan eksekutif, workbook, indeks bukti, dan daftar pertanyaan klarifikasi.
- [ ] Minta review manusia yang berwenang sebelum pelaporan atau pembetulan SPT.

**Output wajib**
- Workbook rekonstruksi final/draft sesuai tingkat bukti.
- Ringkasan temuan dan rekonsiliasi.
- Evidence Gap Register.
- Daftar keputusan dan pertanyaan untuk reviewer.
- Pernyataan batasan dan daftar hal yang belum terbukti.

**Gerbang lulus**
- Tidak ada gap material yang disembunyikan.
- Semua angka penting memiliki jejak sumber.
- Reviewer dapat menelusuri angka dari ringkasan ke register lalu ke file sumber.
- Persetujuan final pelaporan dilakukan oleh pihak perusahaan dan/atau profesional pajak yang berwenang.

**Status awal:** BLOCKED BY PHASES 1–6.

---

## 6. Struktur workbook kerja yang disarankan

Workbook adalah media pencatatan angka; `ROADMAP.md` tetap mengendalikan proses.

| Sheet | Isi minimum |
|---|---|
| Dashboard | Status fase, jumlah dokumen, nominal terverifikasi, gap, isu terbuka |
| Source Inventory | Path, SHA, jenis, tanggal, periode, keterbacaan |
| SPT Masa 2025 | 12 masa, field SPT, halaman sumber, status bayar |
| Sales Register | Invoice penjualan dan data nominal |
| Output Tax Invoice | Faktur pajak keluaran dan relasi ke invoice |
| Purchase Register | Invoice pemasok, nominal, klasifikasi |
| Input Tax Invoice | Faktur pajak masukan dan relasi ke invoice |
| PO Register | Nilai pesanan dan status keterkaitan |
| Payment Register | Pembayaran aktual dan dokumen bukti |
| Bank & Cash | Mutasi kas/bank yang tersedia |
| PPh Register | Bukti potong/setor dan jenis pajak yang benar-benar ditemukan |
| Tax Reconciliation | Rekonsiliasi per masa |
| Financial Statements | Draft laporan berbasis register |
| Evidence Gaps | Bukti hilang, selisih, dampak, tindakan |
| Change Log | Perubahan data, koreksi, dan keputusan |

### Field minimum untuk setiap nominal

- ID transaksi unik.
- Jenis transaksi.
- Pihak lawan transaksi.
- Nomor dokumen.
- Tanggal dokumen.
- Tanggal transaksi/penyerahan (jika tercantum).
- Masa pajak (jika relevan).
- DPP/nilai sebelum pajak.
- PPN.
- PPh/potongan lain (jika ada).
- Total dokumen.
- Nominal dibayar.
- Tanggal pembayaran.
- Status bukti.
- Nama file sumber.
- Halaman/lembar dan referensi lokasi angka.
- Catatan ekstraksi dan reviewer.

Jangan mengisi field yang tidak tersedia dengan angka nol. Gunakan kosong/NA dan jelaskan sebabnya.

---

## 7. Standar status dan tingkat keyakinan

### Status data

| Status | Arti |
|---|---|
| `TERVERIFIKASI` | Angka dibaca dari bukti yang relevan dan telah diperiksa silang |
| `TEREKSTRAK` | Angka terbaca dari sumber, tetapi belum melalui pemeriksaan silang |
| `HASIL_HITUNG` | Angka hasil formula dari data sumber yang tercatat |
| `INFERENSI` | Dugaan kerja yang masuk akal tetapi belum dibuktikan; tidak boleh masuk angka final |
| `BELUM_TERBUKTI` | Bukti yang diperlukan belum ditemukan |
| `TIDAK_COCOK` | Dua atau lebih sumber menunjukkan nilai/identitas/tanggal berbeda |
| `DI_LUAR_PERIODE` | Dokumen/transaksi bukan periode 2025 |
| `DUPLIKAT` | Dokumen salinan/representasi transaksi yang sama |
| `TIDAK_RELEVAN` | Tidak berkontribusi pada tujuan rekonstruksi 2025 |

### Tingkat keyakinan

- **A — kuat:** sumber primer jelas, terbaca, identitas dan nominal cocok dengan bukti pendukung.
- **B — memadai:** sumber primer terbaca, tetapi bukti silang belum lengkap.
- **C — terbatas:** hasil ekstraksi ambigu atau hanya didukung sumber sekunder.
- **D — belum dapat digunakan:** nominal/relasi transaksi belum terbukti.

Tingkat keyakinan bukan pengganti status. Contoh: sebuah angka bisa berstatus TEREKSTRAK dengan keyakinan B.

---

## 8. Format pembaruan wajib setiap fase

Setiap kali fase dikerjakan, perbarui bagian fase terkait dengan format berikut. Jangan hanya menulis “selesai”.

```text
FASE:
TANGGAL UPDATE:
STATUS: NOT STARTED / IN PROGRESS / BLOCKED / REVIEW / DONE
SUMBER YANG DIPERIKSA:
JUMLAH DOKUMEN DIPERIKSA:
OUTPUT/FILE YANG DIPERBARUI:
HASIL TERBUKTI:
NOMINAL YANG BERHASIL DIEKSTRAK:
SELISIH/TEMUAN:
ITEM BELUM TERBUKTI:
BLOCKER:
KEPUTUSAN YANG DIPERLUKAN:
KRITERIA LULUS YANG SUDAH DIPENUHI:
KRITERIA LULUS YANG BELUM DIPENUHI:
LANGKAH BERIKUTNYA:
COMMIT/REFERENSI:
```

### Aturan status fase

- **NOT STARTED:** belum ada pemeriksaan yang dilakukan.
- **IN PROGRESS:** pekerjaan sedang berlangsung; output sementara tidak dianggap final.
- **BLOCKED:** ada ketergantungan atau hambatan yang mencegah pekerjaan berlanjut.
- **REVIEW:** output fase tersedia dan menunggu pemeriksaan.
- **DONE:** seluruh kriteria lulus fase terpenuhi, sumber tercatat, dan hasil telah direview.

Fase tidak boleh diberi status DONE hanya karena semua file sudah diproses oleh OCR/ekstraksi.

---

## 9. Analisis berkala dan kontrol mutu

Pada setiap akhir fase, lakukan evaluasi berikut:

1. **Coverage:** berapa dokumen yang ada dibanding yang sudah diperiksa?
2. **Completeness:** field nominal/tanggal/identitas apa yang masih kosong?
3. **Traceability:** apakah setiap angka bisa ditelusuri ke file dan halaman/lembar?
4. **Consistency:** apakah PO, invoice, faktur pajak, pembayaran, dan SPT saling cocok?
5. **Period cut-off:** apakah dokumen 2024/2026 tercampur dengan 2025?
6. **Duplication:** apakah satu transaksi dihitung lebih dari sekali?
7. **Evidence quality:** apakah sumber primer tersedia atau hanya spreadsheet/catatan?
8. **Tax treatment:** apakah perlakuan pajak telah didukung aturan yang berlaku dan review yang kompeten?
9. **Unresolved exposure:** berapa nominal yang masih belum terbukti atau tidak cocok?
10. **Next action:** tindakan terkecil yang paling efektif untuk membuka blocker.

Dashboard harus menampilkan minimal:
- Jumlah dokumen terinventarisasi/diperiksa.
- Jumlah transaksi teridentifikasi.
- Total nominal terekstrak dan total nominal terverifikasi (jangan disamakan).
- Total nilai yang belum terbukti.
- Jumlah selisih terbuka.
- Status rekonsiliasi tiap masa SPT.
- Status fase dan blocker utama.

---

## 10. Larangan dan pengamanan ruang lingkup

- Dilarang mengalihkan fokus ke pencocokan surat jalan/kuantitas tanpa alasan nominal atau pajak yang jelas.
- Dilarang menyebut semua nilai PO sebagai biaya atau semua nilai invoice sebagai kas masuk/keluar.
- Dilarang menandai transaksi lunas tanpa bukti pembayaran.
- Dilarang mengisi angka kosong berdasarkan kebiasaan, tarif perkiraan, atau pola bulan lain.
- Dilarang menganggap semua faktur pajak masukan dapat dikreditkan.
- Dilarang menganggap angka SPT sebagai bukti bahwa pembayaran pajak telah dilakukan.
- Dilarang mencampur transaksi 2026 dengan laporan 2025.
- Dilarang menghapus selisih atau gap agar rekonsiliasi tampak seimbang.
- Dilarang menggunakan layanan berbayar atau menimbulkan biaya tanpa persetujuan eksplisit.
- Dilarang melakukan perubahan terhadap file bukti asli.
- Dilarang menyatakan laporan siap disampaikan sebelum review akhir pihak yang berwenang.

Jika ada pekerjaan baru di luar mandat, catat sebagai **OUT OF SCOPE** dan jangan mengerjakannya sebelum prioritas fase utama diselesaikan atau ada persetujuan perubahan ruang lingkup.

---

## 11. Urutan eksekusi yang disepakati

Urutan standar:
1. Fase 0 — baseline dan inventaris.
2. Fase 1 — SPT masa.
3. Fase 2 — penjualan.
4. Fase 3 — pembelian/pengeluaran.
5. Fase 4 — pembayaran/kas/bank.
6. Fase 5 — rekonsiliasi pajak.
7. Fase 6 — laporan keuangan pendukung.
8. Fase 7 — gap, review, dan paket final.

Fase 2 dan 3 dapat berjalan paralel setelah inventaris sumber dikunci. Fase 4 dapat dimulai paralel jika bukti pembayaran tersedia. Fase 5 tetap bergantung pada register fase 1–4. Fase 6 bergantung pada transaksi dan saldo yang cukup. Fase 7 menutup seluruh pekerjaan.

**Prioritas pertama setelah roadmap ini disimpan:** jalankan ulang Fase 0, lalu tuntaskan ekstraksi dan verifikasi 12 SPT pada Fase 1. Jangan memulai kesimpulan pajak final sebelum register transaksi dan bukti pendukung selesai.

---

## 12. Change Log

| Tanggal | Perubahan | Alasan | Disetujui oleh |
|---|---|---|---|
| 2026-12-27 | Membuat roadmap kendali awal; menetapkan fokus nominal rupiah, bukti transaksi, SPT, rekonsiliasi, dan larangan mengarang data | Menjaga pekerjaan terarah dan dapat diaudit | Arahan pemilik proyek |
| 2026-12-27 | Menambahkan pemeriksaan isi parsial untuk 12 SPT dan 1 workbook Bakrie; menandai duplikasi biner; membuat register SPT dan laporan Fase 0 | Mengganti inventaris nama-file dengan temuan berbasis isi dan mencatat blocker secara eksplisit | Arahan pemilik proyek |
| 2026-12-27 | Menambahkan temuan cut-off workbook Bakrie: penyerahan lintas tahun dan anomali tanggal 4 Desember 2026 pada kelompok PO 2025; memperjelas bahwa nominal invoice/faktur pajak belum diekstrak karena file biner belum tersedia lokal | Mencegah tanggal/label internal dianggap bukti nominal atau pembayaran | Arahan pemilik proyek |
| 2026-12-27 | Memverifikasi ulang angka tabel SPT 12 masa; mengoreksi register agar Harga Jual/Penyerahan terpisah dari DPP yang ditampilkan SPT | Mencegah salah tafsir kolom Harga Jual sebagai DPP | Arahan pemilik proyek |
| 2026-12-27 | Memperbarui SOURCE_INVENTORY.csv: 12 SPT ditandai isi diperiksa, workbook Bakrie diperiksa parsial, satu salinan faktur pajak SAMI ditandai duplikat biner, dan tiga file kerja ditandai output kerja | Menyamakan status inventaris dengan pekerjaan pemeriksaan yang benar-benar telah dilakukan | Arahan pemilik proyek |
| 2026-12-27 | Mengklarifikasi kompensasi PPN Rp286.000 yang bergulir Mei–September dan memperbarui kolom kompensasi pada register | Mencegah penghitungan ganda saldo lebih bayar yang sama | Arahan pemilik proyek |

---

## 13. Catatan batasan

Dokumen ini adalah metodologi dan rencana kerja rekonstruksi, bukan opini pajak final. Penentuan perlakuan pajak, kelayakan pengkreditan, kewajiban, pembetulan, dan penyampaian SPT harus diverifikasi terhadap peraturan yang berlaku untuk periode terkait dan direview oleh pihak yang kompeten. Jika bukti tidak tersedia, hasil harus menyatakan keterbatasan tersebut secara terbuka.


### Klarifikasi lanjutan Fase 1 — saldo kompensasi PPN Mei–September 2025

Pemeriksaan ulang teks Bagian II dan III pada SPT bulanan menunjukkan pola saldo kompensasi berikut:

| Masa | Pajak Masukan yang dapat diperhitungkan (II.G) | Kompensasi dari masa sebelumnya (II.E) | PPN kurang/(lebih) bayar (III.E) | Perlakuan |
|---|---:|---:|---:|---|
| Mei | Rp286.000 | Rp0 | (Rp286.000) | SPT memilih kompensasi; saldo awal terbentuk |
| Juni | Rp286.000 | Rp286.000 | (Rp286.000) | Saldo Mei dibawa, bukan kredit baru |
| Juli | Rp286.000 | Rp286.000 | (Rp286.000) | Saldo yang sama berlanjut, bukan kredit baru |
| Agustus | Rp286.000 | Rp286.000 | (Rp286.000) | Saldo yang sama berlanjut, bukan kredit baru |
| September | Rp2.070.750 | Rp286.000 | Rp17.903.875 | Termasuk kompensasi Rp286.000; sisa Pajak Masukan masa September secara aritmetika Rp1.784.750 |

**Kontrol anti-penghitungan ganda:** nilai Rp286.000 yang muncul pada Juni, Juli, Agustus, dan September merupakan jejak kompensasi saldo yang sama. Jangan menjumlahkan empat kemunculan tersebut sebagai empat kredit baru. Sumber saldo awal Rp286.000 berasal dari Pajak Masukan Mei; penggunaan dan kontinuitas saldo perlu tetap dicocokkan dengan SPT lengkap/riwayat pelaporan bila tersedia.

**Dampak pada status Fase 1:** angka bulanan Bagian III.E telah dibaca untuk bulan yang diperiksa, tetapi belum ada bukti setor/NTPN. Karena itu register mencatat kurang bayar sebagai angka pelaporan, bukan pembayaran aktual. Rekonsiliasi saldo kompensasi secara fiskal belum dinyatakan final sampai dokumen/riwayat yang relevan diverifikasi.

| Tanggal | Perubahan | Alasan | Disetujui oleh |
|---|---|---|---|
| 2026-12-27 | Mengklarifikasi saldo kompensasi PPN Rp286.000 yang bergulir Mei–September; register membedakan kompensasi masa sebelumnya dari Pajak Masukan yang diperhitungkan | Mencegah empat kemunculan saldo yang sama dihitung sebagai empat kredit baru | Arahan pemilik proyek |


### Klarifikasi Fase 1 — SPT Pembetulan Januari dan Februari

Pemeriksaan Bagian III pada dua SPT berstatus PEMBETULAN menunjukkan bahwa nilai PPN kurang bayar pada Bagian III.E berbeda makna dengan selisih akibat pembetulan pada Bagian III.G:

| Masa | Status | PPN kurang bayar Bagian III.E | PPN akibat pembetulan Bagian III.G |
|---|---|---:|---:|
| Januari 2025 | PEMBETULAN | Rp5.489.000 | Rp0 |
| Februari 2025 | PEMBETULAN | Rp9.942.838 | Rp0 |

Bagian III.F (nilai pada SPT yang dibetulkan sebelumnya) sama dengan Bagian III.E pada masing-masing formulir, sehingga Bagian III.G = III.E − III.F = Rp0. Artinya angka III.E adalah posisi kurang bayar yang tercantum pada formulir pembetulan, tetapi formulir ini tidak menunjukkan tambahan selisih akibat pembetulan. Angka tersebut juga tidak membuktikan bahwa pembayaran telah dilakukan. Register kini memisahkan kolom `ppn_kurang_lebih_bayar_rp` dari `ppn_selisih_akibat_pembetulan_spt_rp` agar keduanya tidak disamakan.


### Pembaruan 2026-12-27 — antrean dokumen moneter 2025

Inventaris 89 baris sumber dipilah untuk menyiapkan ekstraksi nominal. Dibuat `MONETARY_DOCUMENT_QUEUE_2025.csv` berisi 41 kandidat dokumen: 14 faktur pajak, 12 invoice, dan 15 PO/pesanan. Pemilihan menggunakan kategori dan indikasi periode pada metadata inventaris; dokumen berindikasi lintas tahun atau periode belum diketahui sengaja tetap dimasukkan sebagai kandidat untuk verifikasi, bukan dianggap transaksi 2025.

Kolom nominal invoice, DPP, PPN, total tagihan, dan tanggal dokumen terverifikasi sengaja dikosongkan. Tidak ada nominal yang diekstrapolasi dari nama file. PO dipisahkan dari invoice dan faktur pajak, serta tidak dianggap bukti tagihan final atau pembayaran.

Penyaringan nama/path inventaris tidak menemukan kandidat yang secara eksplisit bernama rekening koran, bukti transfer, kuitansi, bukti bayar, NTPN, SSP, atau billing. Ini hanya temuan pada metadata/nama file, bukan bukti bahwa seluruh isi arsip tidak memiliki bukti pembayaran. Status pembayaran tetap BELUM TERBUKTI sampai dokumen primer diperiksa.

**Status:** Fase 0 tetap IN PROGRESS; Fase 2–4 belum dapat diselesaikan karena file moneter biner belum tersedia di lingkungan ekstraksi. Antrean ini adalah alat kendali pemeriksaan, bukan register nominal yang sudah diverifikasi.


### Pembaruan 2026-12-27 — tanggal tanda tangan dan jatuh tempo SPT

Pemeriksaan ulang halaman 2 pada seluruh 12 PDF SPT menemukan tanggal tanda tangan elektronik/lokasi dan tanggal jatuh tempo yang tercetak pada formulir. Kolom `tanggal_tanda_tangan_spt`, `jatuh_tempo_tercetak_spt`, dan `catatan_perbandingan_tanggal` ditambahkan ke `SPT_REGISTER_2025.csv`.

Untuk SPT berstatus NORMAL, tanggal tanda tangan yang tercetak berada setelah tanggal jatuh tempo pada formulir untuk Maret (49 hari), April (18), Juni (7), Juli (37), Agustus (7), September (53), Oktober (23), dan November (19). Mei ditandatangani 12 hari sebelum jatuh tempo; Desember 12 hari sebelum jatuh tempo. Januari dan Februari berstatus PEMBETULAN sehingga perbandingan dengan jatuh tempo SPT awal tidak digunakan untuk menyimpulkan keterlambatan.

**Batas interpretasi:** tanggal tanda tangan pada PDF bukan dengan sendirinya bukti tanggal penerimaan/penyampaian elektronik. Catatan setelah jatuh tempo adalah indikator untuk ditelusuri, bukan kesimpulan pelanggaran atau dasar menghitung sanksi. Diperlukan Bukti Penerimaan Elektronik (BPE)/tanda terima DJP untuk memverifikasi tanggal penyampaian sebenarnya. Ini juga bukan bukti pembayaran PPN.


### Pembaruan 2026-12-27 — register gap BPE dan bukti setor SPT

Pemeriksaan teks pada seluruh 12 PDF SPT lokal (dua halaman per file) mencari penanda NTPN, kode billing, tanggal bayar/setor, SSP, dan bukti penerimaan elektronik. Tidak ditemukan penanda atau nomor bukti tersebut pada PDF SPT yang diperiksa. Batas temuan ini hanya isi 12 PDF SPT; ini **bukan** kesimpulan bahwa bukti tersebut tidak ada di bagian arsip lain atau akun DJP.

Dibuat `SPT_EVIDENCE_GAP_2025.csv` untuk mengendalikan permintaan bukti per masa. Setiap masa berstatus TERBUKA sampai BPE/tanda terima DJP diverifikasi. Untuk masa dengan PPN kurang bayar, NTPN/bukti setor juga harus dicocokkan. Untuk Januari–Februari, diperlukan riwayat BPE SPT normal awal dan pembetulan. Untuk Mei–September, diperlukan jejak kompensasi saldo Rp286.000.

**Status:** angka SPT dan tanggal tercetak sudah diregister; tanggal penyampaian elektronik dan pembayaran pajak belum terbukti. Tidak ada kesimpulan keterlambatan atau pelunasan yang dibuat dari tanggal tanda tangan.


### Pemeriksaan tambahan workbook Bakrie — hidden sheets, formula, dan format angka

Salinan lokal workbook diperiksa ulang dengan memuat seluruh worksheet termasuk yang berstatus hidden, memeriksa kolom tersembunyi, formula, nilai numerik, dan format angka. Hasil struktural:
- 16 worksheet: 4 visible dan 12 hidden.
- Tidak ada kolom tersembunyi.
- Ditemukan 47 formula; formula yang ditinjau mengolah jumlah/kuantitas PO dan surat jalan (misalnya SUM atas kolom kuantitas dan perbandingan jumlah), bukan nilai uang.
- Nilai numerik yang terlihat pada sampel sel menggunakan format bilangan umum/kuantitas; tidak ditemukan kolom harga, DPP, PPN, total tagihan, atau nominal pembayaran.
- Sheet `Sheet6` berisi status `TERBAYAR`, tetapi status ini tetap tidak disertai nilai atau bukti arus kas yang dapat diverifikasi.

Kesimpulan terbatas: pemeriksaan hidden sheet dan formula tidak mengubah kesimpulan bahwa workbook ini bukan ledger nominal rupiah. Workbook tetap hanya indeks/konteks operasional. Tidak ada nominal baru yang dimasukkan ke rekonstruksi. Pemeriksaan ini dilakukan pada dua salinan lokal yang tersedia; keduanya memiliki ukuran sama, namun tidak dianggap menggantikan verifikasi ulang seluruh file sumber di GitHub.


---

## Catatan kemajuan tambahan — 27 Desember 2026

### Pemeriksaan kerangka workbook
File kerja lokal `Kerangka_Rekonstruksi_Pajak_Arsila_2025.xlsx` telah diperiksa pada lima sheet. Sheet SPT masih berupa template 12 masa dan belum berisi nomor BPE/tanggal lapor/bukti bayar; sheet matching invoice masih kosong dari transaksi; sheet Temuan & Gap telah memuat isu lintas tahun, anomali tanggal, dokumen SAMI/Korindo, dan gap bank/kas. Workbook ini bukan hasil rekonstruksi final. Angka SPT yang telah diekstrak tetap dirujuk dari `SPT_REGISTER_2025.csv`.

### Verifikasi ulang bukti SPT
Seluruh 12 PDF SPT diperiksa lagi untuk NTPN, kode billing, SSP, BPE, nomor tanda terima elektronik, dan tanggal bayar/setor. Tidak ditemukan identitas bukti tersebut di dalam PDF SPT. Kata "pembayaran" yang muncul merupakan judul bagian formulir pembayaran kembali Pajak Masukan, bukan bukti setoran. Status pembayaran tetap tidak terbukti dari SPT.

### Cakupan entitas dan dokumen
Tree repo pada HEAD `072b9b588dd1fe6bac2a9b2188471e60b6c37db7` telah diperiksa rekursif tanpa truncation. Dokumen moneter meliputi kelompok Bakrie Metal Industries, SAMI, dan Korindo. Kandidat 2025 telah masuk antrean `MONETARY_DOCUMENT_QUEUE_2025.csv`; seluruh nominal dan tanggal final tetap menunggu pemeriksaan isi dokumen biner. Dokumen 2024/2026 harus dipisahkan dan hanya digunakan sebagai konteks lintas-periode bila relevan.

### Status fase setelah audit tambahan
- **Fase 0 — IN PROGRESS:** metadata repo dan dokumen SPT/workbook tertentu diperiksa; isi seluruh dokumen moneter dan pencarian bukti bank/kas belum selesai.
- **Fase 1 — IN PROGRESS:** 12 SPT diregister; BPE, NTPN, dan rekonsiliasi sumber transaksi belum lengkap.
- **Fase 2–4 — BLOCKED untuk ekstraksi nominal:** belum ada file biner invoice/faktur pajak/PO dan bukti bank yang dapat dibaca di lingkungan ekstraksi lokal.
- **Fase 5–7 — NOT READY:** menunggu register transaksi dan pembayaran.

### Blocker akses biner
GitHub Actions artifact yang tersedia saat pemeriksaan read-only: 0. Konektor GitHub dapat mengembalikan PDF sebagai base64, tetapi jalur transfer ke lingkungan ekstraksi lokal belum tersedia pada sesi ini. Tidak dijalankan workflow, tidak digunakan OCR berbayar, tidak dibuat branch, dan tidak dilakukan deployment. Fase 2–4 tidak boleh diisi dengan nominal perkiraan.

**Gerbang berikutnya:** sediakan arsip ZIP dokumen moneter dari repo (invoice, faktur pajak, PO, dan bukti pembayaran/bank) sebagai lampiran yang dapat diekstrak lokal; setelah itu lanjutkan ekstraksi per dokumen dan matching ke register SPT.


---

## Pembaruan kemajuan — arsip Bakrie diterima (27 Desember 2026)

Tiga arsip ZIP Bakrie telah diterima dan dibuka lokal: PO (14 PDF), invoice (8 PDF), dan faktur pajak (12 PDF). Dua belas faktur pajak berhasil diekstrak teksnya dan diregister dalam `BAKRIE_FAKTUR_PAJAK_REGISTER.csv`. Empat faktur bertanda tangan elektronik Januari 2026 walaupun nama file/referensinya menunjuk 2025; satu faktur terkait PO Desember 2024 tetapi ditandatangani Juli 2025. Semua anomali periode ditandai, bukan dipaksakan masuk 2025.

Nominal faktur pajak yang diekstrak belum menjadi omzet final. Perlu pencocokan ke invoice, tanggal penyerahan, masa pajak, dan SPT. PO dan invoice sebagian besar berupa pindai; OCR lokal belum berhasil diselesaikan dalam batas waktu eksekusi, sehingga nominal PO/invoice belum dinyatakan terverifikasi. Ketiga ZIP tidak menyediakan bukti transfer/rekening koran/kuitansi yang dapat membuktikan pembayaran.

### Status fase yang diperbarui
- **Fase 0 — IN PROGRESS:** tiga arsip Bakrie sudah diterima; isi 12 faktur pajak diekstrak. PO/invoice dan bukti pembayaran masih perlu diperiksa.
- **Fase 1 — IN PROGRESS:** register SPT tersedia; matching faktur pajak Bakrie dan bukti BPE/NTPN belum selesai.
- **Fase 2 — IN PROGRESS (parsial):** faktur pajak penjualan Bakrie diekstrak; invoice penjualan belum terverifikasi dan pencocokan masa pajak belum selesai.
- **Fase 3 — NOT STARTED untuk nominal PO/invoice:** dokumen PO/invoice belum diekstrak secara andal.
- **Fase 4 — BLOCKED:** belum ada bukti pembayaran bank/kas dari arsip yang diterima.
- **Fase 5–7 — NOT READY:** menunggu register transaksi lengkap, matching, dan bukti pembayaran.

File kerja baru: `BAKRIE_FAKTUR_PAJAK_REGISTER.csv`. Tidak ada branch baru, deployment, atau layanan OCR berbayar.


### Koreksi inventaris arsip Bakrie — 28 Desember 2026

Pemeriksaan ulang daftar isi ZIP secara langsung mengonfirmasi jumlah PDF aktual: PO 14, invoice 8, dan faktur pajak 12. Angka 14 PDF untuk faktur pajak pada catatan kemajuan sebelumnya adalah salah hitung; direktori di dalam ZIP ikut terhitung sebagai entri, bukan PDF. Seluruh 12 PDF faktur pajak yang ada di arsip berhasil diekstrak sebagai teks dan tercakup dalam register. Untuk PO, 3 dari 14 PDF menghasilkan teks yang dapat dibaca langsung; 11 lainnya tidak menghasilkan teks yang cukup. Untuk invoice, 0 dari 8 PDF menghasilkan teks yang dapat dibaca langsung. OCR lokal sempat dicoba tetapi tidak selesai dalam batas waktu eksekusi; status ini bukan berarti seluruh opsi OCR telah habis. Belum ada nominal PO/invoice yang boleh dianggap tervalidasi.

Catatan klasifikasi: faktur pajak Bakrie merupakan dokumen pajak keluaran PT Arsila sebagai penjual kepada Bakrie. Dokumen tersebut bukan bukti pembelian PT Arsila. Nilai faktur hanya menjadi kandidat data penjualan/PPN keluaran sampai tanggal transaksi/penyerahan dan masa pajak dicocokkan dengan invoice dan SPT.


### Kemajuan ekstraksi invoice dan PO Bakrie — 28 Desember 2026

OCR lokal pada resolusi rendah disertai inspeksi visual halaman berhasil membaca tiga invoice Bakrie yang terkait kandidat transaksi 2025:

| Dokumen | Tanggal invoice | Referensi PO pada isi | Subtotal (Rp) | PPN (Rp) | Total (Rp) |
|---|---|---|---:|---:|---:|
| INVOICE GAS PO0525049 20 MEI 2025.pdf | 22 Mei 2025 | PO/0525/049; uraian menyebut 20 Mei 2025 | 8.652.500 | 951.775 | 9.604.275 |
| INVOICE Gas Co2 PO0725015.pdf | 6 Agustus 2025 | PO/0725/154 tanggal 30 Juli 2025 | 31.587.500 | 3.474.625 | 35.062.125 |
| INVOICE GAS PO 0925078 22 SEPT 2025.pdf | 22 September 2025 | PO/0925/078 | 22.770.000 | 2.504.700 | 25.274.700 |

Nominal invoice di atas terlihat pada dokumen hasil render dan telah dimasukkan ke antrean moneter. Ketiganya memiliki nilai subtotal/PPN yang cocok secara nominal dengan faktur pajak terkait yang sudah diregister. Ini merupakan matching nominal awal, belum bukti pembayaran dan belum konfirmasi masa pajak final. Perbedaan tanggal invoice 22 Mei dengan tanggal uraian 20 Mei dicatat untuk pemeriksaan cutoff. Nama file invoice CO2 menyebut PO0725015, tetapi isi invoice menyebut PO/0725/154; referensi internal pada isi dokumen yang harus dipakai saat matching, dengan mismatch nama file tetap dicatat.

Satu PO 2025 yang teksnya terbaca langsung juga berhasil diekstrak: PO0125-212 SOLAR IKN.pdf, PO/0125/212 tanggal 24 Januari 2025, subtotal Rp112.000.000, PPN Rp12.320.000, total Rp124.320.000. Nilai ini cocok secara nominal dengan faktur pajak solar PO0125212. PO tetap hanya bukti pesanan, bukan bukti tagihan final atau pembayaran. Dua dokumen PO lain yang teksnya terbaca langsung merujuk tahun 2024 dan tidak dimasukkan ke register transaksi 2025.

OCR batch berhenti karena batas waktu eksekusi. Invoice lain dan PO scan yang tersisa belum dinyatakan terbaca. Status antrean hanya diperbarui pada dokumen yang nominalnya dapat dibaca dan diperiksa; tidak ada nominal yang diisi dari perkiraan. Tidak ada bukti transfer/rekening koran/kuitansi pembayaran baru ditemukan.

**Langkah lanjut:** selesaikan pembacaan invoice tahap 3/4 dan PO scan kandidat 2025; kemudian cocokkan semua faktur pajak Bakrie terhadap invoice/PO dan angka PPN keluaran pada SPT bulanan. Prioritaskan perbedaan masa, faktur bertanda tangan 2026, dan dokumen dengan referensi PO tidak konsisten.


### Kemajuan ekstraksi PO Bakrie — 28 Desember 2026

Pemeriksaan OCR lokal terhadap scan PO berhasil membaca isi nominal dari 7 dokumen: PO/0525/049 (21 Mei 2025), PO/0725/154 (16 Juli 2025), PO/0925/076 (22 September 2025), PO/1125/148 (27 November 2025), PO/1225/223 (23 Desember 2025), PO/0225/124 (20 Februari 2025), dan PO/1224/096 (24 Desember 2024). Nominal dan catatan anomali dimasukkan ke MONETARY_DOCUMENT_QUEUE_2025.csv. Hasil OCR harus tetap dianggap transkripsi awal sampai gambar asli diperiksa manusia.

Anomali yang ditandai: (1) PO/0925/076 baris kuantitas x harga satuan terbaca Rp78.000.000 sedangkan subtotal tercetak Rp75.000.000; (2) PO/1225/223 OCR membaca PPN Rp2.952.900, tetapi subtotal Rp21.390.000 dan grand total Rp23.742.900 menghasilkan selisih Rp2.352.900; (3) PO/1224/096 subtotal, PPN tercetak, dan grand total memiliki selisih Rp5.000. PO/0525/049 nilai PPN diperiksa secara aritmetis dari subtotal dan grand total; faktur pajak pasangannya mencatat PPN Rp951.775.

Status ekstraksi Bakrie kini: 12/12 faktur pajak terbaca teks; PO nominal terbaca pada 7 dokumen (dari 14 PDF), masih ada 7 PO yang belum diekstrak; invoice tetap belum dinyatakan tervalidasi dalam sesi ini. OCR scan masih perlu verifikasi visual. Tidak ada angka dari OCR yang dipakai untuk menyatakan pembayaran lunas. Tidak ada branch baru, deployment, atau layanan OCR berbayar.


### Pembaruan ekstraksi lokal Bakrie — 2026-12-28

Pemeriksaan OCR lokal lanjutan menambah dua invoice 2025:
- Invoice Solar tahap 3 No. 121/AMS/INV/0825, tanggal 12-08-2025: subtotal Rp150.000.000, PPN Rp16.500.000, total Rp166.500.000. Referensi PO terbaca PO/0825/052, tetapi OCR awal dapat terbaca PO/0852/052; verifikasi visual nomor masih diperlukan.
- Invoice Solar tahap 4 No. 222/AMS/INV/0925, tanggal 22-09-2025: subtotal Rp75.000.000, PPN Rp8.250.000, total Rp83.250.000; referensi PO/0925/076.

PO tambahan yang dibaca:
- PO/0925/078 tanggal 22-09-2025: subtotal Rp22.770.000, PPN Rp2.504.700, total Rp25.274.700; nominal sama dengan invoice gas PO/0925/078 dan faktur pajak yang terdaftar.
- PO Solar tahap 3 tanggal 12-08-2025: subtotal Rp150.000.000, PPN Rp16.500.000, total Rp166.500.000; nominal sama dengan invoice tahap 3.
- PO/1225/225 tanggal 23-12-2025 untuk jaminan tabung: subtotal dan total Rp30.000.000, PPN Rp0. Perlakuan akuntansi belum ditetapkan; jangan otomatis menganggapnya beban atau pembayaran.
- PO/0725/015 tanggal 03-07-2025 terbaca berstatus DRAFT dengan subtotal Rp150.000.000 dan PPN Rp16.500.000. Ini bukan PO final dan tidak boleh diperlakukan sebagai realisasi. Perlu ditentukan apakah terkait atau berbeda dari PO/0825/052.

Status invoice Bakrie yang telah diekstrak lokal menjadi 5 dari 8 PDF (3 invoice gas dan 2 invoice solar); 3 PDF invoice lain tetap belum terverifikasi/termasuk dokumen 2026 yang harus dipisahkan. Status PO Bakrie: beberapa PO tambahan telah dibaca, tetapi seluruh 14 PO belum lulus verifikasi visual dan matching. Hasil OCR adalah transkripsi bantu; angka/nomor yang ambigu harus diperiksa ke gambar asli. Tidak ada bukti pembayaran yang diperoleh dari dokumen PO/invoice ini.

**Catatan koreksi integritas:** pembaruan ini hanya mencatat hasil yang dapat ditelusuri dari OCR lokal dan isi register. Angka tidak boleh dijumlahkan sebagai omzet atau total pembelian 2025 sebelum penetapan transaksi, masa pajak, dan penghilangan duplikasi selesai.


### Rekonsiliasi aritmetika SPT September — 2026-12-28

Ditemukan kecocokan aritmetika yang sangat presisi antara dua faktur pajak Bakrie yang ditandatangani 02-09-2025 dan SPT Masa September 2025:
- Faktur Solar PO/0725/015: DPP Rp137.500.000; PPN Rp16.500.000.
- Faktur CO2 PO/0725/154: DPP Rp28.955.208; PPN Rp3.474.625.
- Jumlah kedua faktur: DPP Rp166.455.208; PPN Rp19.974.625.
- SPT September mencatat DPP penyerahan Rp166.455.208 dan PPN keluaran Rp19.974.625.

Nilai DPP dan PPN cocok tepat. Kedua baris faktur pada `BAKRIE_FAKTUR_PAJAK_REGISTER.csv` dan catatan September pada `SPT_REGISTER_2025.csv` diperbarui sebagai MATCH ARITMETIKA, bukan penetapan final masa pajak. Masih perlu verifikasi tanggal penyerahan/terutangnya PPN, validitas dan status faktur, bukti BPE SPT, serta status PO Solar PO/0725/015 yang salinan PO-nya bertanda DRAFT.

Tidak ada kesimpulan bahwa PPN kurang bayar September Rp17.903.875 telah dibayar; SPT/register tetap berstatus TIDAK DIBUKTIKAN OLEH SPT. Kecocokan ini juga tidak membuktikan penerimaan kas.

**Catatan integritas data:** ditemukan dan diperbaiki dua baris CSV antrean invoice Solar yang sebelumnya memiliki fragmen duplikat setelah kolom catatan. Kedua baris kini harus diperiksa kembali sebagai CSV valid sebelum analisis lanjutan.


### Kebijakan interpretasi PO Bakrie — dikonfirmasi pemilik dokumen (2026-12-28)

PO Bakrie berstatus DRAFT tetap diperlakukan sebagai PO/rujukan pesanan dalam rekonstruksi apabila tidak ditemukan PO lain dengan isi/transaksi yang sama sebagai pengganti. Praktik penerbitan PO draft tanpa susulan PO asli telah dikonfirmasi pemilik dokumen. Karena itu, status DRAFT saja bukan alasan untuk mengeluarkan PO dari register atau menandainya tidak berlaku.

Kontrol anti-duplikasi:
- Pertahankan PO draft sebagai dokumen rujukan bila tidak ditemukan dokumen pengganti yang sama isi/transaksinya.
- Jika ditemukan PO lain yang sama isi/transaksinya, hubungkan sebagai duplikasi/pengganti; jangan menjumlahkan keduanya sebagai dua pesanan.
- Jika ada perbedaan isi, nilai, tanggal, atau lingkup, jangan menganggapnya duplikat otomatis; catat perbedaan dan minta klarifikasi.
- PO tetap bukti pesanan, bukan bukti invoice, penyerahan, pembayaran, atau beban yang telah terealisasi.

Dengan aturan ini, PO/0725/015 bertanggal 03-07-2025 tetap menjadi PO rujukan sementara. Harus dibandingkan isi dan lingkupnya dengan PO/0825/052 serta faktur/invoice terkait; status DRAFT tidak menghapus keberadaannya.


---

## Rekonsiliasi SPT Oktober dan Desember — pembaruan 2026-12-28

Register kendali baru: `SPT_RECONCILIATION_GAPS_2025.csv`. Pembaruan ini sengaja merekam status *belum dapat diuji* bila isi nominal sumber belum tersedia; tidak mengubah status tersebut menjadi cocok/tidak cocok berdasarkan nama file.

### Oktober 2025
- SPT mencatat DPP penyerahan Rp246.400.000 dan PPN keluaran/kurang bayar Rp29.568.000.
- Dari register yang saat ini telah diekstrak, belum ada dokumen Bakrie, SAMI, atau Korindo yang nominal dan tanggal penyerahannya dapat ditautkan secara andal ke masa Oktober.
- Status rekonsiliasi: **BELUM DAPAT DIUJI**. Tidak ada selisih yang dihitung karena angka sumber transaksi belum tersedia.
- Bukti BPE dan NTPN/bukti setor Rp29.568.000 tetap belum ditemukan pada PDF SPT.

### Desember 2025
- SPT mencatat DPP penyerahan Rp18.150.000 dan PPN keluaran/kurang bayar Rp2.178.000.
- Kandidat sumber yang perlu diekstrak: dua invoice SAMI (19 dan 22 Desember), dua faktur SAMI (19 dan 22 Desember), PO SAMI Desember; invoice dan faktur Korindo 20 Desember serta PO Korindo 17 Desember.
- Nominal sumber SAMI/Korindo belum diekstrak dari file biner repo pada sesi ini. Karena itu belum dapat dinyatakan cocok atau tidak cocok.
- Faktur Bakrie terkait PO/1225/214 mencatat harga jual Rp90.000.000, DPP Rp82.500.000, PPN Rp9.900.000, tetapi tanda tangan elektroniknya 27 Januari 2026. Dokumen ini **tidak otomatis** dimasukkan ke masa Desember 2025. PO/1225/225 senilai Rp30.000.000 adalah jaminan tabung tanpa PPN; bukan bukti penjualan, beban, atau pembayaran.
- Bukti BPE dan NTPN/bukti setor Rp2.178.000 tetap belum ditemukan pada PDF SPT.

### Batas akses dan langkah berikutnya
File SAMI/Korindo yang tersedia di repo tercatat di `SOURCE_INVENTORY.csv`, tetapi isi nominalnya belum dapat diperiksa dari salinan biner yang tersedia pada lingkungan kerja sesi ini. Konektor file GitHub yang dipakai untuk pemeriksaan saat ini menyediakan teks/metadata; jangan mengisi nominal XLSX/PDF/JPEG hanya dari nama file atau metadata. Tidak ada OCR berbayar, branch baru, deployment, atau biaya tambahan yang dijalankan.

Urutan kerja berikutnya:
1. Dapatkan salinan biner lokal dari dokumen SAMI dan Korindo yang tercantum pada register gap; ekstrak dan verifikasi nominal invoice/faktur/PO.
2. Cocokkan transaksi dengan tanggal penyerahan, tanggal invoice/faktur, dan masa pajak; tandai transaksi lintas tahun secara eksplisit.
3. Lengkapi register perbedaan DPP/PPN untuk Oktober dan Desember setelah nominal sumber tersedia.
4. Telusuri BPE dan NTPN/bukti setor untuk semua masa SPT yang masih berstatus TERBUKA.
5. Setelah itu lanjutkan rekonsiliasi seluruh masa dan penyusunan workbook; Fase 5–7 belum siap.

**Status fase:** Fase 0 tetap IN PROGRESS; Fase 1 register 12 SPT tersedia tetapi BPE/NTPN belum lengkap; Fase 2 parsial (Bakrie); Fase 3 parsial (PO/invoice Bakrie); Fase 4 BLOCKED oleh bukti bank/kas yang belum tersedia; Fase 5–7 NOT READY. Gerbang fase tidak dinyatakan lulus.


---

## Hasil pemeriksaan arsip SAMI dan Korindo — 2026-12-28

Dua arsip yang sebelumnya diminta telah diterima dan diekstrak lokal:
- ZIP SAMI: 10 file.
- ZIP Korindo: 19 file.
Dokumen 2026 dipisahkan dari transaksi 2025. Ekstraksi dilakukan lokal (pdftotext, OCR Tesseract, dan pembacaan XLSX); tidak memakai OCR berbayar. Surat jalan tidak dijadikan dasar nominal.

### Rekonsiliasi Korindo — Desember 2025: MATCH ARITMETIKA
Tiga bukti saling mendukung satu transaksi:
- PO Korindo tanggal 17-12-2025, nomor/ref `1885-PO-KK-P503I-12-25`: subtotal Rp19.800.000; PPN Rp2.178.000; total Rp21.978.000.
- Invoice Korindo `201/AMS/INV/0225`, tanggal 20-12-2025, ref sama: subtotal Rp19.800.000; PPN Rp2.178.000; total Rp21.978.000.
- Faktur Pajak NSFP `04002500427185451`, tanggal 20-12-2025: harga jual Rp19.800.000; DPP Rp18.150.000; PPN Rp2.178.000.
- SPT Desember 2025: DPP Rp18.150.000; PPN keluaran Rp2.178.000.

Hasil: **MATCH ARITMETIKA TEPAT** pada DPP dan PPN untuk satu transaksi Korindo. Ini memperkuat rekonsiliasi nominal SPT Desember, tetapi tidak membuktikan BPE SPT atau pembayaran PPN. Nomor invoice mengandung kode `0225` walau tanggal invoice 20 Desember 2025; anomali penomoran dicatat dan tidak mengubah tanggal yang tercetak. Faktur pajak menyatakan telah dilaporkan/disetujui DJP; bukti BPE SPT dan NTPN/setor tetap perlu diperoleh.

### Rekonsiliasi SAMI — Juni dan November 2025: SELISIH INDIKATIF
**Juni 2025**
- Invoice SAMI tanggal 05-06-2025, nomor terbaca OCR sebagai `051/AMS/INV/0625` (nomor perlu cek visual): subtotal Rp3.900.000; PPN Rp429.000; total Rp4.329.000.
- PO SAMI `PO/0025/PMC0001/SAMI/05/2025`, tanggal 21-05-2025, menyebut 300 liter x Rp13.000. Baris hitung menghasilkan Rp3.900.000, tetapi subtotal cetak pada PO terbaca Rp3.000.000 sementara PPN Rp429.000 dan total Rp4.329.000. Anomali subtotal PO perlu verifikasi visual.
- SPT Juni mencatat DPP dan PPN keluaran nol.
- Status: **SELISIH INDIKATIF** Rp3.900.000 DPP/subtotal dan Rp429.000 PPN terhadap angka SPT, bukan selisih final sampai tanggal penyerahan, faktur pajak, kemungkinan pembatalan/koreksi, dan masa pelaporan diperiksa. Faktur pajak SAMI untuk invoice Juni belum ditemukan dalam ZIP yang diterima.

**November 2025**
- Invoice SAMI `051/AMS/INV/1125`, tanggal 05-11-2025, ref `PO/0142/PMC0001/SAMI/11/2025`: subtotal Rp7.800.000; PPN Rp858.000; total Rp8.658.000.
- SPT November mencatat DPP dan PPN keluaran nol.
- Status: **SELISIH INDIKATIF** Rp7.800.000 DPP/subtotal dan Rp858.000 PPN terhadap angka SPT. PO rujukan, faktur pajak, bukti penyerahan, dan kemungkinan pembatalan/koreksi belum tersedia di ZIP yang diterima. Jangan menyimpulkan kurang lapor sebelum dokumen lanjutan dan masa terutang diperiksa.

### Oktober 2025
Belum ditemukan dokumen SAMI/Korindo/Bakrie yang nominal dan tanggal penyerahannya dapat ditautkan secara andal ke SPT Oktober. DPP Rp246.400.000 dan PPN Rp29.568.000 tetap **BELUM DAPAT DIUJI**.

### Perubahan register dan status fase
`SPT_RECONCILIATION_GAPS_2025.csv` diperluas menjadi empat baris kendali (Juni, Oktober, November, Desember). Desember kini berstatus MATCH ARITMETIKA Korindo; Juni dan November berstatus SELISIH INDIKATIF SAMI; Oktober tetap terbuka. Angka tidak dijumlahkan sebagai total transaksi final dan tidak diperlakukan sebagai bukti pembayaran.

- Fase 0 — IN PROGRESS: dua ZIP tambahan telah diinventarisasi dan dokumen moneter relevan 2025 diperiksa secara parsial; dokumen 2026 dipisahkan.
- Fase 1 — IN PROGRESS: 12 SPT diregister; Juni/November memiliki indikasi transaksi yang belum tercermin pada SPT, Desember match aritmetika, Oktober belum diuji; BPE/NTPN tetap terbuka.
- Fase 2 — IN PROGRESS: faktur Bakrie dan faktur Korindo Desember diekstrak; faktur SAMI Juni/November belum ditemukan.
- Fase 3 — IN PROGRESS: PO/invoice SAMI dan Korindo sebagian diekstrak; anomali subtotal PO SAMI perlu verifikasi.
- Fase 4 — BLOCKED: belum ada bukti bank/kas atau NTPN yang membuktikan pembayaran.
- Fase 5–7 — NOT READY.

### Gerbang berikutnya
1. Verifikasi visual nomor invoice SAMI Juni dan anomali subtotal PO SAMI.
2. Cari faktur pajak SAMI Juni dan November, PO November, serta bukti penyerahan/pembatalan/koreksi.
3. Periksa transaksi lain yang mungkin terkait Oktober.
4. Minta BPE DJP dan NTPN/bukti setor untuk masa yang memiliki kurang bayar.
5. Lanjutkan pencocokan seluruh bulan dan baru susun laporan/workbook final setelah selisih diselesaikan.

Catatan koreksi terhadap pembaruan sebelumnya: akses biner yang belum tersedia pada saat pemeriksaan GitHub kini tersedia melalui dua ZIP yang diunggah; karena itu hasil di atas menggantikan status “belum dapat memeriksa isi SAMI/Korindo” untuk dokumen yang tercantum dan benar-benar diperiksa. Tidak ada branch baru, deployment, atau biaya tambahan.


## Koreksi hasil inspeksi visual SAMI — 2026-12-28
- Invoice SAMI 5 Juni 2025: nomor pada gambar terbaca `051/AMS/INV/625`; subtotal Rp3.900.000, PPN Rp429.000, total Rp4.329.000.
- PO SAMI `PO/0025/PMC0001/SAMI/05/2025` tanggal 21 Mei 2025 telah diperiksa visual. Baris 300 liter × Rp13.000 = Rp3.900.000; subtotal cetak juga Rp3.900.000; PPN Rp429.000; total Rp4.329.000. Pembacaan OCR sebelumnya Rp3.000.000 adalah salah. Hapus temuan anomali subtotal Rp900.000.
- Dengan demikian, Juni tetap memiliki indikasi perbedaan terhadap SPT Juni (yang mencatat nihil), tetapi PO dan invoice SAMI secara aritmetika konsisten satu sama lain. Faktur pajak, tanggal penyerahan, BPE dan bukti pembayaran belum tersedia.
- `SOURCE_INVENTORY.csv` menampilkan invoice/faktur SAMI 19 dan 22 Desember 2025 serta PO Desember yang ada di repo, tetapi file tersebut tidak termasuk ZIP SAMI yang diunggah. Statusnya tetap belum diperiksa; jangan menyatakan seluruh SAMI Desember sudah diekstrak.
- Pencarian kode repo untuk faktur pajak SAMI Juni/November dan PO November belum menghasilkan kecocokan; ini bukan bukti bahwa dokumen tidak ada di luar arsip repo.


## Audit integritas register dan bukti pembayaran — 2026-12-28

Pemeriksaan ulang file di GitHub `main` setelah koreksi visual SAMI:
- `MONETARY_DOCUMENT_QUEUE_2025.csv`: 43 baris data, 11 kolom; seluruh baris memiliki jumlah kolom konsisten.
- `SPT_RECONCILIATION_GAPS_2025.csv`: 4 baris kendali (Juni, Oktober, November, Desember), 9 kolom; struktur konsisten.
- `BAKRIE_FAKTUR_PAJAK_REGISTER.csv`: 12 baris data, 11 kolom; struktur konsisten.
- `SOURCE_INVENTORY.csv`: 89 baris data, 8 kolom; struktur konsisten.
- `SPT_EVIDENCE_GAP_2025.csv`: 12 masa, seluruhnya masih berstatus TERBUKA; BPE tidak ditemukan pada PDF SPT yang diperiksa dan NTPN/bukti setor juga tidak ditemukan pada PDF tersebut.

Catatan batas bukti:
- Pemeriksaan struktur CSV bukan validasi keaslian dokumen sumber atau bukti transaksi.
- Pencarian teks repository untuk invoice/faktur SAMI 19/22 Desember dan PO SAMI Desember tidak memberikan isi yang dapat diekstrak. File biner tercatat di inventaris, tetapi konektor file yang tersedia pada sesi ini tidak mengembalikan isi biner XLSX/PDF/JPEG untuk diperiksa. Jangan mengisi nominal berdasarkan nama file atau ukuran/metadata.
- Pencarian repo atas BPE, NTPN, bukti setor, dan rekening koran tidak menemukan dokumen yang dapat dipakai. Ini hanya berarti belum ditemukan melalui pencarian repository; bukan bukti bahwa dokumen tidak ada pada arsip lain.
- Status Juni dan November tetap selisih indikatif; Desember Korindo tetap match aritmetika; Oktober tetap belum dapat diuji. Tidak ada kesimpulan final tentang kepatuhan, keterlambatan, atau pembayaran.

### Gerbang kerja berikutnya
1. Sediakan salinan biner yang dapat dibaca lokal untuk lima dokumen SAMI Desember (dua invoice, dua faktur pajak, satu PO) dan dokumen SAMI November yang belum tersedia.
2. Sediakan BPE DJP untuk 12 masa, serta NTPN/bukti setor untuk masa yang memiliki PPN kurang bayar (terutama September Rp17.903.875, Oktober Rp29.568.000, Desember Rp2.178.000).
3. Sediakan rekening koran atau bukti transfer pelanggan untuk mencocokkan penerimaan invoice; jangan menyamakan status LUNAS pada spreadsheet dengan pembayaran aktual.
4. Setelah dokumen biner tersedia, lanjutkan ekstraksi nominal dan pencocokan tanggal penyerahan, invoice, faktur pajak, SPT, dan penerimaan kas.

## Revisi rekonsiliasi Oktober 2025 berbasis seluruh referensi repo — 2026-12-28

Koreksi atas catatan sebelumnya: dokumen sumber Oktober tidak boleh dinyatakan tidak ada di repo. Ketiga faktur pajak yang dirujuk pengguna memang tersimpan di BAKRIE_METAL_INDUTRIES/FAKTUR PAJAK/, dan indeks surat jalan Data Surat Jalan PT Bakrie Metal Industries.xlsx memuat referensi PO serta tanggal penyerahan yang relevan. Ketiga dokumen dan pasangan PO/invoice yang dapat diidentifikasi telah ditelusuri pada branch main.

### Hasil pemeriksaan tiga faktur yang dirujuk

| Dokumen | Nilai faktur (harga jual) | DPP | PPN | Tanggal/rujukan isi | Implikasi masa |
|---|---:|---:|---:|---|---|
| Faktur Gas PO/0925/078, NSFP 04002600015697442 | Rp22.770.000 | Rp20.872.500 | Rp2.504.700 | Uraian O2/CO2 PR250900063; ditandatangani elektronik 26-01-2026 | PO yang sama memiliki pengiriman 18, 23, 26 September, satu pengiriman parsial 01 Oktober, dan satu pengiriman 19 Desember 2025. Faktur keseluruhan tidak boleh dialokasikan penuh ke Oktober. |
| Faktur Solar PO/0925/076, NSFP 04002600015685494 | Rp75.000.000 | Rp68.750.000 | Rp8.250.000 | Solar tahap 4; ditandatangani elektronik 26-01-2026 | Workbook mencatat lima pengiriman 08, 11, 15, 20, dan 26 September 2025; seluruh 5.000 L tercatat terkirim pada September, bukan Oktober. |
| Faktur Solar PO/1125/148, NSFP 04002600016337953 | Rp120.000.000 | Rp110.000.000 | Rp13.200.000 | Solar tahap 5; PO bertanggal 27-11-2025; faktur ditandatangani 26-01-2026 | Workbook mencatat kiriman mulai 28 November 2025, dilanjutkan Desember. Satu baris surat jalan memuat tanggal anomali 04-12-2026. Bukan transaksi Oktober berdasarkan bukti yang tersedia. |

### Pengiriman parsial PO/0925/078 pada 01 Oktober 2025

Workbook surat jalan, sheet GAS O2 CO2 PO0925078, mencatat:
- 18-09-2025: 10 O2 + 10 CO2.
- 23-09-2025: 5 CO2.
- 26-09-2025: 10 O2 + 10 CO2.
- 01-10-2025: 10 O2 + 15 CO2, Surat Jalan No. 000083.
- 19-12-2025: 10 O2.

Jumlahnya cocok dengan total PO 40 O2 dan 40 CO2. Dengan demikian ada bukti penyerahan parsial pada Oktober, tetapi invoice/faktur pajak senilai Rp22.770.000 mencakup PO yang diserahterimakan lintas masa. Nilai khusus pengiriman 01 Oktober belum dialokasikan ke DPP/PPN karena belum ada breakdown nilai per surat jalan/tagihan parsial yang tervalidasi. Jangan menganggap seluruh DPP Rp20.872.500 dan PPN Rp2.504.700 sebagai Oktober.

### Posisi terhadap SPT Oktober 2025

SPT Oktober mencatat harga jual/penyerahan Rp268.800.000, DPP Rp246.400.000, dan PPN keluaran/kurang bayar Rp29.568.000. Satu pengiriman parsial PO/0925/078 pada 01 Oktober adalah kandidat yang perlu diuji, tetapi tidak cukup menjelaskan nilai SPT secara keseluruhan. PO/0925/076 seluruh pengiriman berada di September; PO/1125/148 mulai November. Jadi status Oktober berubah dari belum ada sumber menjadi ADA KANDIDAT PENYERAHAN PARSIAL; NOMINAL BULANAN MASIH BELUM DIREKONSILIASI. Belum ada dasar untuk menetapkan match atau mismatch final.

Status tiga faktur bertanda tangan Januari 2026 juga tidak boleh ditentukan hanya dari tanggal tanda tangan. Penetapan masa harus memperhatikan tanggal penyerahan dan ketentuan saat terutang; dokumen harus dianalisis per pengiriman/termin dan status pelaporan faktur. Bukti BPE SPT Oktober dan NTPN/bukti setor Rp29.568.000 masih belum ditemukan di arsip SPT yang ditelaah.

### Pembaruan register dan gerbang lanjutan

- SPT_RECONCILIATION_GAPS_2025.csv diperbarui untuk mencatat pengiriman parsial 01-10-2025 serta batas alokasi nominal.
- SOURCE_INVENTORY.csv diperbarui agar ketiga faktur dan pasangan PO/invoice yang diperiksa tidak lagi berstatus belum diperiksa isi; nomor faktur, nilai, referensi, dan konteks cutoff dicatat.
- Workbook surat jalan tetap merupakan indeks bukti pengiriman, bukan ledger nominal atau bukti pembayaran. Label LUNAS/TERBAYAR pada workbook belum menggantikan rekening koran/bukti transfer.
- Berikutnya: peroleh/inspeksi scan Surat Jalan 000083; cari breakdown harga/tagihan parsial PO/0925/078; identifikasi transaksi lain pembentuk DPP Oktober Rp246.400.000; periksa BPE dan NTPN/bukti setor; selesaikan anomali tanggal surat jalan No. 000092 pada PO/1125/148.

Pekerjaan dilakukan dengan membaca main; tidak ada branch baru, deployment, OCR berbayar, atau biaya tambahan.

## Penegasan mandat dan prioritas — 2026-12-28

Atas arahan pemilik pekerjaan, tujuan final ditegaskan: **membuat laporan pajak Tahun Pajak 2025 sesuai data pajak 2025 yang ada di repository; fokus utama adalah workbook Excel laporan.** Bila angka laporan pajak sesuai dengan invoice atau PO rujukan, status cukup dicatat SE SUAI dan pekerjaan berlanjut. Tidak perlu audit surat jalan/logistik atau pembuktian operasional lain untuk transaksi yang nominalnya sudah cocok. Jika ada selisih, catat secara transparan dan telusuri hanya seperlunya untuk menyelesaikan angka Excel. Seluruh fase dan prioritas lama yang bertentangan dengan mandat ini harus mengikuti penegasan ini.
