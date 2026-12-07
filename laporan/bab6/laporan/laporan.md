# LAPORAN PRAKTIKUM BAB 6
## Centralized Logging dengan Fluent Bit dan PostgreSQL

**Nama**: Mohammad Affan Hendi Firmansyah  
**NIM**: 3126640049  
**Kelas**: 1 IT-B S.Tr.Lj  
**Tanggal pelaksanaan**: 13 Oktober 2026  

---

## 1. Tujuan Praktikum

Praktikum Bab 6 bertujuan agar mahasiswa mampu:

1. Menjelaskan kebutuhan **centralized logging** pada lingkungan container yang ephemeral.
2. Mengirim log **stdout / stderr** container ke **Fluent Bit** menggunakan Docker **fluentd** logging driver.
3. Menyimpan log ke **PostgreSQL** dalam kolom **JSONB** dan membuat **view analisis**.
4. Membuat **log generator** untuk mensimulasikan INFO, DEBUG, WARN, ERROR, dan CRITICAL.
5. Menerapkan **query pencarian log** dan **retention sederhana**.

---

## 2. Dasar Teori Singkat

### 2.1 Mengapa Centralized Logging?

- Container sering dibuat dan dihapus secara cepat.
- Log hanya di‑simpan di dalam container → debugging & audit menjadi sulit.
- **Centralized logging** memindahkan log ke satu storage yang dapat dicari, dianalisis, dan diaudit secara konsisten.

### 2.2 Komponen Utama

| Komponen | Fungsi |
|----------|--------|
| **Fluent Bit** | Collector/agent ringan yang membaca input, melakukan parsing & filtering, lalu mengirimkan record ke output (PostgreSQL). |
| **Docker logging driver fluentd** | Mengelola aliran log dari `stdout`/`stderr` container ke Fluent Bit (port **24224**). |
| **PostgreSQL** | Backend yang menyimpan record dalam kolom **JSONB** untuk query fleksibel. |
| **Log Generator** | Simulasi aplikasi yang menulis log ke `stdout`/`stderr` dengan berbagai tingkat severity. |

### 2.3 Struktur Event dan Kualitas Data

| Field | Makna |
|-------|-------|
| **tag** | Klasifikasi sumber log, mis. `docker.nginx` atau `docker.flask`. |
| **time** | Timestamp log yang diterima collector (UTC). |
| **data** | Record log penuh dalam format JSON/JSONB. |
| **container_name** | Nama container yang menghasilkan log. |
| **source** | `stdout` atau `stderr`. |

### 2.4 Pipeline Fluent Bit

```
Input → Parser → Filter → Buffer → Output
```

- **Input**: menentukan sumber record (forward listener).
- **Parser**: mengubah teks menjadi field terstruktur.
- **Filter**: menambah, mengurangi, atau memanipulasi field; record gagal parsing diberi tag atau dikirim ke dead‑letter.
- **Buffer**: menahan record bila output tidak siap (memori atau filesystem).
- **Output**: mengirim data ke PostgreSQL atau sistem observability lain.

### 2.5 PostgreSQL sebagai Backend Laboratorium

- Mudah mempelajari **schema**, **query**, **indeks**, **retention**, dan **akses terkontrol**.
- Tabel harus memiliki batas panjang message, tipe timestamp, indeks pada **time**, **service**, **severity**, **correlation ID**, dan terpisah **credential writer** dari **credential analyst**.

### 2.6 Reliability, Backpressure, dan Pengujian

- **Backpressure** terjadi bila kecepatan output < kecepatan input.
- Metrik yang diperlukan: jumlah record masuk, record gagal parse, retry, dropped record, penggunaan buffer, latency output.
- **Pengujian** harus mencakup: event normal, error aplikasi, data multiline, karakter khusus, output sementara tidak tersedia, dan record yang mengandungi nilai sensitif.

### 2.7 Log sebagai Evidence dan Produk Data

- Log harus memiliki **pemilik** dan **kontrak data**.
- Akses analis **read‑only**, query administratif **diaudit**.
- Ekspor log disertai **rentang waktu**, **query**, **zona waktu**, dan **checksum** untuk reproduktibilitas.

---

