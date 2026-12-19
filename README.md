# LUMORA — Optimasi Prioritas Pemantauan Zona Lumpur Lapindo
Porong, Sidoarjo, Jawa Timur, Indonesia

---

Proyek Tugas Akhir mata kuliah **Desain dan Analisis Algoritma (DAA)**, Kelompok 2.

LUMORA membantu menentukan zona mana di area Lumpur Lapindo (Porong, Sidoarjo) yang sebaiknya dipantau lebih dulu ketika kapasitas pemantauan terbatas. Dua algoritma dibandingkan: **Greedy** dan **Dynamic Programming (DP) knapsack 0/1**.


## Latar Singkat

- Wilayah studi dibagi menjadi 5 zona (A sampai E) dengan potongan vertikal sama lebar.
- Data: Periode data **2020–2025**, rata-rata per zona. Dataset berisi 30 baris dengan 6 fitur (Elevasi, Curah hujan, NDWI, NDVI, VV, VH) dan 30 baris.
- Menghitung **skor urgensi** tiap zona dari data satelit dan cuaca, lalu memilih zona dengan dua algoritma knapsack 0/1: **Greedy** dan **Dynamic Programming (DP)**. Hasil dan efisiensi keduanya dibandingkan, lalu divalidasi dengan brute force.

## Data

| Sumber | Fitur | Keterangan |
| :-- | :-- | :-- |
| Sentinel-1 (radar) | `VV`, `VH` | Tembus awan |
| Sentinel-2 (optik) | `NDVI`, `NDWI` | Dihitung dari band B3, B4, B8 |
| DEMNAS | `Elevasi_m` | Elevasi dan kemiringan lahan |
| CHIRPS | `Curah_Hujan_mm` | Curah hujan |
| `AOI_Lapindo.geojson` | Batas wilayah | Total area studi ±655,27 ha |


## Metode

- **Normalisasi min-max** pada tiap fitur. Fitur Elevasi, NDVI, VV, VH diarahkan "turun" (nilai kecil berarti risiko tinggi). Fitur Curah hujan dan NDWI diarahkan "naik".
- **Skor baris** = rata-rata sederhana 6 fitur ternormalisasi (bobot sama, 1/6 per fitur).
- **Skor zona** = rata-rata skor baris pada zona tersebut.

| Zona | Luas (ha) | Skor urgensi |
| :-: | --: | --: |
| D | 99,92 | 0,619 |
| E | 33,83 | 0,496 |
| C | 191,47 | 0,481 |
| B | 205,45 | 0,363 |
| A | 124,60 | 0,344 |

### Greedy

Setiap zona diberi rasio nilai terhadap biaya (luas):

$$R_i = \frac{V_i}{W_i}$$

Zona diurutkan dari rasio tertinggi, lalu dipilih selama sisa kapasitas masih mencukupi. Cepat, tetapi tidak selalu optimal.

### Dynamic Programming (knapsack 0/1)

$$
dp[i][c] =
\begin{cases}
dp[i-1][c], & T_i > c \\
\max\big(dp[i-1][c],\; P_i + dp[i-1][c-T_i]\big), & T_i \le c
\end{cases}
$$

Base case: `dp[0][c] = 0` dan `dp[i][0] = 0`. Luas dikali 100 lalu dibulatkan, sehingga ketelitian 0,01 ha.

## Hasil pada Kapasitas 200 ha

| Metode | Zona terpilih | Luas (ha) | Total urgensi | Waktu | Memori |
| :-- | :-: | --: | --: | --: | --: |
| Greedy | D, E | 133,75 | 1,1150 | 0,058 ms | 0,4 KB |
| Dynamic Programming | D, E | 133,75 | 1,1150 | 207,455 ms | 1482,6 KB |

- Pada 200 ha, Greedy dan DP **memilih zona yang sama** dan sesuai dengan hasil brute force.
- Greedy jauh lebih hemat waktu dan memori.
- Dengan hanya 5 zona, hasil kedua algoritma sering sama. DP unggul pada kapasitas tertentu, ketika sisa kapasitas hasil Greedy tidak cukup untuk zona berikutnya.

DP lebih optimal sebesar 13,44 nilai DP. Greedy terjebak karena memilih zona berskor tinggi lebih dulu, sehingga sisa kapasitas tidak cukup untuk zona lain. Pada kapasitas tertentu (misalnya 260 ha dan 330 ha) hasil keduanya sama, jadi perbedaan bergantung pada kapasitas.

## Struktur Repositori

```
.
├── index.html                  # Dashboard web LUMORA (satu file mandiri)
├── LUMORA_PROYEK_TUGAS_AKHIR_DAA_LUSI_KELOMPOK_2.ipynb   # Notebook analisis
├── DATASET_FINAL_PROYEK_AKHIR_DAA.csv   # Dataset
├── AOI_Lapindo.geojson         # Batas area studi (input notebook)
├── Zona_Lapindo.geojson        # Hasil pembagian zona (opsional)
├── peta_prioritas.html         # Peta folium hasil notebook (opsional)
├── requirements.txt            # Daftar library Python
├── CONTRIBUTORS.md             # Daftar kontributor
├── contributors/               # Profil dan peran tiap kontributor
└── README.md
```

## Cara Menjalankan

**Notebook**

1. Pasang library: `pip install -r requirements.txt`
   (utama: `pandas`, `geopandas`, `shapely`, `folium`, `matplotlib`)
2. Pastikan `DATASET_FINAL_PROYEK_AKHIR_DAA.csv` dan `AOI_Lapindo.geojson` berada satu folder dengan notebook.
3. Buka di Jupyter atau Google Colab, lalu jalankan semua sel dari atas ke bawah.

**Dashboard web**
Buka [halaman dashboard](https://lailyfaizah.github.io/LUMORA-optimasi-prioritas-pemantauan-zona-lumpur-lapindo/) atau buka `index.html` di browser. Peta satelit membutuhkan koneksi internet.

## Tim (Kelompok 2)

Lihat [CONTRIBUTORS.md](CONTRIBUTORS.md).

## Tujuan Penelitian
Pengembangan LUMORA bertujuan untuk  mengidentifikasi kondisi perubahan wilayah Lumpur Lapindo Sidoarjo melalui data penginderaan jauh, menentukan skor urgensi tiap zona pemantauan, serta mengoptimalkan dan membandingkan algoritma Greedy dan Dynamic Programming dalam pemilihan zona pada kapasitas pemantauan yang terbatas.
