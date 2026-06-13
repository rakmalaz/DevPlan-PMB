# Development Plan — Modul Penjadwalan Tes Seleksi PMB

**Dibuat oleh:** Claude (AI Assistant)
**Event:** Vibe Coding & Venture — SEVIMA
**Tanggal:** 13 Juni 2026
**Sistem dasar:** Admission App — https://github.com/alfian-sevima/admission-app

---

## BAGIAN 1 — Analisa Teknis (20 poin)

### 1.1 Identifikasi Pengguna

| Pengguna | Peran dalam Modul Penjadwalan |
|---|---|
| **Admin PMB** | Membuat, mengedit, dan menghapus sesi jadwal tes; mengatur kuota per sesi; melihat rekap kehadiran; mengirim notifikasi manual ke peserta |
| **Panitia/Penguji** | Melihat daftar peserta yang terjadwal di sesi mereka; mencatat status kehadiran peserta (hadir/tidak hadir/reschedule) saat hari tes |
| **Calon Mahasiswa (Pendaftar)** | Melihat jadwal tes yang ditetapkan untuk nomor pendaftaran mereka; melakukan permintaan reschedule jika berhalangan |

> Catatan: Admin sudah ada di sistem (tabel `users`, auth Sanctum). Calon mahasiswa sudah ada sebagai data di tabel `pendaftars`. Panitia/Penguji adalah peran **baru** yang perlu ditambahkan atau bisa disederhanakan ke dalam role admin untuk scope awal.

---

### 1.2 Fitur Utama per Pengguna

**Admin PMB:**
1. Membuat sesi jadwal tes (tanggal, jam, lokasi/ruangan, kapasitas, tipe tes: Tertulis/Wawancara)
2. Auto-assign jadwal ke pendaftar berstatus "Lolos Seleksi" berdasarkan prodi/jalur
3. Melihat dashboard jadwal: daftar semua sesi beserta jumlah peserta terdaftar vs kapasitas
4. Mengirim notifikasi (email/WhatsApp link) ke pendaftar yang sudah mendapat jadwal
5. Melihat rekap kehadiran per sesi setelah tes berlangsung

**Panitia/Penguji:**
1. Melihat daftar peserta yang terjadwal di sesi mereka (filter by tanggal/ruangan)
2. Menandai kehadiran peserta: Hadir / Tidak Hadir / Terlambat
3. Melihat detail data peserta (nama, prodi, jalur, nomor HP)

**Calon Mahasiswa (Pendaftar):**
1. Melihat jadwal tes berdasarkan nomor pendaftaran (tanpa login)
2. Mendapatkan informasi lengkap: tanggal, jam, lokasi, dokumen yang dibawa
3. Mengajukan permintaan reschedule dengan alasan
4. Melihat status permintaan reschedule (Menunggu / Disetujui / Ditolak)

---

### 1.3 Tech Stack yang Dipilih

Stack utama tetap mengikuti sistem yang sudah ada. Berikut komponen **tambahan** yang diperlukan:

| Komponen | Library/Tool | Alasan |
|---|---|---|
| **Date & Time Picker** | `react-datepicker` (npm) | Diperlukan untuk form pembuatan sesi jadwal — lebih UX-friendly dari `<input type="datetime-local">` native, dan sudah kompatibel dengan React 18 |
| **Email Notifikasi** | Laravel `Mail` + SMTP (Mailtrap untuk dev) | Sudah built-in di Laravel 12, tidak perlu library baru. Cukup konfigurasi `.env` |
| **WhatsApp Notifikasi** | Generate link `wa.me/?text=...` (URL template) | Pendekatan sederhana tanpa API berbayar — admin bisa klik link untuk blast pesan ke peserta |
| **QR Code** | `phpqrcode` (composer) atau generate via API | Opsional: QR check-in di hari tes untuk efisiensi presensi |
| **Pagination Backend** | Laravel built-in `paginate()` | Sudah tersedia, digunakan untuk endpoint daftar jadwal dan peserta |

---

### 1.4 Batasan & Asumsi

1. **Hanya pendaftar berstatus "Lolos Seleksi" yang bisa dijadwalkan** — Modul ini membaca kolom `status` dari tabel `pendaftars` yang sudah ada. Pendaftar dengan status "Menunggu" atau "Tidak Lolos" tidak akan muncul dalam sistem penjadwalan.