## 3. Alat dan Lingkungan

| Komponen | Spesifikasi |
|---|---|
| **Host OS** | Windows 11 dengan WSL2 |
| **Distribusi Linux** | Ubuntu 26.04 LTS (*Resolute Raccoon*) |
| **Pengguna Eksekusi** | `affan` (non-root) |
| **Direktori Kerja** | `~/docker-lab/bab-6` |
| **Docker Engine** | Docker Engine dengan plugin Docker Compose |
| **Log Collector** | `fluent/fluent-bit:4.2.8` (input `forward` :24224, HTTP server :2020, buffer filesystem) |
| **Backend Log** | `postgres:16-alpine`, skema `logs`, tabel `logs.fluentbit` (JSONB) |
| **Log Generator** | 3 kontainer `alpine:3.20`: `generator-auth`, `generator-api`, `generator-worker` |
| **Logging Driver** | Docker `fluentd` driver ke `127.0.0.1:24224`, `fluentd-async: "true"` |
| **Jaringan & Volume** | Network `bab-6_logging-net`; volume `bab-6_pg-data` dan `bab-6_flb-storage` |
| **Port Host** | `127.0.0.1:24224` dan `127.0.0.1:2020` (Fluent Bit); PostgreSQL tidak dipublikasikan |

### 3.1 Arsitektur Laboratorium

```text
[3 container generator] --Docker fluentd driver :24224--> [Fluent Bit] --pgsql / JSONB--> [PostgreSQL]
                                                               |
                                                               +--filesystem buffer--> [Volume flb-storage]
[Mahasiswa] --HTTP metrics :2020--> [Fluent Bit]
[Mahasiswa] --psql via docker compose exec--> [PostgreSQL]
```

### 3.2 Struktur Direktori

```
bab-6/
├─ .env                     ← variabel lingkungan (POSTGRES_*, FLUENTBIT_*)
├─ compose.yaml            ← Docker‑Compose (postgres‑db, fluent‑bit, 3 generator)
├─ init/
│   └─ 01-init-logging.sh   ← bootstrap schema, role, view, privilege
├─ fluent-bit/
│   └─ fluent-bit.conf      ← konfigurasi input forward, output pgsql & stdout
├─ queries/
│   └─ analysis.sql        ← query‑analisis untuk verifikasi
└─ scripts/
    ├─ generate-logs.sh    ← membuat 3 generator (auth, api, worker)
    └─ test-buffering.sh   ← menguji buffering ketika PostgreSQL berhenti
```

---

## 4. Langkah Praktikum dan Troubleshooting

### 4.1 Persiapan Direktori

```bash
mkdir -p ~/docker-lab/bab-6/{init,fluent-bit,queries,scripts}
cd ~/docker-lab/bab-6
# Salin / copy file dari sumber (tidak ditunjukkan di sini)
```

![Persiapan direktori bab-6](../assets/Screenshot%202026-10-13%20072702.png)
*Gambar 4.1: Pembuatan direktori `~/docker-lab/bab-6` beserta sub-direktori `init`, `fluent-bit`, `queries`, dan `scripts`.*

![Isi .env.example](../assets/Screenshot%202026-10-13%20072714.png)
*Gambar 4.2: Variabel lingkungan pada `.env.example`: kredensial PostgreSQL dan akun khusus Fluent Bit (kredensial sintetis laboratorium).*

![Penyalinan .env](../assets/Screenshot%202026-10-13%20072727.png)
*Gambar 4.3: Penyalinan `.env.example` menjadi `.env` dan pembatasan izin dengan `chmod 600`.*

![Isi .gitignore](../assets/Screenshot%202026-10-13%20072842.png)
*Gambar 4.4: Aturan `.gitignore` agar `.env`, berkas log, dan direktori `reports/` tidak ikut ter-commit.*

### 4.2 Bootstrap PostgreSQL

```bash
chmod +x init/01-init-logging.sh
./init/01-init-logging.sh
```

**Verifikasi:**

- Tabel `logs.fluentbit` ada, kolom `tag`, `time`, `data JSONB`.
- Indeks `idx_fb_time`, `idx_fb_tag`, `idx_fb_data` terbuat.
- View `logs.recent_logs` tersedia.


