# LAPORAN PRAKTIKUM BAB 8
## Docker Security: Hardening, Secrets, Trivy, dan Private Registry

**Nama**: Mohammad Affan Hendi Firmansyah  
**NIM**: 3126640049  
**Kelas**: 1 IT-B S.Tr.Lj  
**Tanggal pelaksanaan**: 17 November 2026  

---

## 1. Tujuan Praktikum

Praktikum Bab 8 bertujuan agar mahasiswa mampu:

1. Menerapkan hardening runtime: non-root, read-only rootfs, drop capability, `no-new-privileges`, limit CPU/memory/PID.
2. Mengelola secret melalui file mount, bukan image atau environment variable.
3. Memindai image dengan Trivy (vuln, secret, misconfig), membuat SBOM CycloneDX, dan menerapkan security gate.
4. Menjalankan private registry dengan TLS dan autentikasi.
5. Menguji kontrol dengan negative test.

---

## 2. Dasar Teori Singkat

| Konsep | Penjelasan |
|---|---|
| Multi-stage build | Dependency dipasang pada stage `builder`; stage `runtime` hanya menyalin venv dan kode aplikasi. |
| Non-root user | Proses berjalan sebagai UID/GID 10001 sehingga dampak kompromi lebih kecil. |
| Read-only rootfs + tmpfs | Filesystem root tidak dapat ditulis; hanya `/tmp` (tmpfs `noexec,nosuid`) yang writable. |
| `cap_drop: ALL` | Seluruh Linux capability dihapus (`CapEff` = 0). |
| `no-new-privileges` | Mencegah proses menaikkan hak akses melalui setuid/setcap. |
| Docker secret (file) | Secret muncul di `/run/secrets/<nama>`, tidak tersimpan di layer image maupun `docker inspect`. |
| Trivy gate | Gagal (exit 1) bila ada HIGH/CRITICAL yang sudah ada fix (`--ignore-unfixed`). |
| SBOM | Daftar komponen image (CycloneDX) untuk audit rantai pasok. |
| Registry TLS + htpasswd | Registry hanya melayani HTTPS dan meminta kredensial bcrypt. |

Scanner tidak menggantikan triage: severity bukan otomatis risiko aktual, dan image yang sama dapat memperoleh temuan baru ketika database vulnerability diperbarui.

---

## 3. Alat dan Lingkungan

| Komponen | Spesifikasi |
|---|---|
| **Host OS** | Windows 11 dengan WSL2 dan Docker Desktop |
| **Distribusi Linux** | Ubuntu 26.04 LTS (*Resolute Raccoon*) |
| **Pengguna Eksekusi** | `affan` (non-root) |
| **Direktori Kerja** | `~/docker-lab/bab-8` |
| **Aplikasi** | Image `pens-web:1.0` (multi-stage, base Debian 13.7), Flask `3.1.3`, Gunicorn `26.1.0`, user `10001:10001` |
| **Private Registry** | `registry:3.1.1` dengan TLS *self-signed* (RSA 3072, SAN `localhost`, `127.0.0.1`) dan autentikasi `htpasswd` bcrypt |
| **Scanner** | Trivy `0.74.0` (vulnerability, secret, misconfiguration, SBOM CycloneDX) |
| **Jaringan & Volume** | Network `bab-8_app-net`, `bab-8_registry-net`; volume `bab-8_registry-data` |
| **Port Host** | `127.0.0.1:8088` (aplikasi) dan `127.0.0.1:5000` (registry) |
| **Skrip Pendukung** | `generate-registry-assets.sh`, `verify-hardening.sh`, `scan-image.sh`, `push-registry.sh` |

---

## 4. Langkah Praktikum dan Troubleshooting

### 4.1 Penyiapan Direktori

```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
touch reports/.gitkeep
```

![Pembuatan struktur direktori](../assets/Screenshot%202026-11-17%20065855.png)
*Gambar 4.1: Pembuatan struktur direktori `~/docker-lab/bab-8` dan berkas `reports/.gitkeep`.*

### 4.2 Pembuatan Berkas Konfigurasi

Berkas yang dibuat sesuai cheatsheet: `.env.example`, `.gitignore`, `.dockerignore`, `app/requirements.txt`, `app/app.py`, `app/Dockerfile`, `secrets/app_secret.txt.example`, `compose.yaml`, dan empat script di `scripts/`.

