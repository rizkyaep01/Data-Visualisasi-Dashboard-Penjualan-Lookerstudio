# Dashboard Penjualan (data visualisasi)
link https://datastudio.google.com/reporting/1ed9f7ee-ddf6-4356-8dbd-f941d3fc8b7e

Sistem sederhana untuk mencatat, menyimpan, dan memvisualisasikan data penjualan secara otomatis menggunakan Google Form, Google Spreadsheet, dan Looker Studio.

Sistem ini membantu monitoring penjualan secara real-time, lebih rapi, dan terpusat.

---

## Tampilan Sistem

![Dashboard](sales_performance_analysis.jpeg)
![Dashboard](expense_analysis.jpeg)

---

## Struktur Sistem

Sistem ini terdiri dari 3 modul utama:

---

## 1. INPUT DATA (Google Form)

Modul pertama digunakan untuk pengumpulan data penjualan.

### Tampilan Input
![Google Form](googleform.jpeg)

### Fungsi:
- Input data penjualan secara cepat
- Bisa diakses dari mana saja
- Data langsung masuk ke database otomatis

👉 Semua data otomatis masuk ke Google Spreadsheet

---

## 2. DATABASE (Google Spreadsheet)

Modul kedua sebagai pusat penyimpanan semua data penjualan.

### Tampilan Database
![Database](database.jpeg)

### Fungsi:
- Menyimpan seluruh data dari Google Form
- Menjadi single source of truth
- Bisa diolah dengan rumus, pivot, atau filter

👉 Data ini menjadi sumber utama dashboard

---

## 3. VISUALISASI (Looker Studio)

Modul ketiga untuk menampilkan data dalam bentuk dashboard interaktif.

### Tampilan Dashboard
![Dashboard](sales_performance_analysis.jpeg)

### Fungsi:
- Visualisasi data penjualan
- Monitoring performa real-time
- Filter berdasarkan cabang dan bulan

### Insight yang ditampilkan:
- Total penjualan
- Grafik penjualan per bulan
- Kategori Produk terlaris
- Performa cabang

👉 Dashboard selalu update otomatis saat data masuk

---

## Teknologi yang Digunakan

- Google Forms → Input data
- Google Sheets → Database utama
- Google Studio → Data Visualisasi

---

## Tujuan Sistem

- Mengotomatisasi input data penjualan
- Mengurangi input manual
- Monitoring penjualan real-time
- Membantu analisis bisnis berbasis data

---

## Kelebihan Sistem

- No-code system (tanpa coding)
- Real-time update
- Mudah digunakan
- Cocok untuk UMKM hingga bisnis multi-cabang
- Bisa dikembangkan ke sistem KPI & reporting

---

## Catatan Penting

- Google Form harus terhubung ke Google Spreadsheet
- Looker Studio harus connect ke Spreadsheet sebagai data source
- Struktur kolom harus konsisten agar dashboard tidak error
- Pastikan permission akses sudah diatur dengan benar
