# Pertemuan 11 — Audit Database dan Data

> **Mata Kuliah:** Audit Teknologi Informasi · SIF25704T  
> **Topik:** Akses, integritas, backup–recovery, audit trail, kualitas & tata kelola data, SQL untuk audit

---

## 📋 Daftar Isi

1. [Tujuan Pembelajaran](#tujuan-pembelajaran)
2. [Peta Risiko Database](#peta-risiko-database)
3. [Materi Utama](#materi-utama)
4. [SQL Audit Queries](#sql-audit-queries)
5. [Studi Kasus](#studi-kasus-pt-sentosa-niaga-nusantara)
6. [Lembar Kerja Mahasiswa](#lembar-kerja-mahasiswa)
7. [Latihan Soal HOTS](#latihan-soal-hots)
8. [Referensi](#referensi)

---

## Tujuan Pembelajaran

Setelah mengikuti pertemuan ini, mahasiswa mampu:

| # | Kemampuan | Level |
|---|-----------|-------|
| 1 | Menganalisis risiko utama pada lapisan database: akses, privilege, integritas, ketersediaan, dan jejak audit | C4 |
| 2 | Menyusun query SQL untuk mendeteksi duplikasi, anomali nilai, transaksi di luar jam kerja, privilege berlebihan, dan inkonsistensi data | C3–C4 |
| 3 | Membedakan hasil query (exception) dari temuan audit melalui konfirmasi dan analisis akar masalah | C4 |
| 4 | Mengevaluasi kecukupan kontrol backup–recovery dan audit trail terhadap kebijakan organisasi | C5 |
| 5 | Merancang prosedur continuous monitoring sederhana berbasis aturan (rule-based) untuk kontrol data kritis | C6 |

---

## Peta Risiko Database

| Area | Risiko Utama | Contoh Kontrol | Contoh Bukti Audit |
|------|-------------|----------------|-------------------|
| Akses & privilege | Akses tidak sah, privilege berlebihan, akun yatim | Least privilege, RBAC, user access review berkala | Daftar user & role, notulen access review |
| Administrasi DBA | DBA mengubah data/log tanpa jejak | SoD, PAM, log ke server terpisah | Konfigurasi log, rekaman sesi privileged |
| Integritas data | Data duplikat, orphan record, nilai di luar domain | Constraint (PK, FK, CHECK), validasi input | Skema DDL, hasil query pengujian |
| Backup & recovery | Data hilang permanen, pemulihan melebihi toleransi | Kebijakan backup 3-2-1, uji restore berkala | Log backup, laporan uji restore |
| Audit trail | Perubahan tidak dapat ditelusuri | Database auditing, log immutable, review log | Sampel log, bukti review |
| Kualitas & tata kelola | Keputusan bisnis dari data buruk | Data owner/steward, data quality rules, kamus data | Kebijakan data governance, dashboard kualitas data |

---

## Materi Utama

### 1. Mengapa Database Menjadi Sasaran Audit

Hampir seluruh proses bisnis modern berakhir sebagai baris data di dalam database. Audit database menilai apakah data:

- ✅ **Lengkap** (completeness)
- ✅ **Akurat** (accuracy)
- ✅ **Valid** (validity)
- ✅ **Terbatas aksesnya** (restricted access)
- ✅ **Tersedia saat dibutuhkan** (availability)

---

### 2. Database Access dan Privilege

| Prinsip | Penjelasan |
|---------|-----------|
| **Least privilege** | Pengguna hanya memiliki hak minimum yang dibutuhkan pekerjaannya |
| **RBAC** | Hak diberikan ke role, bukan ke individu — mudah direview |
| **Akun generik/layanan** | Wajib memiliki pemilik yang jelas, kata sandi terkelola, tidak dipakai login interaktif |
| **Deprovisioning** | Akun pegawai keluar dinonaktifkan sesuai SLA (maks. 1×24 jam) |
| **User Access Review (UAR)** | Pemilik data meninjau daftar akses per triwulan |

**Prosedur Audit Akses Database:**

> 1. Minta daftar seluruh akun, role, dan tanggal pemberian dari sistem (bukan dari spreadsheet).
> 2. Rekonsiliasi dengan data SDM (pegawai aktif/keluar, jabatan).
> 3. Identifikasi akun tanpa pemilik, akun resign yang aktif, dan role yang tidak sesuai jabatan.
> 4. Uji apakah UAR benar-benar dilakukan: ambil bukti review dan cocokkan tindak lanjutnya.

---

### 3. Database Administrator (DBA) dan Segregation of Duties

DBA memiliki hak paling kuat. Kontrol yang diperlukan:

- **Pisahkan fungsi:** DBA tidak boleh menginput atau menyetujui transaksi bisnis; perubahan hak akses disetujui pemilik data.
- **PAM (Privileged Access Management):** Akun DBA dipinjam (check-out) saat dibutuhkan, sesi direkam, kata sandi dirotasi.
- **Log immutable:** Kirim log database ke server log terpisah/SIEM yang tidak dapat diubah DBA.
- **Review independen:** Aktivitas privileged direview berkala oleh tim keamanan informasi.

---

### 4. Data Integrity dan Referential Integrity

| Jenis Integritas | Mekanisme | Contoh Pelanggaran |
|-----------------|-----------|-------------------|
| Entity integrity | PRIMARY KEY (unik, tidak NULL) | Dua transaksi dengan nomor referensi sama |
| Referential integrity | FOREIGN KEY ke tabel induk | Transaksi dengan cust_id yang tidak ada di tabel pelanggan |
| Domain integrity | Tipe data, CHECK, NOT NULL, daftar nilai | Status 'sukses', 'Success', 'SUKSES' bercampur |
| Business rule | Trigger, validasi aplikasi | Transaksi ≥ Rp10 juta tanpa persetujuan |

---

### 5. Backup dan Recovery

**Dua ukuran utama (ditetapkan bisnis, bukan TI):**

| Ukuran | Definisi |
|--------|---------|
| **RPO** (Recovery Point Objective) | Berapa banyak data (dalam waktu) yang boleh hilang. RPO 1 jam = backup minimal tiap jam. |
| **RTO** (Recovery Time Objective) | Berapa lama layanan boleh tidak tersedia sampai pulih. |

**Aturan 3-2-1-1-0:**
- **3** salinan data
- **2** media berbeda
- **1** di lokasi terpisah (off-site)
- **1** salinan immutable/offline
- **0** error saat uji restore

> ⚠️ **Penting:** Log "backup sukses" hanya membuktikan proses berjalan, bukan bahwa data dapat dipulihkan. Uji restore berkala adalah bukti terkuat.

**Pertanyaan kunci auditor:**
> Kapan terakhir kali restore diuji? Berapa lama waktu yang dibutuhkan dibanding RTO? Siapa yang memantau backup yang gagal? Apakah salinan backup terlindungi dari akun administrator yang sama dengan sistem produksi?

---

### 6. Audit Trail

Audit trail adalah catatan kronologis: **siapa** melakukan **apa**, **kapan**, **dari mana**, dan terhadap **objek apa**.

**🚩 Tanda bahaya pada audit trail:**
- Celah urutan nomor log
- Aktivitas `DELETE` pada tabel log
- Aktivitas administratif dini hari
- Akun berprivilege tinggi yang tidak memiliki jejak pembuatan

---

### 7. Data Quality dan Data Governance

| Dimensi | Pertanyaan | Contoh Metrik |
|---------|-----------|---------------|
| Completeness | Apakah data wajib terisi? | % transaksi dengan jumlah NULL |
| Validity | Apakah sesuai format & domain? | % status di luar daftar nilai baku |
| Accuracy | Apakah sesuai kenyataan? | Selisih saldo sistem vs fisik |
| Consistency | Apakah sama antar-sistem/tabel? | Jumlah orphan record |
| Uniqueness | Apakah ada duplikasi? | Jumlah no_ref ganda |
| Timeliness | Apakah mutakhir dan wajar waktunya? | Transaksi bertanggal masa depan |

**Data governance** menetapkan: siapa **data owner** (memutuskan akses), siapa **data steward** (menjaga kualitas harian), siapa **data custodian** (TI/DBA yang menyimpan).

---

### 8. SQL sebagai Teknik Audit (CAAT)

> SQL memungkinkan auditor menguji **100% populasi** alih-alih sampel.  
> Auditor bekerja pada **salinan data (read-only extract)** yang diperoleh dengan prosedur terdokumentasi.

| Sasaran Audit | Teknik SQL | Pola Query |
|--------------|-----------|------------|
| Duplikat | `GROUP BY … HAVING COUNT(*) > 1`; self-join dengan selisih waktu | `SELECT no_ref, COUNT(*) FROM transaksi GROUP BY no_ref HAVING COUNT(*)>1` |
| Transaksi tidak normal | Statistik (rata-rata + 3σ), nilai ≤ 0, nilai tepat di bawah batas otorisasi | `WHERE jumlah BETWEEN 9000000 AND 9999999` |
| Privilege berlebihan | JOIN hak_akses–pengguna–karyawan, bandingkan role vs jabatan | `WHERE role='ADMIN' AND jabatan<>'…'` |
| Di luar jam kerja | Fungsi waktu (`strftime`/`DAYOFWEEK`/`TIME`) | `WHERE time(waktu_trx) NOT BETWEEN '08:00' AND '17:00'` |
| Data tidak konsisten | `LEFT JOIN … IS NULL`; `GROUP BY` domain nilai | `LEFT JOIN pelanggan c … WHERE c.cust_id IS NULL` |

> ⚠️ **Exception ≠ Temuan**  
> Hasil query adalah exception. Sebelum menjadi temuan, auditor harus mengonfirmasi ke auditee. Exception yang tidak dapat dijelaskan dengan bukti barulah menjadi temuan.

---

### 9. Continuous Monitoring dan Continuous Auditing

Langkah membangun continuous monitoring:

1. Pilih kontrol kritis (misalnya: transaksi ≥ batas tanpa approval, akun resign aktif)
2. Tetapkan aturan (rule) dan ambang batas yang disepakati pemilik proses
3. Otomatisasi query (scheduler/ETL/tool GRC) dan kirim exception ke penanggung jawab
4. Lacak tindak lanjut: setiap exception harus ditutup dengan penjelasan atau perbaikan
5. Evaluasi aturan secara berkala untuk mengurangi false positive

---

## SQL Audit Queries

### Setup Dataset

```bash
# SQLite
sqlite3 audit.db < P11_dataset_audit_database.sql

# MySQL/MariaDB
CREATE DATABASE audit_p11; USE audit_p11;
SOURCE P11_dataset_audit_database.sql;

# PostgreSQL
psql -d audit_p11 -f P11_dataset_audit_database.sql
```

### Query 1 — Profiling & Control Total

```sql
SELECT 
    COUNT(*)           AS total_record,
    SUM(jumlah)        AS total_nilai,
    MIN(waktu_trx)     AS tgl_awal,
    MAX(waktu_trx)     AS tgl_akhir,
    SUM(CASE WHEN jumlah IS NULL THEN 1 ELSE 0 END) AS null_jumlah
FROM transaksi;
```

### Query 2 — Transaksi Duplikat (no_ref sama)

```sql
SELECT no_ref, COUNT(*) AS jumlah_duplikat
FROM transaksi
GROUP BY no_ref
HAVING COUNT(*) > 1
ORDER BY jumlah_duplikat DESC;
```

### Query 3 — Duplikat Konten dalam ≤5 Menit (no_ref berbeda)

```sql
SELECT a.trx_id, b.trx_id AS trx_duplikat,
       a.no_ref, a.cust_id, a.jumlah, a.waktu_trx, b.waktu_trx AS waktu_b
FROM transaksi a
JOIN transaksi b 
  ON a.cust_id = b.cust_id 
 AND a.jumlah = b.jumlah 
 AND a.trx_id < b.trx_id
 AND ABS(strftime('%s', a.waktu_trx) - strftime('%s', b.waktu_trx)) <= 300;
```

### Query 4 — Transaksi Tidak Normal (nilai ≤ 0 atau outlier)

```sql
-- Nilai negatif / nol
SELECT * FROM transaksi WHERE jumlah <= 0;

-- Indikasi pemecahan transaksi (di bawah batas approval Rp10 juta)
SELECT * FROM transaksi 
WHERE jumlah BETWEEN 9000000 AND 9999999
ORDER BY waktu_trx;
```

### Query 5 — Pelanggaran Approval & SoD

```sql
-- Transaksi ≥ 10 juta tanpa approval
SELECT * FROM transaksi
WHERE jumlah >= 10000000
  AND (user_approve IS NULL OR user_approve = '');

-- Penginput = penyetuju (SoD violation)
SELECT trx_id, jumlah, user_input, user_approve
FROM transaksi
WHERE user_input = user_approve;
```

### Query 6 — Privilege Berlebihan & Akun Resign Masih Aktif

```sql
-- Akun dengan role ADMIN yang bukan DBA/IT
SELECT p.username, p.status_akun, h.role, k.jabatan
FROM hak_akses h
JOIN pengguna p ON p.user_id = h.user_id
LEFT JOIN karyawan k ON k.emp_id = p.emp_id
WHERE h.role = 'ADMIN'
  AND (k.jabatan IS NULL OR k.jabatan NOT IN ('DBA', 'IT Manager'));

-- Akun resign yang masih aktif
SELECT p.username, p.status_akun, k.nama, k.tgl_keluar
FROM pengguna p
JOIN karyawan k ON k.emp_id = p.emp_id
WHERE k.status = 'Resign'
  AND p.status_akun = 'Aktif';
```

### Query 7 — Transaksi di Luar Jam Kerja

```sql
-- SQLite: Senin–Jumat 08:00–17:00
SELECT t.trx_id, t.waktu_trx, p.username, t.jumlah
FROM transaksi t
JOIN pengguna p ON p.user_id = t.user_input
WHERE (
    strftime('%w', t.waktu_trx) IN ('0', '6')  -- Sabtu/Minggu
    OR time(t.waktu_trx) NOT BETWEEN '08:00' AND '17:00'
)
ORDER BY t.waktu_trx;
```

### Query 8 — Transaksi oleh Akun Pegawai yang Sudah Keluar

```sql
SELECT t.trx_id, t.waktu_trx, p.username, k.tgl_keluar
FROM transaksi t
JOIN pengguna p ON p.user_id = t.user_input
JOIN karyawan k ON k.emp_id = p.emp_id
WHERE k.status = 'Resign'
  AND DATE(t.waktu_trx) > k.tgl_keluar;
```

### Query 9 — Orphan Record & Inkonsistensi Data

```sql
-- Orphan: transaksi dengan cust_id tidak ada di tabel pelanggan
SELECT t.trx_id, t.cust_id, t.jumlah
FROM transaksi t
LEFT JOIN pelanggan c ON c.cust_id = t.cust_id
WHERE c.cust_id IS NULL;

-- Status tidak baku
SELECT status, COUNT(*) AS jumlah
FROM transaksi
GROUP BY status
ORDER BY jumlah DESC;

-- Transaksi bertanggal masa depan
SELECT * FROM transaksi
WHERE DATE(waktu_trx) > DATE('now');
```

### Query 10 — Analisis Audit Log

```sql
-- Aktivitas sensitif (penghapusan, perubahan privilege)
SELECT * FROM audit_log
WHERE aksi IN ('DELETE', 'DROP', 'TRUNCATE', 'GRANT', 'REVOKE')
ORDER BY waktu;

-- Celah kontinuitas log (gap log_id)
SELECT a.log_id + 1 AS missing_log_id
FROM audit_log a
WHERE NOT EXISTS (
    SELECT 1 FROM audit_log b WHERE b.log_id = a.log_id + 1
)
AND a.log_id < (SELECT MAX(log_id) FROM audit_log);
```

---

## Studi Kasus: PT Sentosa Niaga Nusantara

**Profil:** Distributor ritel, 30 pegawai, aplikasi penjualan berbasis database relasional.

**Kebijakan perusahaan:**
1. Jam kerja: Senin–Jumat 08.00–17.00
2. Transaksi ≥ Rp10.000.000 wajib disetujui `FINANCE_APPROVER`
3. Penginput tidak boleh menyetujui transaksinya sendiri
4. Akun pegawai keluar dinonaktifkan maksimal 1×24 jam

### Struktur Dataset

| Tabel | Kolom Utama | Keterangan |
|-------|------------|------------|
| `karyawan` (30) | emp_id, nama, departemen, jabatan, status, tgl_keluar | Status: 'Aktif' atau 'Resign' |
| `pengguna` (32) | user_id, username, emp_id, status_akun, last_login | emp_id kosong = akun tanpa pemilik |
| `hak_akses` (36) | user_id, role, tgl_diberikan, diberikan_oleh | Role: KASIR, SUPERVISOR, FINANCE_STAFF, FINANCE_APPROVER, VIEWER, IT_SUPPORT, DBA, ADMIN |
| `pelanggan` (60) | cust_id, nama_pelanggan, kota | Master pelanggan |
| `transaksi` (452) | trx_id, no_ref, waktu_trx, cust_id, jumlah, user_input, user_approve, status | Sep–Okt 2026; status baku: SUKSES, PENDING, BATAL |
| `audit_log` (34) | log_id, waktu, user_id, aksi, objek, keterangan | Jejak aktivitas administratif dan backup |

### Tugas Kelompok

1. **Profiling:** Jumlah record, total nilai, rentang tanggal, jumlah NULL. Catat sebagai control total.
2. **Duplikat:** Nomor referensi sama; isi sama dengan referensi berbeda dalam ≤5 menit.
3. **Transaksi tidak normal:** Outlier, nilai ≤ 0, pemecahan transaksi, pelanggaran approval/SoD.
4. **Privilege berlebihan:** Akun tanpa pemilik, akun resign masih aktif, privilege tidak sesuai jabatan.
5. **Di luar jam kerja:** Identifikasi transaksi dan pelakunya.
6. **Data tidak konsisten:** Orphan record, status tidak baku, NULL, tanggal masa depan, transaksi oleh akun nonaktif.
7. **Audit trail:** Aktivitas sensitif, penghapusan log, kontinuitas backup.
8. **Prioritas:** Pilih 3 exception paling berisiko + rencana konfirmasi ke auditee.

### Lembar Kerja Mahasiswa (LKM)

| No | Sasaran Audit | Query (ringkas) | Jml Exception | Interpretasi & Risiko | Rencana Konfirmasi |
|----|--------------|----------------|---------------|----------------------|-------------------|
| 1 | Profiling & control total | | | | |
| 2 | Duplikat | | | | |
| 3 | Transaksi tidak normal | | | | |
| 4 | Privilege berlebihan & akun resign | | | | |
| 5 | Di luar jam kerja | | | | |
| 6 | Data tidak konsisten | | | | |
| 7 | Audit trail & backup | | | | |

---

## Latihan Soal HOTS

**1. [C4]** Hasil query menunjukkan 6 transaksi di luar jam kerja. Analisislah mengapa transaksi oleh akun `admin_test` pada dini hari **lebih berisiko** dibandingkan transaksi kasir pada pukul 19.42 hari Kamis. Kriteria penilaian risiko apa yang Anda gunakan?

**2. [C4]** Bedakan pengujian **desain kontrol** dan **pengujian efektivitas operasional** untuk kontrol referential integrity. Berikan contoh prosedur dan bukti untuk masing-masing.

**3. [C5]** Manajemen TI menyatakan: *"Backup kami andal karena log menunjukkan 25 dari 27 hari sukses."* Evaluasilah pernyataan tersebut dan tentukan bukti tambahan apa yang diperlukan auditor untuk menyimpulkan backup andal.

**4. [C5]** Kelompok A menyimpulkan: *"Ditemukan 6 pelanggaran jam kerja."* Kelompok B menyimpulkan: *"Ditemukan 6 exception jam kerja; 4 berisiko tinggi karena dilakukan akun generik/ber-ADMIN, perlu konfirmasi lembur."* Kelompok mana yang lebih tepat? Mengapa?

**5. [C6]** Rancanglah **tiga aturan continuous monitoring** untuk database penjualan PT Sentosa Niaga Nusantara. Untuk setiap aturan tuliskan: kontrol yang dipantau, logika/query, frekuensi, penerima notifikasi, dan kriteria eskalasi.

---

## Rangkuman

| # | Poin Kunci |
|---|-----------|
| 1 | Database adalah titik konsentrasi nilai dan risiko; audit menguji asersi completeness, accuracy, validity, restricted access, dan availability. |
| 2 | Kontrol akses berfokus pada least privilege, RBAC, deprovisioning, akun generik, dan user access review. |
| 3 | DBA perlu diawasi melalui SoD, PAM, dan log yang tidak dapat diubah DBA. |
| 4 | Integritas data diuji dari sisi desain (constraint) dan operasional (data aktual). |
| 5 | Backup dinilai dari kemampuan restore terhadap RPO/RTO, bukan dari log sukses. |
| 6 | SQL memungkinkan pengujian 100% populasi; hasilnya exception yang wajib dikonfirmasi sebelum menjadi temuan. |
| 7 | Query yang teruji dapat diotomatisasi menjadi continuous monitoring/auditing. |

---

## Referensi

1. ISACA. (2019). *COBIT 2019 Framework: Governance and Management Objectives.* Schaumburg, IL: ISACA. (APO14, DSS04, DSS05, DSS06)
2. ISACA. (2020). *ITAF: A Professional Practices Framework for IS Audit/Assurance* (4th ed.). Schaumburg, IL: ISACA.
3. DAMA International. (2017). *DAMA-DMBOK: Data Management Body of Knowledge* (2nd ed.). Technics Publications.
4. Otero, A. R. (2018). *Information Technology Control and Audit* (5th ed.). CRC Press.
5. Hall, J. A. (2016). *Information Technology Auditing* (4th ed.). Cengage Learning.
6. ISO/IEC 27002:2022 — Information security controls (kontrol 5.15, 8.2, 8.13, 8.15).
7. Undang-Undang RI No. 27 Tahun 2022 tentang Pelindungan Data Pribadi.

---

*Dibuat untuk keperluan akademik — Audit Teknologi Informasi SIF25704T*
