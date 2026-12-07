# LAPORAN TUGAS PMB DEVSECOPS LAB
## Centralized Logging Portal PMB dengan Fluent Bit dan PostgreSQL

**Nama**: Mohammad Affan Hendi Firmansyah  
**NIM**: 3126640049  
**Kelas**: 1 IT-B S.Tr.Lj  
**Tanggal pelaksanaan**: 29 Oktober 2026  

---

## 1. Tujuan Praktikum

Tugas ini memakai aplikasi laboratorium **Portal Pendaftaran Mahasiswa Baru (PMB)** untuk menguji centralized logging pada skenario insiden: pendaftaran berhenti pada status `PROCESSING` padahal semua container masih `Up`. Penyebabnya harus dibuktikan dari log terpusat, bukan dari status container. Tujuan praktikum:

1. Membedakan database transaksi dan backend centralized logging.
2. Menghasilkan structured log tanpa membocorkan data pribadi atau credential.
3. Mengorelasikan event lintas service dengan `request_id`.
4. Merekonstruksi kronologi insiden dengan SQL.
5. Menguji retry, timeout, buffering, dan recovery pada pipeline log.
6. Mengumpulkan evidence yang dapat diverifikasi tanpa menyertakan secret.

---

## 2. Dasar Teori Singkat

| Konsep | Penjelasan |
|---|---|
| Centralized logging | Log container yang bersifat ephemeral dikumpulkan ke satu tempat sehingga tetap ada setelah container dihapus. |
| Fluent Bit | Collector ringan yang menerima log lewat input `forward`, membuffer, dan meneruskan ke output `pgsql`. |
| Structured log (JSON) | Setiap event memuat `timestamp`, `service`, `severity`, `event`, dan `request_id` sehingga bisa dicari dengan SQL. |
| `request_id` | Pengait korelasi antara log API, auth, dan worker untuk satu transaksi. |
| Redaksi | Nama, email, password, cookie, dan token tidak ditulis ke log; hanya `user_ref` yang tidak langsung mengungkap identitas. |
| Delivery at-least-once | Retry menjamin data tidak hilang selama batas retry belum habis, tetapi dapat menimbulkan duplikasi. |

Database transaksi (`app-db`) menyimpan status pendaftaran yang menjadi sumber kebenaran bisnis, sedangkan database log (`log-db`) menyimpan jejak event dari semua service. Pemisahan ini penting: kegagalan pada pipeline log tidak boleh menghentikan transaksi, dan data log tidak boleh dipakai untuk mengubah status bisnis.

---

## 3. Alat dan Lingkungan

| Komponen | Spesifikasi |
|---|---|
| **Host OS** | Windows 11 dengan WSL2 (Ubuntu 26.04 LTS) dan Docker Compose |
| **Versi Lab** | PMB DevSecOps Lab `1.0.0` (folder `pmb-devsecops-lab`) |
| **Service Aplikasi** | `registration-api`, `auth-service`, `verification-worker` (build dari `python:3.12-slim`) |
| **Database Transaksi** | `app-db` (`postgres:16-alpine`) |
| **Log Collector** | `fluent-bit` (`fluent/fluent-bit:4.2.8`) dengan buffer volume `fluent-bit-buffer` |
| **Database Log** | `log-db` (`postgres:16-alpine`), tabel `logs.fluentbit` (JSONB) |
| **Jaringan** | `app-net` (aplikasi) dan `logging-net` (pipeline log) |
| **Port Host** | `8081` (portal PMB), `24226` (Fluent Bit forward), `2025` (Fluent Bit HTTP) |
| **Data** | Seluruh akun dan data pendaftaran bersifat sintetis |

### 3.1 Arsitektur

```text
[Browser] --> [Registration API :8081] --> [Auth Service (internal)]
                      |
                      +--> [App DB] <-- [Verification Worker]

[Auth Service] ..stdout..> [Fluent Bit] --> [Log DB (JSONB)]
[Registration API] ..stdout..> [Fluent Bit]
[Verification Worker] ..stdout..> [Fluent Bit]
```

