# 🚀 Streaming Processing + Real-Time Dashboard

(Big Data Project - Praktikum 4)

## 📌 Deskripsi Project

Project ini merupakan implementasi **Streaming Processing** menggunakan **Apache Spark Structured Streaming** dan **Real-Time Dashboard** menggunakan Streamlit.

Pipeline yang dibangun mensimulasikan sistem Big Data modern dengan alur:

Transaction Generator → Stream Processing → Data Lake → Dashboard

---

## 🎯 Tujuan

* Memahami konsep event streaming
* Mengimplementasikan Spark Structured Streaming
* Menyimpan data ke Parquet Data Lake
* Menampilkan data secara real-time menggunakan dashboard

---

## 🏗️ Arsitektur Pipeline

```
Transaction Generator
        ↓
stream_data/ (JSON)
        ↓
Spark Streaming
        ↓
data/serving/stream (Parquet)
        ↓
Streamlit Dashboard
```

---

## 📁 Struktur Project

```
BIGDATA-PROJECT/
│
├── stream_data/
├── data/
│   └── serving/
│       └── stream/
│
├── scripts/
│   ├── streaming_layer.py
│   └── transaction_generator.py
│
├── dashboard/
│   └── dashboard_streamlit.py
│
├── logs/
└── README.md
```

---

## ⚙️ Teknologi yang Digunakan

* Python
* Apache Spark (PySpark)
* Streamlit
* Pandas
* Parquet (Data Lake)

---

## 🔧 Instalasi

Aktifkan virtual environment:

```
source venv/bin/activate
```

Install dependency:

```
pip install streamlit pandas pyarrow pyspark
```

---

## ▶️ Cara Menjalankan

Gunakan **3 terminal**:

### 1️⃣ Jalankan Spark Streaming

```
spark-submit scripts/streaming_layer.py
```

---

### 2️⃣ Jalankan Transaction Generator

```
python3 scripts/transaction_generator.py
```

---

### 3️⃣ Jalankan Dashboard

```
streamlit run dashboard/dashboard_streamlit.py
```

---

## 🌐 Akses Dashboard

Buka di browser:

```
http://localhost:8501
```

---

## 📊 Fitur Dashboard

* Total transaksi
* Total revenue
* Revenue per city
* Top products
* Tabel transaksi real-time

---

## ✅ Checklist Validasi

* [x] Folder `stream_data` terisi
* [x] Spark streaming berjalan
* [x] File Parquet muncul di `serving/stream`
* [x] Dashboard tampil real-time

---

## 📸 Output yang Dikumpulkan

1. Screenshot struktur project
2. Screenshot generator berjalan
3. Screenshot Spark streaming
4. Screenshot folder `serving/stream`
5. Screenshot dashboard

---

## 🧠 Insight

Project ini merupakan simulasi sederhana dari sistem Big Data modern yang digunakan oleh perusahaan seperti:

* Uber
* Netflix

Konsep utama:

* Data Ingestion
* Stream Processing
* Data Lake
* Real-Time Analytics

---

## ⚠️ Catatan

* Jalankan Spark terlebih dahulu sebelum generator
* Pastikan file JSON berformat valid
* Gunakan `Ctrl + C` untuk menghentikan pipeline

---

## 👨‍💻 Author

Nama: mahmudah
Project: Big Data Streaming Practicum

---
