# Agency Resource Allocation Solver (Branch and Bound) 🚀

Proyek ini adalah implementasi **Algoritma Branch and Bound (BnB)** untuk mengoptimalkan alokasi talent pada berbagai proyek di sebuah Digital Creative Agency. Tujuannya adalah memaksimalkan total profit bersih perusahaan dengan mempertimbangkan keterbatasan jam kerja, tarif (rate) talent, dan kesesuaian skill.

## 📌 Masalah Utama
Dalam manajemen agency, sering terjadi konflik alokasi:
- **Keterbatasan Resource**: Talent memiliki batas maksimal jam kerja.
- **Variabel Biaya**: Setiap talent memiliki tarif per jam yang berbeda.
- **Optimasi**: Mencari kombinasi penugasan "Global Optimum" yang menghasilkan cuan maksimal, bukan sekadar "Local Optimum" (Greedy).

## 🛠️ Arsitektur Program
Program dirancang secara modular dengan prinsip **Clean Code**:
- `agency_solver.py`: *Core Engine* yang berisi logika Algoritma Branch and Bound.
- `basic_case.py`: Skenario utama yang disinkronkan dengan diagram State Space Tree (Target Profit: Rp 34.000.000).
- `extended_case.py`: Skenario pengujian tambahan untuk membuktikan fleksibilitas algoritma.
- `run_all.py`: Runner script untuk mengeksekusi seluruh skenario sekaligus.

## 🧮 Analisis Algoritma
### Kompleksitas Brute Force
Jika menggunakan pendekatan naif, jumlah kemungkinan kombinasi penugasan adalah:
$$O(P(m, n)) = O(m!/(m-n)!)$$

### Mengapa Branch and Bound?
- **Pruning**: Algoritma ini secara dinamis memangkas cabang pohon keputusan yang tidak potensial, sehingga hanya mengeksplorasi sedikit node (Efisiensi Tinggi).
- **Global Optimum**: Berbeda dengan Greedy, BnB menjamin hasil akhir yang paling maksimal secara menyeluruh.

## 🚀 Cara Menjalankan
Pastikan Anda memiliki Python 3.x terinstal, lalu jalankan perintah berikut:

```bash
python run_all.py

##📊 Hasil Optimasi (Studi Kasus Utama)
Berdasarkan algoritma, alokasi paling optimal adalah:
Adit: Web E-Commerce (Profit: Rp 20.000.000)
Rosa: Re-branding (Profit: Rp 10.000.000)
Budi: Logo Company (Profit: Rp 4.000.000)
Hendri: Web Kampus (Profit: Rp 0 - Strategi agar Adit bisa fokus di proyek besar)
Total Profit Bersih: Rp 34.000.000

## 👥 Kontributor
Muhammad Rifki Maulana (20240040166)
Rezik Maulana Yusuf (20240040143)
Rifaldi Akmal Fauzan (20240040030)
Proyek ini dibuat untuk memenuhi tugas mata kuliah Kompleksitas Algoritma.