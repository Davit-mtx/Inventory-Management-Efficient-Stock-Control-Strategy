# Inventory Management: Efficient Stock Control Strategy

![Rencana redistribusi Dimsum Ayam antar gudang](assets/inventory-redistribution.svg)

Studi kasus pengendalian stok untuk 10 SKU makanan beku di 5 gudang regional. Proyek ini menjawab satu pertanyaan: stok mana yang berisiko habis, mana yang berlebih, dan tindakan apa yang paling tepat (transfer antar gudang, percepat pesanan yang sudah ada, batalkan pesanan, atau clearance) sebelum membuat PO baru.

> **Catatan penting**
> - Perusahaan (PT Nusantara Rasa Sejati) dan seluruh data adalah **sintetis**. Hasil tidak mencerminkan perusahaan nyata.
> - Dataset, struktur workbook, dan rumus dasar berasal dari template Project 3 bootcamp Supply Chain Management Specialist for FMCG (Ioda Academy). Analisis, rencana transfer dan PO, strategi kontrol, simulasi, ringkasan manajemen, dan refleksi dikerjakan oleh Mochamad Davit Firmansah.
> - Workbook direvisi pada 15 Desember 2026. Aturan lengkap dan asumsi ada di sheet `Metodologi`.

## Ringkasan hasil

Tanggal review 3 November 2026. Angka kondisi awal (stok, ROP, status, ABC, near-expiry, nilai persediaan) dicek ulang terhadap CSV mentah di folder `Data/` dan cocok dengan workbook.

| Indikator | Awal | Setelah rencana aksi |
|---|---:|---:|
| Total stok tersedia | 48.960 unit | 35.136 unit |
| Nilai persediaan (harga pokok) | Rp729,0 juta | Rp567,8 juta |
| SKU Stockout Risk | 2 (Tahu Bakso, Kroket Kentang) | 0 |
| SKU Overstock | 3 (Lumpia Mini, Pisang Cokelat, Pastel Abon) | 0 |
| SKU dengan ketimpangan antar gudang | 4 | 0 |
| Stok near-expiry | 2.660 unit (Rp30,5 juta) | 0 |
| Gudang di atas kapasitas unit | 1 (Medan, 105,9%) | 0 |

Rencana aksi: transfer 432 unit, percepat (expedite) 699 unit dari pesanan yang sudah ada, batalkan 710 unit open PO, dan clearance 2.660 unit near-expiry. **PO baru yang dibutuhkan: 0.**

Angka "setelah rencana aksi" adalah proyeksi, bukan kondisi nyata. Proyeksi itu tidak memasukkan demand yang terjadi selama pelaksanaan.

## Temuan utama

1. **Total stok yang cukup bisa menyesatkan.** Dimsum Ayam punya 3.080 unit, di atas ROP SKU 2.664, tetapi Gudang Balikpapan berisi 0 unit (cover 0 hari, sedangkan lead time 10 hari) dan Makassar hanya 180 unit. Jakarta, Surabaya, dan Medan punya kapasitas donor 849 unit di atas ROP, jadi masalahnya distribusi, bukan jumlah.
2. **Dua SKU berisiko habis, dan solusinya bukan PO baru.** Tahu Bakso (MoC 0,59) dan Kroket Kentang (MoC 0,57) sudah punya pipeline 1.670 dan 1.530 unit. Cukup percepat 382 dan 317 unit. Transfer tidak layak karena hampir tidak ada gudang donor (Tahu Bakso hanya Medan 23 unit, Kroket tidak ada).
3. **Tiga SKU overstock membawa risiko kedaluwarsa.** Lumpia Mini (MoC 3,47), Pisang Cokelat (3,55), dan Pastel Abon (4,18) berada di atas Max di kelima gudang, tanpa pipeline, dan memuat near-expiry 1.020, 870, dan 770 unit.
4. **Dua SKU "Normal" tetap perlu tindakan.** Sosis Solo dan Risol Mayo lolos di level SKU, tetapi 4 dan 3 gudangnya sudah di atas Max dan masih ada pipeline. Open PO 440 dan 270 unit dibatalkan sebelum tiba.
5. **Kapasitas fisik menjadi kendala.** Medan sudah 105,9% dari kapasitas unit. Bila seluruh pipeline tiba sebelum clearance, tiga gudang (Medan, Balikpapan, Makassar) melebihi kapasitas. Keputusan hold dan cancel PO harus dijalankan lebih dulu.

## Hasil per SKU

