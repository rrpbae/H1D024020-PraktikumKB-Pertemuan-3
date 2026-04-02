# Praktikum Kecerdasan Buatan - Pertemuan 3

Folder ini berisi implementasi sistem inferensi logika fuzzy menggunakan library `scikit-fuzzy` pada bahasa pemrograman Python. Terdapat dua studi kasus utama yang dibahas pada pertemuan ini.

## Prasyarat (Prerequisites)
Sebelum menjalankan program-program yang ada di dalam folder ini, pastikan Anda telah menginstal beberapa *library* Python berikut:
```bash
pip install numpy scikit-fuzzy matplotlib
```

## Daftar File & Penjelasan Singkat

### 1. `tokohewan.py`
Program ini mengimplementasikan logika fuzzy untuk menentukan **Jumlah Stok Makanan yang Direkomendasikan**.
*   **Input (Antecedents):** `barang_terjual` (0-100), `permintaan` (0-300), `harga_item` (0-100.000), `profit` (0-4.000.000).
*   **Output (Consequent):** `stok_makanan` (0-1000).
*   **Sistem:** Menggunakan beberapa aturan (rules) fuzzy untuk memutuskan apakah stok makanan harus berjumlah `sedang` atau `banyak`. Saat dijalankan, program akan mencetak hasil perhitungan rekomendasi stok dan membuka 5 jendela grafik (figur) untuk masing-masing variabel.

### 2. `pelayananmasyarakat.py`
Program ini menggunakan skala parameter logika fuzzy yang lebih kompleks untuk mengukur tingkat **Kepuasan Pelayanan Masyarakat**.
*   **Input (Antecedents):** `kejelasan_informasi` (0-100), `kejelasan_persyaratan` (0-100), `kemampuan_petugas` (0-100), `ketersediaan_sarpras` (0-100).
*   **Output (Consequent):** `kepuasan_pelayanan` (0-400).
*   **Sistem:** Memiliki hingga 81 kombinasi aturan mendetail untuk mendelegasikan kepuasan ke dalam kategori penilaian (seperti `kurang memuaskan`, `cukup memuaskan`, `memuaskan`, dan `sangat memuaskan`). Program ini juga menampilkan nilai keluaran (hasil de-fuzzifikasi) beserta representasi visual kurva keanggotaannya.

## Cara Menjalankan
Buka terminal/Command Prompt dan arahkan ke dalam direktori/folder `pert 3`. Kemudian, eksekusi file menggunakan Python:

```bash
# Menjalankan studi kasus Toko Hewan
py tokohewan.py

# Menjalankan studi kasus Pelayanan Masyarakat
py pelayananmasyarakat.py
```
*(Catatan: Setelah grafik/plot divisualisasikan kepada Anda, tutup semua jendela grafik tersebut satu per satu agar terminal dapat menyelesaikan perhitungan dan kembali merespons perintah baru.)*