2. **Satu pendaftar hanya boleh memiliki satu jadwal aktif per tipe tes** — Untuk menghindari duplikasi, sistem memberi constraint UNIQUE pada kombinasi `pendaftar_id` + `tipe_tes`. Jika reschedule disetujui, jadwal lama diubah statusnya menjadi `cancelled`, bukan dihapus.

3. **Auto-assign jadwal bersifat opsional, bukan otomatis** — Admin tetap bisa assign manual. Auto-assign hanya membantu distribusi awal berdasarkan prodi/jalur.

4. **Tidak mengubah tabel `pendaftars` dan `users` yang sudah ada** — Modul baru hanya menambah tabel baru dan mereferensikan tabel lama via Foreign Key. Tidak ada perubahan pada migration atau model yang sudah berjalan.

5. **Notifikasi WhatsApp bersifat semi-manual** — Sistem men-generate link WA dengan pesan yang sudah diformat, tapi admin yang menekan tombol kirim. Ini menghindari kebutuhan integrasi API WhatsApp Business yang berbayar.

---

## BAGIAN 2 — Bisnis Proses & Flow (25 poin)

### 2.1 Flow Utama: Penjadwalan Tes Seleksi

```
[Admin] → Login ke dashboard admin → [Halaman baru: Manajemen Jadwal]
       ↓
[Admin] → Buat Sesi Tes Baru (tanggal, jam, lokasi, kapasitas, tipe_tes: Tertulis/Wawancara, filter_prodi)
       ↓
[Sistem] → Simpan ke tabel `sesi_tes` → [Sesi tersimpan, status: "Aktif"]
       ↓
[Admin] → Klik "Auto-Assign Peserta" pada sesi yang dibuat
       ↓
[Sistem] → Query tabel `pendaftars` WHERE status = 'Lolos Seleksi' AND prodi = [filter_prodi sesi]
          AND belum memiliki jadwal aktif untuk tipe_tes ini
       ↓
[Sistem] → Cek apakah jumlah peserta ≤ kapasitas sesi
       ↓ YA: lanjut assign
[Sistem] → Insert ke tabel `jadwal_tes` (sesi_tes_id, pendaftar_id, status: "Terjadwal")
       ↓
[Sistem] → Generate link notifikasi WA per peserta
       ↓
[Admin] → Klik "Kirim Notifikasi" → [Browser membuka link WA atau generate email]
       ↓
[Pendaftar] → Membuka link/cek status di halaman publik → [Melihat jadwal tes mereka]
```

**Jika kapasitas penuh:**
```
[Sistem] → Menampilkan pesan: "Kapasitas sesi penuh. Buat sesi baru atau perbesar kapasitas."
[Admin] → Edit kapasitas sesi ATAU buat sesi baru
```

---

### 2.2 Flow Alternatif: Peserta Minta Reschedule

```
[Pendaftar] → Buka halaman "Cek Jadwal" → Masukkan nomor pendaftaran
            ↓
[Sistem] → Tampilkan jadwal aktif beserta tombol "Minta Reschedule"
            ↓ (tombol hanya muncul jika tes belum berlangsung dan status = "Terjadwal")
[Pendaftar] → Klik "Minta Reschedule" → Isi form alasan
            ↓
[Sistem] → Simpan ke tabel `reschedule_requests` (jadwal_tes_id, alasan, status: "Menunggu")
            ↓
[Admin] → Melihat daftar permintaan reschedule di dashboard
            ↓
[Admin] → Setujui ATAU Tolak permintaan
            ↓ SETUJU:
[Sistem] → Update `jadwal_tes`.status = "Reschedule"
          → Admin assign ke sesi baru secara manual
          → Kirim notifikasi jadwal baru ke peserta
            ↓ TOLAK:
[Sistem] → Update `reschedule_requests`.status = "Ditolak"
          → Jadwal lama tetap aktif
          → Peserta melihat status "Ditolak" di halaman publik
```

---

### 2.3 Happy Path vs Error Path

**Happy Path:**
1. Admin membuat sesi tes dengan kapasitas cukup
2. Sistem berhasil auto-assign seluruh peserta yang lolos seleksi
3. Admin mengirim notifikasi, semua peserta menerima informasi jadwal
4. Peserta hadir sesuai jadwal, panitia menandai "Hadir"
5. Rekap kehadiran tersedia di dashboard admin