![env](../assets/Screenshot%202026-11-17%20065924.png)
*Gambar 4.2: Isi berkas `.env.example` (credential sintetis lab).*

![gitignore](../assets/Screenshot%202026-11-17%20065955.png)
*Gambar 4.3: Isi berkas `.gitignore` (mengecualikan `.env`, secret, key, laporan).*

![dockerignore](../assets/Screenshot%202026-11-17%20070027.png)
*Gambar 4.4: Isi berkas `.dockerignore` (secret/registry/reports tidak masuk build context).*

![req](../assets/Screenshot%202026-11-17%20070116.png)
*Gambar 4.5: Isi berkas `app/requirements.txt` (Flask 3.1.3, gunicorn 26.1.0 dipin).*

![app](../assets/Screenshot%202026-11-17%20070210.png)
*Gambar 4.6: Isi berkas `app/app.py` (hanya melaporkan keberadaan secret, bukan nilainya).*

![dockerfile](../assets/Screenshot%202026-11-17%20070241.png)
*Gambar 4.7: Isi berkas `app/Dockerfile` (multi-stage, `USER 10001:10001`).*

![compose](../assets/Screenshot%202026-11-17%20071401.png)
*Gambar 4.8: Isi berkas `compose.yaml` (hardening runtime).*

![Template secret](../assets/Screenshot%202026-11-17%20070404.png)
*Gambar 4.9: Template `secrets/app_secret.txt.example` beserta perintah pembuatan secret acak dengan `openssl rand -hex 32`.*

![compose.yaml layanan app](../assets/Screenshot%202026-11-17%20071442.png)
*Gambar 4.10: Cuplikan `compose.yaml` layanan `app`: user 10001, `read_only`, tmpfs `noexec,nosuid`, `cap_drop: ALL`, `no-new-privileges`, serta limit PID, CPU, dan memori.*

![Skrip generate-registry-assets.sh](../assets/Screenshot%202026-11-17%20071539.png)
*Gambar 4.11: Skrip `scripts/generate-registry-assets.sh` untuk membuat sertifikat dan htpasswd registry dengan `umask 077`.*

![Skrip scan-image.sh](../assets/Screenshot%202026-11-17%20071614.png)
*Gambar 4.12: Skrip `scripts/scan-image.sh` yang menyimpan image ke arsip tar lalu memindainya dengan Trivy.*

![Skrip push-registry.sh](../assets/Screenshot%202026-11-17%20071702.png)
*Gambar 4.13: Skrip `scripts/push-registry.sh` yang menolak push bila `reports/gate-status.txt` bukan `PASS`.*

![Skrip verify-hardening.sh](../assets/Screenshot%202026-11-17%20071740.png)
*Gambar 4.14: Skrip `scripts/verify-hardening.sh` berisi rangkaian negative test hardening runtime.*

Aktivasi konfigurasi lokal:

```bash
cp .env.example .env
chmod 600 .env
```

### 4.3 Pembuatan Secret, Sertifikat, dan Akun Registry

```bash
openssl rand -hex 32 > secrets/app_secret.txt
chmod 600 secrets/app_secret.txt
./scripts/generate-registry-assets.sh
```

![Secret dan aset registry dibuat](../assets/Screenshot%202026-11-17%20071924.png)
*Gambar 4.15: Pembuatan secret aplikasi serta sertifikat TLS dan htpasswd registry melalui `generate-registry-assets.sh`.*

Output `[PASS] Sertifikat dan htpasswd berhasil dibuat.` menandakan sertifikat self-signed (SAN `localhost`, `127.0.0.1`, RSA 3072) dan htpasswd bcrypt berhasil dibuat.

### 4.4 Memercayai CA Registry pada Docker Engine

Pada WSL 2 terdapat dua kendala: percobaan `sudo` pertama gagal autentikasi (salah password), dan perintah rootless `systemctl --user restart docker` gagal karena `docker.service` tidak ada (Docker berjalan melalui Docker Desktop, bukan Engine native).

![Trust CA registry](../assets/Screenshot%202026-11-17%20072202.png)
*Gambar 4.16: Penyalinan CA registry ke trust store Docker beserta kendala `sudo` dan `systemctl --user` pada WSL 2.*

