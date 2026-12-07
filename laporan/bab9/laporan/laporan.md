# LAPORAN PRAKTIKUM BAB 9
## Identity and Access Management dengan Keycloak di Docker

**Nama**: Mohammad Affan Hendi Firmansyah  
**NIM**: 3126640049  
**Kelas**: 1 IT-B S.Tr.Lj  
**Tanggal pelaksanaan**: 17 November 2026  

---

## 1. Tujuan Praktikum

Praktikum Bab 9 bertujuan agar mahasiswa mampu:

1. Membedakan autentikasi dan otorisasi dalam konteks aplikasi web modern.
2. Menjalankan Keycloak dengan PostgreSQL backend di Docker.
3. Membuat realm, client, user, role, dan group pada Keycloak secara deklaratif (realm import JSON).
4. Menjelaskan Authorization Code Flow dengan PKCE dan struktur JWT.
5. Mengintegrasikan aplikasi Flask dengan login OIDC dan RBAC sederhana, lalu mengujinya dengan negative test.

---

## 2. Dasar Teori Singkat

Identity and Access Management (IAM) memusatkan proses login, session, token, dan kebijakan akses. Tanpa IAM, setiap aplikasi cenderung membuat autentikasi sendiri-sendiri sehingga audit dan kontrol akses menjadi sulit. **Autentikasi** menjawab siapa principal, sedangkan **otorisasi** menentukan tindakan apa yang diperbolehkan pada resource tertentu.

**OpenID Connect (OIDC)** adalah lapisan identitas di atas **OAuth 2.0**. Pada *Authorization Code Flow*, aplikasi tidak pernah menerima password pengguna; aplikasi menerima *authorization code* yang kemudian ditukar dengan token dari identity provider. **PKCE** (`S256`) mencegah authorization code yang dicegat dipakai oleh pihak lain. Redirect URI harus dibatasi secara tepat, tanpa wildcard.

**JWT** membawa claim seperti `sub`, `iss`, `aud`, `exp`, dan role. Resource server wajib memverifikasi signature dengan key dari endpoint JWKS, lalu memeriksa issuer, audience, masa berlaku, dan algoritme. Memecah payload base64 tanpa verifikasi signature adalah kesalahan kritis.

| Konsep | Deskripsi |
|---|---|
| Realm | Tenant terisolasi yang berisi konfigurasi user, role, client, dan policy |
| Client | Aplikasi yang mendelegasikan login ke Keycloak (*confidential* bila mampu menyimpan secret) |
| User | Identitas yang melakukan autentikasi |
| Role | Hak akses yang diberikan ke user atau group (`viewer`, `admin`) |
| Access token | Token untuk mengakses resource/API |
| Refresh token | Token untuk memperoleh access token baru sesuai kebijakan session |

Otorisasi tetap menjadi tanggung jawab resource server pada setiap request, dengan prinsip *default deny*: respons `401` untuk autentikasi tidak valid dan `403` untuk identitas yang dikenali tetapi tidak berwenang.

---

## 3. Alat dan Lingkungan

| Komponen | Spesifikasi |
|---|---|
| **Host OS** | Windows 11 dengan WSL2 dan Docker Desktop |
| **Distribusi Linux** | Ubuntu 26.04 LTS (*Resolute Raccoon*) |
| **Pengguna Eksekusi** | `affan` (non-root) |
| **Direktori Kerja** | `~/docker-lab/bab-09` (project Compose `devsecops-bab09`) |
| **Identity Provider** | `quay.io/keycloak/keycloak:26.7.2` (port `8080` dan management `9000`) |
| **Database Keycloak** | `postgres:17.11-alpine3.24` dengan volume `keycloak-db-data` |
| **Aplikasi** | `devsecops-bab09-flask:1.0` (multi-stage `python:3.11.16-slim`, user `10001:10001`), Flask `3.1.3`, Authlib `1.7.2`, Gunicorn `26.1.0` |
| **Realm** | `devsecops-lab` dengan role `viewer` dan `admin`, client confidential `flask-app` |
| **Jaringan** | `devsecops-bab09_iam-net` |
| **Skrip Pendukung** | `generate-env.sh`, `validate-lab.sh`, `negative-tests.sh` |

---

## 4. Langkah Praktikum dan Troubleshooting

### 4.1 Penyiapan Berkas Proyek

Direktori kerja `~/docker-lab/bab-09` disiapkan dengan `.gitignore` dan `.dockerignore` agar `.env`, laporan, dan cache Python tidak ikut ter-commit maupun masuk ke build context.

![Isi .gitignore](../assets/Screenshot%202026-11-17%20130508.png)
*Gambar 4.1: Aturan `.gitignore`: `.env`, isi `reports/` (kecuali `.gitkeep`), dan cache Python.*

![Isi .dockerignore](../assets/Screenshot%202026-11-17%20130545.png)
*Gambar 4.2: Aturan `.dockerignore`: `.env`, `.git`, `reports`, `realm`, `scripts`, dan cache Python dikecualikan dari build context.*

### 4.2 Konfigurasi Realm Secara Deklaratif

Realm didefinisikan dalam `realm/devsecops-lab-realm.json` agar konfigurasi dapat direview dan diimpor ulang secara konsisten. Registrasi mandiri dan reset password dinonaktifkan, brute force protection diaktifkan, dan masa berlaku token dibatasi.

![Realm devsecops-lab](../assets/Screenshot%202026-11-17%20130646.png)
*Gambar 4.3: Realm `devsecops-lab`: `bruteForceProtected: true`, `accessTokenLifespan` 300 detik, `ssoSessionIdleTimeout` 900 detik, serta role realm `viewer` dan `admin`.*

### 4.3 Aplikasi Flask dengan OIDC

Aplikasi memakai Authlib sebagai client OIDC. Issuer, client ID, dan session secret dibaca dari environment variable, bukan ditulis di kode.

![requirements.txt](../assets/Screenshot%202026-11-17%20130720.png)
*Gambar 4.4: Dependensi aplikasi pada `app/requirements.txt`: Flask 3.1.3, Authlib 1.7.2, dan Gunicorn 26.1.0.*

![app.py](../assets/Screenshot%202026-11-17%20130750.png)
*Gambar 4.5: Cuplikan `app/app.py`: issuer realm `devsecops-lab`, cookie session `HttpOnly`, `SameSite=Lax`, dan masa berlaku 900 detik.*

![Dockerfile aplikasi](../assets/Screenshot%202026-11-17%20130818.png)
*Gambar 4.6: `app/Dockerfile` multi-stage berbasis `python:3.11.16-slim`, user non-root 10001, healthcheck, dan Gunicorn 2 worker.*

### 4.4 Compose Keycloak, PostgreSQL, dan Aplikasi

```bash
docker compose config --services
docker compose config --images
```

![compose.yaml](../assets/Screenshot%202026-11-17%20130850.png)
*Gambar 4.7: Cuplikan `compose.yaml`: service `db` (`postgres:17.11-alpine3.24`) dengan variabel wajib, healthcheck `pg_isready`, network `iam-net`, `no-new-privileges`, `cap_drop: ALL`, serta limit PID dan memori.*

### 4.5 Pembuatan Secret dan Validasi Statis

Credential tidak ditulis manual. `generate-env.sh` membuat `.env` berisi nilai acak (`openssl rand -hex 24`) dengan `umask 077`, dan menolak menimpa `.env` yang sudah ada.

```bash
./scripts/generate-env.sh
ls -l .env
sed -n 's/^\([^=]*\)=.*/\1=<REDACTED>/p' .env
./scripts/validate-lab.sh
```

![Skrip generate-env.sh](../assets/Screenshot%202026-11-17%20130917.png)
*Gambar 4.8: Skrip `scripts/generate-env.sh` membuat password database, admin bootstrap Keycloak, client secret, dan session secret secara acak.*

![Skrip validate-lab.sh](../assets/Screenshot%202026-11-17%20130951.png)
*Gambar 4.9: Skrip `scripts/validate-lab.sh` memeriksa client confidential, hanya Standard Flow, tanpa implicit/direct access grant, redirect URI tepat `http://localhost:5000/callback`, dan PKCE `S256`.*

![Skrip negative-tests.sh](../assets/Screenshot%202026-11-17%20131019.png)
*Gambar 4.10: Skrip `scripts/negative-tests.sh` dengan fungsi `expect_status` untuk membandingkan kode HTTP aktual dengan yang diharapkan.*

![Pembuatan .env](../assets/Screenshot%202026-11-17%20131304.png)
*Gambar 4.11: `.env` berhasil dibuat dengan izin `-rw-------`; isinya ditampilkan dalam bentuk tersamarkan (`<REDACTED>`).*

![Validasi statis dan compose](../assets/Screenshot%202026-11-17%20131343.png)
*Gambar 4.12: `validate-lab.sh` PASS untuk JSON realm dan kebijakan OIDC/RBAC; Compose memuat service `db`, `keycloak`, `app` dengan image `postgres:17.11-alpine3.24`, `quay.io/keycloak/keycloak:26.7.2`, dan `devsecops-bab09-flask:1.0`.*

### 4.6 Menjalankan Stack

```bash
docker compose up -d
docker compose build
docker compose up -d
docker compose ps
```

![Pull image aplikasi gagal](../assets/Screenshot%202026-11-17%20131521.png)
*Gambar 4.13: `docker compose up -d` pertama gagal karena Compose mencoba menarik `devsecops-bab09-flask` dari registry; image tersebut harus dibangun lokal.*

![Build dan port 8080 bentrok](../assets/Screenshot%202026-11-17%20132447.png)
*Gambar 4.14: Image `devsecops-bab09-flask:1.0` berhasil dibangun; `db` healthy, tetapi Keycloak gagal karena port `127.0.0.1:8080` tidak tersedia.*

![Diagnosis port 8080](../assets/Screenshot%202026-11-17%20132749.png)
*Gambar 4.15: `netstat.exe` menunjukkan port 8080 sudah dipakai proses Windows PID 19928; penghapusan binding `127.0.0.1` tidak menyelesaikan bentrok port.*

![compose ps setelah Keycloak berjalan](../assets/Screenshot%202026-11-17%20133053.png)
*Gambar 4.16: Keycloak `Up` pada port 8080 dan 9000, `db` healthy, tetapi `app` berstatus `Restarting`.*

![compose ps app restarting](../assets/Screenshot%202026-11-17%20133325.png)
*Gambar 4.17: Dua menit kemudian `app` masih `Restarting (3)`.*

![Log aplikasi ModuleNotFoundError](../assets/Screenshot%202026-11-17%20133447.png)
*Gambar 4.18: Log `app`: `ModuleNotFoundError: No module named 'requests'` saat mengimpor `authlib.integrations.flask_client`, sehingga Gunicorn berhenti dengan `Worker failed to boot`.*

### 4.7 Troubleshooting dan Diagnostik

| Gejala | Diagnosis | Tindakan |
|---|---|---|
| `pull access denied for devsecops-bab09-flask` | Image aplikasi hanya ada sebagai definisi `build`, bukan di registry. `docker compose up` mencoba menarik image sebelum dibangun. | Menjalankan `docker compose build` terlebih dahulu (atau `docker compose up -d --build`). Image berhasil dibangun dalam 2,7 detik. |
| Keycloak gagal: `ports are not available: exposing port TCP 127.0.0.1:8080` | `netstat.exe -ano` menunjukkan port 8080 di Windows sudah `LISTENING` oleh PID 19928, sehingga Docker Desktop tidak dapat meneruskan port. | Menghentikan proses yang memakai port 8080 atau memindahkan port Keycloak. Pada percobaan berikutnya Keycloak berhasil `Up` di port 8080; langkah penghentian prosesnya belum terdokumentasi. |
| Binding `127.0.0.1` dihapus dengan `sed -i 's/127.0.0.1://g' compose.yaml` | Perubahan ini tidak menyelesaikan bentrok port, justru membuat Keycloak terpublikasi di `0.0.0.0:8080` dan `0.0.0.0:9000`, termasuk port management. | Mengembalikan binding `127.0.0.1:` pada `compose.yaml` setelah penyebab bentrok port diatasi. |
| `app` terus `Restarting`; log `ModuleNotFoundError: No module named 'requests'` | Integrasi Flask milik Authlib (`authlib.integrations.flask_client`) membutuhkan paket `requests`, tetapi paket ini tidak tercantum di `requirements.txt` sehingga tidak terpasang di image. | Menambahkan `requests` (versi dipin) ke `app/requirements.txt`, lalu `docker compose build app` dan `docker compose up -d`. Perbaikan ini belum dijalankan pada sesi praktikum. |

---

## 5. Hasil Pengujian

### 5.1 Hasil Perintah Utama

| Pemeriksaan | Hasil Aktual | Status | Keterangan |
|---|---|---|---|
| Pembuatan `.env` | `.env` dibuat dengan izin `600`, semua nilai acak | **Terpenuhi** | Langkah 4.5 |
| `validate-lab.sh` | `PASS: JSON realm dan kebijakan OIDC/RBAC valid` | **Terpenuhi** | Validasi statis realm dan client |
| `docker compose config` | 3 service dan 3 image sesuai rancangan | **Terpenuhi** | Langkah 4.5 |
| Build image aplikasi | `devsecops-bab09-flask:1.0` berhasil dibangun | **Terpenuhi** | Langkah 4.6 |
| PostgreSQL Keycloak | `db` berstatus `Up (healthy)` | **Terpenuhi** | Langkah 4.6 |
| Keycloak | `Up` pada port 8080 dan 9000 setelah bentrok port teratasi | **Terpenuhi** | Binding masih `0.0.0.0` |
| Aplikasi Flask | `Restarting`, `ModuleNotFoundError: requests` | **Gagal** | Langkah 4.7 |

### 5.2 Verifikasi Skenario Modul

| No. | Skenario | Status |
|---:|---|---|
| 1 | Keycloak dan PostgreSQL berjalan dengan volume persisten | **Terpenuhi** (`db` healthy dengan volume `keycloak-db-data`, Keycloak `Up`) |
| 2 | Realm, client, user, dan role berhasil dibuat | **Sebagian** (realm JSON tervalidasi statis; import di Keycloak belum didokumentasikan) |
| 3 | Aplikasi dapat redirect ke Keycloak dan menerima callback | **Belum terpenuhi** (aplikasi gagal boot) |
| 4 | JWT berhasil divalidasi dan role dapat dibaca | **Belum terpenuhi** |
| 5 | Endpoint admin ditolak untuk user tanpa role admin | **Belum terpenuhi** (`negative-tests.sh` belum dijalankan) |

---

## 6. Threat Statement

- **Aset yang Dilindungi**: Credential admin bootstrap Keycloak, client secret `flask-app`, session secret Flask, database Keycloak yang berisi konfigurasi realm dan identitas, serta access/refresh token pengguna.
- **Aktor Ancaman**: Pihak di jaringan yang dapat menjangkau admin console atau port management Keycloak, penyerang yang mencoba mencegat authorization code atau memakai token curian, serta pengguna sah yang mencoba mengakses endpoint di luar haknya.
- **Jalur Serangan**:
  1. *Paparan admin console*: Keycloak yang terpublikasi di `0.0.0.0:8080` dan `0.0.0.0:9000` tanpa TLS memudahkan brute force admin dan pembacaan endpoint management.
  2. *Redirect URI longgar*: wildcard pada redirect URI memungkinkan authorization code dialihkan ke pihak tidak sah.
  3. *Validasi token lemah*: aplikasi yang hanya membaca payload JWT tanpa memeriksa signature, `iss`, `aud`, dan `exp` dapat diterobos dengan token palsu.
  4. *Kebocoran secret*: client secret atau password di `.env` ikut ter-commit atau masuk ke image.
- **Dampak**: Pengambilalihan identity provider dan seluruh aplikasi yang mempercayainya, eskalasi hak dari `viewer` ke `admin`, serta pembajakan session pengguna.

---

## 7. Analisis

### 7.1 Analisis Konfigurasi Keamanan IAM

Realm dan client dirancang dengan prinsip *secure by default* dan diuji secara statis sebelum stack dijalankan. Client `flask-app` bersifat confidential, hanya mengizinkan Standard Flow (Authorization Code), menonaktifkan implicit flow, direct access grant (password grant), service account, dan full scope, serta mewajibkan PKCE `S256`. Redirect URI dibatasi tepat ke `http://localhost:5000/callback` dan skrip validasi menolak wildcard. Pada tingkat realm, registrasi mandiri dan reset password dimatikan, brute force protection aktif, access token berlaku 5 menit, dan session idle 15 menit.

Pengelolaan secret juga sudah tepat untuk lingkungan lab: seluruh credential dibuat acak oleh skrip dengan `umask 077`, `.env` berizin `600`, dikecualikan dari Git dan build context, dan ditampilkan dalam bentuk `<REDACTED>` saat diperiksa. Image aplikasi berjalan sebagai UID 10001, sedangkan container database memakai `cap_drop: ALL` dengan capability minimum yang dibutuhkan PostgreSQL.

### 7.2 Analisis Kegagalan Aplikasi

Kegagalan utama praktikum ada pada dependensi aplikasi, bukan pada konfigurasi IAM. Authlib menyediakan integrasi Flask yang mengimpor `requests` secara internal, tetapi `requests` tidak termasuk dependensi wajib Authlib sehingga harus dicantumkan sendiri di `requirements.txt`. Karena modul tidak ditemukan saat import, worker Gunicorn gagal boot dan container masuk siklus restart. Akibatnya, alur login OIDC, validasi JWT, dan negative test RBAC belum dapat dibuktikan.

Kasus ini menunjukkan pentingnya *smoke test* import pada tahap build (misalnya `python -c "import app"` di Dockerfile atau pipeline) agar kesalahan dependensi terdeteksi sebelum container dijalankan.

### 7.3 Analisis Perubahan Binding Port

Menghapus `127.0.0.1:` dari `compose.yaml` adalah langkah diagnosis yang keliru. Penyebab sebenarnya adalah port 8080 yang sudah dipakai proses lain di Windows (PID 19928), sehingga mengubah alamat binding tidak membantu. Perubahan tersebut justru memperluas permukaan serangan karena admin console dan port management Keycloak menjadi terbuka di semua interface. Binding loopback perlu dikembalikan.

### 7.4 Jawaban Evaluasi dan Latihan Mandiri

1. **Apa perbedaan autentikasi dan otorisasi?**  
   *Jawaban*: Autentikasi membuktikan identitas principal (misalnya login ke Keycloak), sedangkan otorisasi menentukan tindakan yang boleh dilakukan identitas tersebut pada resource tertentu (misalnya hanya role `admin` yang boleh membuka endpoint administrasi).
2. **Mengapa Authorization Code Flow lebih aman daripada meminta password langsung ke aplikasi?**  
   *Jawaban*: Password hanya dimasukkan di halaman identity provider sehingga aplikasi tidak pernah melihat atau menyimpannya. Aplikasi menerima authorization code berumur pendek yang ditukar dengan token melalui kanal backend menggunakan client secret dan PKCE, sehingga code yang dicegat tidak dapat dipakai pihak lain.
3. **Apa yang harus dicek ketika memvalidasi JWT?**  
   *Jawaban*: Signature menggunakan public key dari JWKS endpoint, algoritme yang diizinkan, issuer (`iss`), audience (`aud`), masa berlaku (`exp`, `nbf`/`iat`), serta claim role (`realm_access.roles` atau `resource_access`) sesuai policy endpoint.
4. **Bagaimana SSO mengurangi beban user tetapi juga menambah risiko konsentrasi identitas?**  
   *Jawaban*: Pengguna cukup login sekali untuk banyak aplikasi, dan kebijakan seperti MFA dapat diterapkan terpusat. Namun identity provider menjadi titik kegagalan dan target bernilai tinggi: kompromi satu akun atau admin Keycloak berdampak ke semua aplikasi yang mempercayainya.
5. **Apa strategi logout yang benar pada aplikasi berbasis token?**  
   *Jawaban*: Menghapus session lokal aplikasi, memanggil endpoint logout Keycloak (RP-initiated logout) untuk mengakhiri session SSO, mencabut refresh token, dan menjaga access token berumur pendek karena access token yang sudah terbit tetap berlaku sampai kedaluwarsa.

---

## 8. Tindak Lanjut

1. **Memperbaiki dependensi aplikasi**: Menambahkan `requests` (versi dipin) ke `app/requirements.txt`, membangun ulang image, lalu memastikan container `app` berstatus `healthy`.
2. **Mengembalikan binding loopback**: Memulihkan `127.0.0.1:8080` dan `127.0.0.1:9000` pada `compose.yaml`, serta mendokumentasikan proses Windows yang sebelumnya memakai port 8080.
3. **Menyelesaikan pengujian fungsional**: Membuktikan import realm, login OIDC sebagai `mahasiswa1`, callback ke aplikasi, dan claim token yang telah disanitasi.
4. **Menjalankan `negative-tests.sh`**: Menguji akses tanpa login (`401`), role `viewer` ke endpoint admin (`403`), serta token kedaluwarsa, issuer salah, dan signature rusak.
5. **Hardening production-like**: Menjalankan Keycloak dalam mode `start` (bukan `start-dev`) dengan TLS, hostname tetap, admin console yang dibatasi jaringan, MFA untuk admin, dan `SESSION_COOKIE_SECURE=True`.
6. **Backup database Keycloak**: Menjadwalkan backup dan restore test karena konfigurasi realm dan identitas adalah data kritis.

---

## 9. Kesimpulan

Praktikum Bab 9 berhasil menyusun lingkungan IAM berbasis Keycloak 26.7.2 dan PostgreSQL 17.11 dengan konfigurasi yang aman secara deklaratif. Realm `devsecops-lab` dan client confidential `flask-app` lulus validasi statis: hanya Authorization Code Flow dengan PKCE `S256`, redirect URI tepat tanpa wildcard, brute force protection aktif, dan token berumur pendek. Seluruh secret dibuat acak dan tidak keluar dari `.env` berizin `600`. Database dan Keycloak berhasil berjalan setelah kendala build image dan bentrok port 8080 didiagnosis.

Integrasi aplikasi Flask belum berhasil karena paket `requests`, yang dibutuhkan integrasi Flask milik Authlib, tidak tercantum di `requirements.txt`, sehingga container aplikasi terus restart. Akibatnya, login OIDC, validasi JWT, dan negative test RBAC belum terbukti. Langkah perbaikan sudah teridentifikasi dengan jelas: menambahkan dependensi yang hilang, mengembalikan binding loopback, lalu menjalankan pengujian positif dan negatif.

---

## 10. Referensi

1. Ferry Astika Saputra, "Bab 9 — Identity and Access Management dengan Keycloak di Docker," repository DevSecOps PENS, `bab-09.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-09.md
2. Keycloak Documentation, *Server Administration Guide* dan *Running Keycloak in a container*.
3. IETF RFC 6749, *The OAuth 2.0 Authorization Framework*; RFC 7636, *Proof Key for Code Exchange (PKCE)*.
4. OpenID Foundation, *OpenID Connect Core 1.0*.
5. Authlib Documentation, *Flask OAuth Client*.
6. OWASP, *Application Security Verification Standard (ASVS)*.