---

## 4. Langkah Praktikum dan Troubleshooting

### 4.1 Persiapan dan Validasi

```bash
cd pmb-devsecops-lab
./scripts/setup.sh
./scripts/validate.sh
docker compose up -d --build
docker compose ps
```

`setup.sh` membuat `.env` dengan credential acak. `.env` tidak dimasukkan ke laporan.

### 4.2 Tahap A: Baseline (Alur Normal)

Portal dibuka di `http://127.0.0.1:8081` dan login memakai akun sintetis laboratorium.

![Halaman login](../asset/Screenshot%202026-10-29%20080115.png)
*Gambar 4.1: Halaman login Portal PMB dengan akun sintetis laboratorium.*

Pendaftaran dikirim lewat formulir, kemudian skenario normal dijalankan otomatis:

```bash
./scripts/demo-normal.sh
```

![Formulir pendaftaran](../asset/Screenshot%202026-10-29%20080343.png)
*Gambar 4.2: Formulir pendaftaran mahasiswa baru pada portal.*

![demo-normal.sh menghasilkan VERIFIED](../asset/Screenshot%202026-10-29%20080301.png)
*Gambar 4.3: `demo-normal.sh` menghasilkan status `VERIFIED` dengan `attempt = 1`.*

Hasil: `[PASS] Demo normal selesai. Status yang diharapkan: VERIFIED.` dengan `attempt = 1`, tanpa `failure_code`, dan request ID `REQ-49b52838b29c488f8ded4ebae695d1bd`.

Kronologi event untuk satu transaksi normal (query ke `logs.fluentbit`):

![Kronologi normal](../asset/Screenshot%202026-10-29%20081234.png)
*Gambar 4.4: Kronologi event transaksi normal berdasarkan `request_id`.*

| Waktu | Service | Event | Severity |
|---|---|---|---|
| 00:59:21 | registration-api | `registration_submitted` | INFO |
| 00:59:21 | registration-api | `http_request` | INFO |
| 00:59:22 | verification-worker | `verification_started` | INFO |
| 00:59:23 | verification-worker | `verification_completed` (attempt 1) | INFO |

Baseline: penyelesaian verifikasi dalam sekitar 2 detik sejak pendaftaran diterima.

### 4.3 Tahap B: Injeksi Kegagalan (`timeout`)

```bash
./scripts/set-incident.sh timeout
```

![Mode insiden diubah ke timeout, lalu kembali ke none](../asset/Screenshot%202026-10-29%20080808.png)
*Gambar 4.5: Mode insiden diubah ke `timeout`, lalu dikembalikan ke `none`.*

Pendaftaran baru dikirim saat mode `timeout`. Halaman status menampilkan mode `timeout` dan transaksi yang awalnya `SUBMITTED`:

![Mode timeout di halaman status](../asset/Screenshot%202026-10-29%20080450.png)
*Gambar 4.6: Halaman status menampilkan mode `timeout` dan transaksi berstatus `SUBMITTED`.*

Hasil akhir pada database transaksi:

![Daftar status transaksi](../asset/Screenshot%202026-10-29%20080832.png)
*Gambar 4.7: Daftar status transaksi setelah injeksi kegagalan.*

![Query status transaksi di app-db](../asset/Screenshot%202026-10-29%20080910.png)
*Gambar 4.8: Query `app-db`: tiga transaksi `FAILED` dengan `attempt = 3` dan `VERIFY-TIMEOUT`, empat transaksi lain `VERIFIED`.*

Tiga transaksi saat mode timeout berakhir `FAILED` dengan `attempt = 3` dan `failure_code = VERIFY-TIMEOUT` (`79328133`, `1b676d3e`, `1ace6c00`). Transaksi lain yang dibuat saat mode `none` tetap `VERIFIED`.

### 4.4 Rekonstruksi Kronologi Insiden dengan SQL

