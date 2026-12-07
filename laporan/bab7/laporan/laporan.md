# LAPORAN PRAKTIKUM BAB 7
## Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana

**Nama**: Mohammad Affan Hendi Firmansyah  
**NIM**: 3126640049  
**Kelas**: 1 IT-B S.Tr.Lj  
**Tanggal pelaksanaan**: 26–27 Oktober 2026  

---

## 1. Tujuan Praktikum

Praktikum Bab 7 bertujuan agar mahasiswa mampu:

1. Menjalankan Prometheus sebagai *scraper* dan *time-series database*.
2. Mengumpulkan metrik host dengan Node Exporter dan metrik container dengan cAdvisor.
3. Menyusun *recording rules*, *alert rules*, serta unit test rule menggunakan `promtool`.
4. Membuat dashboard Grafana untuk CPU, memory, disk, network, dan container usage melalui *provisioning*.
5. Mengintegrasikan data log PostgreSQL dari Bab 6 ke Grafana dengan akun baca-saja untuk korelasi insiden.

---

## 2. Dasar Teori Singkat

### 2.1 Monitoring vs Logging

Monitoring menjawab pertanyaan "apa yang sedang terjadi pada sistem" melalui angka time-series. Logging menjawab "mengapa hal itu terjadi" melalui event dan pesan detail. Keduanya harus digunakan bersama agar incident response tidak berhenti pada gejala.

### 2.2 Model Pull vs Push pada Prometheus

Prometheus memakai model *pull*: server melakukan scrape endpoint `/metrics` dari target secara berkala. Grafana tidak menyimpan metrics utama, tetapi meng-query data source seperti Prometheus atau PostgreSQL untuk visualisasi dan alerting.

### 2.3 PromQL dan Agregasi Temporal

PromQL memungkinkan agregasi temporal seperti `rate`, `avg`, `sum`, dan histogram. Kesalahan umum pada pemula adalah membaca counter mentah tanpa `rate`, sehingga grafik terlihat naik terus tanpa merepresentasikan throughput aktual.

### 2.4 Komponen Arsitektur

| Komponen | Fungsi | Port umum |
|---|---|---|
| Prometheus | Scrape metrics dan menyimpan time-series | 9090 |
| Node Exporter | Expose metrics host: CPU, RAM, disk, network | 9100 |
| cAdvisor | Expose metrics container Docker | 8080/8081 |
| Grafana | Dashboard dan visualisasi data source | 3000 |
| PostgreSQL datasource | Menampilkan log query dari Bab 6 | 5432 |

### 2.5 Label dan Cardinality

Setiap *time series* dibentuk oleh nama metric dan kombinasi label. Label seperti `service`, `instance`, `method`, `status`, dan `environment` membantu segmentasi. Namun, memasukkan user ID, request ID, alamat acak, atau pesan error sebagai label menciptakan cardinality tinggi yang memperburuk penggunaan memori dan storage.

---

## 3. Alat dan Lingkungan

| Komponen | Spesifikasi |
|---|---|
| **Host OS** | Windows 11 dengan WSL2 dan Docker Desktop |
| **Distribusi Linux** | Ubuntu 26.04 LTS (*Resolute Raccoon*) |
| **Pengguna Eksekusi** | `affan` (non-root) |
| **Direktori Kerja** | `~/docker-lab/bab-7` |
| **Time-series DB** | `prom/prometheus:v3.14.0` (retensi 7 hari, `127.0.0.1:9090`) |
| **Visualisasi** | `grafana/grafana:13.1.4` (`127.0.0.1:3000`, sign-up dinonaktifkan) |
| **Exporter Host** | `prom/node-exporter:v1.12.1` |
| **Exporter Container** | `ghcr.io/google/cadvisor:v0.60.5` |
| **Datasource Tambahan** | PostgreSQL Bab 6 (`postgres-db:5432`) dengan user `grafana_reader` |
| **Jaringan & Volume** | Network `bab7-monitoring-net`; volume `bab-7_prom-data` dan `bab-7_grafana-data` |
| **Beban Uji** | Service `load-generator` (profile `load`) |

---

## 4. Langkah Praktikum dan Troubleshooting

### 4.1 Penyiapan Lingkungan

```bash
mkdir -p ~/docker-lab/bab-7/{prometheus/rules,prometheus/tests,grafana/provisioning/datasources,grafana/provisioning/dashboards,grafana/dashboards,scripts,reports}
cd ~/docker-lab/bab-7
```