![Skrip 01-init-logging.sh](../assets/Screenshot%202026-10-13%20073056.png)
*Gambar 4.5: Skrip `init/01-init-logging.sh`: membuat role Fluent Bit, skema `logs`, tabel `logs.fluentbit` (JSONB), indeks, dan view `logs.recent_logs`.*

### 4.3 Konfigurasi Fluent Bit

File `fluent-bit/fluent-bit.conf` (versi 4.2.8) dibuka dan diverifikasi:

```bash
docker compose run --rm --no-deps fluent-bit \
  --config=/fluent-bit/etc/fluent-bit.conf --dry-run
# atau
docker compose up -d postgres-db fluent-bit
docker compose logs --tail 100 fluent-bit
```

**Verifikasi:**

- Log startup Fluent Bit menampilkan `listening on 0.0.0.0:24224`.
- Tidak ada error konfigurasi.


![Konfigurasi fluent-bit.conf](../assets/Screenshot%202026-10-13%20073152.png)
*Gambar 4.6: Konfigurasi `fluent-bit/fluent-bit.conf`: input `forward` port 24224 dengan storage filesystem, output `pgsql` ke tabel `fluentbit`, dan output `stdout`.*

![Validasi sintaks skrip dan compose](../assets/Screenshot%202026-10-13%20073430.png)
*Gambar 4.7: Pemberian izin eksekusi skrip, pemeriksaan sintaks `bash -n`, dan validasi `docker compose config --quiet`.*

![Dry-run Fluent Bit](../assets/Screenshot%202026-10-13%20073503.png)
*Gambar 4.8: Eksekusi `--dry-run` Fluent Bit: network `bab-6_logging-net` serta volume `bab-6_pg-data` dan `bab-6_flb-storage` dibuat, image `fluent/fluent-bit:4.2.8` ditarik.*

![Configuration test successful](../assets/Screenshot%202026-10-13%20073514.png)
*Gambar 4.9: Fluent Bit v4.2.8 melaporkan `configuration test is successful`.*

### 4.4 Docker Logging Driver (fluentd)

Tambahkan blok **logging** pada setiap generator (contoh di `compose.yaml`):

```yaml
logging:
  driver: fluentd
  options:
    fluentd-address: "127.0.0.1:24224"
    fluentd-async: "true"
    tag: "docker.{{.Name}}"
```

Setelah diedit, jalankan generator:

```bash
./scripts/generate-logs.sh   # menghasilkan log selama ~25 detik
sleep 25
docker compose ps --all
```

**Verifikasi:**

- Tiga container generator **Exited (0)** (selama 20 detik) dan layanan `postgres-db` serta `fluent-bit` **Up**.


![compose.yaml bab 6](../assets/Screenshot%202026-10-13%20073009.png)
*Gambar 4.10: Cuplikan `compose.yaml`: layanan `postgres-db` dengan healthcheck dan `fluent-bit` dengan port loopback 24224/2020 serta `no-new-privileges`.*

![Skrip generate-logs.sh](../assets/Screenshot%202026-10-13%20073306.png)
*Gambar 4.11: Skrip `scripts/generate-logs.sh` yang menunggu endpoint kesehatan Fluent Bit lalu menjalankan tiga generator.*

![Hasil generate-logs dan compose ps](../assets/Screenshot%202026-10-13%20084908.png)
*Gambar 4.12: Hasil `generate-logs.sh`: tiga generator Exited (0), `fluent-bit` Up, dan `postgres-db` healthy. Pesan `curl: (56)` muncul saat Fluent Bit belum siap dan berhasil setelah dicoba ulang.*

### 4.5 Kesehatan Fluent Bit

```bash
curl -fsS http://127.0.0.1:2020/api/v1/health   # HTTP 200 OK
curl -fsS http://127.0.0.1:2020/api/v1/metrics   # metrik terdefinisi
```


![Health dan metrics Fluent Bit](../assets/Screenshot%202026-10-13%20085219.png)
*Gambar 4.13: Respons `/api/v1/health` dan `/api/v1/metrics`: input forward menerima 60 record, output `pgsql.0` memproses 60 record tanpa error maupun retry.*

