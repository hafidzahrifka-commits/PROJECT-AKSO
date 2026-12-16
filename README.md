# Proyek UAS Arsitektur Komputer dan Sistem Operasi
## Thread vs Process vs Asyncio: Evaluasi pada Beban I/O-bound dan CPU-bound

Proyek UAS Arsitektur Komputer dan Sistem Operasi, Program Studi S-1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya, Semester Gasal 2026/2027.

**Kelompok 6**

## Anggota Kelompok

| Nama | NIM |
|---|---|
| Hafidzah Rifka Zervinda | 26031554174 |
| Amanda Ramadhani | 26031554049 |
| M. Farel Maulana | 26031554173 |

## Ringkasan

Proyek ini bertujuan membandingkan empat model eksekusi program, yaitu sekuensial (V1), threading (V2), multiprocessing (V3), dan asyncio (V4), untuk mengetahui pengaruhnya terhadap kecepatan pemrosesan data pada dua jenis beban kerja, yaitu I/O-bound dan CPU-bound.

Dua workload yang digunakan adalah:

- **W1 — Unduh File (I/O-bound):** Mengunduh 200 file dari server HTTP lokal dengan jeda respons acak antara 40–80 ms dan ukuran file 10–20 KB.
- **W2 — Pengolahan Gambar (CPU-bound):** Mengolah 200 gambar sintetis berukuran 64 × 64 piksel melalui tahapan grayscale, operasi pengolahan citra tambahan, dan thresholding dengan nilai ambang 128.

Pengujian dilakukan menggunakan variasi jumlah worker sebanyak 1, 2, 4, 8, 16, 32, dan 64 worker dengan 5 kali pengulangan pada setiap konfigurasi.

Metrik pengujian meliputi waktu eksekusi, speedup, penggunaan CPU per core, penggunaan memori (RSS), serta context switch.

## Tujuan Proyek

1. Membandingkan performa sequential, threading, multiprocessing, dan asyncio.
2. Mengetahui model konkurensi yang paling sesuai untuk workload I/O-bound dan CPU-bound.
3. Menganalisis pengaruh jumlah worker terhadap waktu pemrosesan.
4. Mengamati penggunaan CPU, memori, dan context switch.
5. Menghubungkan hasil eksperimen dengan konsep sistem operasi, khususnya thread, process, event loop, dan Global Interpreter Lock (GIL).

## Struktur Repositori

Struktur berikut menggambarkan berkas utama yang digunakan dan dihasilkan dalam proyek.

```text
PROJECT AKSO/
│
├── Proyek_Arsitektur_Komputer_dan_SO.ipynb
│   └── Notebook utama eksperimen
│
├── tugas.py
│   └── Fungsi workload unduh file dan pengolahan gambar
│
├── konfig_kelompok.json
│   └── Identitas dan konfigurasi kelompok
│
├── hipotesis.json
│   └── Prediksi hasil eksperimen yang dikunci
│
├── hasil_mentah.csv
│   └── Data hasil pengukuran eksperimen
│
├── server_lokal.py
│   └── Server HTTP lokal untuk workload W1
│
├── pemantau_lokal.py
│   └── Pemantauan penggunaan CPU dan memori
│
├── grafik1_speedup.png
├── grafik2_cpu_per_core.png
├── grafik3_context_switch.png
│
├── laporan.pdf
│   └── Laporan hasil evaluasi proyek
│
└── README.md
    └── Dokumentasi proyek
```

*Catatan: sesuaikan nama dan keberadaan berkas dengan isi folder repositori yang benar-benar kamu unggah.*

## Konfigurasi Eksperimen

| Parameter | Nilai |
|---|---|
| Nomor kelompok | 6 |
| Seed | 6123 |
| Jumlah file W1 | 200 file |
| Jeda server | 40–80 ms |
| Ukuran file | 10–20 KB |
| Jumlah gambar W2 | 200 gambar |
| Ukuran gambar | 64 × 64 piksel |
| Threshold | 128 |
| Jumlah worker | 1, 2, 4, 8, 16, 32, 64 |
| Jumlah pengulangan | 5 kali |
| Metode start process | Spawn |
| Mode uji cepat | False |

## Varian Program

| Varian | Metode | Keterangan |
|---|---|---|
| V1 | Sequential | Program berjalan secara berurutan |
| V2 | Threading | Menggunakan ThreadPoolExecutor |
| V3 | Multiprocessing | Menggunakan ProcessPoolExecutor |
| V4 | Asyncio | Menggunakan event loop dan asynchronous execution |