**Error Path 1 — Kapasitas Sesi Tidak Cukup:**
- Kondisi: Jumlah pendaftar yang lolos seleksi melebihi kapasitas sesi
- Respons Sistem: Menampilkan warning "Tersedia X slot, ada Y peserta yang belum terjadwal. Buat sesi tambahan."
- Aksi Admin: Membuat sesi baru dan menjalankan auto-assign lagi untuk sisa peserta

**Error Path 2 — Pendaftar Mengakses dengan Nomor yang Belum Dijadwalkan:**
- Kondisi: Pendaftar memasukkan nomor pendaftaran di halaman cek jadwal, tapi belum ada jadwal yang di-assign
- Respons Sistem: Menampilkan pesan "Jadwal tes Anda belum ditetapkan. Silakan pantau terus atau hubungi panitia."
- Tidak menampilkan error yang membingungkan

---

## BAGIAN 3 — Alur Data (20 poin)

### 3.1 Alur Data: Proses Penjadwalan

```
[Input Admin: Form Buat Sesi] 
    → [React Component: FormSesiTes.jsx] 
    → [POST /api/admin/sesi-tes] 
    → [Laravel: SesiTesController@store] 
    → [Validasi: StoreSesiTesRequest] 
    → [Simpan ke tabel `sesi_tes`]
    
Lalu untuk auto-assign:
[Input Admin: Klik "Auto-Assign"] 
    → [POST /api/admin/sesi-tes/{id}/assign] 
    → [Laravel: JadwalController@autoAssign]
    → [READ tabel `pendaftars` WHERE status='Lolos Seleksi' AND prodi=filter]
    → [INSERT ke tabel `jadwal_tes` (sesi_tes_id, pendaftar_id)]
    → [Response JSON: daftar peserta yang berhasil di-assign]
    → [React: TabelJadwal.jsx menampilkan hasil]
```

### 3.2 Alur Data: Peserta Cek Jadwal

```
[Input Peserta: Nomor Pendaftaran di form publik]
    → [React Component: CekJadwal.jsx]
    → [GET /api/jadwal/{nomor_pendaftaran}]
    → [Laravel: JadwalController@showByNomor]
    → [READ tabel `jadwal_tes` JOIN `sesi_tes` WHERE pendaftar.nomor_pendaftaran = input]
    → [Response JSON: {sesi_tes: {tanggal, jam, lokasi, tipe_tes}, status_jadwal, status_reschedule}]
    → [React: Tampilkan kartu jadwal + tombol "Minta Reschedule" jika eligible]
```

### 3.3 Data Sensitif

| Field | Tabel | Alasan Perlakuan Khusus |
|---|---|---|
| `nomor_hp` | `pendaftars` | Tidak boleh ditampilkan di halaman publik cek jadwal. Hanya admin & panitia yang bisa melihat |
| `email` | `pendaftars` | Sama seperti nomor HP — hanya untuk keperluan notifikasi internal, tidak ditampilkan ke publik |
| `alasan` di reschedule | `reschedule_requests` | Bersifat sensitif (bisa berisi info personal/medis), hanya admin yang bisa melihat |
| Token admin (Sanctum) | `personal_access_tokens` | Sudah ditangani sistem lama via `sessionStorage` — pastikan endpoint admin jadwal juga dilindungi middleware `auth:sanctum` |

---

## BAGIAN 4 — ERD / Desain Database (25 poin)

### 4.1 Daftar Tabel Baru

| Nama Tabel | Deskripsi |
|---|---|
| `sesi_tes` | Menyimpan data sesi/slot jadwal tes yang dibuat admin (tanggal, jam, lokasi, kapasitas, tipe tes) |
| `jadwal_tes` | Tabel pivot yang menghubungkan pendaftar dengan sesi tes — menyimpan status kehadiran tiap peserta |
| `reschedule_requests` | Menyimpan permintaan reschedule dari peserta beserta alasan dan status persetujuan admin |

Tabel yang **sudah ada dan tidak diubah:** `pendaftars`, `users`, `personal_access_tokens`

---

### 4.2 Struktur Tiap Tabel

**Tabel: `sesi_tes`**

