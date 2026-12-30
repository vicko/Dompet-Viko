# VIKO

Aplikasi web untuk mengelola keuangan pribadi dalam Rupiah. Tampilannya berbahasa Indonesia, berwarna hijau dan krem, dengan mode terang dan gelap.

## Fitur

- **Ringkasan:** saldo, pemasukan, pengeluaran, arus kas bersih, dana masuk tabungan, rasio tabungan, grafik, wawasan, dan tagihan mendatang.
- **Transaksi:** tambah, ubah, hapus, cari, saring per jenis, urutkan, dan transfer antarakun.
- **Akun:** tunai, rekening bank, dompet digital, tabungan, dan investasi.
- **Anggaran:** batas bulanan per kategori, dengan tanda saat hampir atau sudah melebihi batas.
- **Target:** jumlah target, dana terkumpul, dan perkiraan yang perlu disisihkan per bulan.
- **Tagihan Rutin:** mingguan, bulanan, atau tahunan.
- **Utang:** utang Anda maupun piutang, sisa pembayaran, dan status tenggat.
- **Pengaturan:** ekspor CSV, pulihkan data contoh, atau mulai dari kosong.

## Cara menjalankan

1. Unduh `viko.html`.
2. Buka di browser modern. Tidak perlu instalasi.
3. Pastikan ada koneksi internet untuk memuat grafik dan font.

## Cara memakai

1. Aplikasi terbuka dengan data contoh. Pilih **Pengaturan > Mulai dari kosong** untuk memakai data sendiri.
2. Tambahkan akun beserta saldo awalnya.
3. Catat transaksi lewat tombol **Tambah transaksi**.
4. Buat anggaran dan target sesuai kebutuhan.

## Teknologi

- HTML, CSS, dan JavaScript dalam satu file
- Chart.js 4.4.1 untuk grafik
- Font Plus Jakarta Sans
- `localStorage` untuk penyimpanan

## Penyimpanan data

Data hanya tersimpan di browser yang dipakai dan tidak disinkronkan ke perangkat lain. Menghapus data browser akan menghapus data VIKO. Data di versi artifact dan di file unduhan terpisah.

## Keterbatasan

- Ekspor CSV hanya tersedia di versi artifact. Di file unduhan, tombolnya disembunyikan.
- Belum ada login atau database online.
- Belum ada halaman analitik dan laporan, ekspor PDF atau Excel, pusat notifikasi, anggaran mingguan, lampiran, pencadangan, serta pilihan bahasa Inggris.

## Rencana pengembangan

- Halaman analitik dan laporan dengan rentang tanggal
- Cadangkan dan pulihkan data
- Versi React dan TypeScript dengan Supabase