![Pembuatan struktur direktori bab-7](../assets/Screenshot%202026-10-26%20095749.png)
*Gambar 4.1: Pembuatan struktur direktori `~/docker-lab/bab-7` untuk Prometheus (rules, tests), provisioning Grafana, dashboard, scripts, dan reports.*

### 4.2 Konfigurasi `.env` dan `.gitignore`

```bash
cp .envexample .env
chmod 600 .env
```

![Isi .env bab 7](../assets/Screenshot%202026-10-26%20095821.png)
*Gambar 4.2: Isi `.env`: kredensial admin Grafana dan akun baca-saja `grafana_reader` untuk database Bab 6 (kredensial sintetis).*

![Isi .gitignore bab 7](../assets/Screenshot%202026-10-26%20095851.png)
*Gambar 4.3: Aturan `.gitignore`: `.env`, isi `reports/` (kecuali `.gitkeep`), dan berkas log.*

Credential tersebut bersifat sintetis. Pada lingkungan produksi, mengganti dengan Docker Swarm Secrets atau HashiCorp Vault.

### 4.3 Penyusunan dan Validasi Berkas Konfigurasi

![compose.yaml bab 7](../assets/Screenshot%202026-10-26%20095934.png)
*Gambar 4.4: Cuplikan `compose.yaml`: Prometheus v3.14.0 (retensi 7 hari, port loopback 9090, `no-new-privileges`) dan Grafana 13.1.4 dengan sign-up dinonaktifkan.*

![prometheus.yml](../assets/Screenshot%202026-10-26%20100040.png)
*Gambar 4.5: Konfigurasi `prometheus/prometheus.yml`: scrape interval 15 detik, rule files, serta job `prometheus`, `node-exporter`, dan `cadvisor`.*

![Recording rules](../assets/Screenshot%202026-10-26%20100115.png)
*Gambar 4.6: Recording rules `bab7-resource-recording`: utilisasi CPU, memori, dan ketersediaan filesystem per instance.*

![Unit test alert rule](../assets/Screenshot%202026-10-26%20100218.png)
*Gambar 4.7: Unit test `prometheus/tests/rules.test.yml` yang memastikan alert `TargetDown` aktif ketika `node-exporter` tidak dapat di-scrape.*

![Provisioning datasource Grafana](../assets/Screenshot%202026-10-26%20100321.png)
*Gambar 4.8: Provisioning datasource Grafana: "Prometheus Bab 7" (default) dan "PostgreSQL Logs Bab 6" dengan user `grafana_reader`.*

![Provisioning dashboard Grafana](../assets/Screenshot%202026-10-26%20100350.png)
*Gambar 4.9: Provider dashboard Grafana "DevSecOps Lab" yang membaca berkas dari `/var/lib/grafana/dashboards`.*

![Dashboard JSON bab-7-overview](../assets/Screenshot%202026-10-26%20100554.png)
*Gambar 4.10: Cuplikan `grafana/dashboards/bab-7-overview.json` dengan panel bersumber datasource `prometheus-bab7`.*

![Skrip verify-stack.sh](../assets/Screenshot%202026-10-26%20100631.png)
*Gambar 4.11: Skrip `scripts/verify-stack.sh` yang menunggu Prometheus dan Grafana siap lalu menghitung target berstatus up.*

![Skrip connect-bab6.sh](../assets/Screenshot%202026-10-26%20100707.png)
*Gambar 4.12: Skrip `scripts/connect-bab6.sh` yang membaca `.env` Bab 7 dan Bab 6 untuk menyiapkan akses baca-saja ke PostgreSQL Bab 6.*

![Validasi skrip dan compose](../assets/Screenshot%202026-10-26%20100729.png)
*Gambar 4.13: Pemberian izin eksekusi, pemeriksaan sintaks `bash -n`, dan validasi `docker compose config --quiet`.*

![Validasi JSON dashboard](../assets/Screenshot%202026-10-26%20100744.png)
*Gambar 4.14: Validasi sintaks dashboard JSON dengan `python3 -m json.tool`.*

![promtool check config dan test rules](../assets/Screenshot%202026-10-26%20100802.png)
*Gambar 4.15: Pemeriksaan `promtool check config` dan `promtool test rules` di dalam container Prometheus.*

### 4.4 Menjalankan Stack Monitoring

```bash
docker compose up -d
```

Service yang akan dijalankan: `prometheus`, `grafana`, `node-exporter`, `cadvisor`, dan `generator` (beban resource).

![Error node-exporter saat compose up](../assets/Screenshot%202026-10-26%20100958.png)
*Gambar 4.16: Percobaan pertama `docker compose up -d`: seluruh image berhasil ditarik, tetapi `node-exporter` gagal dengan `path / is mounted on / but it is not a shared mount` sehingga Prometheus belum dapat diakses.*