| Nama Kolom | Tipe Data | Constraint | Keterangan |
|---|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT | Primary key |
| `nama_sesi` | VARCHAR(100) | NOT NULL | Contoh: "Tes Tertulis TI Sesi 1" |
| `tipe_tes` | ENUM('Tertulis','Wawancara') | NOT NULL | Tipe tes seleksi |
| `tanggal` | DATE | NOT NULL | Tanggal pelaksanaan tes |
| `jam_mulai` | TIME | NOT NULL | Jam mulai sesi |
| `jam_selesai` | TIME | NOT NULL | Jam selesai sesi |
| `lokasi` | VARCHAR(200) | NOT NULL | Ruangan/gedung pelaksanaan |
| `kapasitas` | SMALLINT UNSIGNED | NOT NULL | Jumlah maksimal peserta |
| `filter_prodi` | VARCHAR(50) | NULLABLE | Jika diisi, hanya untuk prodi ini; NULL = semua prodi |
| `status` | ENUM('Aktif','Selesai','Dibatalkan') | NOT NULL, DEFAULT 'Aktif' | Status sesi |
| `created_by` | BIGINT UNSIGNED | FK → users.id, NOT NULL | Admin yang membuat |
| `created_at` | TIMESTAMP | NOT NULL | |
| `updated_at` | TIMESTAMP | NOT NULL | |

**Tabel: `jadwal_tes`**

| Nama Kolom | Tipe Data | Constraint | Keterangan |
|---|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT | Primary key |
| `sesi_tes_id` | BIGINT UNSIGNED | FK → sesi_tes.id, NOT NULL | Sesi yang dijadwalkan |
| `pendaftar_id` | BIGINT UNSIGNED | FK → pendaftars.id, NOT NULL | Peserta yang dijadwalkan |
| `status_kehadiran` | ENUM('Terjadwal','Hadir','Tidak Hadir','Terlambat','Reschedule','Dibatalkan') | NOT NULL, DEFAULT 'Terjadwal' | Status kehadiran peserta |
| `notifikasi_terkirim` | BOOLEAN | NOT NULL, DEFAULT FALSE | Flag apakah notifikasi sudah dikirim |
| `catatan` | TEXT | NULLABLE | Catatan panitia saat tes |
| `created_at` | TIMESTAMP | NOT NULL | |
| `updated_at` | TIMESTAMP | NOT NULL | |

**UNIQUE:** (`sesi_tes_id`, `pendaftar_id`) — satu peserta tidak boleh terdaftar dua kali di sesi yang sama.

Catatan: Constraint "satu pendaftar satu jadwal aktif per tipe tes" ditangani di level aplikasi (business logic di Laravel), bukan constraint database, agar lebih fleksibel saat reschedule.

**Tabel: `reschedule_requests`**

| Nama Kolom | Tipe Data | Constraint | Keterangan |
|---|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT | Primary key |
| `jadwal_tes_id` | BIGINT UNSIGNED | FK → jadwal_tes.id, NOT NULL | Jadwal yang diminta reschedule |
| `alasan` | TEXT | NOT NULL | Alasan permintaan reschedule dari peserta |
| `status` | ENUM('Menunggu','Disetujui','Ditolak') | NOT NULL, DEFAULT 'Menunggu' | Status persetujuan admin |
| `catatan_admin` | TEXT | NULLABLE | Alasan penolakan atau catatan admin |
| `diproses_oleh` | BIGINT UNSIGNED | FK → users.id, NULLABLE | Admin yang memproses |
| `created_at` | TIMESTAMP | NOT NULL | |
| `updated_at` | TIMESTAMP | NOT NULL | |

---

### 4.3 Relasi Antar Tabel

```
[users] ---(1 ke banyak)--- [sesi_tes]
Keterangan: Satu admin dapat membuat banyak sesi tes. 
            FK: sesi_tes.created_by → users.id

[sesi_tes] ---(1 ke banyak)--- [jadwal_tes]
Keterangan: Satu sesi tes dapat menampung banyak peserta (sesuai kapasitas).
            FK: jadwal_tes.sesi_tes_id → sesi_tes.id

[pendaftars] ---(1 ke banyak)--- [jadwal_tes]
Keterangan: Satu pendaftar bisa memiliki lebih dari satu jadwal (misal: tes tertulis 
            dan wawancara terpisah). FK: jadwal_tes.pendaftar_id → pendaftars.id

[jadwal_tes] ---(1 ke banyak)--- [reschedule_requests]
Keterangan: Satu jadwal bisa memiliki riwayat beberapa permintaan reschedule 
            (meskipun hanya satu yang aktif pada satu waktu).
            FK: reschedule_requests.jadwal_tes_id → jadwal_tes.id

[users] ---(1 ke banyak)--- [reschedule_requests]
Keterangan: Satu admin bisa memproses banyak permintaan reschedule.
            FK: reschedule_requests.diproses_oleh → users.id (nullable)
```