Query analisis ada di `queries/incident-analysis.sql`. Distribusi event per tag dari `reports/incident-analysis.txt`:

| Tag | Total event |
|---|---:|
| `pmb.pmb-lab-registration-api-1` | 135 |
| `pmb.pmb-lab-auth-service-1` | 64 |
| `pmb.pmb-lab-verification-worker-1` | 10 |
| `pmb.pmb-lab-registration-api-run-24d7db7fd435` | 8 |

Urutan event insiden yang diharapkan: `verification_started` → `verification_retry` ×3 → `dependency_timeout`. Service pertama yang menghasilkan `WARN`/`ERROR` adalah **`verification-worker`**, bukan `auth-service` atau `registration-api`. Ketiga service `healthy` dan container `Up` selama insiden, sehingga status container saja tidak cukup untuk mendeteksi kegagalan fungsi bisnis.

Transaksi `FAILED` tidak otomatis berubah menjadi `VERIFIED` setelah mode dikembalikan ke `none`, karena worker sudah mencapai batas retry dan menyimpan status akhir. Pemulihan membutuhkan pengiriman ulang terkontrol atau dead-letter queue.

### 4.5 Verifikasi Sistem, Secret, dan Unit Test

```bash
./scripts/verify.sh
docker compose run --rm --no-deps registration-api python -m unittest discover -s tests -v
```

![verify.sh: service sehat dan pemeriksaan secret bersih](../asset/Screenshot%202026-10-29%20081317.png)
*Gambar 4.9: `verify.sh` melaporkan service sehat dan pemeriksaan secret bersih.*

![Unit test redaksi dan validasi request_id](../asset/Screenshot%202026-10-29%20081342.png)
*Gambar 4.10: Tiga unit test redaksi dan validasi `request_id` lulus.*

`verify.sh` melaporkan service sehat, 7 pendaftaran, 803 record log, dan `pemeriksaan secret bersih`. Tiga unit test lulus: `invalid_request_id_is_replaced`, `sensitive_fields_are_redacted`, dan `valid_request_id_is_preserved`.

### 4.6 Tahap D: Resilience Logging

```bash
docker compose exec -T log-db psql -U log_admin -d logdb -c "SELECT count(*) FROM logs.fluentbit;"
docker compose stop log-db
# kirim transaksi baru saat log-db mati
docker compose logs fluent-bit
docker compose start log-db
docker compose exec -T log-db psql -U log_admin -d logdb -c "SELECT count(*) FROM logs.fluentbit;"
```

![count sebelum](../asset/Screenshot%202026-10-29%20082621.png)
*Gambar 4.11: Jumlah record `logs.fluentbit` sebelum insiden: 1264.*

![stop log-db](../asset/Screenshot%202026-10-29%20082745.png)
*Gambar 4.12: `log-db` dihentikan dengan `docker compose stop log-db`.*

![curl register](../asset/Screenshot%202026-10-29%20083102.png)
*Gambar 4.13: Transaksi baru dikirim lewat `curl` saat `log-db` mati.*

![log fluent-bit](../asset/Screenshot%202026-10-29%20083448.png)
*Gambar 4.14: Log Fluent Bit mencatat retry, galat resolusi host `log-db`, dan chunk yang tidak dapat dikirim ulang.*

![start log-db](../asset/Screenshot%202026-10-29%20083617.png)
*Gambar 4.15: `log-db` dinyalakan kembali dan berstatus `healthy`.*

![count sesudah](../asset/Screenshot%202026-10-29%20083753.png)
*Gambar 4.16: Jumlah record sesudah pemulihan: 1526.*

Log Fluent Bit saat `log-db` mati memperlihatkan pola berikut:

- `[warn] [engine] failed to flush chunk ..., retry in 9 seconds`
- `[error] [output:pgsql:pgsql.0] could not translate host name "log-db" to address: Name or service not known`
- `[error] [engine] chunk '1-1793237396.915677471.flb' cannot be retried: task_id=5, input=forward.0 > output=pgsql.0`

