# Bakery Market Basket Analysis & Smart Bundling (Algoritma Apriori)

Projek analisis keranjang belanja (*Market Basket Analysis*) pada data transaksi toko roti (*bakery*) menggunakan **Algoritma Apriori** untuk menemukan pola pembelian konsumen serta merancang strategi bisnis **Cross-Selling** dan **Cuci Gudang (Clearance Bundling)**.

> **Notebook Utama:** [`Final.ipynb`](Final.ipynb)  
> *(File `Bakery_BreadApriori.ipynb` merupakan versi eksplorasi awal sebelum penambahan kategorisasi produk dan strategi bundling lanjutan.)*

---

## Latar Belakang

Toko roti seringkali memiliki produk unggulan (*Fast Moving*) dan produk yang jarang dilirik (*Slow Moving*). Jika dibiarkan, produk lambat ini berisiko menjadi *dead stock*. Projek ini menggunakan pendekatan *Data-Driven* dengan Algoritma Apriori dan analisis Lift untuk memahami pola pembelian konsumen sekaligus memasangkan produk lambat maupun kategori pelengkap (`Pantry & Extras`, `Merchandise`, `Event`) dengan produk pemicu trafik (*Hero Products*).

---

## Ringkasan Dataset

- **File:** `bread basket in london.csv`
- **Jumlah data mentah:** 20.507 baris (9.465 transaksi unik, 94 item unik)
- **Jumlah data bersih:** 20.506 baris (**9.464 transaksi unik**, **93 item unik**) setelah menghapus entri non-produk/sistem (`adjustment`)
- **Periode data:** Oktober 2016 – April 2017
- **Kolom utama:** `Transaction`, `Item`, `date_time`, `period_day`, `weekday_weekend`

### Kategorisasi Produk (4 Kategori)
Seluruh produk bersih dikelompokkan ke dalam 4 kategori di [`Final.ipynb`](Final.ipynb):
| Kategori | Jumlah Baris Transaksi | Contoh Produk |
| :--- | :---: | :--- |
| **Makanan dan Minuman** | 20.007 | `coffee`, `bread`, `tea`, `cake`, `pastry`, `sandwich` |
| **Pantry & Extras** | 333 | `jam`, `extra salami or feta`, `granola`, `crisps`, `dulce de leche` |
| **Merchandise** | 115 | `art tray`, `tshirt`, `valentine's card`, `nomad bag`, `basket` |
| **Event** | 51 | `afternoon with the baker`, `argentina night` |

---

## Alur Analisis & Metodologi

1. **Data Preprocessing & Cleaning**
   - Konversi `date_time` dengan format eksplisit `%d-%m-%Y %H:%M` serta ekstraksi fitur waktu (`date`, `month`, `weekday`, `hour`).
   - Normalisasi nama produk (`lowercase` dan `strip`) serta penghapusan entri non-produk (`adjustment`).
   - Pengelompokan 93 item ke dalam 4 kategori bisnis.
2. **Exploratory Data Analysis (EDA)**
   - Identifikasi 10 produk terlaris (*Top 10 Best Selling Items*).
   - Distribusi jumlah item per transaksi (*basket size*).
   - Pola volume penjualan berdasarkan bulan, hari dalam seminggu, dan jam operasional.
3. **Association Rule Mining (Algoritma Apriori)**
   - Transformasi transaksi ke matriks *one-hot encoding* bertipe boolean (`my_basket > 0`).
   - Parameter pemodelan: `min_support = 0.01`, `metric = "lift"`, `min_threshold = 1.2`.
   - Menghasilkan **61 frequent itemsets** dan **16 aturan asosiasi kuat**.
4. **Implementasi Strategi Smart Bundling**
   - **Cross-Selling per Kategori:** Memasangkan 20 *Hero Products* (Makanan & Minuman terlaris) dengan 33 *Target Products* (`Pantry & Extras`, `Merchandise`, `Event`) menggunakan skor **Lift** dengan filter signifikansi **minimal 3x dibeli bersama & Lift > 1,0** agar bebas dari *noise* kebetulan.
   - **Cuci Gudang (Clearance):** Mengidentifikasi 36 produk *slow-moving* (bottom 40%, terjual ≤ 11 transaksi) dan memasangkannya secara bergilir dengan Top 3 Hero (`coffee`, `bread`, `tea`) beserta rekomendasi copywriting promo per kategori.

