# Sistem Terpadu BK SD

Aplikasi Bimbingan & Konseling untuk **Sekolah Dasar (SD/MI)** berbasis
Google Apps Script + HTML (di-host di Google Sheets sebagai Web App).

> Versi ini diadaptasi dari [sistem-bk-smp](https://github.com/irvan5926-blip/sistem-bk-smp).
> Karena siswa SD pada umumnya **tidak membawa HP** dan belum mahir
> menggunakan aplikasi mandiri, **versi ini tidak menyediakan akun
> siswa**. Semua data siswa diinput dan dikelola oleh **Guru BK / Wali
> Kelas / Admin**.

---

## Perbedaan versi SD vs SMP

| Hal | Versi SMP | Versi SD (ini) |
|-----|-----------|----------------|
| Akun siswa (login) | Ada | **Tidak ada** |
| Booking konseling oleh siswa | Ada | **Tidak ada** (input langsung oleh guru BK) |
| Data siswa | Sheet `Users` (role siswa) | Sheet **`Siswa`** terpisah (tanpa password) |
| Modul Alumni / tracer study | Ada | **Tidak ada** (kelas 6 lulus = data dihapus / diarsipkan manual) |
| Item AKPD | 50 item gaya SMP (diisi siswa) | **40 item gaya SD** (diisi guru BK / wali kelas berdasarkan pengamatan) |
| Bidang AKPD | Pribadi, Sosial, Belajar, Karir | Pribadi, Sosial, Belajar, Karir (item disesuaikan jenjang SD) |
| Kelas | VII–IX | **I–VI** (1A, 2B, 3C, 4A, 5B, 6C, dst) |
| Bahasa karir | "Lanjut SMA / SMK / MA" | **"Lanjut SMP / MTs"** |
| Role aktif | admin, gurubk, kepsek, siswa, alumni | **admin, gurubk, kepsek** |

---

## Struktur kode

| File | Isi |
|------|-----|
| [`Code.gs`](Code.gs) | Backend Google Apps Script (auth, CRUD, laporan, AKPD, dsb.) |
| [`index.html`](index.html) | Frontend SPA (Tailwind + Phosphor Icons + Chart.js) |

Saat aplikasi dideploy ke Google Apps Script, `Code.gs` jadi backend
dan `index.html` di-serve via `doGet()`.

---

## Sheet yang dibuat otomatis (`initDB()`)

| Sheet | Kolom utama |
|-------|-------------|
| `Users` | ID, Username, Password, Nama, Role (`admin`/`gurubk`/`kepsek`), Kelas |
| `Siswa` | ID, NIS, Nama, Kelas, JK, Tgl Lahir, Nama Wali, No HP Wali, Catatan, Updated |
| `Layanan` | Riwayat layanan konseling (individu, kelompok, klasikal, dll.) |
| `Perkembangan` | Catatan perkembangan siswa per layanan |
| `BukuPribadi` | Buku Pribadi Siswa |
| `Anekdot` | Catatan anekdot |
| `Laiseg` | Evaluasi laiseg pasca-layanan |
| `BukuTamu` | Buku tamu BK |
| `JurnalGuru` | Jurnal kegiatan harian guru BK |
| `AKPD_Item`, `AKPD_Respon` | Asesmen Kebutuhan Peserta Didik |
| `Sosiogram` | Sosiogram kelas |
| `HomeVisit` | Kunjungan rumah |
| `Inventaris` | Inventaris sarpras BK |
| `EvadirBK` | Evaluasi diri guru BK tahunan |
| `Pengaturan` | Pengaturan sekolah (nama, alamat, kepala sekolah, dll.) |

> Sheet `Permintaan` (booking siswa) dan `AlumniData` **tidak dibuat
> lagi** di versi SD.

---

## Cara deploy ke Google Apps Script

1. Buat Spreadsheet baru di Google Drive — beri nama bebas
   (misal: `DB BK SD Muhammadiyah`).
2. Dari spreadsheet itu, buka menu **Extensions → Apps Script**.
3. Buat dua file:
   - `Code.gs` — copy isi dari [`Code.gs`](Code.gs).
   - `index.html` — buat file HTML baru (File → New → HTML), beri nama
     `index`, lalu copy isi dari [`index.html`](index.html).
4. Tekan **Save** (Ctrl+S).
5. Jalankan fungsi `initDB()` sekali lewat editor Apps Script untuk
   membuat semua sheet & seed user default + 40 item AKPD bawaan.
6. Deploy: **Deploy → New deployment → Type: Web app**.
   - Execute as: **Me**
   - Who has access: **Anyone with the link** (atau sesuai kebijakan
     sekolah)
7. Buka URL Web App yang dihasilkan.

### User default setelah `initDB()`

| Username | Password | Role |
|----------|----------|------|
| `admin`  | `admin123`  | admin |
| `gurubk` | `bk123`     | gurubk |
| `kepsek` | `kepsek123` | kepsek |

Segera ganti password setelah login pertama.

---

## Workflow versi SD

1. **Admin** membuat akun guru BK / wali kelas / kepala sekolah.
2. **Guru BK / Wali Kelas** mengisi master data siswa di menu
   **Database Siswa** (NIS, nama, kelas, JK, tgl lahir, data wali).
3. Layanan BK diinput langsung oleh guru BK (konseling individu,
   kelompok, klasikal, home visit, dsb.) dengan memilih nama siswa
   dari autocomplete.
4. AKPD diisi oleh guru BK berdasarkan pengamatan + wawancara dengan
   siswa & wali kelas — bukan diisi sendiri oleh siswa.
5. Buku Pribadi, Anekdot, Sosiogram, Laiseg semuanya diinput oleh
   guru BK.
6. **Naik kelas** dilakukan massal per kelas dari menu Database Siswa.
   Siswa kelas 6 yang **lulus** → datanya dihapus dari sheet `Siswa`
   (versi SD tidak menyimpan arsip alumni).
7. **Kepala Sekolah** login dengan role `kepsek` untuk pemantauan
   read-only (tanpa tombol edit).

---

## Lisensi

Bebas digunakan untuk keperluan SD/MI.