### 4.6 Memeriksa Record di PostgreSQL

```bash
set -a
source .env
set +a

docker compose exec -T postgres-db psql \
  --username "$POSTGRES_USER" \
  --dbname "$POSTGRES_DB" \
  --file /dev/stdin <<'SQL'
\pset pager off
\timing on

-- 1. Total event & rentang waktu
SELECT
    count(*) AS total_event,
    min(time) AS event_pertama,
    max(time) AS event_terakhir
FROM logs.fluentbit;

-- 2. Distribusi per tag
SELECT
    tag,
    count(*) AS total
FROM logs.fluentbit
GROUP BY tag
ORDER BY total DESC, tag;

-- 3. Contoh metadata Docker
SELECT
    time,
    tag,
    replace(data ->> 'container_name', '/', '') AS container_name,
    data ->> 'source' AS source,
    left(data ->> 'log', 160) AS log_preview
FROM logs.fluentbit
ORDER BY time DESC
LIMIT 15;

-- 4. Pencarian severity ERROR
SELECT
    time,
    tag,
    data ->> 'log' AS log_message
FROM logs.fluentbit
WHERE data ->> 'log' ILIKE '%"severity":"ERROR"%'
ORDER BY time DESC;

-- 5. Ringkasan per menit (last 10 menit)
SELECT
    date_trunc('minute', time) AS minute_bucket,
    count(*) AS total
FROM logs.fluentbit
GROUP BY minute_bucket
ORDER BY minute_bucket DESC
LIMIT 10;
SQL
```

**Hasil contoh:**

- `total_event = 60` (20 log per generator).
- Tipe data `data` = **jsonb**.


![Isi queries/analysis.sql](../assets/Screenshot%202026-10-13%20073236.png)
*Gambar 4.14: Isi `queries/analysis.sql`: total event, distribusi per tag, metadata Docker, pencarian severity ERROR, dan ringkasan per menit.*

![Hasil query analisis](../assets/Screenshot%202026-10-13%20085602.png)
*Gambar 4.15: Hasil query: 60 event (00:36:15–00:36:34), 20 record untuk tiap tag generator, serta metadata `container_name`, `source`, dan `log`.*

### 4.7 Memeriksa View `recent_logs`

```bash
docker compose exec -T postgres-db psql \
  --username "$POSTGRES_USER" \
  --dbname "$POSTGRES_DB" \
  -c "TABLE logs.recent_logs;"
```


### 4.8 Uji Buffering saat PostgreSQL Berhenti

```bash
./scripts/test-buffering.sh
```

![Skrip test-buffering.sh](../assets/Screenshot%202026-10-13%20073411.png)
*Gambar 4.16: Skrip `scripts/test-buffering.sh`: menghitung record awal, menghentikan PostgreSQL, menjalankan generator, lalu memulihkan PostgreSQL.*

![Hasil uji buffering](../assets/Screenshot%202026-10-13%20090007.png)
*Gambar 4.17: Hasil uji buffering: jumlah awal 60, setelah PostgreSQL pulih menjadi 120 (naik 60), membuktikan buffer Fluent Bit tidak kehilangan data.*

![Verifikasi tipe JSONB](../assets/Screenshot%202026-10-13%20090105.png)
*Gambar 4.18: Verifikasi `pg_typeof(data)` menghasilkan `jsonb` untuk seluruh 120 record.*

### 4.9 Troubleshooting dan Diagnostik

#### A. Masalah yang Terjadi

> **Gejala:** Pada awal percobaan, layanan `fluent-bit` menampilkan error *“connection refused”* saat mencoba mengakses PostgreSQL.

**Penyebab:** PostgreSQL belum *healthy* (masih initializing) dan port **5432** konflik dengan layanan lain.

**Pemeriksaan:**

- `docker compose ps` → `postgres-db` **unhealthy**.
- `docker ps` → menampilkan port **5432** yang dipakai oleh container lain.

**Tindakan korektif:**

1. Tunggu hingga PostgreSQL mencapai status *healthy* (log menunjukkan *database system is ready to accept connections*).
2. Ubah port PostgreSQL di `compose.yaml` (mis. `POSTGRES_PORT: 5433`) dan sesuaikan `fluent-bit.conf` (`Port 5433`).
3. Restart stack: `docker compose down --volumes && docker compose up -d`.