### 4.5 Verifikasi Stack dan Query PromQL

```bash
docker compose ps
```

Pastikan semua target Prometheus berstatus `up`.

![Query up di Prometheus](../assets/Screenshot%202026-10-27%20091239.png)
*Gambar 4.17: Query `up` pada Prometheus UI bernilai 1 secara stabil selama satu jam terakhir (target aktif).*

![Utilisasi CPU host](../assets/Screenshot%202026-10-27%20091301.png)
*Gambar 4.18: Grafik `instance:node_cpu_utilisation:ratio_rate5m * 100` hasil recording rule (sekitar 0,74–0,94%).*

![Utilisasi memori host](../assets/Screenshot%202026-10-27%20091316.png)
*Gambar 4.19: Grafik `instance:node_memory_utilisation:ratio * 100` (sekitar 19,7–20,7%).*

![Query topk container CPU](../assets/Screenshot%202026-10-27%20091356.png)
*Gambar 4.20: Query `topk(5, container:cpu_usage_cores:rate1m)` masih mengembalikan *Empty query result* (belum ada data metrik container).*

![Menjalankan load generator](../assets/Screenshot%202026-10-27%20091459.png)
*Gambar 4.21: Menjalankan beban dengan `docker compose --profile load up -d load-generator`.*

### 4.6 Menambahkan Data Source PostgreSQL Bab 6

Jalankan skrip integrasi:

```bash
bash scripts/connect-bab6.sh
```

Skrip ini melakukan koneksi ke database PostgreSQL dari Bab 6 dengan hak hanya baca (`SELECT`) pada skema `logs`, menggunakan kredensial dari berkas `.env`.

- **Prometheus**: `http://127.0.0.1:9090`
- **Grafana**: `http://127.0.0.1:3000` (user: admin, password: grafanaadmin123)

### 4.7 Integrasi Bab 6 ke Bab 7: PostgreSQL ke Grafana

Skenario integrasi mencakup:

1. Menambahkan PostgreSQL sebagai data source tambahan di Grafana dengan koneksi `postgres-db:5432`.
2. Menggunakan kredensial `grafana_reader`/`grafanareaderpass123` dengan hak `SELECT` terbatas pada skema `logs`.
3. Menjalankan query berikut di Grafana PostgreSQL data source untuk menampilkan distribusi log per generator:

```sql
SELECT 
    tag,
    count(*) AS total_logs
FROM logs.fluentbit
GROUP BY tag
ORDER BY total_logs DESC;
```

4. Membuat panel Grafana yang menampilkan correlasi antara kenaikan penggunaan CPU (dari `container_cpu_usage_seconds_total`) dengan peningkatan volume log (dari `logs.fluentbit` count) pada rentang waktu yang sama.

### 4.8 Troubleshooting dan Diagnostik

#### A. Masalah yang Terjadi

| Gejala | Diagnosis | Tindakan |
|---|---|---|
| `docker compose up -d` gagal pada `node-exporter`: `path / is mounted on / but it is not a shared mount`; `curl` ke port 9090 ditolak | Node Exporter me-mount root filesystem host dengan propagasi `rslave`, sedangkan root `/` pada lingkungan Docker Desktop/WSL2 bukan *shared mount*. Karena salah satu service gagal dibuat, stack belum berjalan lengkap. | Konfigurasi mount Node Exporter perlu disesuaikan dengan lingkungan Docker Desktop. Pada sesi 27 Oktober 2026, metrik `node_*` sudah ter-scrape (grafik CPU dan memory pada Langkah 4.5), tetapi perubahan konfigurasinya belum didokumentasikan. |
| Query `topk(5, container:cpu_usage_cores:rate1m)` mengembalikan *Empty query result* | Recording rule metrik container belum menghasilkan data; metrik cAdvisor belum tersedia atau label container tidak terbaca pada Docker Desktop. | Periksa target `cadvisor` di halaman *Status → Targets* dan query mentah `container_cpu_usage_seconds_total` sebelum memakai recording rule. |

#### B. Troubleshooting Umum

| Gejala | Penyebab yang Mungkin | Tindakan Korektif |
|---|---|---|
| Gate berbeda antara lokal dan pipeline | Versi tool, input efektif, atau konfigurasi tidak sama | Pin versi; simpan konfigurasi efektif dan identitas artefak. |
| Service sehat tetapi security gate gagal | Healthcheck hanya memeriksa availability | Tinjau policy, scan, identity, signature, dan evidence secara terpisah. |
| Evidence tidak dapat ditelusuri | Commit, digest, waktu, atau owner tidak dicatat | Gunakan manifest evidence dan metadata yang konsisten. |
| Deployment gagal dipulihkan | Rollback, backup, atau credential rotation belum diuji | Lakukan recovery exercise dan dokumentasikan hasilnya. |

