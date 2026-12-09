# Dompetku – Laporan Keuangan Pribadi

Aplikasi pencatat keuangan pribadi yang nyaman dipakai di HP. Ada dua versi di repository ini:

| Versi | Lokasi | Data disimpan di | Butuh Apps Script? |
|---|---|---|---|
| **Web app online** | `index.html` (root) | Firebase (online, sinkron) | Tidak |
| **Apps Script + Google Sheets** | `apps-script/` | Google Spreadsheet | Ya |

## Fitur

- **Dompet/rekening**: tambah, ubah, arsipkan, atau hapus. Ada saldo awal, ikon, dan warna.
- **Transaksi**: pemasukan, pengeluaran, dan transfer antar dompet. Saldo dihitung otomatis.
- **Kategori**: bisa diatur sendiri, termasuk anggaran bulanan per kategori.
- **Filter periode**: per bulan atau rentang tanggal custom (misalnya 1–2 Des), dengan tombol cepat Hari ini, Kemarin, 7 hari, Minggu ini, 30 hari, Bulan ini, dan Bulan lalu. Berlaku di menu Transaksi dan Analisis.
- **Filter transaksi**: jenis, dompet, kategori, dan kata kunci.
- **Analisis**:
  - Pemasukan, pengeluaran, rasio tabungan, dan perbandingan dengan bulan lalu.
  - Grafik per kategori, tren 6 bulan, dan pengeluaran harian.
  - Progres anggaran dan komposisi saldo.
  - Insight otomatis: proyeksi akhir bulan, kategori terbesar, dan perkiraan dana darurat.
- **Mode sembunyikan nominal** (👁️).
- **Scan struk/screenshot**: teks dibaca langsung di HP (Tesseract OCR). Nominal, tanggal, kategori, dan nama merchant terisi otomatis, tinggal diperiksa lalu disimpan. Di Android, screenshot juga bisa dibagikan langsung ke Dompetku.
- **Batas pengeluaran harian**: kartu indikator di Beranda, notifikasi saat mencapai 80% dan saat melewati batas, serta tanda di ikon aplikasi.
- **Pintasan ikon**: tekan lama ikon Dompetku untuk Scan struk, Catat transaksi, atau Agenda hari ini.
- **Aktivitas harian**: agenda dan checklist yang bisa diatur sendiri per hari, ditambah catatan refleksi harian.
- **Evaluasi mingguan**: tabel centang 7 hari, ringkasan otomatis, nilai bintang, dan form evaluasi.
- **Analisis bulanan**: kalender heatmap, rekor hari sempurna, persentase per agenda, tren per minggu, insight self development, dan ekspor CSV.
- **Tentang Pasangan** 💞: kategori Musik, Film, Buah, Buku, Aktivitas, Bunga, dan Kopi, plus kategori buatan sendiri. Tiap kategori berisi daftar (contoh Bunga: Mawar) dengan catatan, tanda ⭐ favorit, dan pencarian.
- **Goals**: mingguan atau bulanan. Progres bisa otomatis dari centang agenda atau diisi manual.

## 1. Web app online (GitHub Pages + Firebase)

Tampilan aplikasi di-host oleh GitHub Pages. Data tersimpan online di **Firebase Firestore**, sehingga:
- Kamu login dengan akun Google atau email.
- Data sinkron realtime di semua perangkat (HP, laptop).
- Saat tidak ada internet, perubahan tetap tersimpan dan otomatis terkirim begitu online lagi.
- Setiap akun hanya bisa melihat datanya sendiri, sesuai aturan di `firestore.rules`.

File yang penting:
- `index.html`: aplikasinya.
- `firebase-config.js`: **wajib diisi** dengan konfigurasi project Firebase-mu.
- `firestore.rules`: aturan keamanan database (ditempel di Firebase Console).

Cadangan (.json) dan ekspor CSV ke Google Sheets tetap tersedia di menu **Atur**.

### Setup Firebase (sekali saja)

1. Buka **console.firebase.google.com**, klik **Create a project / Buat project**, beri nama `dompetku`, lalu ikuti langkahnya. Google Analytics boleh dimatikan.
2. **Authentication** → **Get started** → **Sign-in method**:
   - Aktifkan **Google** (pilih email dukungan), lalu **Save**.
   - Aktifkan **Email/Password**, lalu **Save**.
3. **Authentication** → **Settings** → **Authorized domains** → **Add domain**, lalu isi `USERNAME.github.io`.
4. **Firestore Database** → **Create database**:
   - Pilih lokasi `asia-southeast2 (Jakarta)`.
   - Pilih mode **production**.
   - Buka tab **Rules**, ganti isinya dengan isi `firestore.rules`, lalu **Publish**.
5. **⚙️ Project settings** → **General** → **Your apps** → klik ikon **</>** (Web):
   - Beri nama `dompetku-web`, lalu **Register app**.
   - Salin isi `firebaseConfig` ke file `firebase-config.js`.
6. Upload ulang `index.html`, `sw.js`, `firebase-config.js`, `firestore.rules`, dan `README.md` ke repository.

## 2. Apps Script + Google Sheets

Versi ini menyimpan data langsung ke Google Spreadsheet. Pakai versi ini jika akun Google-mu mengizinkan Apps Script.

1. Buat Google Spreadsheet baru, lalu buka **Ekstensi → Apps Script**.
2. Tempel isi `apps-script/Code.gs` ke file `Code.gs`.
3. Tambahkan file HTML bernama `Index`, lalu tempel isi `apps-script/Index.html`.
4. Pilih **Terapkan → Deployment baru → Aplikasi web**, dengan *Jalankan sebagai: Saya* dan *Akses: Hanya saya sendiri*.
5. Buka link `/exec` di HP.

Sheet **Dompet**, **Transaksi**, dan **Kategori** dibuat otomatis saat aplikasi pertama kali dibuka.