Sertifikat tetap disalin ke `/etc/docker/certs.d/localhost:5000/ca.crt` dan `~/.config/docker/certs.d/...`. Karena Docker Desktop, trust store yang relevan adalah `~/.docker/certs.d/localhost:5000/ca.crt` disertai restart Docker Desktop.

### 4.5 Build dan Menjalankan Runtime

```bash
docker compose build --pull app
docker compose up -d app registry
docker compose ps
```

![Build image](../assets/Screenshot%202026-11-17%20072343.png)
*Gambar 4.17: Build image `pens-web:1.0` secara multi-stage dengan `docker compose build --pull app`.*

Build selesai dalam 39,2 detik. Image `pens-web:1.0` dibangun dengan dua stage (`builder` dan `runtime`).

![Compose up awal](../assets/Screenshot%202026-11-17%20073532.png)
*Gambar 4.18: `docker compose up -d app registry`: app healthy, tetapi registry terus *Restarting* dan `curl` ke port 8088 gagal tersambung.*

![Konfigurasi lengkap layanan app](../assets/Screenshot%202026-11-17%20073940.png)
*Gambar 4.19: Konfigurasi lengkap layanan `app` termasuk port `127.0.0.1:8088:8080` dan healthcheck ke `/health`.*

#### 4.5.1 Troubleshooting Registry dan Akses Port

Setelah stack berjalan, aplikasi belum dapat diakses dari host dan registry terus restart. Langkah diagnosis yang dilakukan:

![Status compose dan curl gagal](../assets/Screenshot%202026-11-17%20075159.png)
*Gambar 4.20: Status `docker compose ps` setelah restart; aplikasi masih *health: starting* dan port 8088 belum dapat dijangkau.*

![Pemeriksaan mapping port](../assets/Screenshot%202026-11-17%20075600.png)
*Gambar 4.21: Pemeriksaan mapping port `127.0.0.1:8088:8080` pada `compose.yaml`.*

![Docker Desktop container stats](../assets/Screenshot%202026-11-17%20075839.png)
*Gambar 4.22: Tampilan Docker Desktop: `app-1` berjalan (61,73 MB / 256 MB) sedangkan `registry-1` belum berjalan.*

![Registry panic htpasswd](../assets/Screenshot%202026-11-17%20080643.png)
*Gambar 4.23: Log registry: `panic: unable to configure authorization (htpasswd): open /auth/htpasswd: permission denied`.*

![Compose ps dan curl ulang](../assets/Screenshot%202026-11-17%20081241.png)
*Gambar 4.24: Pengecekan ulang `docker compose ps` dan `curl`; koneksi ke port 8088 masih ditolak.*

![Verifikasi port dan restart stack](../assets/Screenshot%202026-11-17%20081514.png)
*Gambar 4.25: Verifikasi `docker compose config` (port 8088 dan 5000 hanya pada 127.0.0.1) lalu `down`/`up` ulang; registry kembali *Restarting*.*

![Izin berkas dan log registry](../assets/Screenshot%202026-11-17%20081851.png)
*Gambar 4.26: Daftar izin berkas proyek dan log registry yang gagal membaca `/certs/domain.key` (*permission denied*).*

![Log registry dan app](../assets/Screenshot%202026-11-17%20081912.png)
*Gambar 4.27: Lanjutan log: registry fatal pada `domain.key`; app Gunicorn 26.1.0 berjalan dan `/health` merespons 200.*

![Perbaikan izin dan restart registry](../assets/Screenshot%202026-11-17%20082239.png)
*Gambar 4.28: Perbaikan izin baca dengan `chmod -R a+rX registry/ secrets/` lalu `docker compose restart registry`; registry kini Up.*

![Response aplikasi berhasil](../assets/Screenshot%202026-11-17%20082547.png)
*Gambar 4.29: `curl` ke `http://127.0.0.1:8088/` akhirnya berhasil mengembalikan JSON aplikasi.*

### 4.6 Verifikasi Response Aplikasi

```bash
curl --fail --silent --show-error http://127.0.0.1:8088/ | python3 -m json.tool
```

