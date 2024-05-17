## Deteksi Kebersihan WC Berbasis IoT Menggunakan Sensor MQ-135 untuk Pemantauan Amonia

# Masalah
Masalah yang sering terjadi di WC umum adalah sulitnya mengetahui kebersihan dan bau secara real-time. Hal ini sering menyebabkan pengalaman yang tidak nyaman bagi pengguna WC umum, serta menyulitkan petugas kebersihan untuk memprioritaskan area yang perlu dibersihkan.

# Batasan Masalah
* Jenis Gas yang Dideteksi: Sistem ini hanya fokus pada deteksi gas amonia (NH3) menggunakan sensor MQ-135 dan tidak mendeteksi gas-gas lain yang mungkin ada di WC.
* Area Pemantauan: Sistem ini diterapkan pada WC umum di fasilitas seperti mall, stasiun, dan kantor besar, bukan pada WC pribadi atau skala kecil.
* Tingkat Amonia: Ambang batas deteksi gas amonia ditetapkan pada nilai tertentu (misalnya, 25 ppm) yang dianggap sebagai indikator bahwa WC perlu dibersihkan.
* Infrastruktur IoT: Sistem ini menggunakan mikrokontroler dengan konektivitas Wi-Fi (ESP32) untuk mengirim data ke cloud atau server untuk analisis lebih lanjut.
* Notifikasi: Notifikasi hanya diberikan melalui aplikasi Telegram berupa pesan, tidak melalui metode lain seperti panggilan telepon atau alarm fisik di tempat.
* Waktu Pemantauan: Sistem memantau WC secara real-time dengan frekuensi pengambilan data yang diatur (misalnya, setiap menit).
* Pengguna Sistem: Hanya petugas kebersihan yang ditugaskan yang akan menerima notifikasi, tidak untuk umum atau manajemen tingkat
* atas kecuali diperlukan.

# Rumusan Masalah
Bagaimana sistem berbasis IoT dapat mendeteksi dan memantau tingkat gas amonia di WC umum secara real-time menggunakan sensor MQ-135?
Apa saja parameter dan ambang batas yang harus ditetapkan untuk menentukan kapan WC membutuhkan pembersihan berdasarkan tingkat gas amonia yang terdeteksi?
Bagaimana data dari sensor MQ-135 dapat dikumpulkan, diproses, dan dianalisis untuk memberikan notifikasi otomatis kepada petugas kebersihan?
Apa saja komponen dan perangkat lunak yang dibutuhkan untuk mengintegrasikan sensor MQ-135 dengan platform IoT yang akan mengelola dan menyimpan data?
Bagaimana cara memastikan sistem notifikasi berjalan efektif dan dapat diandalkan sehingga petugas kebersihan menerima pemberitahuan tepat waktu saat tingkat amonia mencapai ambang batas?
Apa langkah-langkah pengujian dan kalibrasi yang diperlukan untuk memastikan akurasi dan keandalan sistem dalam berbagai kondisi penggunaan di WC umum?
Bagaimana solusi ini dapat diimplementasikan dan dikembangkan lebih lanjut untuk meningkatkan efisiensi pemantauan kebersihan WC di berbagai fasilitas umum?
Solusi yang Diberikan
Rancangan sistem ini melibatkan sensor MQ-135 yang dipasang di WC untuk mendeteksi gas amonia. Data yang dikumpulkan oleh sensor akan dibaca oleh mikrokontroler ESP32 dan dikirimkan melalui Wi-Fi ke platform IoT. Di sana, data disimpan dan dianalisis. Ketika konsentrasi amonia melebihi ambang batas yang ditetapkan, sistem akan mengirim notifikasi kepada petugas kebersihan melalui SMS atau push notification. Dengan demikian, petugas dapat merespons dengan cepat untuk menjaga kebersihan WC.

# Rancangan Sistem
Rancangan sistem alat pendeteksi kebersihan WC menggunakan IoT dengan sensor MQ-135 mencakup beberapa langkah. Pertama, sensor MQ-135 dipilih dan ditempatkan di titik strategis dalam WC untuk mendeteksi gas amonia. Sensor ini dihubungkan ke mikrokontroler ESP32, yang akan membaca dan mengirim data ke cloud melalui konektivitas Wi-Fi. Platform IoT seperti ThingsBoard, atau Blynk digunakan untuk menyimpan dan menganalisis data, dengan ambang batas konsentrasi amonia ditetapkan (misalnya, 25 ppm) untuk memicu notifikasi. Sistem ini kemudian mengirimkan notifikasi otomatis kepada petugas kebersihan melalui Telegram saat ambang batas terlampaui. Untuk memastikan keakuratan dan keandalan, dilakukan pengujian dan kalibrasi sensor. Implementasi awal di beberapa WC umum akan dievaluasi untuk pengembangan lebih lanjut, dengan tujuan meningkatkan efisiensi dan efektivitas pemantauan kebersihan WC serta kenyamanan pengguna.

# Uniqueness 
Deteksi Khusus: Sensor MQ-135 khusus untuk amonia, memastikan akurasi pemantauan.
Konektivitas IoT: Integrasi IoT memungkinkan pemantauan dan analisis data real-time.
Notifikasi Otomatis: Fitur notifikasi otomatis menginformasikan petugas kebersihan saat amonia melebihi ambang batas.
Efisiensi dan Responsif: Meningkatkan efisiensi dan responsivitas pengelolaan kebersihan WC.
Kesehatan dan Kenyamanan: Meningkatkan kesehatan dan kenyamanan pengguna dengan lingkungan yang lebih bersih.