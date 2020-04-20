Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus. Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis. kita akan membuat porjek sederhana seperti gambar berikut:

![capture_20200420024532](https://user-images.githubusercontent.com/55968737/79740171-18cc7c80-82b4-11ea-974a-1fe27d1f67ed.png)

Untuk Apa Visualisasi Data? Manfaat dari visualisasi data diantaranya adalah:
Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus.
Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses.
Membantu pengguna untuk menentukan keputusan.
Framework yang digunakan pada visualisasi data ini adalah: 
• Codeigniter v3.1.11 (PHP Framework) 
• Uikit v3.4.0 (UI Framework) 
• Google Charts (Visualization Framework)

# 1. Codeiginter
Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP. Codeigniter dapat diperoleh dengan cara mengunduh di website resminya. Instalasi codeigniter dilakukan dengan cara:

• Unduh file master Codeigniter v3.1.11
• Extrak file CI dan letakkan folder CI pada folder installan Xampp di dalam htdocs. 
• terus ganti nama folder yang kita inginkan disini saya mengannti nama foldernya menjadi visin-gcharts.
• Pastikan Xampp sudah berjalan dan akses melalui browser ke alamat localhost/visin-gcharts.

![capture_20200420031116](https://user-images.githubusercontent.com/55968737/79740549-b627b080-82b4-11ea-91dc-c0ae7ecc4355.png)

# 2. Instalasi Ukit
Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter. Berikut ini adalah langkah untuk mengintegrasikan Uikit kedalam Codeigniter:

• Unduh Uikit dari web resmi. Versi yang kita gunakan adalah Uikit Versi 3.
• Buat folder pada proyek Codeigniter dengan nama vendor. Simpan folder CSS dan JS dari Uikit kedalam folder vendor/uikit/.
• Buka file application/config/autoload.php dan cari baris kode $autoload['helper']=array(). Update menjadi $autoload['helper']=array('url') agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi seperti base_url()

![capture_20200420032032](https://user-images.githubusercontent.com/55968737/79741334-ecb1fb00-82b5-11ea-8277-a61f13f4eb9e.png)

# Instalasi Google Charts
Google Charts merupakan framework visualisasi data. Berisi grafik-grafik yang dapat digunakan secara mudah untuk memvisualkan data. Google Charts tidak menyediakan file-file yang harus disimpan dalam file lokal kita, tapi menyediakan tautan librari yang dapat diintegrasikan kedalam proyek Codeigniter. Ikuti langkah berikut untuk memasang Google Charts kedalam Codeigniter.

Lampirkan tautan librari Javascript pada elemen head. Update file application/views/visin.php:

![capture_20200420032435](https://user-images.githubusercontent.com/55968737/79741674-82e62100-82b6-11ea-860f-efddcb6b505b.png)

# Menyusun Problem statement
Berdasarkan data row yang sudah kita peroleh, problem statement dapat kita susun. Problem statement yang mungkin diperoleh dari data row terebut diantaranya adalah:

1. Bagaimana data penjualan berdasarkan region.
2. Bagaimana data penjualan berdasdarkan sales.
3. Bagaimana data penjualan berdasarkan produk.
4. Bagaimana data penjualan berdasarkan bulan di tahun tertentu.
Problem statement tidak terbatas seperti yang dicontohkan diatas. Penentuan problem statement sangat dipengaruhi oleh target pengguna. Oleh sebab itu, sebaiknya kita menentukan target pengguna terlebih dahulu dan juga melakukan wawancara untuk memperoleh problem statement yang tepat.

Data penjualan kita peroleh dari variabel Units untuk setiap item yang terjual. Oleh sebab itu pada tahap berikutnya kita perlu untuk menentukan algoritma agar diperoleh akumasi jumlah units berdasarkan kategori yang kita tentukan.
# Data penjualan Berdasarkan Region
• Format Tabulasi Format tabulasi yang kita harapkan adalah: Central n West n East n

• Algoritma Konversi Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi yang diharapkan. Ikuti algoritma berikut untuk membuatnya:

• Buatlah variabel array C.
• Lakukan perulangan untuk setiap data.
• Jika belum terdapat region yang sama didalam C simpan variabel region dan unit.
• Jika terdapat region yang sama dalam C maka jumlahkan unit. Algoritma diatas kita konversi dalam PHP.

# Menentukan Layout Visualisasi
![capture_20200420033423](https://user-images.githubusercontent.com/55968737/79742563-d9a02a80-82b7-11ea-85e4-5982a8997358.png)

Tahapan Visualisasi
Jika format data sudah sesuai maka selanjutnya adalah memvisualkan data menggunakan Google Charts. Pertama, pastikan kode pada file controllers/Visin.php adalah seperti berikut: