# Analisis Sentimen Pembelajaran Daring (E-Learning) Pasca-Pandemi

Proyek ini merupakan implementasi sistem analisis sentimen otomatis untuk mengevaluasi efektivitas pembelajaran daring dari perspektif siswa. Menggunakan teknik *Natural Language Processing* (NLP) dan algoritma *Machine Learning* XGBoost, proyek ini mengidentifikasi elemen-elemen kunci dalam ruang kelas luring yang sulit digantikan oleh platform digital.

## 🚀 Deskripsi Proyek
Meskipun *e-learning* memberikan fleksibilitas selama pandemi, evaluasi jangka panjang mengenai efektivitasnya sangat krusial. Proyek ini menganalisis 582 respons terbuka dari siswa (dataset India) untuk memetakan sentimen mereka. Kami membangun *pipeline* analisis dari nol, mulai dari pembersihan data hingga pemodelan, untuk mendapatkan wawasan berbasis data (*data-driven insights*) mengenai pilar utama efektivitas pembelajaran.

## 🛠️ Tech Stack
* **Language:** Python
* **Library NLP:** `NLTK`, `TextBlob` (Tokenization, Stemming, Stopwords Removal)
* **Feature Engineering:** `Scikit-Learn` (TF-IDF Vectorization)
* **Modeling:** `XGBoost` (dengan penyeimbang bobot untuk *imbalanced dataset*)
* **Visualization:** `Matplotlib`, `Seaborn`

## 📊 Hasil Utama
* **Akurasi Model:** Mencapai **89%** setelah optimalisasi *balanced sample weights*.
* **Feature Importance:** Model mengidentifikasi fitur kata seperti **"presence"** dan **"classmate replication"** sebagai indikator terkuat sentimen negatif, membuktikan bahwa hilangnya kehadiran sosial (*social presence*) adalah hambatan terbesar *e-learning*.

## 📂 Struktur Folder
```text
├── data/
│   └── student_survey_processed.csv   # Dataset utama
├── notebooks/
│   └── Sentiment_Analysis.ipynb       # Kode lengkap (Preprocessing hingga Modeling)
├── requirements.txt                   # Daftar dependensi library
├── .gitignore                         # File untuk mengabaikan sampah sistem
└── README.md                          # Dokumentasi proyek