---

### 4.4 Indexing

| Tabel | Kolom | Alasan |
|---|---|---|
| `sesi_tes` | `tanggal` | Filter dan sorting sesi berdasarkan tanggal adalah operasi paling sering di halaman manajemen jadwal |
| `sesi_tes` | `status` | Filtering sesi aktif/selesai di dashboard |
| `jadwal_tes` | `pendaftar_id` | Digunakan saat peserta cek jadwal — query `WHERE pendaftar_id = ?` |
| `jadwal_tes` | `sesi_tes_id` | JOIN yang sering terjadi: ambil semua peserta di satu sesi |
| `jadwal_tes` | `status_kehadiran` | Filter peserta belum hadir / sudah hadir saat rekap kehadiran |
| `reschedule_requests` | `status` | Admin sering filter permintaan yang masih "Menunggu" |
| `reschedule_requests` | `jadwal_tes_id` | JOIN untuk mengecek apakah jadwal sudah ada permintaan reschedule aktif |

---

## BAGIAN 5 — Prompt Siap Pakai untuk AI (10 poin)

```
[KONTEKS]
Saya sedang mengembangkan Sistem PMB (Penerimaan Mahasiswa Baru) yang sudah berjalan. 
Stack: React 18 + Vite + Tailwind CSS (frontend, port 5173) dan Laravel 12 + Sanctum + SQLite 
(backend, port 8000). Sistem yang sudah ada mencakup: form pendaftaran online, generate nomor 
pendaftaran otomatis (PMB-2025-XXXX), cek status pendaftaran by nomor, dashboard admin 
(statistik, filter, update status pendaftar, export CSV), login admin via Sanctum token, 
dan tombol heregistrasi untuk pendaftar lolos.

Database sudah memiliki tabel `pendaftars` (id, nomor_pendaftaran, nama, nomor_hp, email, 
asal_sekolah, prodi, jalur, status [Menunggu/Lolos Seleksi/Tidak Lolos], heregistrasi_at) 
dan `users` (admin, auth via Sanctum). Semua kode mengikuti konvensi: hooks di src/hooks/, 
utils di src/utils/, komponen pmb di src/components/pmb/, fetch wrapper di src/utils/api.js.

[TUJUAN]
Tambahkan modul penjadwalan tes seleksi ke sistem yang sudah ada. Modul ini memungkinkan 
admin menjadwalkan pendaftar yang berstatus "Lolos Seleksi" ke sesi tes (tertulis/wawancara), 
dan pendaftar bisa melihat jadwal mereka via halaman publik tanpa login.

[FITUR]
Backend (Laravel) — Buat migration, model, dan controller baru:
1. Tabel `sesi_tes`: id, nama_sesi, tipe_tes (enum: Tertulis/Wawancara), tanggal (DATE), 
   jam_mulai (TIME), jam_selesai (TIME), lokasi, kapasitas (int), filter_prodi (nullable), 
   status (enum: Aktif/Selesai/Dibatalkan, default Aktif), created_by (FK → users.id), timestamps
2. Tabel `jadwal_tes`: id, sesi_tes_id (FK), pendaftar_id (FK → pendaftars.id), 
   status_kehadiran (enum: Terjadwal/Hadir/Tidak Hadir/Terlambat/Reschedule/Dibatalkan, 
   default Terjadwal), notifikasi_terkirim (boolean, default false), catatan (nullable), timestamps.
   UNIQUE constraint pada (sesi_tes_id, pendaftar_id).
3. Tabel `reschedule_requests`: id, jadwal_tes_id (FK), alasan (text), status (enum: 
   Menunggu/Disetujui/Ditolak, default Menunggu), catatan_admin (nullable), 
   diproses_oleh (FK → users.id, nullable), timestamps
4. Endpoint admin (semua butuh Bearer token Sanctum):
   - GET /api/admin/sesi-tes — daftar sesi dengan jumlah peserta terdaftar
   - POST /api/admin/sesi-tes — buat sesi baru
   - POST /api/admin/sesi-tes/{id}/assign — auto-assign pendaftar berstatus "Lolos Seleksi" 
     ke sesi ini (query pendaftars WHERE status='Lolos Seleksi' AND prodi=filter_prodi 
     AND belum punya jadwal aktif untuk tipe_tes yang sama)
   - PATCH /api/admin/jadwal-tes/{id}/kehadiran — update status kehadiran
   - GET /api/admin/reschedule-requests — daftar permintaan reschedule
   - PATCH /api/admin/reschedule-requests/{id} — setujui atau tolak reschedule
5. Endpoint publik (tanpa auth):
   - GET /api/jadwal/{nomor_pendaftaran} — cek jadwal by nomor pendaftaran
   - POST /api/jadwal/{nomor_pendaftaran}/reschedule — ajukan permintaan reschedule

Frontend (React) — Buat komponen baru di src/components/pmb/:
1. ManajemenJadwal.jsx — halaman admin: tabel sesi tes + tombol buat sesi + tombol auto-assign
2. FormSesiTes.jsx — form modal untuk buat/edit sesi (gunakan input datetime-local untuk 
   tanggal dan jam, tanpa library tambahan)
3. TabelJadwalPeserta.jsx — tabel peserta per sesi + dropdown update status kehadiran + 
   generate link WA notifikasi (format: wa.me/62{nomor_hp}?text=...)
4. DaftarReschedule.jsx — tabel permintaan reschedule dengan tombol setujui/tolak
5. CekJadwal.jsx — halaman publik: input nomor pendaftaran → tampilkan kartu jadwal 
   (nama, prodi, tipe tes, tanggal, jam, lokasi) + tombol "Minta Reschedule" 
   (hanya jika status='Terjadwal' dan tanggal tes belum lewat)

Tambahkan tab baru "Cek Jadwal" di navigasi halaman publik (App.jsx, sejajar dengan 
tab Daftar dan Cek Status yang sudah ada). Tambahkan menu "Jadwal Tes" di dashboard admin.

[CONSTRAINT]
- JANGAN ubah tabel `pendaftars` dan `users` yang sudah ada
- JANGAN ubah routes dan controller yang sudah ada (PendaftarController, AdminAuthController)
- Semua endpoint admin baru harus menggunakan middleware auth:sanctum
- Token admin sudah disimpan di sessionStorage key 'pmb_admin_token' — gunakan helper 
  yang sudah ada di src/utils/api.js untuk attach Authorization header
- Gunakan Fetch API (bukan axios) sesuai konvensi yang sudah ada
- Tidak menggunakan library npm baru — gunakan input native HTML untuk date/time picker
- Semua pesan error ke user harus dalam Bahasa Indonesia
- Konvensi komponen: functional component + hooks, Tailwind CSS only, tidak ada CSS custom
- Laravel: gunakan Form Request untuk validasi, Resource untuk response JSON
- Tambahkan index pada kolom: jadwal_tes.pendaftar_id, jadwal_tes.sesi_tes_id, sesi_tes.tanggal

[TAMPILAN]
Ikuti gaya visual dashboard admin yang sudah ada:
- Warna utama: biru (bg-blue-600, hover:bg-blue-700) untuk tombol aksi utama
- Warna sekunder: abu-abu (bg-gray-100, border-gray-200) untuk tabel dan card
- Status badge: gunakan pola yang sama dengan StatusBadge.jsx yang sudah ada 
  (rounded-full, text-xs, font-medium dengan warna per status)
  - Terjadwal: bg-yellow-100 text-yellow-800
  - Hadir: bg-green-100 text-green-800  
  - Tidak Hadir: bg-red-100 text-red-800
  - Reschedule: bg-purple-100 text-purple-800
- Kartu jadwal publik: tampilan card bersih dengan border-l-4 border-blue-500, 
  informasi berurutan: Nama Sesi → Tanggal & Jam → Lokasi → Tipe Tes
- Tombol "Minta Reschedule": warna amber (bg-amber-500) untuk membedakan dari aksi utama
- Tabel admin: header bg-gray-50, baris alternating, font-size text-sm sesuai TabelPendaftar.jsx
```

