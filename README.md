# Retail Insight — Multi-DBMS Data Pipeline & Web Visualization

Dashboard analisis penjualan retail dengan integrasi **SQLite dan MongoDB**, pengolahan data menggunakan Pandas, serta visualisasi interaktif Streamlit + Plotly.

## 1. Skenario bisnis
Sistem analisis retail memisahkan data transaksi terstruktur dan metadata/aktivitas pelanggan:
- **SQLite (relational):** menyimpan transaksi penjualan pada tabel `sales`.
- **MongoDB (document NoSQL):** menyimpan `product_metadata` dan `customer_activity`.
- **Python + Pandas:** mengambil data dari dua DBMS lalu melakukan `merge()` berdasarkan `stock_code`.
- **Streamlit + Plotly:** menyajikan KPI, tren penjualan, produk terlaris, distribusi kategori, dan aktivitas pelanggan.

## 2. Arsitektur dan alur data
```text
UCI Online Retail dataset
          |
          +----> SQLite: sales (invoice, customer, product, quantity, price)
          |
          +----> MongoDB: product_metadata + customer_activity
                              |
SQLite query -----------------+
          |
          v
Pandas merge(stock_code)
          |
          v
Streamlit + Plotly dashboard
          |
          v
Public deployment (Streamlit Community Cloud)
```

## 3. Sumber data dan referensi
- Dataset primer: [UCI Machine Learning Repository — Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)
- Dokumentasi Streamlit: https://docs.streamlit.io/
- Dokumentasi Pandas merge: https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.merge.html
- Dokumentasi SQLAlchemy: https://docs.sqlalchemy.org/
- Dokumentasi PyMongo: https://www.mongodb.com/docs/languages/python/pymongo-driver/current/
- Referensi visualisasi Plotly: https://plotly.com/python/

Dataset UCI dapat diunduh sebagai `Online_Retail.xlsx` dan disimpan di folder `data/`. Script `database/import_uci.py` mengimpor transaksi ke SQLite serta metadata produk ke MongoDB. Untuk uji coba cepat, gunakan seed demo (data sintetis) dengan `database/seed_data.py`; jangan menyebut data demo sebagai data asli UCI.

## 4. Instalasi lokal
1. Install Python 3.10 atau lebih baru.
2. Clone repository:
   ```bash
   git clone https://github.com/USERNAME/retail-multi-dbms-dashboard.git
   cd retail-multi-dbms-dashboard
   ```
3. Buat virtual environment dan install:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # macOS/Linux:
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
4. Seed database demo:
   ```bash
   python database/seed_data.py
   ```
   Jika ingin memakai dataset asli, unduh `Online_Retail.xlsx`, letakkan di `data/`, atur `MONGO_URI`, lalu jalankan `python database/import_uci.py`.
5. Jalankan:
   ```bash
   streamlit run app.py
   ```

## 5. Konfigurasi MongoDB
Buat cluster gratis MongoDB Atlas, buat database user, izinkan koneksi dari alamat IP yang sesuai, lalu salin connection string. Jangan commit password ke GitHub.

Untuk lokal, buat `.streamlit/secrets.toml`:
```toml
MONGO_URI = "mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/?retryWrites=true&w=majority"
MONGO_DB = "retail_analytics"
```
Untuk Streamlit Community Cloud, masukkan nilai yang sama melalui **App settings → Secrets**.

## 6. Struktur repository
```text
retail-multi-dbms-dashboard/
├── app.py
├── requirements.txt
├── README.md
├── database/
│   ├── schema.sql
│   ├── seed_data.py
│   └── import_uci.py
├── data/
│   └── (Online_Retail.xlsx — tidak di-commit)
└── .streamlit/
    └── config.toml
```

## 7. Deployment ke Streamlit Community Cloud
1. Buat repository GitHub publik dan upload seluruh file proyek.
2. Pastikan `retail.db`, file dataset besar, dan `secrets.toml` tidak diunggah.
3. Buka https://share.streamlit.io/ lalu login dengan GitHub.
4. Pilih **Create app**, pilih repository, branch `main`, dan file utama `app.py`.
5. Pada Advanced settings / Secrets, isi `MONGO_URI` dan `MONGO_DB`.
6. Deploy dan tunggu proses build selesai.
7. Buka URL publik aplikasi dan uji filter serta grafik.
8. Simpan URL aplikasi dan URL repository untuk pengumpulan LMS.

**Catatan deployment:** SQLite pada cloud bersifat lokal dan dapat kembali ke kondisi awal saat aplikasi dibangun ulang. Untuk demonstrasi tugas, seed database pada proses awal atau gunakan volume persisten/layanan database terkelola. MongoDB Atlas digunakan sebagai database cloud kedua.

## 8. Checklist pengumpulan
- [ ] URL aplikasi Streamlit aktif dan publik.
- [ ] URL GitHub repository publik.
- [ ] URL dataset asli UCI.
- [ ] URL referensi kode/dokumentasi.
- [ ] README menjelaskan arsitektur dua DBMS dan alur Pandas merge.
- [ ] `schema.sql`, `seed_data.py`, `import_uci.py`, `app.py`, dan `requirements.txt` tersedia.
- [ ] Secrets/password tidak di-hardcode atau di-commit.
- [ ] Screenshot dashboard (opsional, jika diminta dosen).

## 9. Penjelasan tahapan pengerjaan untuk laporan
1. Menentukan studi kasus analisis penjualan retail.
2. Mengidentifikasi sumber data Online Retail dari UCI.
3. Merancang skema SQLite untuk transaksi penjualan.
4. Merancang koleksi MongoDB untuk metadata produk dan aktivitas pelanggan.
5. Membuat koneksi kedua DBMS melalui SQLAlchemy dan PyMongo.
6. Mengambil data transaksi dari SQLite dan metadata/aktivitas dari MongoDB.
7. Menggabungkan transaksi dan metadata dengan Pandas `merge()` menggunakan `stock_code`.
8. Menghitung KPI dan agregasi pendapatan.
9. Membuat grafik interaktif menggunakan Plotly.
10. Menyusun dashboard dengan Streamlit.
11. Menguji aplikasi lokal, menyiapkan secrets, lalu deploy ke Streamlit Community Cloud.
12. Mempublikasikan kode dan dokumentasi di GitHub.

## 10. Batasan yang perlu diselesaikan sebelum pengumpulan
Proyek ini merupakan paket kode awal yang dapat dijalankan. URL live app dan repository GitHub belum otomatis tercipta: pemilik akun harus membuat repository, menghubungkan MongoDB Atlas, dan melakukan deployment. Gunakan dataset UCI untuk hasil final; data seed bawaan hanya data demo sintetis.
#
