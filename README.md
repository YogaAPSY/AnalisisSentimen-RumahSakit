# Analisis Sentimen Ulasan Pasien

Repositori ini berisi notebook eksperimen analisis sentimen ulasan pasien menggunakan IndoBERT P2 dan algoritma Machine Learning berbasis TF-IDF.

## Cakupan eksperimen

Notebook mendokumentasikan tahapan berikut:

1. Pembersihan dan normalisasi teks ulasan.
2. Pembagian dataset menjadi data training dan validation.
3. Augmentasi teks menggunakan Easy Data Augmentation (EDA): Synonym Replacement (SR), Random Insertion (RI), Random Deletion (RD), dan Random Swap (RS).
4. Augmentasi menggunakan Back-Translation dengan model Helsinki-NLP.
5. Pencarian hyperparameter IndoBERT P2.
6. Eksperimen Machine Learning berbasis TF-IDF.
7. Fine-tuning IndoBERT P2 dengan beberapa skenario augmentasi.
8. Perbandingan strategi penanganan class imbalance.
9. Evaluasi cross-domain pada dataset eksternal.
10. Rekapitulasi metrik dan visualisasi hasil eksperimen.

## File utama

- `revisi-2-github.ipynb` — notebook eksperimen yang telah diberi penjelasan dan judul bagian agar lebih mudah dibaca.

## Persiapan

Lingkungan eksekusi yang digunakan perlu menyediakan Python dan library yang diimpor pada masing-masing sel notebook. Instalasi library dilakukan melalui sel instalasi di notebook. Beberapa eksperimen juga memerlukan GPU agar proses pelatihan atau penerjemahan berjalan lebih efisien.

Checkpoint IndoBERT P2 dan model Back-Translation diunduh/dimuat oleh kode. Koneksi internet mungkin diperlukan pada pemanggilan pertama.

## Dataset dan direktori

Notebook menggunakan sejumlah file dataset dan artefak eksperimen, antara lain:

- Dataset ulasan yang akan dibersihkan dan diproses.
- `train_80.xlsx` dan `validation_20.xlsx`.
- File hasil augmentasi EDA dan Back-Translation.
- File hasil augmentasi LLM untuk eksperimen terkait.
- Dataset eksternal RSMH dan Alodokter untuk evaluasi cross-domain.
- Direktori model/checkpoint, vectorizer TF-IDF, dan hasil evaluasi.

Nama file dan lokasi direktori ditentukan pada bagian konfigurasi masing-masing sel. Sesuaikan path dengan lingkungan lokal atau server sebelum menjalankan notebook. File dataset dan artefak model tidak otomatis tersedia hanya dengan mengunduh notebook ini.

## Urutan menjalankan

Jalankan notebook dari atas ke bawah. Setiap tahap dapat menghasilkan file yang dibutuhkan oleh tahap berikutnya. Secara umum, alurnya adalah:

1. Persiapan lingkungan dan model dasar.
2. Pembersihan/normalisasi dan pembagian dataset.
3. Pembuatan data augmentasi.
4. Pencarian hyperparameter dan pelatihan model.
5. Evaluasi cross-domain.
6. Rekapitulasi hasil.

Beberapa sel di bagian bawah notebook berisi eksperimen alternatif atau lanjutan. Periksa konfigurasi input dan outputnya sebelum menjalankannya. Bagian fine-tuning untuk subset 25% dan 50% pada versi notebook ini masih berupa bagian dokumentasi dan belum memiliki implementasi kode.

## Catatan metodologi

- Data validation digunakan untuk evaluasi dan pemilihan model sesuai rancangan pada masing-masing eksperimen.
- Augmentasi ditujukan untuk data training; jangan menerapkan augmentasi pada data validation.
- Pada eksperimen Machine Learning, TF-IDF harus di-fit menggunakan data training, kemudian digunakan untuk mentransformasi data validation.
- Evaluasi cross-domain menggunakan model yang sudah dilatih dan berfokus pada inferensi di dataset eksternal.
- Perhatikan keterangan pada setiap eksperimen karena terdapat beberapa rancangan/variasi eksperimen dalam notebook ini. Jangan menggabungkan metrik dari protokol evaluasi yang berbeda tanpa menjelaskan perbedaannya.

## Privasi dan penggunaan data

Pastikan seluruh dataset yang diunggah ke repositori telah memperoleh izin dan dianonimkan sesuai kebijakan yang berlaku. Jangan mengunggah informasi identitas pasien, data rekam medis, data internal rumah sakit, kredensial, access token, atau file sensitif lainnya. Untuk repositori publik, gunakan data yang memang diizinkan untuk dibagikan atau sediakan petunjuk memperoleh dataset secara sah tanpa menyertakan datanya.

## Reproduksibilitas

Untuk memudahkan replikasi, cantumkan versi Python dan library, spesifikasi perangkat keras, random seed, versi checkpoint model, serta keterangan dataset yang digunakan. Hasil eksperimen dapat berbeda jika versi library, checkpoint, perangkat keras, atau konfigurasi berubah.