| SKU | ABC | MoC | Status awal | Strategi kontrol | Tindakan utama |
|---|:-:|---:|---|---|---|
| Siomay Frozen | A | 1,00 | Normal | Min-Max Stock | Pantau; cycle count mingguan |
| Dimsum Ayam | A | 0,92 | Normal, gudang timpang | Redistribution | Transfer 432 unit (Jakarta 324, Surabaya 79, Medan 29) ke Balikpapan 266 dan Makassar 166 |
| Bakso Goreng | A | 1,10 | Normal | Min-Max Stock | Pantau; cycle count mingguan |
| Tahu Bakso | A | 0,59 | Stockout Risk | Supplier Expedite | Percepat 382 unit dari pipeline |
| Lumpia Mini | A | 3,47 | Overstock | Combined Control | Tahan pembelian, FEFO, clearance 1.020 unit near-expiry |
| Sosis Solo | B | 1,98 | Normal | Reduce / Cancel PO | Batalkan open PO 440 unit |
| Risol Mayo | B | 1,67 | Normal | Reduce / Cancel PO | Batalkan open PO 270 unit |
| Pisang Cokelat | B | 3,55 | Overstock | Near-Expiry Clearance | Clearance 870 unit, tahan pembelian |
| Kroket Kentang | C | 0,57 | Stockout Risk | Supplier Expedite | Percepat 317 unit dari pipeline |
| Pastel Abon | C | 4,18 | Overstock | Near-Expiry Clearance | Clearance 770 unit, bundling dengan produk A |

## Stress test

Skenario: demand naik 20% dan lead time mundur 3 hari. Tiga SKU berstatus At Risk setelah rencana aksi: Dimsum Ayam (kurang 517 unit terhadap ROP skenario), Tahu Bakso (862), dan Kroket Kentang (445). Ketiganya masih tertutup oleh pipeline yang tersisa (1.730, 1.288, dan 1.213 unit) lewat expedite, sehingga **PO baru tetap 0**. Tujuh SKU lain Covered.

## Metode

- **Rumus utama:** Available Stock = On Hand − Blocked Stock; MoC = Available Stock ÷ rata-rata demand bulanan; Safety Stock = demand per hari × Safety Stock Days; ROP = demand per hari × Lead Time + Safety Stock; EOQ = √(2 × demand tahunan × biaya pesan ÷ biaya simpan per unit).
- **Status SKU:** Stockout Risk bila Available < ROP; Overstock bila MoC ≥ 3,0; selain itu Normal. Fast bila MoC ≤ 1,5. Klasifikasi ABC dari kumulatif nilai konsumsi tahunan (A ≤ 80%, B ≤ 95%).
- **Status gudang:** Shortage bila Available < ROP gudang; Surplus bila Available > Max gudang (demand per hari × (lead time + safety stock days + 30)); selain itu Balanced.
- **Pemicu PO baru** memakai Inventory Position (Available + In Transit + Open PO) terhadap ROP. Pipeline tidak dihitung dua kali.
- **Urutan tindakan:** transfer dari gudang donor (kapasitas di atas ROP, minimal 50 unit, dialokasikan pro rata) → expedite pipeline → PO baru hanya bila pipeline tidak cukup. Gudang surplus dengan open PO: batalkan open PO sebesar kelebihan di atas Max.
- **Kondisi awal dan setelah rencana dipisahkan.** Kondisi awal selalu dihitung dari data mentah; kondisi setelah rencana adalah proyeksi tersendiri dan tidak dicampur.

## Keterbatasan

- Demand rata-rata enam bulan memuat dua bulan promo (Agustus, September), dan penjualan bulan terakhir lebih tinggi dari rata-rata pada seluruh SKU, sehingga MoC dapat sedikit terlalu rendah.
- Lead time dianggap pasti. Waktu dan biaya transfer antar pulau tidak dimodelkan, dan donor dialokasikan pro rata, bukan berdasarkan jarak.
- Minimum transfer 50 unit adalah asumsi perencana.
- EOQ dibaca sebagai acuan; belum dibatasi kapasitas produksi, shelf life, dan minimum batch.
- Dampak finansial clearance (diskon, margin, potensi write-off) belum dihitung; nilai persediaan memakai harga pokok.
- Klasifikasi Fast/Slow hanya dua kategori.

## Isi repository

```
README.md
Project 3 Inventory Management Final.xlsx   Workbook final (13 sheet: Tugas 1-3, Scenario, Summary, Self-Evaluation, Metodologi)
Data/                                       5 CSV dataset sintetis (produk, gudang, demand, snapshot stok, parameter) + README.txt
assets/inventory-redistribution.svg         Gambar untuk README
```

## Tools

Microsoft Excel: `SUMIF`, `SUMPRODUCT`, `COUNTIF`, `IFERROR`, formula berantai antar sheet, dan 1 grafik batang di Management Summary.

## Penulis

Mochamad Davit Firmansah, Mathematics (ITS).