Pada workload W2, asyncio dibedakan menjadi dua pendekatan:

- **V4a:** Coroutine biasa yang menjalankan fungsi CPU-bound secara langsung.
- **V4b:** Menggunakan `run_in_executor` dengan ProcessPoolExecutor untuk menjalankan pekerjaan pada process terpisah.

## Teknologi dan Library

Proyek ini menggunakan Python dengan beberapa library pendukung:

| Library | Fungsi |
|---|---|
| threading | Pengelolaan thread |
| multiprocessing | Pengelolaan process |
| concurrent.futures | ThreadPoolExecutor dan ProcessPoolExecutor |
| asyncio | Pemrograman asynchronous |
| aiohttp | Permintaan HTTP asynchronous |
| psutil | Pemantauan CPU dan memori |
| pandas | Pengolahan data hasil eksperimen |
| matplotlib | Pembuatan grafik |
| resource | Pengukuran penggunaan resource proses |

## Lingkungan Pengerjaan

| Komponen | Keterangan |
|---|---|
| Perangkat | Laptop/PC |
| Sistem operasi | Ubuntu melalui WSL2 |
| Bahasa pemrograman | Python |
| Editor | Visual Studio Code |
| Lingkungan virtual | Python Virtual Environment |
| Sistem eksekusi | Linux (WSL2) |

## Cara Menjalankan Proyek

Notebook dirancang untuk dijalankan pada lingkungan Linux karena menggunakan modul `resource` dan pemantauan sistem melalui `/proc`.

### 1. Masuk ke folder proyek

Buka terminal Ubuntu (WSL), kemudian masuk ke folder proyek.

```bash
cd ~/PROJECT\ AKSO
```

### 2. Aktifkan virtual environment

```bash
source .venv/bin/activate
```

### 3. Instal library yang dibutuhkan

```bash
pip install psutil pandas matplotlib aiohttp ipykernel
```

### 4. Buka proyek menggunakan Visual Studio Code

```bash
code .
```

### 5. Jalankan notebook

Buka file notebook utama, kemudian pilih kernel Python dari virtual environment yang telah dibuat.

Jalankan setiap bagian notebook secara berurutan sesuai petunjuk pengerjaan:

| Bagian | Keterangan |
|---|---|
| Bagian 0 | Identitas kelompok dan import library |
| Bagian 1 | Konfigurasi kelompok |
| Bagian 2 | Penyusunan hipotesis |
| Bagian 3 | Pembuatan fungsi workload |
| Bagian 4 | Pembuatan server HTTP lokal |
| Bagian 5 | Implementasi varian program |
| Bagian 6 | Pengukuran dan validasi |
| Bagian 7 | Pelaksanaan eksperimen |
| Bagian 8 | Analisis hasil dan visualisasi |

## Analisis Hasil Eksperimen

Hasil eksperimen digunakan untuk membandingkan performa setiap model eksekusi pada workload W1 dan W2.

Analisis mencakup:

1. Perbandingan waktu eksekusi setiap varian.
2. Perhitungan speedup terhadap program sekuensial.
3. Perbandingan penggunaan CPU pada setiap core.
4. Analisis penggunaan memori.
5. Perbandingan jumlah context switch.
6. Evaluasi kesesuaian hasil eksperimen dengan hipotesis awal.

Data hasil pengukuran disimpan dalam file CSV dan digunakan untuk menghasilkan grafik perbandingan.

## Kesimpulan

Proyek ini diharapkan dapat memberikan gambaran mengenai perbedaan performa thread, process, dan asynchronous execution dalam menangani pekerjaan yang memiliki karakteristik I/O-bound maupun CPU-bound.

Melalui eksperimen ini, dapat diketahui bagaimana pemilihan model konkurensi dan jumlah worker memengaruhi kecepatan pemrosesan serta penggunaan sumber daya komputer.

Hasil akhir dan pembahasan lengkap disajikan dalam laporan evaluasi proyek.

## Dokumentasi

- Notebook utama: `Proyek_Arsitektur_Komputer_dan_SO.ipynb`
- Data eksperimen: `hasil_mentah.csv`
- Grafik hasil pengujian: `grafik1_speedup.png`, `grafik2_cpu_per_core.png`, `grafik3_context_switch.png`
- Laporan akhir: `laporan.pdf`
