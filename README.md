# UAS Machine Learning — K-Means, PCA + K-Means, & Q-Learning

**Nama :** ..................................................
**NIM :** ................................................**36**
**Kelas :** Reg B / Reg C
**RANDOM_STATE :** 36 (2 digit terakhir NIM)

Notebook: [`tugas_UAS_jawaban_36.ipynb`](tugas_UAS_jawaban_36.ipynb) — sudah dijalankan lengkap dengan output dan grafik.

---

## Ringkasan Hasil

### Bagian A — K-Means Clustering (`Kopi_Data.csv`, 120 pelanggan)

| Hal | Hasil |
|---|---|
| Scaling | `mean_` = [13,125; 63,925], `std_` = [6,994; 35,101] |
| Inertia 10 seed (K=4) | 23,6910 … 105,1500 → selisih **343,8%** (bukti local minimum) |
| `kmeans_best(K=4)` | inertia **23,691** |
| Elbow & silhouette | keduanya memilih **K = 4**; silhouette **0,6325** |
| Segmentasi | 4 cluster (30 / 24 / 35 / 31 pelanggan) |

Profil cluster: pengunjung jarang (4,47 kunjungan; Rp47,37 ribu), **premium setia** (10,33; Rp121,79 ribu), **harian hemat** (21,80; Rp27,91 ribu), dan menengah stabil (13,87; Rp75,81 ribu). Pelanggan baru P5 paling meragukan (selisih jarak ke 2 centroid terdekat hanya 0,169).

### Bagian B — PCA + K-Means (`Smartphone_Data.csv`, 120 unit, 7 fitur)

| Hal | Hasil |
|---|---|
| Korelasi terkuat | Harga–RAM 0,78; RAM–Storage 0,78; Baterai–Berat 0,67 |
| Komponen ≥ 80% | **3 komponen** (85,81%) |
| 2 komponen | **78,95%** informasi |
| `PC1` | "kelas harga/spesifikasi" (Harga 0,502; RAM 0,494; Kamera 0,443) |
| `PC2` | "kebesaran fisik & daya tahan" (Berat 0,590; Baterai 0,532; Layar 0,476) |
| K terpilih | **4** (silhouette **0,7101**) |
| PCA vs 7 fitur asli | **2 dari 120 (1,7%)** smartphone berpindah cluster |

Segmen: **entry-level**, **mid-range ringan**, **flagship kamera**, **baterai jumbo/phablet**. Smartphone baru: H1 → entry-level, H2 → flagship kamera, H3 → baterai jumbo, H4 → mid-range.

### Bagian C — Q-Learning (`Maze_Map.csv`, 7 × 9, ada sel lumpur)

| Hal | Hasil |
|---|---|
| Jalur manual lewat lumpur | 8 langkah, reward **+4** |
| Jalur manual memutar | 10 langkah, reward **+11** ← lebih baik |
| Random agent (1000 episode) | goal 53 (5,3%), hole 921 (92,1%), time out 26 (2,6%) |
| Training 500 episode | reward 50 pertama **−52,08** → 50 terakhir **+8,60** |
| Policy hasil belajar | 10 langkah, reward **+11**, **tidak melewati lumpur** |
| Reward lumpur impas | **−3** (kedua jalur reward 11) |
| Uji 5 seed pada nilai impas | 4 seed memilih memutar, 1 seed memilih lumpur → tidak stabil |

Eksperimen hyperparameter: `alpha = 0,01` gagal konvergen (policy 100 langkah, reward −100), `epsilon_decay = 0,999` membuat reward training tetap rendah (−23,32) walau jalur yang dipelajari sudah benar (off-policy).

### Bonus — Perbandingan scikit-learn

Inertia **23,6910 vs 23,6910** dan silhouette **0,6325 vs 0,6325** (Kopi, identik); inertia **57,9624 vs 57,9853** dan silhouette **0,7101 vs 0,7091** (Smartphone, selisih 0,04%), hanya **1 dari 120** data berpindah cluster. Perbedaan berasal dari inisialisasi **k-means++** milik scikit-learn vs **sampel acak** pada implementasi materi.

---

## Struktur Repositori

```
uas-machine-learning-<NIM>/
├── README.md
├── tugas_UAS_jawaban_36.ipynb     # notebook sudah dijalankan (Run All)
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

## Cara Menjalankan

1. Pastikan Python 3 dengan `numpy`, `pandas`, `matplotlib` (dan `scikit-learn` untuk sel Bonus).
2. Letakkan notebook dan ketiga CSV dalam satu folder (path CSV bersifat relatif).
3. Buka notebook lalu **Restart & Run All** — hasil akan sama karena semua `random_state` eksplisit.