![Response aplikasi](../assets/Screenshot%202026-11-17%20082730.png)
*Gambar 4.30: Response JSON aplikasi menunjukkan `uid`/`gid` 10001 dan `secret_mounted: true`.*

Response menunjukkan `uid` = `gid` = `10001` dan `secret_mounted: true`.

### 4.7 Negative Test Hardening

```bash
./scripts/verify-hardening.sh
```

![verify-hardening percobaan pertama](../assets/Screenshot%202026-11-17%20082849.png)
*Gambar 4.31: Percobaan pertama `verify-hardening.sh`: 10 kontrol PASS, tetapi kontrol registry FAIL (status anonim `000`).*

![Diagnosis kontrol registry](../assets/Screenshot%202026-11-17%20083754.png)
*Gambar 4.32: Diagnosis kontrol registry: potongan skrip, `curl` ke `https://127.0.0.1:5000/v2/` gagal tersambung, serta status dan log registry.*

![verify-hardening PASS](../assets/Screenshot%202026-11-17%20084748.png)
*Gambar 4.33: Hasil akhir `verify-hardening.sh`: seluruh 11 kontrol hardening PASS.*

| No. | Kontrol | Hasil |
|---:|---|---|
| 1 | Proses berjalan UID 10001 | PASS |
| 2 | Penulisan ke root filesystem ditolak | PASS |
| 3 | tmpfs `/tmp` dapat dipakai | PASS |
| 4 | `CapEff` = `0000000000000000` | PASS |
| 5 | `NoNewPrivs` = 1 | PASS |
| 6 | Secret tersedia sebagai file read-only | PASS |
| 7 | Secret tidak ada sebagai env `APP_SECRET` | PASS |
| 8 | Docker socket tidak terpasang | PASS |
| 9 | Limit memory, CPU, PID, dan read-only rootfs aktif | PASS |
| 10 | Health endpoint merespons sukses | PASS |
| 11 | Registry menolak akses anonim dengan HTTP 401 | PASS (setelah perbaikan, lihat 4.9) |

Total kontrol terverifikasi: **11**.

### 4.8 Trivy, SBOM, dan Security Gate

```bash
./scripts/scan-image.sh
cat reports/gate-status.txt
sha256sum --check reports/SHA256SUMS
```

![Trivy gagal no space left](../assets/Screenshot%202026-11-17%20084913.png)
*Gambar 4.34: Percobaan pertama `scan-image.sh` gagal karena unduhan Trivy DB kehabisan ruang disk (`no space left on device`).*

![Trivy mengunduh database](../assets/Screenshot%202026-11-17%20085152.png)
*Gambar 4.35: Trivy mengunduh vulnerability database dan memindai image `pens-web:1.0`.*
![Gate BLOCKED](../assets/Screenshot%202026-11-17%20085224.png)
*Gambar 4.36: Security gate berstatus `BLOCKED` karena ada temuan HIGH/CRITICAL yang dapat diperbaiki.*

Log memperlihatkan Trivy 0.74.0 mendeteksi OS Debian 13.7 (87 paket) dan paket Python, lalu gate memberi `[BLOCKED] Temuan HIGH/CRITICAL yang dapat diperbaiki terdeteksi.` `gate-status.txt` berisi `BLOCKED`.

`sha256sum --check reports/SHA256SUMS` gagal (`No such file or directory`) karena script berhenti (`exit 1`) sebelum tahap pembuatan checksum. Ini konsisten dengan desain: checksum hanya dibuat bila gate lulus.

Sesuai prosedur cheatsheet, status gate tidak diubah manual. Tindak lanjut yang benar adalah meninjau `reports/trivy-gate.txt`, memperbarui base image atau dependency, membangun ulang, lalu memindai ulang.

### 4.9 Pengujian Private Registry

```bash
curl --silent --output /dev/null --write-out 'HTTP %{http_code}\n' \
  --cacert registry/certs/domain.crt https://localhost:5000/v2/
```

![Registry menolak anonim](../assets/Screenshot%202026-11-17%20085258.png)
*Gambar 4.37: Registry menolak akses anonim dengan `HTTP 401` melalui TLS yang tervalidasi.*

