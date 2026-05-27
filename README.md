# Praktikum Kecerdasan Buatan - Algoritma Genetika 1

> **Nama  :** Naila Alifatul Mabruroh  
> **NIM   :** H1D024043  
> **Shift :** Shift D  

---

## Deskripsi

Repository ini berisi implementasi **Algoritma Genetika (Genetic Algorithm/GA)** dalam bahasa Python untuk menyelesaikan **Knapsack Problem**. Algoritma Genetika adalah metode pencarian dan optimasi berbasis populasi yang terinspirasi dari proses evolusi biologis — seleksi alam, crossover (kawin silang), dan mutasi.

Tujuan utama program ini adalah menemukan **kombinasi barang terbaik** yang dapat dimasukkan ke dalam tas dengan kapasitas terbatas, sehingga total nilai barang yang dipilih menjadi **maksimal**.

---

## Struktur Folder

```
Algoritma Genetika/
│
├── InisiasiPopulasi.py   # Tahap 1 — Inisialisasi populasi awal secara acak
├── EvaluasiFitness.py    # Tahap 2 — Menghitung nilai fitness setiap individu
├── selection.py          # Tahap 3 — Seleksi orang tua (Roulette Wheel & Tournament)
├── crossover.py          # Tahap 4 — Proses crossover / kawin silang
├── mutation.py           # Tahap 5 — Proses mutasi kromosom
├── main.py               # Tahap 6 — Program utama, menjalankan keseluruhan GA
└── README.md             # Dokumentasi proyek
```

---

## ▶️ Cara Menjalankan

1. Clone atau download repository ini
2. Masuk ke folder `Algoritma Genetika`
3. Jalankan program utama:

```bash
python main.py
```

## Penjelasan Setiap File

---

### 1. `InisiasiPopulasi.py` — Inisialisasi Populasi

File ini bertugas membangkitkan **populasi awal** secara acak. Setiap individu (kromosom) direpresentasikan sebagai array biner, di mana:
- `1` = barang dipilih
- `0` = barang tidak dipilih

**Contoh kromosom dengan 5 barang:**
```
Individu 1: [1, 0, 1, 0, 1]  → Barang ke-1, ke-3, dan ke-5 dipilih
Individu 2: [0, 1, 0, 1, 0]  → Barang ke-2 dan ke-4 dipilih
```

**Fungsi utama:**
| Fungsi | Keterangan |
|---|---|
| `inisialisasi_populasi(jumlah_populasi, jumlah_gen)` | Menghasilkan populasi awal berisi kromosom biner acak |

---

### 2. `EvaluasiFitness.py` — Evaluasi Fitness

File ini menghitung **nilai fitness** setiap individu. Fitness = total harga barang yang dipilih, dengan syarat total bobot tidak melebihi kapasitas tas. Jika melebihi kapasitas, fitness = `0` (penalti).

**Contoh perhitungan:**
```
Individu [0, 1, 0, 1, 0] → Barang2 + Barang4
Total harga : 100 + 90 = 190
Total bobot : 20 + 25  = 45 ≤ 50 (kapasitas) 
Fitness     : 190
```

**Fungsi utama:**
| Fungsi | Keterangan |
|---|---|
| `hitung_fitness(kromosom, barang, kapasitas_tas)` | Mengembalikan total harga jika bobot valid, atau 0 jika melebihi kapasitas |

---

### 3. `selection.py` — Seleksi Orang Tua

File ini mengimplementasikan dua metode seleksi untuk memilih individu yang akan menjadi parent:

####  Roulette Wheel Selection
Setiap individu memiliki peluang dipilih sebanding dengan nilai fitness-nya. Individu dengan fitness lebih tinggi punya sektor lebih lebar di "roda roulette".

**Langkah-langkah:**
1. Hitung total fitness semua individu
2. Hitung probabilitas setiap individu = `fitness / total_fitness`
3. Hitung probabilitas kumulatif
4. Generate bilangan acak `r` antara 0–1
5. Pilih individu pertama yang probabilitas kumulatifnya ≥ `r`

####  Tournament Selection
Pilih `k` individu secara acak, lalu ambil yang nilai fitness-nya paling tinggi sebagai pemenang.

**Fungsi utama:**
| Fungsi | Keterangan |
|---|---|
| `roulette_wheel_selection(populasi, fitness_populasi)` | Seleksi berbasis proporsi fitness |
| `tournament_selection(populasi, fitness_populasi, k=3)` | Seleksi berbasis turnamen antar-individu |

---

### 4. `crossover.py` — Proses Crossover

File ini mengimplementasikan tiga metode crossover (rekombinasi dua parent menghasilkan dua anak):

