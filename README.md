# Laporan Praktikum — Workshop DevOps (DevSecOps)

Repositori ini berisi laporan praktikum (folder `laporan/`) mata kuliah Workshop DevOps (DevSecOps Terintegrasi). Materi tiap bab ada di berkas `bab-XX.md` pada root repositori.

| Butir | Keterangan |
| --- | --- |
| Nama | Mohammad Affan Hendi Firmansyah |
| NIM | 3126640049 |
| Kelas | 1 IT-B S.Tr.Lj |

## Struktur Folder

Setiap bab di dalam folder `laporan/` memakai struktur yang sama:

```text
.
├── README.md                     ← berkas ini
├── .gitignore                    ← mengabaikan laporan.html sementara
├── convert_md_to_pdf.py          ← konversi laporan.md → laporan.pdf (dengan cover)
├── bab-01.md … bab-17.md         ← materi modul per bab
└── laporan/
    ├── cover/logo-pens.jpg       ← logo untuk halaman cover PDF
    ├── babN/
    │   ├── assets/               ← tangkapan layar praktikum (Screenshot YYYY-MM-DD HHMMSS.png)
    │   └── laporan/
    │       ├── laporan.md        ← naskah laporan (sumber utama)
    │       ├── laporan.pdf       ← hasil konversi laporan.md
    │       └── laporan.docx      ← versi Word lama (hanya Bab 1–5)
    ├── bab8/praktikum/           ← materi pendukung: alur praktikum Bab 8 (HTML)
    └── Demo Tugas/               ← laporan demo tugas (PDF)
```

Gambar di `laporan.md` dirujuk dengan path relatif `../assets/<nama file>` (spasi ditulis `%20`), lalu diikuti keterangan bernomor per bagian, misalnya `*Gambar 4.3: ...*`. Seluruh tangkapan layar di folder `assets/` setiap bab sudah dimuat di laporan dan PDF-nya.

## Struktur Isi Laporan

Setiap laporan mengikuti struktur laporan Bab 1:

| No. | Bagian | Isi |
| --- | --- | --- |
| — | Cover | Judul, mata kuliah, dosen pengampu, logo PENS, nama/NIM, kelas, institusi, tahun (hanya di PDF) |
| 1 | Tujuan Praktikum | Kompetensi yang ingin dicapai |
| 2 | Dasar Teori Singkat | Konsep inti bab |
| 3 | Alat dan Lingkungan | Tabel host, distro, versi tool, image, port |
| 4 | Langkah Praktikum dan Troubleshooting | Perintah, tangkapan layar, kendala dan perbaikannya |
| 5 | Hasil Pengujian | Tabel hasil pemeriksaan beserta statusnya |
| 6 | Threat Statement | Aset, aktor ancaman, jalur serangan, dampak |
| 7 | Analisis | Analisis risiko/hasil dan jawaban evaluasi |
| 8 | Tindak Lanjut | Rekomendasi perbaikan |
| 9 | Kesimpulan | Ringkasan hasil praktikum |
| 10 | Referensi | Modul bab dan dokumentasi resmi |

## Daftar Laporan

| Bab | Topik | Jumlah gambar | Laporan |
| --- | --- | :---: | --- |
| 1 | Fondasi Teoretis dan Kerangka Kerja DevSecOps (baseline WSL2 & Docker) | 9 | [md](laporan/bab1/laporan/laporan.md) · [pdf](laporan/bab1/laporan/laporan.pdf) |
| 2 | Konsep Container dan Instalasi Docker | 14 | [md](laporan/bab2/laporan/laporan.md) · [pdf](laporan/bab2/laporan/laporan.pdf) |
| 3 | Docker Network, Volume, Bind Mount, tmpfs, dan Compose | 8 | [md](laporan/bab3/laporan/laporan.md) · [pdf](laporan/bab3/laporan/laporan.pdf) |
| 4 | Web Service Container: Apache, Nginx, Reverse Proxy, dan TLS | 19 | [md](laporan/bab4/laporan/laporan.md) · [pdf](laporan/bab4/laporan/laporan.pdf) |
| 5 | Database Service di Docker: PostgreSQL & pgAdmin | 20 | [md](laporan/bab5/laporan/laporan.md) · [pdf](laporan/bab5/laporan/laporan.pdf) |
| 6 | Centralized Logging dengan Fluent Bit dan PostgreSQL | 18 | [md](laporan/bab6/laporan/laporan.md) · [pdf](laporan/bab6/laporan/laporan.pdf) |
| 7 | Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana | 21 | [md](laporan/bab7/laporan/laporan.md) · [pdf](laporan/bab7/laporan/laporan.pdf) |
| 8 | Docker Security: Hardening, Secrets, Trivy, dan Private Registry | 37 | [md](laporan/bab8/laporan/laporan.md) · [pdf](laporan/bab8/laporan/laporan.pdf) |
| 9 | Identity and Access Management dengan Keycloak di Docker | 18 | [md](laporan/bab9/laporan/laporan.md) · [pdf](laporan/bab9/laporan/laporan.pdf) |
| — | Tugas PMB DevSecOps Lab: Centralized Logging Portal PMB | 16 | [md](pmb-devsecops-lab/report/laporan.md) · [pdf](pmb-devsecops-lab/report/laporan.pdf) |
| — | Demo Tugas | — | [pdf](laporan/Demo%20Tugas/Laporan%20Demo%20Tugas.pdf) |

Catatan:

- `laporan/bab5/laporan/laporan_lengkap.md` adalah versi alternatif Bab 5 dengan uraian tujuan yang lebih panjang. Versi resmi yang dikonversi ke PDF adalah `laporan.md`.
- Laporan Tugas PMB berada di `pmb-devsecops-lab/report/` dengan tangkapan layar di `pmb-devsecops-lab/asset/`. Berkas `report.md` di folder yang sama adalah catatan lama dan tidak dikonversi.
- `laporan/bab8/praktikum/alur-praktikum-bab8.html` adalah diagram alur pengerjaan Bab 8 dan bisa dibuka langsung di browser.

## Membuat Ulang PDF

PDF Bab 2–9 dan laporan Tugas PMB dibuat dari `laporan.md` dengan skrip [`convert_md_to_pdf.py`](convert_md_to_pdf.py). Skrip ini membuat halaman cover (judul diambil dari baris `## ...` kedua, nama dan NIM dari baris `**Nama**`/`**NIM**`), menyisipkan gambar dari `laporan/babN/assets/`, lalu mencetaknya ke PDF memakai Microsoft Edge headless dengan gaya Times New Roman seperti laporan Bab 1. Data cover yang sama untuk semua bab (mata kuliah, dosen, kelas, tahun) diatur di bagian atas skrip.

PDF Bab 1 dibuat langsung dari Microsoft Word dan menjadi acuan gaya; jangan ditimpa dengan skrip ini.

```bash
# dari root repositori
python convert_md_to_pdf.py bab6                                 # → laporan/bab6/laporan/laporan.pdf
python convert_md_to_pdf.py pmb-devsecops-lab/report/laporan.md  # → pmb-devsecops-lab/report/laporan.pdf
```

Kebutuhan: Python 3 dan Microsoft Edge (`C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`). Berkas `laporan.html` yang dibuat selama konversi otomatis dihapus setelah PDF jadi.

## Menambah Laporan Bab Baru

1. Buat folder `laporan/babN/assets/` dan `laporan/babN/laporan/`.
2. Simpan tangkapan layar ke `laporan/babN/assets/`.
3. Tulis `laporan/babN/laporan/laporan.md` mengikuti **Struktur Isi Laporan** di atas, diawali judul dan identitas:

   ```markdown
   # LAPORAN PRAKTIKUM BAB N
   ## Judul Bab

   **Nama**: Mohammad Affan Hendi Firmansyah
   **NIM**: 3126640049
   ```

   Untuk setiap gambar, tulis:

   ```markdown
   ![Deskripsi singkat](../assets/Screenshot%202026-01-01%20080000.png)
   *Gambar 4.1: Keterangan gambar.*
   ```

4. Jalankan `python convert_md_to_pdf.py babN`.
5. Tambahkan baris bab tersebut ke tabel **Daftar Laporan** di atas.
