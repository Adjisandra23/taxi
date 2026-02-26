# Introduce
Pada proyek ini, saya melakukan analisis terhadap dataset `Yellow Taxi Trip Records` yang terdiri dari lebih dari `5.000.000` baris data transaksi perjalan taksi di New York. Dataset ini mencakup berbagai informasi penting seperti waktu perjalanan, jarak tempuh, lokasi penjemputan dan pengantaran, tarif, hingga jumlah tip yang diberikan oleh pelanggan.

<br>

Analisis dimulai dengan proses **Exploratory Data Analysis (EDA)** untuk memahami karakteristik data, mendeteksi anomali, menangani missing values, serta mengidentifikasi pola dan hubungan antar variabel yang berpotensi memengaruhi tip_amount.

<br>

Selanjutnya, dilakukan proses feature engineering dan pembangunan model machine learning menggunakan **XGBoost Resgressor** untuk memprediksi nilai tip_amount yang diberikan customer kepada driver. Model ini dikembangkan dan dievaluasi menggunakan beberapa metrik performa regresi guna mengukur tingkat akurasi dan kemampuan generalisasi model.

<br>

Proyek ini bertujuan untuk:

* Memahami pola perilaku pemberian tip pada layanan taksi
* Mengidentifikasi faktor-faktor yang paling berpengaruh terhadap tip
* Membangun model prediksi yang dapat memperkirakan tip_amount secara akurat