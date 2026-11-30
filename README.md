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
- **Filter transaksi**: per bulan, jenis, dompet, kategori, dan kata kunci.
- **Analisis**:
  - Pemasukan, pengeluaran, rasio tabungan, dan perbandingan dengan bulan lalu.
  - Grafik per kategori, tren 6 bulan, dan pengeluaran harian.
  - Progres anggaran dan komposisi saldo.
  - Insight otomatis: proyeksi akhir bulan, kategori terbesar, dan perkiraan dana darurat.
- **Mode sembunyikan nominal** (👁️).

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