Jumlah record naik dari 1264 menjadi 1526 setelah `log-db` pulih, sehingga backlog yang masih tersimpan di buffer berhasil terkirim. Namun baris terakhir di atas (`cannot be retried`) berarti ada chunk yang melewati batas retry dan tidak dikirim ulang. Pertambahan jumlah record bukan bukti bahwa semua log terkirim, dan juga tidak membuktikan exactly-once delivery.

### 4.7 Evidence Konfigurasi

`./scripts/collect-evidence.sh` menghasilkan berkas pada `reports/`:

| Berkas | Isi |
|---|---|
| `compose-ps.txt` | Status container saat evidence dikumpulkan |
| `fluent-bit-metrics.json` | 217 record diterima dan diproses `pgsql.0`, `errors = 0`, `retries = 0`, `dropped_records = 0` (diambil sebelum Tahap D) |
| `registration-status.txt` | Status transaksi (`VERIFIED`, `FAILED`/`VERIFY-TIMEOUT`) |
| `incident-analysis.txt` | Hasil query kronologi |
| `config-sha256.txt` | SHA-256 untuk `compose.yaml`, source aplikasi, konfigurasi Fluent Bit, skrip init, dan query |

### 4.8 Troubleshooting dan Diagnostik

| Gejala | Diagnosis | Tindakan |
|---|---|---|
| Pendaftaran berhenti `SUBMITTED`/`FAILED` padahal semua container `Up` | Status container tidak mewakili fungsi bisnis. Log terpusat menunjukkan `verification-worker` melakukan 3 retry lalu `dependency_timeout`. | Gunakan query kronologi per `request_id` dan cari `WARN`/`ERROR` pertama. |
| Log baru tidak masuk ke `log-db` | `log-db` dihentikan sehingga Fluent Bit gagal flush (`could not translate host name "log-db"`) dan melakukan retry. | Jalankan `docker compose start log-db`, lalu bandingkan `count(*)` sebelum dan sesudah. |
| Chunk tidak dapat dikirim ulang | Retry mencapai batas sehingga chunk dibuang (`cannot be retried`). | Atur `Retry_Limit`, perbesar buffer disk, dan tambahkan alert pada retry. |
| Port Fluent Bit terbuka di semua interface | `compose-ps.txt` menunjukkan `0.0.0.0:24226->24224` dan `0.0.0.0:2025->2020`, berbeda dari dokumentasi (`127.0.0.1`). | Ikat ke `127.0.0.1:...` pada `compose.yaml`. |

---

## 5. Hasil Pengujian

### 5.1 Ringkasan Target

| No. | Target | Status |
|---:|---|---|
| 1 | Seluruh service berjalan dan `healthy` | **PASS** |
| 2 | Alur normal: `login_success` → `registration_submitted` → `verification_started` → `verification_completed`, status `VERIFIED` | **PASS** |
| 3 | Injeksi kegagalan `timeout`: 3 percobaan, status `FAILED` / `VERIFY-TIMEOUT` | **PASS** |
| 4 | Kronologi insiden direkonstruksi dengan SQL berdasarkan `request_id` | **PASS** |
| 5 | Pemeriksaan secret dan unit test redaksi | **PASS** |
| 6 | Resilience: `log-db` dihentikan, lalu dinyalakan kembali | **PASS dengan catatan** (ada chunk yang gagal dikirim ulang, lihat Langkah 4.6) |
| 7 | Recovery: transaksi baru `VERIFIED` setelah mode dikembalikan ke `none` | **Belum terdokumentasi** pada screenshot |

### 5.2 Verifikasi dan Skenario Pengujian

