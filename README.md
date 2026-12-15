# PROYEK-UAS-AKSO-KELOMPOK-5
# Thread vs Process vs Async: Studi Kasus Sistem Berbasis Thread, Process, dan Async

Proyek UAS mata kuliah **Arsitektur Komputer dan Sistem Operasi**, Semester Gasal 2026/2027.
Program Studi Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya.
Dosen pengampu: Hasanuddin Al-habib, S.Si, M.Si.

## Anggota Kelompok 5

| Nama | NIM |
|---|---|
| Anjar Dwi Kusuma | 26031554032 |
| Bunga Anggraini | 26031554122 |
| Selvya Ellen Anggraina | 26031554044 |

## Latar Belakang Singkat

Sebuah layanan e-learning kampus menjalankan dua job otomatis pada malam hari di server
4 core: mengunduh ratusan file tugas mahasiswa dan mengolah ratusan gambar hasil scan.
Kedua job punya karakter berbeda, sehingga pilihan model konkurensi sangat berpengaruh.
Proyek ini membandingkan empat model pada kedua job lewat pengukuran langsung, agar
pemilihan model didasarkan pada data.

## Beban Kerja dan Varian

**Dua beban kerja**

| Kode | Pekerjaan | Sifat |
|---|---|---|
| W1 | Mengunduh 297 file dari server HTTP lokal (jeda acak 70 sampai 250 ms, ukuran 50 sampai 190 KB) | I/O-bound |
| W2 | Mengolah 750 gambar 79x79 piksel: grayscale (luminance), blur rata-rata 3x3, lalu threshold 240, dengan Python murni tanpa NumPy atau Pillow | CPU-bound |

**Empat varian program**

| Varian | Mekanisme |
|---|---|
| V1 | Sekuensial (satu thread, satu process), sebagai pembanding |
| V2 | Threading (`ThreadPoolExecutor`) |
| V3 | Multiprocessing (`ProcessPoolExecutor`, metode start `spawn`) |
| V4 | Asyncio. W1 memakai `aiohttp` dengan `asyncio.Semaphore`. W2 dijalankan dua kali: V4a (coroutine biasa) dan V4b (`run_in_executor` ke `ProcessPoolExecutor`) |

**Metrik:** waktu total, speedup terhadap V1, CPU rata-rata dan per core, memori puncak (RSS),
serta context switch voluntary dan non-voluntary.

## Struktur Repositori

| Berkas | Fungsi |
|---|---|
| `Proyek_Arsitektur_Komputer_SO.ipynb` | Notebook utama: konfigurasi, hipotesis, varian, eksperimen, dan analisis |
| `tugas.py` | Fungsi tugas W1 dan W2 (dihasilkan oleh sel `%%writefile` di Bagian 3 notebook) |
| `server_lokal.py` | Server HTTP lokal untuk W1, berjalan sebagai process terpisah |
| `pemantau_lokal.py` | Pemantau CPU per core dan memori (`psutil`), berjalan sebagai process terpisah |
| `konfig_kelompok.json` | Konfigurasi kelompok dan spesifikasi mesin uji |
| `hipotesis.json` | Hipotesis kelompok yang dikunci sebelum eksperimen |
| `referensi_227c22d8.json` | Hasil acuan untuk memeriksa kebenaran keluaran tiap varian |
| `hasil_mentah.csv` | Seluruh hasil pengukuran mentah (255 baris) |
| `grafik1_speedup.png` | Grafik 1: speedup per varian terhadap jumlah worker |
| `grafik2_cpu_per_core.png` | Grafik 2: pemakaian CPU per core pada W2 (4 worker) |
| `grafik3_context_switch.png` | Grafik 3: context switch voluntary dan non-voluntary (16 worker) |
| `Laporan_UAS_AKSO_Kelompok_5.pdf` | Laporan lengkap |
| `requirements.txt` | Daftar paket Python |

## Cara Menjalankan

Notebook dirancang untuk **Linux** (diuji di Ubuntu 24.04 pada WSL2) dengan Python 3.12.
Notebook menolak berjalan di sistem operasi non-Linux.

