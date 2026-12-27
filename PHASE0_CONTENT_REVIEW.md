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