####  One-Point Crossover
Pilih satu titik potong secara acak, lalu tukar bagian setelah titik potong antara kedua parent.
```
Parent1: [1, 0 | 1, 1, 0]
Parent2: [0, 1 | 0, 0, 1]
              ↕ titik potong = 2
Anak1:   [1, 0, 0, 0, 1]
Anak2:   [0, 1, 1, 1, 0]
```

####  Two-Point Crossover
Pilih dua titik potong, tukar segmen di antara kedua titik tersebut.

####  Uniform Crossover
Buat mask biner acak. Untuk setiap posisi:
- Mask `0` → anak1 ambil dari parent1, anak2 ambil dari parent2
- Mask `1` → anak1 ambil dari parent2, anak2 ambil dari parent1

**Fungsi utama:**
| Fungsi | Keterangan |
|---|---|
| `one_point_crossover(parent1, parent2)` | Crossover satu titik potong |
| `two_point_crossover(parent1, parent2)` | Crossover dua titik potong |
| `uniform_crossover(parent1, parent2)` | Crossover berbasis mask acak |

---

### 5. `mutation.py` — Proses Mutasi

File ini mengimplementasikan tiga metode mutasi untuk menjaga keragaman genetik populasi dan mencegah konvergensi prematur:

####  Swap Mutation
Pilih dua posisi gen secara acak, lalu tukar nilainya.
```
Sebelum : [1, 0, 1, 1, 0]
Tukar posisi 1 dan 3
Sesudah : [1, 1, 1, 0, 0]
```

####  Inversion Mutation
Pilih segmen acak dalam kromosom, lalu balik urutannya.

####  Uniform Mutation
Setiap gen berpeluang dibalik nilainya (0→1 atau 1→0) sesuai `mutation_rate` (default 10%).

**Fungsi utama:**
| Fungsi | Keterangan |
|---|---|
| `swap_mutation(kromosom)` | Menukar dua gen secara acak |
| `inversion_mutation(kromosom)` | Membalik urutan gen dalam segmen |
| `uniform_mutation(kromosom, mutation_rate)` | Membalik gen berdasarkan probabilitas |

---

### 6. `main.py` — Program Utama

File ini mengintegrasikan seluruh tahapan GA dan menjalankan evolusi selama beberapa generasi.

**Parameter yang digunakan:**
| Parameter | Nilai | Keterangan |
|---|---|---|
| `jumlah_generasi` | 50 | Jumlah iterasi evolusi |
| `jumlah_populasi` | 20 | Jumlah individu per generasi |
| `prob_crossover` | 0.5 | Probabilitas crossover terjadi |
| `prob_mutasi` | 0.1 | Probabilitas mutasi terjadi |
| `kapasitas_tas` | 50 | Kapasitas maksimum tas (satuan bobot) |

**Data barang yang digunakan:**
| Barang | Nilai | Bobot |
|---|---|---|
| Barang1 | 60 | 10 |
| Barang2 | 100 | 20 |
| Barang3 | 120 | 30 |
| Barang4 | 90 | 25 |
| Barang5 | 69 | 11 |
| Barang6 | 70 | 9 |
| Barang7 | 80 | 15 |
| Barang8 | 90 | 10 |
| Barang9 | 25 | 3 |

**Alur kerja `run_ga()`:**
```
1. Inisialisasi populasi awal secara acak
        ↓
2. Evaluasi fitness setiap individu
        ↓
3. [Loop generasi]
   ├─ Simpan fitness terbaik, terburuk, rata-rata
   ├─ Seleksi dua parent (Roulette Wheel)
   ├─ Crossover → hasilkan dua anak (One-Point)
   ├─ Mutasi → modifikasi anak (Swap Mutation)
   └─ Bentuk populasi baru
        ↓
4. Tampilkan grafik perkembangan fitness
        ↓
5. Tampilkan barang terpilih & nilai fitness terbaik
```

---

##  Output Program

### Grafik Perkembangan Fitness
Program menghasilkan grafik yang menampilkan evolusi fitness selama 50 generasi:

| Warna | Keterangan |
|---|---|
|  Biru | Fitness tertinggi per generasi |
|  Merah | Fitness rata-rata per generasi |
|  Kuning | Fitness terendah per generasi |
|  Abu-abu | Nilai fitness semua individu |

> Nilai yang fluktuatif adalah hal normal — GA memiliki sifat variatif tinggi dan memungkinkan eksplorasi berbagai kemungkinan solusi.

### Hasil Terminal
```
Nilai Fitness Terbaik: 329
Total Bobot: 50
Barang Terpilih:
- Barang2
- Barang5
- Barang6
- Barang8
```

---

## Konsep Algoritma Genetika

```
Populasi Awal (acak)
        ↓
  Evaluasi Fitness
        ↓
     Seleksi ──────────────────────┐
        ↓                          │
     Crossover                     │
        ↓                     (ulangi tiap
      Mutasi                    generasi)
        ↓                          │
  Generasi Baru ───────────────────┘
        ↓
  Solusi Optimal
```