Hasil `HTTP 401`: TLS tervalidasi dengan sertifikat lab dan registry menolak akses tanpa kredensial. Script `push-registry.sh` **tidak dijalankan** karena gate masih `BLOCKED`, sehingga push, pull, katalog, dan digest belum dibuktikan.

### 4.10 Kotak Perintah I dan J

Pembuktian secret tidak ada di image (`docker history`, `docker run ... test ! -e /run/secrets/app_secret`) dan cleanup (`docker compose --profile tools down --volumes --remove-orphans`) **belum didokumentasikan** pada praktikum ini.

### 4.11 Troubleshooting dan Diagnostik

Masalah yang muncul selama praktikum, beserta diagnosis dan perbaikannya:

| Gejala | Diagnosis | Tindakan korektif |
|---|---|---|
| `curl http://127.0.0.1:8088/` gagal `Could not connect to server`; `docker compose ps` hanya menampilkan `8080/tcp` tanpa mapping host | Port tidak terpublikasi ke host. `docker compose config` menunjukkan `ports` benar (`host_ip 127.0.0.1`, `published 8088`), sehingga penyebabnya ada pada network: `app-net` dan `registry-net` dideklarasikan `internal: true`, dan Docker tidak mempublikasikan port untuk container yang hanya terhubung ke network internal. | Memberi akses network non-internal pada service yang perlu dijangkau host (atau membuat network publikasi terpisah). Setelah itu `curl` ke port 8088 berhasil (4.6). |
| Registry berstatus `Restarting`; log `panic: unable to configure authorization (htpasswd): open /auth/htpasswd: permission denied` lalu `open /certs/domain.key: permission denied` | Script membuat `htpasswd` dan `domain.key` dengan mode 600 milik user host. Proses registry berjalan non-root di dalam container sehingga tidak dapat membaca berkas pada bind mount. | `chmod -R a+rX registry/ secrets/` lalu `docker compose restart registry`. Registry `Up`, log menampilkan `configured "htpasswd" access controller`. |
| `verify-hardening.sh`: `[FAIL] Registry memberi status anonim 000` | Kode `000` berarti koneksi gagal (bukan respons HTTP). `curl -v` ke `127.0.0.1:5000` menunjukkan `Connection refused` karena port registry belum terpublikasi. | Masalah port dan permission di atas diperbaiki; hasil ulang `HTTP 401` dan 11 kontrol PASS. |
| Trivy: `no space left on device` saat mengunduh `trivy-db` (134 MiB) | Direktori sementara Trivy berupa tmpfs `size=64m` (`/tmp` pada service `trivy`) lebih kecil dari arsip database. | Memperbesar tmpfs service `trivy` (atau memakai volume `trivy-cache`), lalu mengulang scan; database berhasil diunduh. |
| `sha256sum --check` gagal `No such file` | `SHA256SUMS` dibuat setelah gate lulus; gate `BLOCKED` sehingga script berhenti. | Bukan bug: selesaikan temuan gate, bangun ulang, scan ulang. |
| Log aplikasi `Control server error: Read-only file system: '/home/appuser'` | Gunicorn 26 mencoba membuat control socket di home directory (`--no-create-home`, rootfs read-only). Bukan fatal: worker tetap menerima request dan `/health` merespons 200. | Dapat diredam dengan mengarahkan lokasi control socket ke `/tmp`, tanpa melonggarkan read-only rootfs. |

---

## 5. Hasil Pengujian

### 5.1 Ringkasan Hasil

Praktikum Bab 8 membangun aplikasi Flask (`pens-web:1.0`) dengan prinsip *container hardening*, memisahkan secret dari image, memindai image dengan **Trivy** sebagai security gate, dan menyiapkan **private registry** dengan TLS serta autentikasi `htpasswd` bcrypt. Trivy memindai arsip image (`docker image save`) sehingga tidak perlu mount `/var/run/docker.sock`.

Hasil akhir praktikum:

| No. | Target | Status |
|---:|---|---|
| 1 | Build multi-stage image non-root (UID 10001) | **PASS** |
| 2 | Runtime hardening (read-only rootfs, `cap_drop: ALL`, `no-new-privileges`, limit resource) | **PASS** |
| 3 | Secret dipasang sebagai file `/run/secrets/app_secret`, bukan env var | **PASS** |
| 4 | `verify-hardening.sh` | **PASS** (11 dari 11 kontrol) |
| 5 | Registry TLS menolak akses anonim (HTTP 401) | **PASS** |
| 6 | Trivy security gate | **BLOCKED** (ada temuan HIGH/CRITICAL yang sudah punya perbaikan) |
| 7 | Push ke private registry | **Tidak dijalankan** (diblokir gate, sesuai desain) |

