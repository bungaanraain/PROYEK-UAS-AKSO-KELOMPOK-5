# PROYEK-UAS-AKSO-KELOMPOK-5
# Thread vs Process vs Async: Studi Kasus Sistem Operasi

Proyek UAS mata kuliah **Arsitektur Komputer dan Sistem Operasi**, Semester Gasal 2026/2027.
Program Studi Sains Data. Dosen pengampu: Hasanuddin Al-habib, S.Si, M.Si.

## Anggota Kelompok 5

| Nama | NIM |
|---|---|
| Anjar Dwi Kusuma | 26031554032 |
| Bunga Anggraini | 26031554122 |
| Selvya Ellen Anggraina | 26031554044 |

## Deskripsi

Proyek ini membandingkan empat cara menjalankan pekerjaan secara konkuren di Python
pada dua jenis beban kerja, lalu mengukur kecepatan, pemakaian CPU, memori, dan
context switch-nya.

**Dua beban kerja**

| Kode | Pekerjaan | Sifat |
|---|---|---|
| W1 | Mengunduh file dari server HTTP lokal (ada jeda acak per permintaan) | I/O-bound |
| W2 | Mengolah gambar (grayscale, operasi tambahan, thresholding) dengan loop Python murni | CPU-bound |

**Empat varian program**

| Varian | Mekanisme |
|---|---|
| V1 | Sekuensial (satu thread, satu process), sebagai pembanding |
| V2 | Threading (`ThreadPoolExecutor`) |
| V3 | Multiprocessing (`ProcessPoolExecutor`, metode start `spawn`) |
| V4 | Asyncio (W1 dengan `aiohttp`; W2 dijalankan sebagai V4a coroutine biasa dan V4b `run_in_executor` ke `ProcessPoolExecutor`) |

**Metrik yang diukur:** waktu total, speedup terhadap V1, CPU rata-rata dan per core,
memori puncak (RSS), serta context switch voluntary dan non-voluntary.

## Struktur Berkas

| Berkas | Fungsi |
|---|---|
| `Proyek_Arsitektur_Komputer_SO.ipynb` | Notebook utama: konfigurasi, hipotesis, varian, eksperimen, dan analisis |
| `tugas.py` | Fungsi pengolahan gambar yang dipakai W2 |
| `server_lokal.py` | Server HTTP lokal untuk W1 (dijalankan sebagai process terpisah) |
| `pemantau_lokal.py` | Pemantau CPU per core dan memori memakai `psutil` |
| `konfig_kelompok.json`