---

## BAGIAN 6 — Jalankan Prompt & Evaluasi Hasil ⭐ Bonus

### 6.1 Catatan Pengerjaan

> *Bagian ini dirancang untuk diisi setelah prompt di Bagian 5 dijalankan di lingkungan pengembangan lokal (dengan backend Laravel dan frontend React berjalan). Karena development plan ini dibuat sebagai artefak mandiri, bagian ini berisi panduan evaluasi yang bisa langsung digunakan saat prompt dijalankan.*

**Prompt Utama:** Gunakan prompt dari Bagian 5 secara keseluruhan.

**Kemungkinan Iterasi yang Diperlukan:**

Iterasi 1 — Jika auto-assign tidak memfilter dengan benar:
```
[KONTEKS] Melanjutkan dari output sebelumnya.
[TUJUAN] Perbaiki logic auto-assign di JadwalController@autoAssign.
[FITUR] Query harus: SELECT pendaftars WHERE status='Lolos Seleksi' AND (filter_prodi IS NULL 
OR prodi = filter_prodi) AND id NOT IN (SELECT pendaftar_id FROM jadwal_tes 
JOIN sesi_tes ON jadwal_tes.sesi_tes_id = sesi_tes.id 
WHERE sesi_tes.tipe_tes = [tipe_tes sesi ini] AND jadwal_tes.status_kehadiran != 'Dibatalkan')
[CONSTRAINT] Hanya ubah method autoAssign, jangan ubah method lain
[TAMPILAN] Tidak ada perubahan tampilan
```