Gate berstatus `BLOCKED` adalah perilaku yang benar: `push-registry.sh` menolak mempromosikan image yang belum lulus gate. Status gate tidak diubah secara manual.

### 5.2 Verifikasi dan Skenario Pengujian

| No. | Kontrol | Evidence | Hasil |
|---:|---|---|:---:|
| 1 | User non-root | Response `uid` 10001; `verify-hardening.sh` | PASS |
| 2 | Read-only rootfs | `touch /unauthorized-write` ditolak | PASS |
| 3 | Writable path terkontrol | `/tmp` tmpfs dapat ditulis | PASS |
| 4 | Capability | `CapEff` bernilai nol | PASS |
| 5 | Privilege escalation | `NoNewPrivs` = 1 | PASS |
| 6 | Secret injection | File ada, tidak ada env `APP_SECRET` | PASS |
| 7 | Docker socket | Tidak terpasang | PASS |
| 8 | Resource limit | Memory, CPU, PID aktif | PASS |
| 9 | Healthcheck | Container `healthy`, `/health` 200 | PASS |
| 10 | Scan lengkap (JSON, SBOM, config, secret) | Berhenti sebelum checksum karena gate gagal | Parsial |
| 11 | Security gate | `gate-status.txt` = `BLOCKED` | FAIL (BLOCKED) |
| 12 | TLS registry | `curl --cacert` berhasil | PASS |
| 13 | Autentikasi registry | HTTP 401 anonim | PASS |
| 14 | Distribusi (push/pull/katalog/digest) | Tidak dijalankan karena gate | Belum diuji |

---

## 6. Threat Statement

- **Aset yang Dilindungi**: Image `pens-web:1.0` dan rantai pasoknya, secret aplikasi `secrets/app_secret.txt`, kunci privat dan sertifikat registry, berkas `htpasswd`, serta laporan scan dan status gate sebagai evidence.
- **Aktor Ancaman**: Penyerang yang mengeksploitasi aplikasi Flask, pengguna lokal yang dapat membaca berkas proyek, pihak yang mencoba mendorong image tidak terverifikasi ke registry, serta dependensi atau base image yang mengandung CVE.
- **Jalur Serangan**:
  1. *Container escape/privilege escalation*: proses root, capability berlebih, atau Docker socket yang terpasang memberi jalan menuju host.
  2. *Kebocoran secret*: secret yang dimasukkan ke image atau environment variable terbaca melalui `docker history`/`docker inspect`.
  3. *Distribusi image rentan*: image dengan temuan HIGH/CRITICAL dipromosikan ke registry tanpa melewati security gate.
  4. *Akses registry tanpa izin*: registry tanpa TLS atau autentikasi memungkinkan pembacaan atau penimpaan image.
- **Dampak**: Kompromi host, kebocoran kredensial, tersebarnya image rentan ke lingkungan lain, dan hilangnya kepercayaan terhadap evidence keamanan.

---

## 7. Analisis

### 7.1 Analisis Risiko Keamanan dan Operasional

* **Scanner bukan jaminan**: image yang sama dapat berubah dari lulus menjadi `BLOCKED` ketika database vulnerability diperbarui; versi Trivy dan waktu scan perlu dicatat.
* **Sertifikat self-signed dan credential `.env`** hanya layak untuk lab. Private key dan htpasswd yang dibuat `chmod a+rX` pada solusi permission lebih longgar dari mode 600 dan memberi akses baca ke semua user lokal; pada lingkungan bersama, gunakan pemilik berkas yang sesuai UID registry atau Docker secret.
* **Basic auth registry** tidak menyediakan otorisasi granular per repository.
* **Hardening harus diuji terhadap fungsi aplikasi**: read-only rootfs menimbulkan galat Gunicorn di atas; kontrol yang ketat tetap membutuhkan penyesuaian jalur tulis paling sempit.
* **Trust CA pada Docker Desktop/WSL** berbeda dari Engine native; menyalin CA ke lokasi yang salah membuat `docker login` gagal `x509`.

