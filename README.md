# LUMORA: Optimasi Prioritas Pemantauan Zona Lumpur Lapindo

Proyek Tugas Akhir mata kuliah **Desain dan Analisis Algoritma (DAA)**, Kelompok 2.

LUMORA membantu menentukan zona mana di area Lumpur Lapindo (Porong, Sidoarjo) yang sebaiknya dipantau lebih dulu ketika kapasitas pemantauan terbatas. Dua algoritma dibandingkan: **Greedy** dan **Dynamic Programming (DP) knapsack 0/1**.

**Demo web:** https://lapindo-insight.netlify.app/

## Latar Singkat

- Wilayah studi dibagi menjadi 5 zona (A sampai E) dengan potongan vertikal sama lebar.
- Data: 30 baris, tahun 2020 sampai 2025, 6 fitur (Elevasi, Curah hujan, NDWI, NDVI, VV, VH).
- Kapasitas pemantauan dibatasi oleh total luas (hektare).

## Metode

1. **Normalisasi min-max** pada tiap fitur. Fitur Elevasi, NDVI, VV, VH diarahkan "turun" (nilai kecil berarti risiko tinggi). Fitur Curah hujan dan NDWI diarahkan "naik".
2. **Skor baris** = rata-rata sederhana 6 fitur (bobot sama). **Skor zona** = rata-rata skor barisnya.
3. **Nilai DP** = skor zona x luas zona (ha).
4. **Greedy**: urutkan zona dari skor tertinggi, ambil zona jika luasnya masih muat di sisa kapasitas.
5. **DP knapsack 0/1**: pilih kombinasi zona yang memaksimalkan total nilai DP tanpa melebihi kapasitas.

## Hasil pada Kapasitas 200 ha

| Metode | Zona Terpilih | Luas (ha) | Nilai DP |
| :-- | :-- | --: | --: |
| Greedy | D, E | 133,75 | 78,62 |
| DP | C | 191,47 | 92,06 |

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
2. Pastikan `DATASET_FINAL_PROYEK_AKHIR_DAA.csv` dan `AOI_Lapindo.geojson` berada satu folder dengan notebook.
3. Buka notebook di Jupyter atau Google Colab, lalu jalankan semua sel dari atas ke bawah.

**Dashboard web**
Buka `index.html` di browser. Peta satelit memerlukan koneksi internet.

## Tim (Kelompok 2)

Lihat [CONTRIBUTORS.md](CONTRIBUTORS.md).