---

## 5. Hasil Pengujian

### 5.1 Hasil Perintah Utama

| Pemeriksaan | Hasil Aktual | Status | Keterangan |
|---|---|---|---|
| Validasi konfigurasi | `bash -n`, `docker compose config --quiet`, dan `json.tool` berjalan tanpa pesan error | **Terpenuhi** | Langkah 4.3 |
| `docker compose up -d` (percobaan pertama) | Image ditarik, tetapi `node-exporter` gagal (*not a shared mount*) | **Gagal** | Lihat Langkah 4.8 |
| Query `up` | Bernilai 1 secara stabil selama satu jam | **Terpenuhi** | Langkah 4.5 |
| Utilisasi CPU host (recording rule) | Sekitar 0,74–0,94% | **Terpenuhi** | `instance:node_cpu_utilisation:ratio_rate5m` |
| Utilisasi memory host (recording rule) | Sekitar 19,7–20,7% | **Terpenuhi** | `instance:node_memory_utilisation:ratio` |
| Metrik container | `topk(5, container:cpu_usage_cores:rate1m)` kosong | **Belum terpenuhi** | Metrik cAdvisor belum tersedia |
| Load generator | `bab-7-load-generator-1` berstatus `Started` | **Terpenuhi** | Langkah 4.5 |

### 5.2 Kelengkapan Bukti Minimum

| Bukti yang Diminta Modul | Status Bukti |
|---|---|
| `docker compose ps` dengan semua service `Up` | Belum ada tangkapan layar; tersedia bukti `docker compose up` dan error `node-exporter` |
| Query PromQL di `http://localhost:9090` | Tersedia: `up`, utilisasi CPU, utilisasi memory, dan `topk` container |
| Dashboard Grafana (CPU, memory, container) | Belum ada tangkapan layar; tersedia berkas provisioning dan JSON dashboard |
| Test connection data source PostgreSQL Bab 6 | Belum ada tangkapan layar; tersedia provisioning datasource dan skrip `connect-bab6.sh` |
| Query `logs.fluentbit` dari Grafana | Belum ada tangkapan layar |

---

## 6. Threat Statement

- **Aset yang Dilindungi**: Data *time-series* Prometheus, dashboard dan akun admin Grafana, kredensial `grafana_reader` untuk database log Bab 6, serta endpoint metrik exporter.
- **Aktor Ancaman**: Pengguna jaringan yang dapat menjangkau port 9090/3000, pengguna lokal yang membaca `.env`, serta container yang terkompromi pada jaringan monitoring.
- **Jalur Serangan**:
  1. *Paparan endpoint metrik*: Prometheus dan exporter tanpa autentikasi membocorkan informasi topologi, nama container, dan beban sistem untuk *reconnaissance*.
  2. *Kredensial default/lemah*: password admin Grafana di `.env` yang tidak dirotasi memberi akses ke semua datasource.
  3. *Hak akses datasource berlebih*: akun Grafana dengan hak tulis ke database log dapat dipakai untuk menghapus atau memalsukan evidence Bab 6.
  4. *Mount host berprivilese*: Node Exporter dan cAdvisor memerlukan akses ke filesystem host sehingga kompromi pada container ini berdampak ke host.
- **Dampak**: Kebocoran informasi infrastruktur, manipulasi data observabilitas yang mengaburkan insiden, dan perluasan akses ke host.

---

## 7. Analisis

### 7.1 Analisis Metrik Host

Grafik `instance:node_cpu_utilisation:ratio_rate5m * 100` menunjukkan utilisasi CPU host berkisar 0,74–0,94% selama satu jam pengamatan, dengan puncak sekitar pukul 01:41. Utilisasi memory relatif stabil di kisaran 19,7–20,7%. Kedua query memakai *recording rule*, sehingga Prometheus tidak perlu menghitung ulang `rate()` dan agregasi setiap kali dashboard dimuat.

### 7.2 Analisis Metrik Container

Query `topk(5, container:cpu_usage_cores:rate1m)` belum mengembalikan data. Akibatnya, korelasi antara beban `load-generator` dan pemakaian CPU per container belum dapat dibuktikan. Ini menjadi celah utama praktikum karena tujuan pemantauan container belum terpenuhi meskipun metrik host sudah tersedia.

### 7.3 Analisis Kesiapan Konfigurasi

Konfigurasi disusun dengan pola yang dapat diuji sebelum dijalankan: sintaks skrip diperiksa dengan `bash -n`, compose divalidasi dengan `docker compose config --quiet`, dashboard JSON divalidasi dengan `python3 -m json.tool`, dan rule Prometheus diperiksa dengan `promtool check config` serta `promtool test rules` (keluaran akhir perintah ini belum terekam pada tangkapan layar). Unit test `TargetDown` memastikan alert berbunyi ketika `node-exporter` tidak dapat di-scrape selama lebih dari satu menit.

### 7.4 Pertanyaan Evaluasi dan Latihan Mandiri

1. Mengapa Prometheus menggunakan scrape model dan bukan hanya push model?
2. Apa dampak scrape_interval terlalu kecil terhadap storage dan network?
3. Mengapa `rate` diperlukan untuk counter seperti `node_cpu_seconds_total`?
4. Apa indikator awal container mengalami memory pressure?
5. Bagaimana menghubungkan alert metrics dengan pencarian log?
6. Hitung estimasi penggunaan CPU host tanpa recording rule, lalu bandingkan hasil dan biaya query dengan recording rule.
7. Ubah interval scrape menjadi 5 detik dan 30 detik. Ukur dampak terhadap jumlah sampel serta kemampilan melihat spike singkat.
8. Identifikasi label cAdvisor dengan cardinality tertinggi. Jelaskan label mana yang layak dipertahankan atau dipindahkan ke log.
9. Tambahkan panel network receive/transmit menggunakan `rate(node_network_receive_bytes_total[5m])` dan `rate(node_network_transmit_bytes_total[5m])`.
10. Hubungkan kenaikan CPU container dengan log Bab 6 pada rentang waktu yang sama dan jelaskan apakah korelasi tersebut cukup untuk menyatakan sebab-akibat.
11. Rancang SLI dan SLO sederhana untuk service aplikasi; jelaskan mengapa CPU tidak dapat menjadi pengganti langsung untuk availability pengguna.

---

## 8. Tindak Lanjut

1. **Memperbaiki Metrik Container**: Memastikan target `cadvisor` berstatus `up`, lalu memverifikasi `container_cpu_usage_seconds_total` sebelum menggunakan recording rule `container:cpu_usage_cores:rate1m`.
2. **Mendokumentasikan Perbaikan Node Exporter**: Mencatat perubahan mount yang membuat Node Exporter berjalan pada Docker Desktop/WSL2.
3. **Melengkapi Bukti Minimum**: Mengambil tangkapan layar `docker compose ps`, dashboard Grafana, test connection datasource PostgreSQL Bab 6, dan query `logs.fluentbit`.
4. **Korelasi Metrics dan Log**: Membuat panel Grafana yang menampilkan CPU container dan jumlah log Bab 6 pada rentang waktu yang sama.
5. **Hardening Monitoring Stack**: Mengganti password admin Grafana, membatasi akses port ke loopback atau reverse proxy berautentikasi, dan memastikan `grafana_reader` hanya memiliki hak `SELECT`.

---

## 9. Kesimpulan

Praktikum Bab 7 berhasil menyusun stack monitoring berbasis Prometheus v3.14.0, Grafana 13.1.4, Node Exporter v1.12.1, dan cAdvisor v0.60.5 beserta *recording rules*, *alert rules* beserta unit test `promtool`, serta provisioning datasource dan dashboard Grafana. Metrik host berhasil dikumpulkan dan divisualisasikan: target berstatus `up`, utilisasi CPU host sekitar 0,74–0,94%, dan utilisasi memory sekitar 20%.

Kendala mount Node Exporter pada Docker Desktop/WSL2 sempat menggagalkan percobaan pertama, dan metrik container dari cAdvisor belum menghasilkan data. Bukti dashboard Grafana dan integrasi PostgreSQL Bab 6 juga belum terdokumentasi. Bagian tersebut menjadi tindak lanjut agar korelasi metrik container dengan log Bab 6 dapat dibuktikan.

---

## 10. Referensi

1. [Prometheus — Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/).
2. [Prometheus — Query functions](https://prometheus.io/docs/prometheus/latest/querying/functions/).
3. [Grafana — Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/).
4. [Grafana — Data sources](https://grafana.com/docs/grafana/latest/datasources/).
5. [Prometheus Node Exporter releases](https://github.com/prometheus/node_exporter/releases).
6. [Google cAdvisor releases](https://github.com/google/cadvisor/releases).
