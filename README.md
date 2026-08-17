- Melakukan proses data understanding dan eksplorasi awal dataset buku, rating, serta pengguna.<br>
- Melakukan data cleaning, filtering, penggabungan data, dan penyamaan unit item menjadi Book-Title.<br>
- Menerapkan eligible user filtering, iterative K-Core Filtering, serta pembagian data training dan testing.<br>
- Menyiapkan data CBF menggunakan metadata buku dan representasi TF-IDF.<br>
- Menyiapkan data UBCF melalui pembentukan user-item matrix serta analisis density dan sparsity.<br>
- Mengimplementasikan Content-Based Filtering dengan profil pengguna dan Cosine Similarity.<br>
- Mengimplementasikan User-Based Collaborative Filtering menggunakan Pearson Correlation Coefficient, Top-K Neighbor, dan Weighted Sum.<br>
- Menghasilkan rekomendasi Top-10 dari kedua metode.<br>
- Melakukan evaluasi dengan Precision, Recall, F1-Score, Recommendation Coverage, dan Hit Rate.<br>
- Menambahkan visualisasi dan analisis perbandingan kinerja CBF dan UBCF.<br>

<br>
<br>

- Hasil evaluasi menunjukkan CBF memperoleh Precision 0,0277, Recall 0,0840, dan F1-Score 0,0377.<br>
- UBCF memperoleh Precision 0,0033, Recall 0,0073, dan F1-Score 0,0042.<br>
- CBF menghasilkan Recommendation Coverage 100% dan Hit Rate 19,67%.<br>
- UBCF menghasilkan Recommendation Coverage 75% dan Hit Rate 3%.<br>
- Matriks user-item memiliki sparsity 99,846925%, sehingga membatasi kemampuan UBCF dalam memperoleh neighbor yang memadai.<br>
- Hasil perbandingan menunjukkan CBF memberikan relevansi rekomendasi yang lebih baik dibandingkan UBCF pada dataset penelitian.<br>
- CBF lebih sesuai ketika metadata buku tersedia dengan baik meskipun data interaksi sparse, sedangkan UBCF membutuhkan data rating yang lebih padat dan overlap - item antar pengguna yang lebih tinggi.<br>


Penelitian menggunakan Book Recommendation Dataset (Book-Crossing) dari Kaggle yang terdiri atas 271.360 data buku, 1.149.780 interaksi rating, dan 278.858 pengguna. Setelah cleaning, penghapusan rating implisit (rating 0), penyamaan item berdasarkan judul, serta iterative k-core filtering, diperoleh 4.196 pengguna, 16.490 judul buku, dan 133.907 interaksi. Data kemudian dibagi menjadi 105.453 data training dan 28.454 data testing. Evaluasi dilakukan terhadap 300 pengguna dari 3.135 pengguna yang memenuhi kriteria evaluasi.