Iterasi 2 — Jika tab navigasi publik tidak muncul:
```
Tambahkan tab "Cek Jadwal" di App.jsx. Tab ini memanggil komponen CekJadwal.jsx 
dan berada di posisi ketiga setelah tab "Cek Status".
```

---

### 6.2 Tabel Evaluasi Kesesuaian dengan Development Plan

| Fitur | Status Target | Catatan Evaluasi |
|---|---|---|
| **Bagian 1.2 — Fitur Admin** | | |
| Buat sesi tes baru | ✅ / ⚠️ / ❌ | |
| Auto-assign peserta "Lolos Seleksi" | ✅ / ⚠️ / ❌ | |
| Dashboard daftar sesi + kapasitas | ✅ / ⚠️ / ❌ | |
| Generate link WA notifikasi | ✅ / ⚠️ / ❌ | |
| Rekap kehadiran per sesi | ✅ / ⚠️ / ❌ | |
| **Bagian 1.2 — Fitur Peserta** | | |
| Cek jadwal by nomor pendaftaran | ✅ / ⚠️ / ❌ | |
| Tampilkan info lengkap sesi | ✅ / ⚠️ / ❌ | |
| Ajukan permintaan reschedule | ✅ / ⚠️ / ❌ | |
| Lihat status reschedule | ✅ / ⚠️ / ❌ | |
| **Bagian 2 — Flow** | | |
| Flow auto-assign berjalan benar | ✅ / ⚠️ / ❌ | |
| Flow reschedule (ajukan → proses admin → notifikasi) | ✅ / ⚠️ / ❌ | |
| Error path kapasitas penuh ditangani | ✅ / ⚠️ / ❌ | |
| **Bagian 4 — Database** | | |
| Tabel `sesi_tes` terbentuk dengan benar | ✅ / ⚠️ / ❌ | |
| Tabel `jadwal_tes` dengan UNIQUE constraint | ✅ / ⚠️ / ❌ | |
| Tabel `reschedule_requests` terbentuk | ✅ / ⚠️ / ❌ | |
| Index pada kolom yang ditentukan | ✅ / ⚠️ / ❌ | |
| **Regresi — Fitur Lama** | | |
| Form pendaftaran masih berfungsi | ✅ / ⚠️ / ❌ | |
| Cek status by nomor pendaftaran masih berfungsi | ✅ / ⚠️ / ❌ | |
| Dashboard admin (statistik, tabel, export CSV) masih berfungsi | ✅ / ⚠️ / ❌ | |
| Login admin Sanctum masih berfungsi | ✅ / ⚠️ / ❌ | |
| Tombol heregistrasi masih berfungsi | ✅ / ⚠️ / ❌ | |

---

*Development Plan ini dibuat sebagai output challenge Vibe Coding & Venture — SEVIMA.*
*Siap digunakan sebagai prompt langsung ke Claude atau AI coding assistant lainnya.*