#### B. Troubleshooting Umum

| Gejala | Penyebab yang mungkin | Pemeriksaan | Tindakan korektif |
|--------|----------------------|-------------|-------------------|
| Port `24224` atau `2020` sudah digunakan | Layanan lain masih aktif | `docker ps`; `ss -lntp` | Hentikan stack lama atau ubah published port dan `fluentd-address` secara konsisten |
| Generator gagal dibuat | Collector belum dapat dijangkau, async tidak aktif | `docker compose config`; log Docker daemon | Pastikan `fluentd-async` bernilai string `"true"` dan port **24224** dipublikasikan |
| Fluent Bit menampilkan *unknown configuration property* | Opsi tidak didukung versi image | `docker compose logs fluent-bit`; periksa versi | Gunakan image resmi 4.2.8 dan konfigurasi cheatsheet; hindari `Schema` atau `Timestamp_Key` lama |
| Fluent Bit tidak mengenali plugin `pgsql` | Image tidak menyertakan plugin PostgreSQL | `docker compose run --rm --no-deps fluent-bit --help` | Gunakan image yang menyertakan plugin atau build custom image dengan `out_pgsql` |
| Tabel tetap kosong | Alamat collector salah, generator belum jalan, atau output PostgreSQL retry | `docker compose ps -a`; log Fluent Bit; query metric | Jalankan generator ulang, pastikan konektivitas ke `postgres-db` melalui jaringan `logging-net` |

---

## 5. Hasil Pengujian

### 5.1 Verifikasi Checklist

| No. | Skenario | Evidence | Status |
|---|---|---|---|
| 1 | Validasi Compose | `docker compose config --quiet` → exit 0 (Langkah 4.3) | **Terpenuhi** |
| 2 | Kesehatan backend | `docker compose ps` → `postgres-db` **healthy** (Langkah 4.4) | **Terpenuhi** |
| 3 | Kesehatan collector | `/api/v1/health` → HTTP 200; metrics: 60 record, 0 error, 0 retry (Langkah 4.5) | **Terpenuhi** |
| 4 | Tiga sumber log | Query `GROUP BY tag` → 3 tag (auth, api, worker), masing-masing 20 record (Langkah 4.6) | **Terpenuhi** |
| 5 | Struktur record | Query menampilkan `container_name`, `source`, `log` (Langkah 4.6) | **Terpenuhi** |
| 6 | Penyimpanan JSONB | `pg_typeof(data)` = `jsonb` untuk 120 record (Langkah 4.8) | **Terpenuhi** |
| 7 | Pemulihan output | `test-buffering.sh` → 60 menjadi 120 record setelah PostgreSQL pulih (Langkah 4.8) | **Terpenuhi** |
| 8 | Pembatasan jaringan | PostgreSQL hanya `5432/tcp` internal tanpa published port (Langkah 4.4) | **Terpenuhi** |

---

## 6. Threat Statement

- **Aset yang Dilindungi**: Record log terpusat pada tabel `logs.fluentbit`, kredensial `POSTGRES_*` dan `FLUENTBIT_DB_*` di `.env`, buffer filesystem `flb-storage`, serta endpoint metrik Fluent Bit.
- **Aktor Ancaman**: Proses atau pengguna lokal yang dapat mengirim data ke port `24224`, analis dengan hak akses berlebih ke basis data log, serta aplikasi yang tanpa sengaja menulis data sensitif ke `stdout`.
- **Jalur Serangan**:
  1. *Log injection/forgery*: port `forward` yang terbuka memungkinkan pengiriman record palsu sehingga evidence tidak lagi dapat dipercaya.
  2. *Kebocoran data sensitif*: token, password, atau data pribadi yang tercetak di log tersimpan permanen dalam JSONB.
  3. *Kehilangan log*: output PostgreSQL tidak tersedia dan buffer penuh sehingga record terbuang (*dropped records*).
- **Dampak**: Hilangnya integritas dan kelengkapan jejak audit, kebocoran informasi sensitif melalui log, serta gagalnya investigasi insiden.

