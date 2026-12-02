# Machine Learning Practice Notebooks

Kumpulan notebook praktikum Machine Learning, Data Mining, dan Text Mining dengan Python (scikit-learn, SciPy, NLTK, spaCy). Setiap notebook diawali sel deskripsi berisi tujuan, dataset, alur, dan ringkasan hasil.

## Isi Repositori

| Folder | Topik | Notebook |
|---|---|---:|
| [01-supervised-learning](01-supervised-learning) | Regresi dan klasifikasi: Regresi Linear, Regresi Logistik, KNN, Decision Tree, Random Forest | 5 |
| [02-clustering](02-clustering) | K-Means, Hierarchical Clustering, Fuzzy C-Means | 3 |
| [03-text-mining](03-text-mining) | Preprocessing teks, ekstraksi fitur, klasifikasi teks | 4 |

```
.
├── 01-supervised-learning/
│   ├── regresi_linear_iris.ipynb
│   ├── klasifikasi_iris_logreg_knn.ipynb
│   ├── decision_tree_random_forest_iris.ipynb
│   ├── klasifikasi_vertebrata_dt_knn.ipynb
│   └── klasifikasi_diabetes_dt_knn.ipynb
├── 02-clustering/
│   ├── kmeans_hierarchical_clustering.ipynb
│   ├── hierarchical_clustering_mall_customers.ipynb
│   └── fuzzy_cmeans_segmentasi_pelanggan.ipynb
├── 03-text-mining/
│   ├── 01_preprocessing_teks.ipynb
│   ├── 02_ekstraksi_fitur.ipynb
│   ├── 03_klasifikasi_teks_us_economic_news.ipynb
│   └── 04_klasifikasi_teks_complaints.ipynb
├── requirements.txt
└── README.md
```

## Data

Dataset tidak disertakan di repo ini. Notebook yang memakai file data membaca dari Google Drive (`/content/drive/MyDrive/...`), dan sel pertama setelah deskripsi di tiap notebook menghubungkan Drive ke Colab. Sesuaikan `path` pada sel pemuatan data dengan lokasi file di Drive Anda.

Notebook yang tidak butuh file eksternal: `regresi_linear_iris` (dataset bawaan scikit-learn), `01_preprocessing_teks` (korpus NLTK), dan `02_ekstraksi_fitur` (teks contoh).

## Cara Menjalankan

**Google Colab (disarankan, langsung dari GitHub):**
1. Buka notebook lewat badge **Open in Colab** di README tiap folder, atau di [colab.research.google.com](https://colab.research.google.com) pilih tab **GitHub** lalu masukkan `gabriellaaan`.
2. Jalankan sel pertama (menghubungkan Google Drive) dan izinkan akses.
3. Sesuaikan `path` data jika perlu, lalu **Runtime → Run all**.
4. Untuk menyimpan hasil (output) kembali ke repo: **File → Save a copy in GitHub**.

**Lokal:**
```bash
git clone https://github.com/gabriellaaan/machine-learning-practice-notebooks.git
cd machine-learning-practice-notebooks
pip install -r requirements.txt
python -m spacy download en_core_web_sm
jupyter notebook
```
Hapus atau lewati sel `drive.mount` dan ubah `path` data ke lokasi lokal. Visualisasi pohon keputusan memakai `pydotplus`, yang membutuhkan [Graphviz](https://graphviz.org/download/) terpasang di sistem.

## Penulis

Gabriella Mustika Anugraheni
S1 Sains Data, Universitas Logistik dan Bisnis Internasional (ULBI)