---

## Hasil Utama & Visualisasi

### 1. Aturan Asosiasi Utama (Apriori)
Beberapa aturan asosiasi terkuat yang ditemukan:
- `toast → coffee`: Confidence **70,4%**, Lift **1,47**
- `spanish brunch → coffee`: Confidence **59,9%**, Lift **1,25**
- `tea + coffee → cake`: Confidence **20,1%**, Lift **1,94**
- `hot chocolate → cake`: Confidence **19,6%**, Lift **1,88**
- `cake → tea`: Confidence **22,9%**, Lift **1,60**

| Lift Heatmap | Confidence Heatmap |
| :---: | :---: |
| ![Itemsets Lift Heatmap](VisualisasiLift.png) | ![Itemsets Confidence Heatmap](VisualisasiConfidence.png) |

### 2. Strategi Cross-Selling Signifikan (Min. 3x Beli Bareng & Lift > 1)
Ditemukan **14 pasangan cross-selling signifikan**, di antaranya:
- `crisps + juice` — Lift **11,11** (6x beli bareng)
- `ella's kitchen pouches + juice` — Lift **9,15** (6x beli bareng)
- `pick and mix bowls + juice` — Lift **8,64** (4x beli bareng)
- `dulce de leche + alfajores` — Lift **6,35** (3x beli bareng)
- `art tray + juice` — Lift **5,46** (8x beli bareng)
- `extra salami or feta + toast` — Lift **4,70** (6x beli bareng)
- `nomad bag + bread` — Lift **2,29** (6x beli bareng)

![Strategi Cross-Selling Signifikan](cross-selling1.png)

### 3. Strategi Cuci Gudang (Clearance Prioritas Stok Mati)
Produk *slow-moving* (terjual 1–11 kali) dipasangkan secara bergilir dengan 3 produk pemicu trafik utama (**`coffee`**, **`bread`**, **`tea`**):

![Program Cuci Gudang](CuciGudang.png)

---

## Struktur Folder

```text
Projek Apriori/
├── Final.ipynb                         # Notebook utama (preprocessing, EDA, Apriori, cross-selling, cuci gudang)
├── Bakery_BreadApriori.ipynb           # Notebook eksplorasi/draft awal
├── bread basket in london.csv          # Dataset transaksi bakery
├── VisualisasiLift.png                 # Heatmap nilai Lift dari aturan Apriori
├── VisualisasiConfidence.png           # Heatmap nilai Confidence (≥ 0.2)
├── CrossSelling.png                    # Grafik Lift skor strategi Cross-Selling
├── cross-selling1.png                  # Grafik Cross-Selling dengan teks rekomendasi marketing
├── CuciGudang.png                      # Grafik prioritas 15 produk slow-moving untuk Cuci Gudang
├── Laporan_AlgoritmaApriori_Kel2.pdf   # Laporan lengkap proyek (PDF)
├── Laporan_AlgoritmaApriori_Kel2.docx  # Laporan lengkap proyek (Word)
├── requirements.txt                    # Daftar dependensi Python
├── .gitignore                          # Filter file cache Jupyter/Anaconda/OS
└── README.md                           # Dokumentasi projek
```

---

## Cara Menjalankan Projek

1. **Clone repository:**
   ```bash
   git clone https://github.com/aninnars/smart-bundling-apriori-market-basket-analyst.git
   cd smart-bundling-apriori-market-basket-analyst
   ```

2. **Buat dan aktifkan environment Python (opsional tapi disarankan):**
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # macOS/Linux:
   source .venv/bin/activate
   ```

3. **Install dependensi:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Jalankan Jupyter Notebook:**
   ```bash
   jupyter notebook Final.ipynb
   ```
