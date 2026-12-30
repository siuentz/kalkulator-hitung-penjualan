# kalkulator-hitung-penjualan

Aplikasi web untuk memudahkan menghitung penjualan — cukup buka satu file (`index.html`), tanpa instalasi.

**Demo online:** https://siuentz.github.io/kalkulator-hitung-penjualan/

## Fitur

- Hitung profit item otomatis: `(harga jual − modal) × qty`
- Dua cara menghitung profit: profit per item (manual) dan markup global (%) di akhir
- Ringkasan langsung: subtotal item asli, markup global, **total potensi profit**, grand total
- Cetak dokumen:
  - 📄 Laporan Internal (detail modal + profit, arsip pribadi)
  - 🤝 Penawaran Harga — versi *hanya grand total* atau *detail harga + markup*
  - 🧾 Invoice — versi *hanya grand total* atau *detail harga + markup*
- No. Dokumen/Referensi dan Catatan/Info Pembayaran (opsional) ikut tercetak di dokumen
- Simpan / muat data lewat CSV (kompatibel dengan file CSV dari versi sebelumnya)
- Draft tersimpan otomatis di browser (localStorage) — aman saat halaman di-refresh
- Tombol Reset untuk membersihkan form & draft
- Tampilan responsif (HP & desktop) + siap cetak / simpan ke PDF

## Cara Pakai

1. Buka `index.html` di browser, atau buka link demo di atas
2. Isi identitas perusahaan & klien (nama klien, perihal, nomor dokumen, tanggal, catatan)
3. Tambah item: deskripsi, qty, modal, harga jual satuan
4. Atur "Profit Tambahan Akhir (%)" bila perlu
5. Klik salah satu tombol Cetak Dokumen → 🖨️ Cetak / Save to PDF
6. Gunakan 💾 Save Data (CSV) / 📂 Load Data (CSV) untuk backup atau pindah data

## Struktur

- `index.html` — seluruh aplikasi (HTML + CSS + JS dalam satu file)

## Perubahan V11

- File dirapikan menjadi `index.html` (siap GitHub Pages)
- Perbaikan keamanan: input pengguna (nama barang, keterangan, dll.) sekarang di-escape — tidak bisa merusak tampilan / menyisipkan HTML
- CSV: quoting yang benar untuk field berisi `;`, tanda kutip, dan baris baru; BOM UTF-8 untuk Excel; impor tetap menerima format CSV lama
- Nominal rupiah selalu dibulatkan ke bilangan bulat (tidak ada lagi "1.098,9")
- Harga satuan bertanda markup × qty konsisten dengan total baris di penawaran/invoice
- Tanggal dokumen tidak lagi bergeser zona waktu
- Nomor item dirapikan ulang setelah item dihapus
- Fitur baru: draft otomatis (localStorage), reset data, No. Dokumen, Catatan/Info Pembayaran, Total Potensi Profit
- Perbaikan tampilan di layar kecil & hasil cetak
- Desain ulang dokumen Penawaran, Invoice & Laporan Internal: kop dokumen dengan badge judul berwarna (biru = penawaran, oranye = invoice, abu = internal), blok klien, tabel rapi dengan zona warna & baris belang, kotak grand total yang menonjol, blok catatan, dan area tanda tangan