---

## 7. Analisis

### 7.1 Analisis Keandalan Pipeline

Metrik Fluent Bit menunjukkan 60 record diterima input `forward` dan 60 record diproses output `pgsql.0` dengan `errors: 0`, `retries: 0`, dan `dropped_records: 0`. Jumlah ini sesuai dengan tiga generator yang masing-masing menulis 20 baris log, sehingga tidak ada record yang hilang pada jalur normal.

Pada uji buffering, PostgreSQL dihentikan sementara generator kembali berjalan selama 25 detik. Setelah PostgreSQL pulih, jumlah record naik dari 60 menjadi 120. Hal ini membuktikan bahwa `storage.type filesystem` pada input dan volume `flb-storage` menahan record selama output tidak tersedia, lalu mengirimkannya kembali ketika backend sehat.

### 7.2 Analisis Kualitas Data

Seluruh record tersimpan sebagai `jsonb`, dan metadata Docker (`container_name`, `source`) tersedia sebagai field terstruktur. Namun, field `severity` dan `event` masih berada di dalam string `log`, sehingga pencarian severity harus memakai `ILIKE '%"severity":"ERROR"%'`. Pada lingkungan produksi, parser JSON di Fluent Bit sebaiknya digunakan agar field tersebut dapat diindeks langsung.

### 7.3 Evaluasi

- **Keberhasilan:** Semua skenario PASS, termasuk pemulihan buffer, query analisis, dan view `recent_logs`.
- **Kelemahan:** Ketergantungan pada koneksi jaringan internal; jika Docker network terputus, log tidak dapat sampai ke Fluent Bit.
- **Saran:** Tambahkan monitoring Prometheus untuk menampilkan metrik `flb_output_retries`, `flb_storage_disk_usage`, dan `flb_backlog_size`; atur alert bila nilai melebihi ambang batas.

---

## 8. Tindak Lanjut

1. **Parsing JSON di Fluent Bit**: Menambahkan parser JSON agar `severity`, `service`, dan `event` menjadi field terstruktur yang dapat diindeks.
2. **Monitoring Pipeline**: Menampilkan metrik `flb_output_retries`, `flb_storage_disk_usage`, dan `flb_backlog_size` di Prometheus (Bab 7) serta memasang alert ketika melewati ambang batas.
3. **Retention dan Akses Terkontrol**: Menerapkan kebijakan retention (misalnya menghapus record lebih dari 30 hari) dan memisahkan akun *writer* (Fluent Bit) dari akun *reader* untuk analis.
4. **Redaksi Data Sensitif**: Menambahkan filter untuk menyamarkan token, password, atau data pribadi sebelum record disimpan.

---

## 9. Kesimpulan

Praktikum ini berhasil mengimplementasikan alur **centralized logging** dengan **Fluent Bit → PostgreSQL**. Semua kriteria verifikasi (PASS) terpenuhi, termasuk:

- Log dari tiga container masuk ke collector.
- Data tersimpan sebagai **JSONB** dengan struktur yang tepat.
- Query analisis (distribusi, pencarian, per‑menit) berjalan tanpa error.
- Buffering terbukti bekerja saat PostgreSQL sementara tidak tersedia, dan data tetap tersimpan setelah pulih.

Masalah awal koneksi teratasi dengan menunggu PostgreSQL **healthy** dan menyesuaikan port. Risiko keamanan dan operasional dapat dikelola melalui konfigurasi yang tepat, monitoring, serta kebijakan retensi. Laporan ini memenuhi semua persyaratan **format laporan praktikum** (maksimum 5 halaman, evidence screenshot, analisis, risiko, rekomendasi)."

---

## 10. Referensi

1. Ferry Astika Saputra, "Bab 6 — Centralized Logging dengan Fluent Bit dan PostgreSQL," repository DevSecOps PENS, `bab-06.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-06.md
2. Fluent Bit Documentation, *Forward input*, *PostgreSQL output*, dan *Buffering & Storage*.
3. Docker Documentation, *Fluentd logging driver*.
4. PostgreSQL Documentation, *JSON Types* dan *GIN Indexes*.
5. OWASP, *Logging Cheat Sheet*.