| No. | Kontrol | Evidence | Hasil |
|---:|---|---|:---:|
| 1 | Service sehat | `docker compose ps`, `verify.sh` | PASS |
| 2 | Alur normal berakhir `VERIFIED` | `demo-normal.sh`, kronologi 4 event | PASS |
| 3 | Mode `timeout` menyebabkan `FAILED` | Tabel status, `attempt = 3`, `VERIFY-TIMEOUT` | PASS |
| 4 | Korelasi lintas service dengan `request_id` | Query kronologi | PASS |
| 5 | Redaksi data sensitif | 3 unit test, `verify.sh` secret bersih | PASS |
| 6 | Buffering saat `log-db` mati | Log Fluent Bit, count 1264 → 1526 | PASS (dengan catatan) |
| 7 | Tidak ada log yang hilang | Ditemukan pesan `cannot be retried` | Tidak terbukti |
| 8 | Recovery transaksi baru `VERIFIED` setelah mode `none` | Tidak ada screenshot | Belum terdokumentasi |
| 9 | Checksum konfigurasi | `config-sha256.txt` | PASS |

---

## 6. Threat Statement

- **Aset yang Dilindungi**: Data pendaftaran calon mahasiswa di `app-db`, record log terpusat di `logs.fluentbit`, credential pada `.env`, serta integritas kronologi insiden yang dipakai sebagai evidence.
- **Aktor Ancaman**: Pihak di jaringan yang dapat menjangkau port Fluent Bit atau portal, pengguna yang mengirim `request_id` atau input berbahaya lewat portal, serta pembaca log yang tidak berwenang atas data pribadi.
- **Jalur Serangan**:
  1. *Log injection*: input `forward` Fluent Bit tanpa autentikasi yang terbuka di `0.0.0.0` dipakai untuk menyuntikkan event palsu.
  2. *Pemalsuan korelasi*: `request_id` dari client tanpa validasi mengacaukan rekonstruksi kronologi.
  3. *Kebocoran data pribadi*: nama, email, password, atau token tercetak ke log dan tersimpan lama di JSONB.
  4. *Kehilangan evidence*: chunk log dibuang setelah batas retry habis ketika `log-db` tidak tersedia.
- **Dampak**: Investigasi insiden menghasilkan kesimpulan salah, data pribadi calon mahasiswa bocor melalui log, dan jejak audit tidak lengkap saat dibutuhkan.

---

## 7. Analisis

### 7.1 Analisis Risiko Keamanan dan Operasional

- **At-least-once dan kehilangan log:** retry dapat menimbulkan duplikasi, sedangkan chunk yang melewati batas retry hilang. Pada screenshot terlihat keduanya mungkin terjadi, sehingga hasil Tahap D tidak boleh disebut exactly-once.
- **Port forward Fluent Bit terbuka:** layanan `forward` yang tidak terautentikasi pada `0.0.0.0` memungkinkan pihak lain di jaringan menyuntikkan log palsu.
- **Data pribadi di log:** nama, email, password, cookie, dan token tidak boleh masuk log; kontrol ini divalidasi oleh unit test redaksi dan pemeriksaan secret.
- **`request_id` dari client:** harus divalidasi (ada unit test `invalid_request_id_is_replaced`) agar tidak dipakai untuk log injection atau pemalsuan korelasi.
- **Retensi dan ukuran tabel:** `logs.fluentbit` tumbuh tanpa batas dan memuat noise seperti `GET /healthz`.
- **PostgreSQL sebagai backend log:** memadai untuk lab, tetapi volume besar memerlukan penyimpanan yang dioptimalkan untuk log.

### 7.2 Keterbatasan Pengujian

- Recovery (transaksi baru `VERIFIED` setelah mode `none`) tidak terlihat pada screenshot yang tersedia.
- `fluent-bit-metrics.json` diambil sebelum Tahap D, sehingga tidak merekam retry dan chunk yang dibuang pada Tahap D.
- Seluruh pengujian dilakukan pada satu laptop dengan data sintetis.

### 7.3 Jawaban Evaluasi (Pertanyaan Analitis)