```bash
git clone https://github.com/bungaanraain/PROYEK-UAS-AKSO-KELOMPOK-5.git
cd PROYEK-UAS-AKSO-KELOMPOK-5

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Buka `Proyek_Arsitektur_Komputer_SO.ipynb` di VS Code atau Jupyter, pilih kernel `.venv`,
lalu jalankan semua sel (**Run All**). Server lokal dan pemantau dijalankan otomatis oleh
notebook.

Catatan:

- Eksperimen penuh terdiri dari 255 pengukuran (51 kombinasi x 5 ulangan) dan memakan
  waktu cukup lama.
- Hasil ditambahkan ke `hasil_mentah.csv`. Jika file itu sudah berisi hasil untuk
  konfigurasi yang sama, notebook melanjutkan dan hanya menjalankan pengukuran yang belum ada.
- Untuk mengulang dari awal, ubah nama `hasil_mentah.csv` lebih dulu.
- Setelah mengubah `tugas.py`, restart kernel agar versi terbaru terbaca.

## Konfigurasi Eksperimen

ID konfigurasi `227c22d8`.

| Parameter | Nilai |
|---|---|
| `seed` | 5576 |
| `n_file` (W1) | 297 |
| `delay_ms` | 70 sampai 250 |
| `ukuran_kb` | 50 sampai 190 |
| `n_gambar` (W2) | 750 |
| `sisi_gambar` | 79 piksel |
| `ambang` | 240 |
| `worker` | 1, 2, 4, 8, 16, 32, 64 |
| `ulangan` | 5 per kombinasi (nilai yang dilaporkan: median) |
| `metode_start` | `spawn` |
| `mode_uji_cepat` | `False` |

Hipotesis dikunci pada 2026-12-09T19:20:14 dengan sidik `33e0ea952d4c`.

## Spesifikasi Mesin Uji

| Item | Nilai |
|---|---|
| Perangkat | Acer Aspire Lite 14 |
| Sistem operasi | Ubuntu 24.04 pada WSL2 di Windows 11 |
| CPU | 4 core fisik, 8 core logis |
| RAM | 3,8 GB |
| Python | 3.12.3 (GIL aktif) |
| Pustaka | psutil, aiohttp, pandas, matplotlib |

## Ringkasan Hasil

Waktu pembanding V1: W1 = 49,637 s dan W2 = 9,830 s. Speedup terhadap V1 (median 5 ulangan):

| Workload | Varian | 4 worker | 8 worker | 64 worker |
|---|---|---|---|---|
| W1 | V2 (threading) | 3,969 | 7,874 | 49,483 |
| W1 | V3 (multiprocessing) | 3,716 | 6,797 | 10,095 |
| W1 | V4 (asyncio) | 3,964 | 7,855 | 47,146 |
| W2 | V2 (threading) | 0,934 | 0,904 | 0,880 |
| W2 | V3 (multiprocessing) | 2,072 | 3,913 | 1,679 |
| W2 | V4a (coroutine biasa) | 0,990 | 0,863 | 0,830 |
| W2 | V4b (`run_in_executor`) | 2,301 | 3,832 | 2,279 |

Seluruh 255 pengukuran menghasilkan keluaran yang sama dengan hasil acuan (kolom `benar` bernilai `True`).

**Temuan utama**

- **W1 (I/O-bound):** threading dan asyncio hampir linear sampai 64 worker dengan memori
  tetap sekitar 153 sampai 157 MB. Multiprocessing mencapai puncak 16,4 kali pada 32 worker
  lalu turun, karena biaya pembuatan process (memori naik sampai 1.622 MB pada 64 worker).
  Threading unggul tipis dalam waktu, sedangkan asyncio lebih hemat context switch.
- **W2 (CPU-bound):** threading dan coroutine biasa tidak mempercepat (sekitar 0,8 sampai
  1,0 kali) karena GIL dan satu thread event loop. Multiprocessing dan `run_in_executor`
  mencapai puncak sekitar 3,9 kali pada 8 worker, lalu turun setelah jumlah worker melebihi
  jumlah core.
- **Context switch (16 worker):** thread didominasi voluntary (W2 V2: 36.035), sedangkan
  process didominasi non-voluntary saat jumlahnya melebihi core (W2 V3: 4.465, W2 V4b: 7.857).
- **Hipotesis:** 4 dari 7 prediksi tepat pada 4 worker. Yang meleset: W1 V3, W2 V2, dan W2 V4a.
- **Rekomendasi:** W1 memakai threading atau asyncio. W2 memakai multiprocessing atau
  `run_in_executor` ke process pool dengan sekitar 4 sampai 8 worker.

Analisis lengkap ada di `Laporan_UAS_AKSO_Kelompok_5.pdf` dan di Bagian 8 notebook.

## Keterbatasan

- Server lokal berjalan di mesin yang sama dengan eksperimen sehingga berbagi CPU.
- Pengujian dilakukan di WSL2 dengan RAM 3,8 GB, sehingga pengukuran pada 32 dan 64 worker
  dipengaruhi tekanan memori.
- Hanya satu konfigurasi (seed 5576) dengan 5 ulangan per kombinasi, jadi hasil belum tentu
  sama di mesin atau konfigurasi lain.
