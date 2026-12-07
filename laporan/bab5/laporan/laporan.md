# LAPORAN PRAKTIKUM BAB 5
## Database Service di Docker: PostgreSQL

**Nama**: Mohammad Affan Hendi Firmansyah  
**NIM**: 3126640049  
**Kelas**: 1 IT-B S.Tr.Lj  
**Tanggal pelaksanaan**: 29 September 2026  

---

## 1. Tujuan Praktikum

1. **Orkestrasi Database & GUI Management**: Menjalankan layanan basis data PostgreSQL 16 Alpine (`postgres:16-alpine`) bersama antarmuka web pgAdmin 4 (`dpage/pgadmin4:latest`) dalam bridge network `data-net` menggunakan konfigurasi `.env`.
2. **Inisialisasi Otomatis Skema**: Mengotomatisasi pembuatan skema tabel `students` beserta indeks secara deklaratif melalui skrip `/docker-entrypoint-initdb.d/01-schema.sql`.
3. **Pengelolaan Persistensi Volume**: Mengelola persistensi data menggunakan Docker Named Volume (`pg-data`) dan membuktikan integritas data melintasi siklus hidup kontainer (`down` dan `up`).
4. **Healthcheck & Startup Dependency**: Menerapkan healthcheck database berbasis perintah `pg_isready` dengan sinkronisasi dependensi `condition: service_healthy` pada pgAdmin.
5. **Backup, Checksum, & Restore Test**: Mengimplementasikan pencadangan logis (`pg_dump -Fc`), verifikasi integritas hash SHA-256, dan validasi pemulihan data terisolasi ke database `labdb_restore_test`.

---

## 2. Dasar Teori Singkat

Dalam arsitektur layanan berbasis kontainer, basis data relasional diklasifikasikan sebagai *stateful service* yang memerlukan perlakuan arsitektural berbeda dibandingkan aplikasi *stateless*:

| Parameter Evaluasi | Stateless Service (Web/App) | Stateful Service (PostgreSQL Database) | Implikasi DevSecOps |
|---|---|---|---|
| **Penyimpanan Data** | Ephemeral (hilang saat kontainer dihancurkan) | Persisten menggunakan Docker Named Volume (`pg-data`) | Data tidak boleh terikat pada siklus hidup kontainer (*container lifecycle*). |
| **Inisialisasi Data** | Setiap kontainer baru berjalan dari image mentah | Dieksekusi via `/docker-entrypoint-initdb.d/` hanya pada volume kosong | Perubahan skema lanjutan wajib dikelola melalui *database migration tools*. |
| **Kesiapan Layanan** | Port HTTP terbuka dan merespons probe web | Socket database siap melayani transaksi (`pg_isready`) | Healthcheck mencegah *race condition* aplikasi yang bergantung pada database. |
| **Strategi Backup** | Cukup menyimpan kode dan Dockerfile di Git | Logical backup (`pg_dump -Fc`) + audit checksum kriptografis SHA-256 | Backup harus diuji pemulihannya secara berkala (*restore verification drill*). |
| **Penanganan Bencana** | Otomatis dibuat ulang via orchestrator (`docker compose up`) | Memerlukan prosedur *Disaster Recovery* dengan target RPO dan RTO terukur | Larangan keras mengeksekusi `docker compose down -v` di lingkungan produksi. |

---

## 3. Alat dan Lingkungan

| Komponen | Spesifikasi |
|---|---|
| **Host OS** | Windows 11 dengan WSL2 |
| **Distribusi Linux** | Ubuntu 26.04 LTS (*Resolute Raccoon*) |
| **Pengguna Eksekusi** | `affan` (non-root) |
| **Direktori Kerja** | `~/docker-lab/bab-5/docker_devops` |
| **Docker Engine** | Docker CE `29.7.2` dengan plugin Docker Compose |
| **Basis Data** | `postgres:16-alpine` (PostgreSQL `16.15`) |
| **GUI Administrasi** | `dpage/pgadmin4:latest` |
| **Volume** | `docker_devops_pg-data`, `docker_devops_pgadmin-data` |
| **Jaringan** | Bridge `data-net` |
| **Port Host** | `127.0.0.1:5432` (PostgreSQL) dan `127.0.0.1:5050` (pgAdmin), hanya loopback |
| **Skrip Pendukung** | `init/01-schema.sql`, `scripts/backup.sh`, `scripts/restore-test.sh` |

---

## 4. Langkah Praktikum dan Troubleshooting

### 4.1 Penyiapan Lingkungan, Variabel `.env`, dan Deklarasi Compose
Lingkungan kerja disiapkan pada direktori `~/docker-lab/bab-5/docker_devops` dengan struktur sub-direktori `init/`, `backup/`, `pgadmin/`, dan `scripts/`. Kredensial disimpan pada file `.env` dengan izin berkas ketat (`chmod 600`), sedangkan deklarasi multi-service diatur dalam `compose.yaml`:

![Inisialisasi proyek docker_devops](../assets/Screenshot%202026-09-29%20102529.png)
*Gambar 4.1: Inisialisasi proyek `docker_devops` melalui Composer: package discovery, tidak ada advisory kerentanan, dan application key berhasil dibuat.*

![Penyalinan .env dan chmod 600](../assets/Screenshot%202026-09-29%20102556.png)
*Gambar 4.2: Isi direktori proyek, penyalinan `.env.example` menjadi `.env`, dan pembatasan izin berkas dengan `chmod 600 .env`.*

![Variabel lingkungan .env](../assets/Screenshot%202026-09-29%20102613.png)
*Gambar 4.3: Variabel lingkungan PostgreSQL dan pgAdmin pada `.env` (kredensial khusus laboratorium).*

![Pembuatan sub-direktori](../assets/Screenshot%202026-09-29%20102702.png)
*Gambar 4.4: Pembuatan sub-direktori `init`, `backup`, `pgadmin`, dan `scripts`.*

![Isi .gitignore](../assets/Screenshot%202026-09-29%20102834.png)
*Gambar 4.5: Aturan `.gitignore` agar `.env`, berkas dump, checksum, dan `backup.log` tidak ikut ter-commit.*

![compose.yaml pada editor](../assets/Screenshot%202026-09-29%20102905.png)
*Gambar 4.6: Isi `compose.yaml` pada editor yang mendeklarasikan layanan `postgres-db` dan `pgadmin`, healthcheck, volume, dan network `data-net`.*

```yaml
services:
  postgres-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports: ["127.0.0.1:5432:5432"]
    volumes:
      - pg-data:/var/lib/postgresql/data
      - ./init:/docker-entrypoint-initdb.d:ro
    networks: [data-net]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 10s
    restart: unless-stopped
  pgadmin:
    image: dpage/pgadmin4:latest
    environment:
      PGADMIN_DEFAULT_EMAIL: ${PGADMIN_DEFAULT_EMAIL}
      PGADMIN_DEFAULT_PASSWORD: ${PGADMIN_DEFAULT_PASSWORD}
    ports: ["127.0.0.1:5050:80"]
    volumes:
      - pgadmin-data:/var/lib/pgadmin
      - ./pgadmin/servers.json:/pgadmin4/servers.json:ro
    networks: [data-net]
    depends_on:
      postgres-db: { condition: service_healthy }
    restart: unless-stopped
volumes: { pg-data: , pgadmin-data: }
networks: { data-net: { driver: bridge } }
```

![Validasi docker compose config](../assets/Screenshot%202026-09-29%20103330.png)
*Gambar 4.7: Cuplikan `docker compose config` menampilkan nama volume `docker_devops_pg-data` dan `docker_devops_pgadmin-data` serta daftar layanan.*

### 4.2 Inisialisasi Otomatis Skema Basis Data
Skrip `init/01-schema.sql` dipetakan ke `/docker-entrypoint-initdb.d:ro`. Saat pertama kali container `postgres-db` dijalankan pada volume kosong, PostgreSQL secara otomatis menjalankan skrip DDL/DML tersebut:

![Skrip 01-schema.sql](../assets/Screenshot%202026-09-29%20102936.png)
*Gambar 4.8: Isi `init/01-schema.sql`: pembuatan tabel `students`, data awal dua mahasiswa, dan indeks `idx_students_name`.*

![Menjalankan docker compose up](../assets/Screenshot%202026-09-29%20103352.png)
*Gambar 4.9: Eksekusi `docker compose up -d` yang menarik image `dpage/pgadmin4:latest` dan `postgres:16-alpine`.*

![Log Inisialisasi Skema SQL](../assets/Screenshot%202026-09-29%20103509.png)
*Gambar 4.10: Output log kontainer membuktikan eksekusi 01-schema.sql, pembuatan tabel students, insert data awal, dan transisi ke status ready.*

### 4.3 Akses Dashboard Administrasi pgAdmin 4
Layanan pgAdmin dijalankan pada port loopback 5050 dan membaca konfigurasi otomatis dari `pgadmin/servers.json` yang meregistrasikan server PostgreSQL Bab 5:

![Konfigurasi servers.json](../assets/Screenshot%202026-09-29%20103002.png)
*Gambar 4.11: Konfigurasi `pgadmin/servers.json` yang meregistrasikan server "PostgreSQL Bab 5" (host `postgres-db`, port 5432) secara otomatis.*

![Dashboard GUI pgAdmin 4](../assets/Screenshot%202026-09-29%20105153.png)
*Gambar 4.12: Antarmuka Web GUI pgAdmin 4 pada port 5050 menampilkan server PostgreSQL Bab 5 dalam grup Laboratorium DevSecOps.*

### 4.4 Validasi Skema Relasional dan Data Awal via CLI `psql`
Pemeriksaan struktur skema dan data awal dilakukan langsung di dalam kontainer database menggunakan utility terminal `psql`:

![Verifikasi Skema CLI psql](../assets/Screenshot%202026-09-29%20105215.png)
*Gambar 4.13: Verifikasi CLI psql membuktikan relasi tabel students terbentuk sempurna dan memuat 2 baris rekaman awal mahasiswa.*

![Pemeriksaan status layanan](../assets/Screenshot%202026-09-29%20105548.png)
*Gambar 4.14: Pemeriksaan `docker compose ps`, log `postgres-db`, `pg_isready`, `SELECT version()` (PostgreSQL 16.15), `docker volume ls`, dan `docker system df -v`.*

### 4.5 Pengujian Ketahanan Persistensi Named Volume
Untuk membuktikan persistensi data, ditambahkan baris baru (`31230003`, 'Mahasiswa Tiga'). Seluruh kontainer dan jaringan kemudian dihancurkan menggunakan `docker compose down`, lalu dihidupkan kembali via `docker compose up -d`:

![Uji Persistensi Volume](../assets/Screenshot%202026-09-29%20105403.png)
*Gambar 4.15: Pengujian persistensi volume: record ketiga tersimpan utuh setelah siklus docker compose down dan docker compose up -d.*

### 4.6 Pembuatan Logical Backup dan Audit Integritas SHA-256
Pencadangan basis data dieksekusi melalui skrip `./scripts/backup.sh` menggunakan utility `pg_dump` dengan format custom archive (`-Fc`) serta verifikasi kriptografis:

![Skrip backup.sh](../assets/Screenshot%202026-09-29%20103026.png)
*Gambar 4.16: Isi `scripts/backup.sh`: memuat `.env`, menjalankan `pg_dump --format custom`, lalu membuat checksum SHA-256.*

![Eksekusi Backup dan Checksum](../assets/Screenshot%202026-09-29%20105427.png)
*Gambar 4.17: Eksekusi skrip backup otomatis menghasilkan file dump biner custom (3.4 KB) dan checksum SHA-256 terverifikasi OK.*

### 4.7 Validasi Pemulihan Data (Restore Test) pada Database Terisolasi
Validasi keandalan cadangan diuji menggunakan skrip `./scripts/restore-test.sh` yang memulihkan data ke database baru `labdb_restore_test` tanpa menyentuh database operasional utama:

![Skrip restore-test.sh](../assets/Screenshot%202026-09-29%20103102.png)
*Gambar 4.18: Isi `scripts/restore-test.sh`: verifikasi checksum, membuat ulang database `labdb_restore_test`, `pg_restore`, dan menghitung jumlah baris.*

![Compose down dan up postgres-db](../assets/Screenshot%202026-09-29%20105625.png)
*Gambar 4.19: Siklus `docker compose down` lalu `docker compose up -d postgres-db` serta penghapusan database uji lama sebelum restore test.*

![Validasi Restore Terisolasi](../assets/Screenshot%202026-09-29%20105456.png)
*Gambar 4.20: Uji restore terisolasi ke database labdb_restore_test membuktikan pemulihan 3 record data dengan integritas sempurna.*

### 4.8 Troubleshooting dan Diagnostik

1. **Mekanisme Skip Inisialisasi Script pada Volume Non-Kosong**:
   - *Temuan*: Penambahan berkas SQL baru pada `init/` tidak dieksekusi saat kontainer direstart.
   - *Diagnosis*: Entrypoint PostgreSQL (`docker-entrypoint.sh`) memeriksa direktori `$PGDATA/base`. Jika direktori telah berisi basis data, proses inisialisasi sengaja dilewati (*skipping initialization*) guna mencegah penimpaan data (*overwrite*). Pada fase operasional, perubahan struktur tabel harus dikelola melalui *schema migration tool* (seperti Flyway atau Prisma).
2. **Resolusi Hostname Antar-Kontainer pgAdmin (`postgres-db` vs `localhost`)**:
   - *Temuan*: Mengonfigurasi host `localhost:5432` pada pgAdmin menghasilkan pesan error *connection refused*.
   - *Diagnosis*: Setiap kontainer memiliki *network namespace* terisolasi; `localhost` pada pgAdmin merujuk ke kontainernya sendiri. pgAdmin wajib menggunakan hostname service `postgres-db` yang di-resolve otomatis oleh DNS engine bawaan Docker bridge network `data-net`.
3. **Manajemen Variabel Lingkungan & Mitigasi Kesalahan Penulisan**:
   - *Temuan*: Kesalahan ketik (*typo*) variabel lingkungan pada `.env` dapat memicu penggunaan konfigurasi fallback bawaan yang tidak aman.
   - *Diagnosis*: Docker Compose tidak memvalidasi semantik variabel secara ketat. Mitigasi dilakukan dengan menjalankan `docker compose config` sebelum deployment, membatasi izin berkas via `chmod 600 .env`, serta memasukkan `.env` dan `backup/*.dump` ke `.gitignore` guna mencegah kebocoran kredensial ke Git.

---

## 5. Hasil Pengujian

### 5.1 Hasil Perintah Utama

| Pemeriksaan | Hasil Aktual | Status | Keterangan |
|---|---|---|---|
| Inisialisasi skema | `01-schema.sql` dieksekusi, tabel `students` dan 2 baris awal terbentuk | **Terpenuhi** | Langkah 4.2 |
| `docker compose ps` | `postgres-db` `healthy`, `pgadmin` `Up`, port hanya pada `127.0.0.1` | **Terpenuhi** | Langkah 4.4 |
| `SELECT version();` | PostgreSQL `16.15` on x86_64-pc-linux-musl | **Terpenuhi** | Langkah 4.4 |
| Dashboard pgAdmin | Server *PostgreSQL Bab 5* terdaftar otomatis | **Terpenuhi** | Langkah 4.3 |
| Uji persistensi volume | Baris ketiga tetap ada setelah `down` lalu `up -d` | **Terpenuhi** | Langkah 4.5 |
| `scripts/backup.sh` | Dump custom 3.4 KB dan checksum SHA-256 `OK` | **Terpenuhi** | Langkah 4.6 |
| `scripts/restore-test.sh` | Restore ke `labdb_restore_test` berisi 3 baris | **Terpenuhi** | Langkah 4.7 |

---

## 6. Threat Statement

- **Aset yang Dilindungi**: Data tabel `students` pada volume `pg-data`, kredensial PostgreSQL dan pgAdmin di `.env`, berkas cadangan `backup/*.dump` beserta checksum-nya.
- **Aktor Ancaman**: Penyerang jaringan yang memindai port basis data, pengguna lokal atau repositori Git yang dapat membaca `.env` dan berkas dump, serta penyerang aplikasi yang memanfaatkan SQL Injection.
- **Jalur Serangan**:
  1. *Brute force port 5432*: bila port dipublikasikan ke `0.0.0.0`, basis data dapat diserang dari luar host.
  2. *Kebocoran kredensial dan dump*: `.env` atau `backup/*.dump` yang ter-commit memberi akses penuh ke data.
  3. *Hak akses berlebih*: aplikasi memakai superuser `labuser` sehingga SQL Injection berdampak pada seluruh basis data.
- **Dampak**: Pencurian atau manipulasi data mahasiswa, hilangnya data permanen bila volume terhapus tanpa cadangan teruji, serta gangguan ketersediaan layanan.

---

## 7. Analisis

### 7.1 Analisis Risiko Keamanan dan Operasional

1. **Risiko Kredensial Plaintext pada File Compose**: Menyimpan kata sandi secara mentah pada berkas konfigurasi rentan terbaca via `docker inspect` atau riwayat repositori Git. Kredensial produksi wajib disuntikkan melalui *Docker Secrets* (`_FILE` convention) atau Secret Manager terenkripsi (HashiCorp Vault).
2. **Paparan Port Database Host (Port Binding 5432)**: Memublikasikan port 5432 ke `0.0.0.0` membuka permukaan serangan terhadap brute force eksternal. Praktikum memitigasinya dengan membatasi binding ke loopback `127.0.0.1:5432`. Pada arsitektur produksi, port database seharusnya diisolasi murni di jaringan privat tanpa published port ke host (*Zero Trust*).
3. **Radius Ledakan Superuser & Prinsip Least Privilege**: Menjalankan koneksi aplikasi menggunakan superuser `labuser` memperluas *blast radius* jika terjadi SQL Injection. Standar DevSecOps mewajibkan pemisahan peran: user DDL untuk migrasi skema dan user DML dengan hak akses terbatas (hanya SELECT/INSERT/UPDATE) untuk aplikasi runtime.
4. **Bahaya Kehilangan Data via `docker compose down -v`**: Flag `-v` menghapus seluruh *named volume* secara permanen tanpa konfirmasi. Tanpa strategi pencadangan otomatis di luar host, eksekusi perintah ini mengakibatkan bencana hilangnya data secara permanen (*catastrophic data loss*).

### 7.2 Jawaban Evaluasi dan Latihan Mandiri

1. **Mengapa init script tidak dijalankan ulang saat volume lama masih ada?**  
   *Jawaban*: Skrip entrypoint resmi PostgreSQL (`docker-entrypoint.sh`) memeriksa apakah direktori klaster `$PGDATA/base` telah memiliki data. Jika direktori tersebut tidak kosong, proses inisialisasi pada `/docker-entrypoint-initdb.d/` sengaja dilewati guna melindungi integritas data eksisting dari bahaya penimpaan (*overwrite*) atau benturan skema (*constraint violation*). Evolusi skema lanjutan harus dikelola menggunakan alat migrasi database terkelola (seperti Flyway, Liquibase, atau Prisma).
2. **Apa risiko menaruh password database pada docker-compose.yml?**  
   *Jawaban*: Menaruh password secara mentah (*hardcoded plaintext*) pada `docker-compose.yml` berisiko membocorkan kredensial ke riwayat repositori Git publik (*commit history*), dapat dibaca oleh pengguna non-root lokal melalui perintah `docker inspect` atau `docker compose config`, terekspos pada log CI/CD, serta menyulitkan proses rotasi kata sandi. Praktik aman mewajibkan penggunaan berkas `.env` berizin ketat (`chmod 600`) atau *Docker Secrets*.
3. **Bagaimana cara membuktikan backup dapat dipulihkan?**  
   *Jawaban*: Keberadaan berkas dump belum membuktikan pemulihan dapat berhasil (*untested backup is not a backup*). Pembuktian wajib dilakukan melalui *restore drill* terisolasi: (1) Validasi integritas berkas via checksum hash SHA-256 (`sha256sum --check`); (2) Eksekusi `pg_restore` ke database uji terpisah (`labdb_restore_test`); (3) Verifikasi kuantitatif jumlah baris record (`SELECT COUNT(*)`); (4) Verifikasi kualitatif struktur skema dan constraint; serta (5) Pengukuran durasi pemulihan terhadap target RTO.
4. **Apa bedanya logical backup pg_dump dan backup filesystem volume mentah?**  
   *Jawaban*:  
   - **Logical Backup (`pg_dump`)**: Mengekstrak struktur DDL dan data DML ke dalam berkas SQL atau arsip custom (`-Fc`). Bersifat sangat portabel lintas platform/versi PostgreSQL, mendukung kompresi hemat ruang, dan memungkinkan pemulihan parsial (per-tabel), namun proses pemulihan lebih lambat pada basis data skala terabyte.  
   - **Backup Filesystem Mentah (Physical/Raw Volume)**: Menyalin blok direktori `$PGDATA` langsung (snapshot volume/EBS). Pemulihannya sangat cepat pada skala masif, namun berisiko korupsi jika diambil saat DB aktif tanpa WAL archiving konsisten (*crash-inconsistent*), terikat kaku pada arsitektur CPU dan versi PostgreSQL yang identik, serta tidak mendukung pemulihan granular.
5. **Apa dampak docker compose down -v terhadap database?**  
   *Jawaban*: Opsi `-v` (*volumes*) memerintahkan Docker Compose untuk menghapus seluruh kontainer, jaringan, dan **menghapus secara permanen seluruh named volume yang terdaftar** (`pg-data` dan `pgadmin-data`). Seluruh data transaksional, tabel skema, dan konfigurasi server akan musnah seketika dari storage host tanpa dialog konfirmasi. Jika dieksekusi di produksi tanpa cadangan eksternal teruji, tindakan ini memicu bencana kehilangan data fatal (*unrecoverable data loss*).

---

## 8. Tindak Lanjut

Rekomendasi perbaikan untuk lingkungan produksi:

1. **Manajemen Kredensial via Docker Secrets / Vault**: Gantikan variabel environment plaintext dengan Docker Secrets (`_FILE` convention) atau HashiCorp Vault dengan rotasi berkala.
2. **Pencadangan Kontinu 3-2-1 & WAL Archiving (PITR)**: Terapkan *Write-Ahead Log (WAL) archiving* menggunakan `pgBackRest` ke cloud object storage (S3/MinIO) terenkripsi guna mendukung pemulihan *Point-in-Time Recovery* (PITR) sesuai target RPO/RTO.
3. **Database Connection Pooling (PgBouncer)**: Pasang PgBouncer sebagai connection pooler untuk mengoptimalkan alokasi memori dan mencegah *connection starvation* akibat lonjakan beban mikroservis.
4. **Enkripsi End-to-End & Storage at Rest**: Wajibkan enkripsi TLS penuh pada koneksi client-database (`ssl=on`) dan terapkan enkripsi blok penyimpanan fisik pada host.
5. **Otomasi Disaster Recovery Drill**: Integrasikan skrip pengujian restore otomatis berkala pada pipeline CI/CD untuk memastikan integritas cadangan secara berkelanjutan.

---

## 9. Kesimpulan

Praktikum Bab 5 membuktikan keberhasilan orkestrasi layanan basis data PostgreSQL 16 Alpine dan pgAdmin 4 menggunakan Docker Compose dengan arsitektur berorientasi ketahanan (*resilience*) dan tata kelola DevSecOps. Mekanisme otomasi inisialisasi skema `/docker-entrypoint-initdb.d/` sukses mengeksekusi DDL/DML awal saat volume pertama kali dibuat, sementara *Docker Named Volume* (`pg-data`) terbukti menjamin persistensi data melintasi siklus `docker compose down` dan `up -d`. Keandalan stack diperkuat oleh healthcheck `pg_isready` dengan sinkronisasi dependensi `service_healthy`. Prosedur pencadangan logis `pg_dump -Fc` terverifikasi aman melalui audit hash SHA-256 dan berhasil diuji pemulihannya secara terisolasi ke database `labdb_restore_test` dengan integritas 100%. Dari sisi DevSecOps, isolasi jaringan privat `data-net`, restriksi port binding ke loopback `127.0.0.1`, perlindungan hak akses `.env` (`chmod 600`), mitigasi risiko `down -v`, serta perancangan pemisahan hak akses superuser telah meletakkan fondasi operasional database yang aman dan andal sesuai standar industri.

---

## 10. Referensi

1. Ferry Astika Saputra, "Bab 5 — Database Service di Docker: PostgreSQL," repository DevSecOps PENS, `bab-05.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-05.md
2. Docker Hub, *postgres Official Image* (inisialisasi `/docker-entrypoint-initdb.d`).
3. PostgreSQL Documentation, *pg_dump*, *pg_restore*, dan *pg_isready*.
4. pgAdmin Documentation, *Container Deployment* (`servers.json`).
5. OWASP, *Database Security Cheat Sheet*.