1. **Mengapa status container `Up` tidak membuktikan fungsi bisnis sehat?** Proses yang hidup dapat tetap gagal pada dependency atau logika bisnis. Pada insiden ini semua service `healthy`, tetapi transaksi berakhir `FAILED`.
2. **Mengapa nama dan email tidak dimasukkan ke structured log?** Log disimpan lama dan dibaca banyak pihak; data pribadi di log memperluas dampak kebocoran. Log memakai `request_id` dan `user_ref`.
3. **Apa risiko `request_id` dari client tanpa validasi?** Penyerang dapat memalsukan atau menyuntikkan nilai untuk mengacaukan korelasi atau memasukkan karakter berbahaya ke log. Aplikasi mengganti nilai tidak valid (unit test lulus).
4. **Apa yang terjadi bila buffer penuh atau retry habis?** Chunk dibuang. Pesan `cannot be retried` pada log Fluent Bit adalah contohnya.
5. **Mengapa Tahap D belum membuktikan exactly-once?** Jumlah record bertambah, tetapi tidak ada mekanisme deduplikasi dan sebagian chunk gagal dikirim ulang, sehingga duplikasi maupun kehilangan masih mungkin.
6. **Bagaimana mendeteksi duplikasi?** Tambahkan `event_id` unik dan cek `GROUP BY event_id HAVING count(*) > 1`.

---

## 8. Tindak Lanjut

Rekomendasi untuk lingkungan *production-like*:

1. Aktifkan buffer filesystem persisten dengan batas ukuran dan alert saat penggunaan tinggi.
2. Tambahkan `event_id` (UUID) pada setiap log untuk mendeteksi dan menghapus duplikasi setelah retry.
3. Ikat port Fluent Bit ke loopback atau network internal, dan gunakan TLS serta autentikasi untuk jalur ke `log-db`.
4. Terapkan retensi (misalnya hapus atau arsipkan data lebih dari 30 hari) dan role database dengan hak minimum untuk penulis log.
5. Pantau metrik Fluent Bit (retry, error, dropped) dan kapasitas PostgreSQL; ambil metrik setelah Tahap D, bukan hanya sebelumnya.
6. Gunakan retry terkontrol atau dead-letter queue untuk transaksi `FAILED`.
7. Simpan checksum konfigurasi dan versi image sebagai evidence yang dapat ditelusuri.
8. Dokumentasikan skenario recovery (transaksi baru `VERIFIED` setelah mode `none`) yang belum terekam.

---

## 9. Kesimpulan

Centralized logging dengan Fluent Bit dan PostgreSQL berhasil membuktikan penyebab insiden Portal PMB. Saat mode `timeout` aktif, semua container tetap `Up` dan `healthy`, tetapi tiga transaksi berakhir `FAILED` dengan `attempt = 3` dan `VERIFY-TIMEOUT`. Kronologi berbasis `request_id` menunjukkan `verification-worker` sebagai service pertama yang menghasilkan `WARN`/`ERROR` (tiga kali `verification_retry` lalu `dependency_timeout`). Hal ini menegaskan bahwa status container tidak cukup untuk menilai kesehatan fungsi bisnis.

Kontrol keamanan log terbukti bekerja: unit test redaksi dan validasi `request_id` lulus, dan pemeriksaan secret bersih. Uji resilience menunjukkan buffer Fluent Bit mengirim ulang backlog setelah `log-db` pulih (1264 → 1526 record), tetapi pesan `cannot be retried` membuktikan sebagian chunk tetap hilang. Karena itu pipeline ini bersifat at-least-once dengan risiko kehilangan data saat batas retry habis, dan perlu diperkuat dengan buffer persisten, `event_id`, serta pembatasan port sebelum dipakai di lingkungan production-like.

---

## 10. Referensi

1. Ferry Astika Saputra, "Bab 6 — Centralized Logging dengan Fluent Bit dan PostgreSQL," repository DevSecOps PENS, `bab-06.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-06.md
2. [Fluent Bit Documentation](https://docs.fluentbit.io/manual).
3. [Docker — Fluentd logging driver](https://docs.docker.com/engine/logging/drivers/fluentd/).
4. [PostgreSQL — JSON types](https://www.postgresql.org/docs/current/datatype-json.html).
5. [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html).