### 7.2 Catatan Keterbatasan

Security gate masih `BLOCKED`, sehingga SBOM/checksum, push-pull-katalog-digest, dan pembuktian secret tidak ada di image (Kotak Perintah I) belum didokumentasikan. Langkah tersebut dilanjutkan setelah base image atau dependency diperbarui dan gate berstatus `PASS`.

### 7.3 Jawaban Evaluasi dan Latihan Mandiri

1. **Mengapa `--ignore-unfixed` hanya dipakai pada gate?** Agar gate tidak berhenti pada temuan yang belum punya perbaikan; temuan tersebut tetap tercatat di `trivy-image.json` dan harus ditriase atau diterima dengan dokumentasi.
2. **Apa yang dibuktikan `CapEff` nol?** Proses tidak memiliki Linux capability efektif sehingga operasi privileged (mis. mengubah jaringan, `chown` sembarang) tidak dapat dilakukan meski proses dikompromikan.
3. **Mengapa secret tidak ditaruh di environment variable?** Env var terlihat melalui `docker inspect`, dapat bocor ke proses anak dan log crash; file mount `/run/secrets` hanya dapat dibaca proses yang berwenang.
4. **Mengapa Trivy memindai arsip image, bukan lewat Docker socket?** Mount `docker.sock` ke container setara akses root pada host; arsip `.tar` cukup dan jauh lebih aman.
5. **Mengapa gate `BLOCKED` tidak boleh diedit manual?** Status adalah evidence kontrol; mengeditnya meniadakan fungsi gate dan merusak keterlacakan.

---

## 8. Tindak Lanjut

Rekomendasi untuk lingkungan *production-like*:

1. Gunakan CA terpercaya, nama DNS nyata, dan rotasi sertifikat serta password registry terjadwal.
2. Pin base image dengan digest dan jalankan `scan-image.sh` pada pipeline CI dengan versi Trivy yang dipin.
3. Gunakan secret manager (Vault/Swarm/Kubernetes Secrets) menggantikan file `.env`.
4. Atur kepemilikan berkas registry sesuai UID proses, bukan membuka izin baca bagi semua user.
5. Dokumentasikan triage dan exception (owner, alasan, mitigasi, masa berlaku) untuk CVE yang belum dapat diperbaiki.
6. Simpan laporan scan, SBOM, dan checksum sebagai evidence yang dapat ditelusuri.

---

## 9. Kesimpulan

Praktikum Bab 8 berhasil menerapkan *container hardening* pada aplikasi `pens-web:1.0`: proses berjalan sebagai UID 10001, root filesystem read-only dengan tmpfs `/tmp` yang dibatasi, seluruh capability dihapus, `no-new-privileges` aktif, resource dibatasi, dan secret dipasang sebagai file `/run/secrets/app_secret`. Seluruh 11 kontrol pada `verify-hardening.sh` lulus setelah masalah publikasi port dan izin berkas registry diperbaiki. Private registry juga terbukti hanya melayani HTTPS dan menolak akses anonim dengan HTTP 401.

Trivy security gate berstatus `BLOCKED` karena masih ada temuan HIGH/CRITICAL yang sudah memiliki perbaikan, sehingga image tidak dipromosikan ke registry. Perilaku ini sesuai desain: gate berfungsi sebagai kontrol, bukan formalitas. Tahap berikutnya adalah memperbarui base image atau dependency, memindai ulang hingga gate `PASS`, lalu membuktikan push, pull, dan digest image.

---

## 10. Referensi

1. [NIST SP 800-190 — Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final).
2. [Docker — Building best practices](https://docs.docker.com/build/building/best-practices/).
3. [Docker — Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/).
4. [Docker — Manage secrets in Compose](https://docs.docker.com/compose/how-tos/use-secrets/).
5. [Docker — Verify registry certificates](https://docs.docker.com/engine/security/certificates/).
6. [CNCF Distribution — Deploy a registry](https://distribution.github.io/distribution/about/deploying/).
7. [Trivy — Container image scanning](https://trivy.dev/docs/latest/guide/target/container_image/).
8. [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html).
