# surabaya-gee-urban-features-extraction

Pipeline pengambilan data fitur urban Kota Surabaya per kecamatan menggunakan Google Earth Engine (GEE). Data diambil dari citra satelit dan diagregasi ke level kecamatan, kemudian disimpan dalam format CSV.

---

## Variabel yang Diambil

### Notebook 1 — `01_NDVI_NDBI_LST_POPULATION.ipynb`

| Variabel | Sumber Data | Resolusi | Keterangan |
|----------|-------------|----------|------------|
| NDVI | Sentinel-2 SR Harmonized | 10 m | Normalized Difference Vegetation Index |
| NDBI | Sentinel-2 SR Harmonized | 10 m | Normalized Difference Built-up Index |
| LST | MODIS MOD11A2 | 1 km | Land Surface Temperature (°C) |
| Population | WorldPop 100m | 100 m | Total populasi per kecamatan |

### Notebook 2 — `02_RTH_LAHAN_KOSONG_JARAK_AIR.ipynb`

| Variabel | Sumber Data | Resolusi | Keterangan |
|----------|-------------|----------|------------|
| RTH (%) | ESA WorldCover v200 | 10 m | Persentase Ruang Terbuka Hijau |
| Lahan Kosong (%) | ESA WorldCover v200 | 10 m | Persentase lahan bare/sparse vegetation |
| Jarak ke Sumber Air (m) | JRC Global Surface Water v1.4 | 100 m | Rata-rata jarak ke badan air permanen |

> **Catatan ketersediaan data:** Sentinel-2 dan MODIS secara otomatis mencari tahun terbaru yang tersedia (2026 → 2025 → 2024). ESA WorldCover hanya tersedia hingga 2021 (v200). WorldPop hanya tersedia hingga 2020.

---

## Contoh Output

**NDVI Kota Surabaya**
![NDVI Map](images/ndvi_map.png)

**NDBI Kota Surabaya**
![NDBI Map](images/ndbi_map.png)

---

## Struktur Repositori

```
surabaya-gee-urban-features-extraction/
├── images/                          # Screenshot output peta
├── data/
│   └── raw/                         # Letakkan shapefile GADM di sini (tidak di-push)
├── output/                          # Hasil CSV dari notebook
├── 01_NDVI_NDBI_LST_POPULATION.ipynb
├── 02_RTH_LAHAN_KOSONG_JARAK_AIR.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Cara Penggunaan

### 1. Clone repositori

```bash
git clone https://github.com/TOPIHITAMRAWR/surabaya-gee-urban-features-extraction.git
cd surabaya-gee-urban-features-extraction
```

### 2. Install dependensi

Pastikan menginstal `earthengine-api` (bukan `ee`) untuk menghindari konflik:

```bash
pip uninstall ee -y
pip install -r requirements.txt
```

### 3. Download data shapefile

Download shapefile batas administrasi Indonesia level 3 (kecamatan) dari:
[https://gadm.org/download_country.html](https://gadm.org/download_country.html)

Pilih **Indonesia** → **Level 3** → format **Shapefile**.

Letakkan semua file hasil download (`.shp`, `.dbf`, `.shx`, `.prj`, `.cpg`) ke dalam folder `data/raw/`.

---

## 🛠️ Persiapan & Autentikasi Google Earth Engine (GEE)

Proyek ini membutuhkan akses ke GEE API melalui Google Cloud Project (GCP). Ikuti langkah berikut:

### 4. Buat Google Cloud Project

1. Buka [Google Cloud Console](https://console.cloud.google.com/)
2. Klik **New Project**, beri nama, lalu catat **Project ID**-nya
3. Di search bar Cloud Console, cari **"Google Earth Engine API"** lalu klik **Enable**

### 5. Daftarkan Akses Earth Engine

1. Buka halaman [Registrasi Earth Engine](https://code.earthengine.google.com/register)
2. Pilih opsi **Non-commercial / Unpaid** (untuk keperluan akademis/student)
3. Pada pilihan project, pilih **Select an existing Google Cloud project**, lalu pilih Project ID yang baru dibuat
4. Tunggu konfirmasi akses (biasanya instan untuk akun akademis)

### 6. Autentikasi di Jupyter Notebook

Jalankan cell berikut **sekali saja** di awal, lalu komentari setelah berhasil:

```python
import ee

# Jalankan sekali untuk login, lalu komentari baris ini
ee.Authenticate()

# Ganti dengan Project ID Google Cloud milik Anda
ee.Initialize(project='GANTI-DENGAN-PROJECT-ID-ANDA')
```

Saat `ee.Authenticate()` dijalankan, browser akan terbuka meminta izin akses. Setelah disetujui, salin kode otorisasi dan paste di kotak input yang muncul di notebook.

### 7. Jalankan notebook

Jalankan notebook secara berurutan: `01_` terlebih dahulu, kemudian `02_`.

---

## Catatan Metodologi

- **Agregasi spasial:** Semua variabel diagregasi ke level kecamatan menggunakan `reduceRegions()` dengan reducer `mean()`, kecuali populasi yang menggunakan `sum()`
- **Jarak ke sumber air:** Menggunakan threshold `occurrence >= 99` pada JRC Global Surface Water untuk memfilter hanya badan air permanen (sungai, waduk) dan menghindari deteksi laut. Threshold ini ditentukan berdasarkan analisis distribusi data aktual Kota Surabaya
- **Perubahan lahan tidak dimasukkan:** Variabel perubahan lahan yang semula direncanakan dihapus karena ESA WorldCover v100 (2020) dan v200 (2021) menggunakan algoritma klasifikasi yang berbeda, sehingga perbedaan yang terdeteksi tidak dapat dianggap sebagai perubahan lahan yang sesungguhnya

---

## Wilayah Studi

**Kota Surabaya, Jawa Timur, Indonesia**
- Jumlah kecamatan: 31
- Sumber batas administrasi: GADM v4.1 Level 3
