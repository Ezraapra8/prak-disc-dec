# Praktik 10 - Data Terdistribusi

Judul Modul : Data Terdistribusi<br>
Mata Kuliah : **Praktikum Sistem Terdistribusi dan Terdesentralisasi**


| Field | Keterangan |
| :--- | :--- |
| **Nama** | Ezra Adyatma Pranantio |
| **NIM** | 255410002 |

---

## 📌 Tujuan Praktikum

1. Memahami konsep dasar data terdistribusi dan distributed database serta penerapannya dalam pengelolaan data.

2. Mengenal YugabyteDB sebagai salah satu sistem basis data terdistribusi yang mendukung skalabilitas dan high availability.

3. Memahami arsitektur YugabyteDB, termasuk fungsi node dan cluster dalam pengelolaan serta penyimpanan data.

4. Memahami konsep sharding sebagai metode pembagian data ke beberapa tablet dalam sebuah cluster.

5. Mengetahui perbedaan metode range sharding dan hash sharding serta penerapannya dalam pengelolaan data.

6. Mempelajari proses distribusi data dan pengaruhnya terhadap performa query melalui perintah EXPLAIN ANALYZE.


## 📖 Dasar Teori

<p align ="justify">Data terdistribusi merupakan konsep penyimpanan dan pengelolaan data yang tersebar pada beberapa lokasi atau server. Konsep ini digunakan untuk meningkatkan skalabilitas dan high availability sehingga sistem tetap dapat mengelola data ketika jumlah pengguna maupun kebutuhan penyimpanan meningkat. Distributed database merupakan sistem basis data yang menyimpan dan mengelola data melalui beberapa node yang saling terhubung dalam satu kesatuan sistem.

<p align ="justify">YugabyteDB merupakan salah satu distributed SQL database yang digunakan untuk mengelola data secara terdistribusi. Sistem ini mendukung penyimpanan data pada beberapa node dalam sebuah cluster. Arsitektur YugabyteDB memungkinkan setiap node bekerja sama dalam mengelola dan mendistribusikan data. Node merupakan bagian dari sistem yang menjalankan layanan basis data, sedangkan cluster merupakan kumpulan beberapa node yang bekerja bersama untuk menyediakan layanan penyimpanan dan pengelolaan data.

<p align ="justify">Sharding merupakan proses pembagian baris-baris tabel ke beberapa bagian yang disebut tablet dalam sebuah cluster. Pembagian ini dilakukan berdasarkan primary key sehingga setiap baris dapat diarahkan ke tablet tertentu secara deterministik. Dengan adanya sharding, data dapat didistribusikan ke beberapa bagian penyimpanan untuk membantu proses pengelolaan dan akses data.

<p align ="justify">Terdapat dua metode utama dalam sharding, yaitu range sharding dan hash sharding. Range sharding membagi data berdasarkan rentang nilai pada primary key. Metode ini sesuai untuk query yang melakukan pencarian berdasarkan rentang nilai tertentu karena data yang dicari dapat diarahkan ke bagian penyimpanan yang sesuai. Sementara itu, hash sharding membagi data berdasarkan hasil proses hash dari primary key. Metode ini dapat membantu penyebaran data, tetapi kurang sesuai untuk query yang membutuhkan pencarian berdasarkan rentang nilai.

<p align ="justify">Tablet merupakan bagian penyimpanan yang terbentuk dari proses pembagian tabel dalam YugabyteDB. Setiap tablet menyimpan sebagian data dari tabel dan dapat didistribusikan ke node yang berbeda dalam cluster. Distribusi data tersebut memungkinkan sistem membagi beban penyimpanan dan pemrosesan sesuai dengan pembagian data yang telah ditentukan.

<p align ="justify">Performa query berkaitan dengan waktu dan sumber daya yang dibutuhkan sistem untuk mengambil atau mengolah data. Dalam YugabyteDB, performa query dapat diamati menggunakan perintah EXPLAIN ANALYZE dengan informasi distribusi melalui DIST. Hasilnya dapat menunjukkan jumlah baris yang dibaca, permintaan pembacaan data, serta waktu eksekusi. Melalui pengamatan tersebut, dapat diketahui bagaimana metode sharding dan distribusi data memengaruhi proses pencarian, baik untuk seluruh data, satu baris, maupun pencarian berdasarkan rentang tertentu.

<br>

# 📝Pembahasan Praktikum

## 0. Pengantar

### Mengakses Halaman Unduhan Resmi YugabyteDB

<img src="images/gambar 1_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses pertama pada praktikum ini adalah mengakses situs resmi pengunduhan YugabyteDB melalui peramban web pada alamat <code>https://download.yugabyte.com</code>. Tujuan utama dari tahapan ini adalah untuk memperoleh paket distribusi perangkat lunak basis data terdistribusi YugabyteDB versi stabil terbaru serta melihat perintah instalasi yang direkomendasikan. Pada halaman awal tersebut ditampilkan informasi bahwa server YugabyteDB dan SQL shell dirilis di bawah lisensi sumber terbuka Apache 2.0. Pengguna dapat memilih metode pemasangan mulai dari instalasi lokal (<i>Local Install</i>), klaster multi-node, hingga layanan terkelola YugabyteDB Aeon maupun migrasi melalui YugabyteDB Voyager. Untuk kebutuhan praktikum di lingkungan subsistem Linux (WSL), bagian yang diperhatikan adalah opsi instalasi lokal untuk sistem operasi Linux dengan arsitektur prosesor x86_64. Halaman dokumentasi tersebut juga menyediakan panduan perintah dasar seperti pengunduhan menggunakan <code>wget</code>, ekstraksi arsip kompresi <code>tar xvfz</code>, serta perintah awal menjalankan layanan <code>yugabyted start</code>. Informasi versi rilis jangka panjang (LTS) seperti V2025.2 membantu memastikan kompatibilitas fitur YSQL dan YCQL selama pengujian klaster berlangsung. Melalui tahapan ini, praktikan memahami sumber distribusi resmi biner YugabyteDB sebelum melakukan persiapan direktori di terminal Ubuntu. Keberhasilan mengakses halaman ini menjadi acuan awal yang valid untuk mengunduh paket instalasi yang sesuai dengan arsitektur sistem operasi yang digunakan.</p>

### Pembuatan Struktur Direktori Kerja YugabyteDB

<img src="images/gambar2_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedua ini merupakan tahap persiapan ruang kerja di dalam terminal Ubuntu WSL dengan berpindah ke direktori home menggunakan perintah <code>cd ~</code>. Setelah berada di direktori utama pengguna, dijalankan perintah <code>mkdir -p ~/master/dbms/yugabytedb ~/sofware/dbms ~/env/bash/dbms</code> untuk membentuk struktur folder secara terorganisir. Tujuan pembuatan tiga jalur direktori terpisah ini adalah untuk memisahkan antara berkas arsip mentah hasil unduhan, direktori instalasi perangkat lunak aktif, dan skrip pengaturan variabel lingkungan. Penggunaan opsi <code>-p</code> pada perintah <code>mkdir</code> berfungsi untuk menciptakan seluruh direktori induk maupun subdirektori secara otomatis tanpa memunculkan pesan galat apabila folder induknya belum tersedia. Direktori <code>~/master/dbms/yugabytedb</code> difungsikan sebagai tempat penyimpanan berkas kompresi instalasi agar mudah dilacak jika diperlukan instalasi ulang. Sementara itu, direktori <code>~/sofware/dbms</code> disiapkan untuk menampung hasil ekstraksi program YugabyteDB yang akan dieksekusi oleh sistem. Adapun direktori <code>~/env/bash/dbms</code> berperan sebagai wadah penyimpanan berkas konfigurasi jalur eksekusi (<i>PATH</i>) agar perintah YugabyteDB dapat dipanggil dari lokasi mana pun. Pemisahan struktur direktori seperti ini merupakan praktik administrasi sistem yang rapi dalam mengelola berbagai perangkat lunak manajemen basis data. Dengan terbentuknya ketiga direktori tersebut, lingkungan sistem operasi telah siap menerima berkas instalasi YugabyteDB pada tahapan berikutnya.</p>

### Navigasi ke Direktori Penyimpanan Arsip Master

<img src="images/gambar3_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses ketiga yang terlihat pada terminal adalah perpindahan direktori kerja aktif menuju folder master menggunakan perintah <code>cd ~/master/dbms/yugabytedb</code>. Tujuan dari langkah navigasi ini adalah memastikan bahwa berkas paket instalasi yang akan diunduh dari internet tersimpan tepat di dalam direktori penyimpanan arsip yang telah disiapkan sebelumnya. Perubahan prompt pada baris perintah dari <code>~$</code> menjadi <code>~/master/dbms/yugabytedb$</code> menunjukkan bahwa lokasi kerja shell saat ini telah berhasil berpindah ke direktori target. Fungsi utama pengaturan lokasi direktori sebelum pengunduhan adalah mencegah penumpukan berkas berukuran besar di direktori home utama pengguna. Selain itu, penempatan arsip pada direktori khusus mempermudah pengelolaan versi paket perangkat lunak apabila di kemudian hari dilakukan pembaruan rilis YugabyteDB. Langkah ini juga meminimalkan risiko kesalahan jalur saat menjalankan perintah ekstraksi berkas arsip pada tahap selanjutnya. Dalam administrasi lingkungan Linux, memastikan posisi direktori aktif sebelum mengeksekusi perintah manipulasi berkas merupakan kebiasaan penting untuk menjaga keteraturan struktur sistem berkas. Dengan posisi prompt yang sudah berada di dalam <code>~/master/dbms/yugabytedb</code>, terminal kini siap menjalankan proses pengunduhan biner YugabyteDB.</p>

### Pengunduhan Paket Biner YugabyteDB untuk Linux

<img src="images/gambar4_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses keempat pada praktikum ini adalah mengunduh paket instalasi YugabyteDB untuk platform Linux x86_64 menggunakan utilitas baris perintah <code>wget</code>. Perintah yang dieksekusi mengambil arsip terkompresi bernama <code>yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz</code> langsung dari repositori resmi <code>software.yugabyte.com</code>. Selama proses berlangsung, sistem melakukan resolusi nama domain (DNS) dan membuka koneksi aman HTTPS menuju server distribusi YugabyteDB. Server kemudian memberikan respons pengalihan sementara (<i>HTTP 307 Temporary Redirect</i>) menuju server konten <code>downloads.yugabyte.com</code> sebelum akhirnya memulai transfer data dengan status <code>200 OK</code>. Tujuan dari pengunduhan melalui terminal secara langsung adalah memperoleh arsip biner lengkap tanpa perlu memindahkan berkas secara manual dari sistem operasi host Windows ke dalam WSL. Berkas arsip yang diunduh memiliki ukuran sekitar 457 MB dan tersimpan utuh di dalam direktori <code>~/master/dbms/yugabytedb</code> setelah progres mencapai 100 persen. Paket ini berisi seluruh komponen inti YugabyteDB, meliputi <code>yb-master</code>, <code>yb-tserver</code>, alat manajemen klaster <code>yugabyted</code>, serta klien baris perintah <code>ysqlsh</code> dan <code>ycqlsh</code>. Keberhasilan pengunduhan yang ditandai dengan pesan <i>saved</i> menandakan bahwa paket instalasi telah tersedia secara lokal dan siap untuk diekstrak.</p>

### Pengujian Awal Variabel Lingkungan sebelum Konfigurasi

<img src="images/gambar5_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kelima ini menampilkan pengujian pemuatan berkas variabel lingkungan YugabyteDB dari direktori home menggunakan perintah <code>source ~/env/bash/dbms/yugabytedb</code>. Saat perintah tersebut dijalankan, sistem shell Bash menampilkan pesan keluaran <code>No such file or directory</code> karena berkas konfigurasi lingkungan tersebut memang belum dibuat pada tahap ini. Tujuan dari pengujian ini adalah untuk memverifikasi keberadaan skrip pengaturan <i>environment variable</i> sebelum proses instalasi dan konfigurasi direktori aplikasi diselesaikan. Perintah <code>source</code> sendiri berfungsi untuk membaca dan mengeksekusi isi suatu berkas skrip ke dalam sesi shell yang sedang aktif saat itu juga tanpa perlu membuka terminal baru. Dalam pengelolaan perangkat lunak basis data di Linux, berkas skrip lingkungan biasanya digunakan untuk mendaftarkan lokasi folder <code>bin</code> aplikasi ke dalam variabel <code>PATH</code> sistem. Pesan galat yang muncul menjadi indikator diagnostik yang jelas bahwa konfigurasi jalur eksekusi belum didefinisikan sehingga perintah <code>yugabyted</code> maupun <code>ysqlsh</code> belum dapat dipanggil secara global. Hal ini menegaskan perlunya menyelesaikan proses ekstraksi aplikasi, penempatan direktori perangkat lunak, serta pembuatan berkas skrip lingkungan terlebih dahulu. Dengan mengetahui kondisi awal ini, praktikan memahami hubungan antara keberadaan berkas skrip lingkungan dengan kemudahan akses perintah CLI YugabyteDB.</p>

## 1. Instalasi

### Ekstraksi Arsip Paket Instalasi YugabyteDB

<img src="images/gambar6_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses keenam adalah mengekstrak isi berkas arsip terkompresi <code>yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz</code> menggunakan utilitas <code>tar -xvf</code> di dalam direktori master. Opsi <code>-x</code> berfungsi untuk mengekstrak berkas dari dalam arsip, opsi <code>-v</code> menampilkan daftar seluruh berkas yang sedang diproses secara rinci di layar terminal, dan opsi <code>-f</code> menentukan nama berkas arsip target. Tujuan dari proses ekstraksi ini adalah membuka seluruh struktur direktori beserta program biner YugabyteDB agar dapat dijalankan oleh sistem operasi Ubuntu. Selama proses berlangsung, terlihat berbagai komponen penting diekstrak ke dalam folder <code>yugabyte-2025.2.3.0/bin/</code>, antara lain <code>yugabyted</code>, <code>ysqlsh</code>, <code>yb-master</code>, <code>yb-tserver</code>, <code>yb-admin</code>, serta skrip pendukung <code>post_install.sh</code>. Komponen <code>yb-master</code> berperan sebagai pengelola metadata sistem dan koordinasi penempatan tablet pada klaster, sedangkan <code>yb-tserver</code> bertugas menangani penyimpanan serta pemrosesan permintaan data aktual. Selain itu, terdapat pula utilitas diagnostik seperti <code>sst_dump</code>, <code>yb-ysck</code>, dan komponen antarmuka web <code>yugabyted-ui</code> untuk pemantauan klaster secara visual. Ekstraksi ini membentuk direktori distribusi mandiri yang memuat seluruh pustaka pendukung dan dependensi internal yang dibutuhkan YugabyteDB. Setelah seluruh baris berkas selesai diekstrak tanpa pesan kesalahan, paket perangkat lunak siap dipindahkan ke direktori instalasi aktif.</p>

### Pemindahan Direktori Aplikasi ke Lokasi Perangkat Lunak Aktif

<img src="images/gambar7_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses ketujuh ini melakukan pemindahan hasil ekstraksi direktori <code>yugabyte-2025.2.3.0</code> dari folder arsip master menuju direktori perangkat lunak aktif <code>~/sofware/dbms/</code> menggunakan perintah <code>mv</code>. Tujuan pemindahan ini adalah memisahkan lokasi penyimpanan arsip mentah dari direktori aplikasi yang akan digunakan secara operasional oleh layanan basis data. Setelah perintah pemindahan selesai, dijalankan perintah <code>ls -la ~/sofware/dbms/yugabyte-2025.2.3.0/</code> untuk memverifikasi kelengkapan isi serta izin akses seluruh subdirektori di lokasi baru. Keluaran terminal memperlihatkan struktur lengkap direktori instalasi YugabyteDB yang meliputi folder <code>bin</code>, <code>lib</code>, <code>postgres</code>, <code>pylib</code>, <code>python</code>, <code>share</code>, <code>tools</code>, dan <code>www</code>. Selain subdirektori program, terdapat pula berkas konfigurasi bawaan seperti <code>auto_flags.json</code>, <code>master_flags.xml</code>, <code>tserver_flags.xml</code>, serta <code>version_metadata.json</code>. Keberadaan folder <code>postgres</code> menunjukkan integrasi lapisan eksekusi SQL YugabyteDB (YSQL) yang dibangun di atas arsitektur kueri PostgreSQL untuk mendukung kompatibilitas SQL terdistribusi. Sementara itu, folder <code>www</code> menyimpan aset antarmuka web yang digunakan oleh layanan pemantauan klaster YugabyteDB UI. Verifikasi daftar berkas ini memastikan bahwa seluruh komponen perangkat lunak telah berpindah secara utuh dan memiliki hak akses baca serta eksekusi yang sesuai bagi pengguna.</p>

### Pembuatan Tautan Simbolik (Symbolic Link) Direktori Instalasi

<img src="images/gambar8_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedelapan pada tahap instalasi ini adalah membuat tautan simbolik atau <i>symbolic link</i> bernama <code>yugabytedb</code> yang mengarah ke direktori versi spesifik <code>yugabyte-2025.2.3.0</code> di dalam <code>~/sofware/dbms</code>. Perintah yang digunakan adalah <code>ln -sfn yugabyte-2025.2.3.0 yugabytedb</code>, yang kemudian diverifikasi melalui perintah <code>ls -la yugabyte*</code>. Tujuan pembuatan tautan simbolik ini adalah menyediakan nama jalur direktori yang tetap dan generik tanpa terikat pada nomor versi rilis tertentu. Opsi <code>-s</code> berfungsi menciptakan tautan lunak (<i>soft link</i>), opsi <code>-f</code> memaksa penimpaan apabila tautan lama sudah ada, dan opsi <code>-n</code> mencegah dereferensi jika target tautan berupa direktori. Pada keluaran <code>ls -la</code>, tanda huruf <code>l</code> di awal atribut izin akses serta panah <code>yugabytedb -> yugabyte-2025.2.3.0</code> membuktikan bahwa tautan simbolik telah aktif dengan benar. Dengan adanya tautan ini, konfigurasi variabel lingkungan maupun skrip otomasi cukup merujuk ke jalur <code>~/sofware/dbms/yugabytedb</code>. Apabila di masa mendatang dilakukan pembaruan ke versi YugabyteDB yang lebih baru, administrator hanya perlu mengarahkan ulang tautan simbolik tersebut tanpa mengubah konfigurasi sistem lainnya. Langkah ini meningkatkan fleksibilitas pemeliharaan perangkat lunak basis data di lingkungan pengembangan maupun praktikum.</p>

### Eksekusi Skrip Konfigurasi Pasca-Instalasi (`post_install.sh`)

<img src="images/gambar9_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kesembilan adalah menjalankan skrip pasca-instalasi <code>./post_install.sh</code> dari dalam direktori <code>~/sofware/dbms/yugabytedb/bin</code>. Tujuan utama dari eksekusi skrip ini adalah melakukan penyesuaian pustaka dinamis (<i>dynamic linker patching</i>) pada biner YugabyteDB serta memverifikasi integritas modul kriptografi OpenSSL dan FIPS. Selama skrip berjalan, sistem menguji berbagai algoritma keamanan mulai dari fungsi hash (HMAC, SHA1, SHA2, SHA3), penyandian simetris (AES_GCM, AES_ECB), tanda tangan digital (RSA, ECDSA, DSA), hingga mekanisme derivasi kunci (PBKDF2, HKDF, TLS13_KDF). Setiap modul pengujian menampilkan status <code>Pass</code> sebagai bukti bahwa fungsi kriptografi dan pustaka sistem yang dibawa oleh paket instalasi bekerja dengan normal di lingkungan Ubuntu WSL. Selain memvalidasi keamanan kriptografi, skrip <code>post_install.sh</code> juga memastikan seluruh biner di dalam folder <code>bin</code> dan <code>postgres/bin</code> dapat menemukan pustaka bersama di direktori <code>lib</code> secara mandiri. Pesan penutup <code>INSTALL PASSED</code> pada baris terakhir menjadi konfirmasi resmi bahwa proses instalasi biner YugabyteDB telah lolos seluruh pengujian internal. Tanpa menjalankan tahapan ini, biner YugabyteDB berpotensi mengalami kegagalan pemuatan pustaka saat node klaster mulai dijalankan. Dengan status kelulusan tersebut, perangkat lunak YugabyteDB telah siap dikonfigurasi pada tingkat parameter sistem operasi.</p>

### Verifikasi Batas Sumber Daya Sistem (`limits.conf`)

<img src="images/gambar10_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kesepuluh ini menampilkan pemeriksaan konfigurasi batas sumber daya sistem operasi Linux pada berkas <code>/etc/security/limits.conf</code> menggunakan perintah <code>tail -n 12</code>. Tujuan pengecekan ini adalah memastikan bahwa sistem operasi memberikan alokasi batas berkas terbuka (<i>open files</i>), jumlah proses, serta antrean pesan yang memadai bagi operasional klaster YugabyteDB. Sebagai basis data terdistribusi dengan arsitektur penyimpanan LSM-tree (DocDB), YugabyteDB membuka banyak berkas SSTable dan koneksi jaringan antar-node secara bersamaan. Pada hasil pembacaan konfigurasi terlihat bahwa nilai <code>soft nofile</code> dan <code>hard nofile</code> telah ditetapkan sebesar <code>1048576</code> untuk mencegah galat <i>too many open files</i>. Selain itu, batas jumlah proses pengguna (<code>nproc</code>) diatur pada angka <code>12000</code>, ukuran antrean pesan (<code>msgqueue</code>) sebesar <code>819200</code>, ukuran tumpukan memori (<code>stack</code>) sebesar <code>8192</code>, serta batas CPU dan penguncian memori (<code>locks</code>) diatur ke <code>unlimited</code>. Pengaturan parameter kernel dan batasan pengguna seperti ini sangat krusial agar node-node YugabyteDB tetap stabil ketika menangani replikasi data dan operasi sharding secara paralel. Verifikasi terhadap dua belas baris terakhir berkas <code>limits.conf</code> memastikan bahwa penyesuaian batas sistem telah tersimpan secara permanen. Dengan terpenuhinya syarat batas sumber daya tersebut, performa dan keandalan klaster multi-node pada lingkungan lokal dapat terjaga dengan baik.</p>

### Memulai Ulang Subsistem WSL (`wsl --shutdown`)

<img src="images/gambar10a_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kesebelas memperlihatkan langkah keluar dari sesi terminal Ubuntu menggunakan perintah <code>exit</code>, yang kemudian diikuti dengan eksekusi perintah <code>wsl --shutdown</code> pada terminal host Windows (UCRT64/Git Bash). Tujuan dari penghentian penuh subsistem WSL ini adalah untuk menerapkan ulang konfigurasi batas sumber daya sistem (<code>limits.conf</code>) dan sesi pengguna yang baru saja diperbarui. Dalam lingkungan Windows Subsystem for Linux (WSL2), perubahan pada berkas konfigurasi tingkat sistem sering kali belum berlaku aktif sebelum instans mesin virtual Linux dihentikan dan dimuat ulang. Perintah <code>wsl --shutdown</code> berfungsi mematikan seluruh distribusi Linux yang sedang berjalan di latar belakang secara bersih sehingga kernel dan layanan sesi pengguna dapat diinisialisasi ulang saat terminal dibuka kembali. Langkah ini mencegah terjadinya ketidaksesuaian batas <i>ulimit</i> yang dapat menyebabkan node YugabyteDB gagal menyala atau mengalami pembatasan proses. Setelah proses shutdown selesai, membuka kembali terminal Ubuntu akan memulai sesi login baru yang sudah mewarisi seluruh pengaturan batas sumber daya terbaru. Tahapan ini menunjukkan pemahaman penting mengenai siklus hidup layanan pada lingkungan virtualisasi WSL saat mempersiapkan infrastruktur basis data terdistribusi. Dengan dimuat ulangnya sesi Ubuntu, sistem kini siap untuk tahapan aktivasi variabel lingkungan dan pengoperasian klaster.</p>

### Pemeriksaan Isi Berkas Variabel Lingkungan YugabyteDB

<img src="images/gambar11_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedua belas ini menampilkan pemeriksaan isi berkas konfigurasi lingkungan <code>~/env/bash/dbms/yugabytedb</code> menggunakan perintah <code>cat</code>. Keluaran terminal memperlihatkan satu baris perintah ekspor variabel jalur, yaitu <code>export PATH="$HOME/sofware/dbms/yugabytedb/bin:$HOME/sofware/dbms/yugabytedb/postgres/bin:$HOME/sofware/dbms/yugabytedb/tools:$PATH"</code>. Tujuan pembuatan dan pemeriksaan berkas ini adalah untuk mendefinisikan jalur pencarian program biner YugabyteDB agar dapat dikenali langsung oleh shell Bash. Penambahan direktori <code>yugabytedb/bin</code> memungkinkan pengguna mengeksekusi perintah utama seperti <code>yugabyted</code> dan <code>ysqlsh</code> tanpa harus mengetikkan jalur direktori lengkapnya. Sementara itu, penyertaan jalur <code>postgres/bin</code> dan <code>tools</code> berfungsi menyediakan akses cepat ke utilitas pendukung PostgreSQL serta alat diagnostik dan pemeliharaan basis data. Penggunaan tanda kutip ganda serta penyertaan <code>:$PATH</code> di bagian akhir memastikan bahwa jalur lama sistem operasi tetap dipertahankan dan tidak tertimpa. Pemisahan konfigurasi <code>PATH</code> ke dalam berkas khusus seperti ini memudahkan pengelolaan lingkungan apabila terdapat beberapa sistem basis data berbeda di dalam satu mesin. Melalui verifikasi dengan <code>cat</code>, dipastikan bahwa sintaks penulisan jalur direktori di dalam berkas skrip sudah tepat dan siap dimuat ke sesi shell aktif.</p>

### Aktivasi Variabel Lingkungan dan Pengujian CLI `yugabyted`

<img src="images/gambar12_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses ketiga belas adalah mengaktifkan berkas konfigurasi lingkungan dengan perintah <code>source ~/env/bash/dbms/yugabytedb</code> dan menguji ketersediaan antarmuka baris perintah melalui <code>yugabyted --help</code>. Berbeda dengan percobaan awal sebelum instalasi, kali ini perintah <code>source</code> berhasil memuat variabel <code>PATH</code> tanpa pesan galat. Keberhasilan tersebut langsung dibuktikan dengan tampilnya panduan lengkap utilitas <code>yugabyted</code> saat dipanggil dari terminal. Utilitas <code>yugabyted</code> berfungsi sebagai antarmuka baris perintah terpadu untuk membuat, mengonfigurasi, memantau, mencadangkan, hingga menghentikan klaster YugabyteDB. Pada daftar perintah yang ditampilkan terdapat berbagai subperintah operasional seperti <code>start</code>, <code>stop</code>, <code>destroy</code>, <code>status</code>, <code>connect</code>, <code>demo</code>, dan <code>configure</code>. Subperintah <code>configure</code> memiliki peran penting dalam praktikum ini karena digunakan untuk mengatur kebijakan penempatan data (<i>data placement</i>) dan toleransi kesalahan klaster. Pengujian bantuan CLI ini memastikan bahwa seluruh biner eksekusi YugabyteDB telah terintegrasi dengan baik ke dalam lingkungan shell Ubuntu pengguna. Dengan aktifnya perintah <code>yugabyted</code> secara global, proses pembentukan klaster multi-node dapat segera dilaksanakan.</p>

## 2. Buat Kluster

### Menjalankan Node Pertama Klaster YugabyteDB

<img src="images/gambar13_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses keempat belas merupakan langkah awal pembentukan klaster YugabyteDB dengan menjalankan node pertama menggunakan perintah <code>yugabyted start</code>. Parameter <code>--advertise_address 127.0.0.1</code> ditetapkan untuk mendefinisikan alamat IP jaringan yang digunakan node pertama agar dapat dikenali oleh klien maupun node lain yang akan bergabung. Parameter <code>--base_dir=${HOME}/var/node1</code> berfungsi menentukan direktori khusus tempat penyimpanan berkas data, log, dan konfigurasi milik node pertama secara terisolasi. Sementara itu, parameter <code>--cloud_location aws.us-east-2.us-east-2a</code> mensimulasikan penempatan topologi geografis node pada penyedia cloud AWS, wilayah <i>us-east-2</i>, dan zona ketersediaan <i>us-east-2a</i>. Penetapan lokasi zona yang berbeda-beda pada tiap node lokal sangat penting sebagai fondasi pengujian replikasi lintas zona dan toleransi kegagalan (<i>fault tolerance</i>). Karena belum menyertakan parameter <code>--join</code>, node pertama ini otomatis menginisialisasi klaster baru dan bertindak sebagai titik koordinasi awal bagi klaster. Pemisahan alamat IP loopback dan direktori kerja memungkinkan simulasi arsitektur terdistribusi multi-node dijalankan di dalam satu mesin Ubuntu WSL. Eksekusi perintah ini memulai proses latar belakang <code>yb-master</code>, <code>yb-tserver</code>, serta layanan antarmuka pemantauan web untuk node pertama.</p>

### Verifikasi Keberhasilan Inisialisasi Node Pertama

<img src="images/gambar13a_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kelima belas menampilkan keluaran terminal yang mengonfirmasi bahwa proses inisialisasi dan penyalaan node pertama pada alamat <code>127.0.0.1</code> telah berhasil dijalankan. Pesan <code>YugabyteDB Started</code>, <code>UI ready</code>, dan <code>Data placement constraint successfully verified</code> menandakan seluruh layanan inti node pertama telah aktif. Tabel ringkasan yang ditampilkan memberikan informasi operasional penting, meliputi status proses <code>Running.</code>, status lapisan SQL <code>YSQL Status : Ready</code>, serta nilai awal <code>Replication Factor : 1</code> karena baru terdapat satu node aktif. Selain itu, ditampilkan pula alamat antarmuka web pemantauan di <code>http://127.0.0.1:15433</code>, string koneksi JDBC pada port <code>5433</code>, serta perintah koneksi klien untuk antarmuka YSQL dan YCQL. Sistem juga mencatat lokasi direktori penyimpanan data di <code>/home/ezraapra8/var/node1/data</code>, lokasi log di <code>/home/ezraapra8/var/node1/logs</code>, serta identitas unik klaster berupa <code>Universe UUID</code>. Peringatan mengenai <i>transparent hugepages</i> dan mode tanpa autentikasi merupakan pemberitahuan standar untuk lingkungan pengujian lokal non-produksi. Keberadaan <i>Universe UUID</i> yang valid menjadi acuan identitas klaster yang akan diikuti oleh node-node berikutnya saat bergabung. Dengan selesainya inisialisasi ini, node pertama telah siap melayani koneksi SQL maupun menerima permintaan penggabungan node baru.</p>

### Pengecekan Status Operasional Node Pertama

<img src="images/gamabr 13b_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses keenam belas ini menunjukkan verifikasi status operasional node pertama secara eksplisit menggunakan perintah <code>yugabyted status --base_dir=${HOME}/var/node1</code>. Tujuan dari pengecekan status ini adalah memastikan bahwa layanan proses latar belakang node pertama tetap berjalan stabil setelah proses penyalaan awal selesai. Penggunaan parameter <code>--base_dir=${HOME}/var/node1</code> sangat diperlukan dalam arsitektur multi-node lokal agar utilitas <code>yugabyted</code> membaca berkas konfigurasi dan status proses milik node pertama secara spesifik. Hasil keluaran memperlihatkan bahwa status <code>yugabyted</code> berada pada kondisi <code>Running.</code> dan <code>YSQL Status</code> berada pada status <code>Ready</code>. Informasi lain seperti alamat UI web, port koneksi YSQL maupun YCQL, direktori log, serta identitas <i>Universe UUID</i> juga ditampilkan kembali secara konsisten. Dalam operasional klaster basis data terdistribusi, perintah <code>status</code> berfungsi sebagai alat pemantauan kesehatan cepat untuk mendeteksi apabila ada layanan node yang berhenti secara tidak terduga. Konsistensi nilai <i>Universe UUID</i> dan kesiapan layanan YSQL memastikan bahwa node pertama berfungsi normal sebagai koordinator awal klaster. Tahapan verifikasi ini memberikan kepastian sebelum melanjutkan proses penambahan node kedua ke dalam klaster.</p>

### Menjalankan dan Menggabungkan Node Kedua ke dalam Klaster

<img src="images/gambar 14_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses ketujuh belas adalah menjalankan node kedua pada alamat IP loopback <code>127.0.0.2</code> sekaligus menggabungkannya ke dalam klaster yang sudah dibentuk oleh node pertama. Perintah yang dijalankan menyertakan parameter <code>--advertise_address 127.0.0.2</code>, <code>--base_dir=${HOME}/var/node2</code>, <code>--cloud_location aws.us-east-2.us-east-2b</code>, serta parameter kunci <code>--join 127.0.0.1</code>. Tujuan penambahan parameter <code>--join 127.0.0.1</code> adalah mengarahkan node kedua untuk mengambil konfigurasi metadata klaster dari node pertama alih-alih membuat klaster baru yang terpisah. Penetapan lokasi cloud pada zona <code>us-east-2b</code> membedakan topologi penempatan node kedua dari node pertama yang berada di zona <code>us-east-2a</code>. Pada keluaran terminal terlihat pesan <code>Fetching configs from join IP...</code> diikuti dengan konfirmasi <code>Node joined a running cluster with UUID 01239527-bcb6-4466-ab90-9906fa1738cd</code>. Kesamaan <i>Universe UUID</i> antara node pertama dan node kedua membuktikan bahwa kedua node kini telah tergabung dalam satu kesatuan klaster terdistribusi yang sama. Node kedua juga mengaktifkan antarmuka web pemantauannya sendiri pada alamat <code>http://127.0.0.2:15433</code> serta endpoint SQL pada alamat <code>127.0.0.2</code>. Dengan bergabungnya node kedua, kapasitas komputasi dan penyimpanan klaster mulai bertambah secara horizontal.</p>

### Pengecekan Status Operasional Node Kedua

<img src="images/gamabr 14a_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedelapan belas ini menampilkan pemeriksaan status operasional node kedua menggunakan perintah <code>yugabyted status --base_dir=${HOME}/var/node2</code>. Tujuan pengecekan ini adalah memvalidasi bahwa proses layanan pada direktori <code>node2</code> berjalan lancar setelah proses penggabungan ke klaster selesai dilakukan. Keluaran terminal menampilkan status <code>Running.</code> untuk layanan utama <code>yugabyted</code> dan status <code>Ready</code> untuk antarmuka kueri SQL <code>YSQL</code>. Terlihat pula informasi direktori data di <code>/home/ezraapra8/var/node2/data</code> dan direktori log di <code>/home/ezraapra8/var/node2/logs</code> yang terpisah sepenuhnya dari berkas milik node pertama. Pada tahap dua node ini, nilai <code>Replication Factor</code> masih terbaca <code>1</code> karena jumlah minimum tiga node belum terpenuhi untuk mengaktifkan replikasi kuorum tiga arah secara otomatis. Pengujian status secara individual pada tiap <code>base_dir</code> memudahkan identifikasi apabila terjadi konflik port jaringan atau kesalahan konfigurasi direktori pada salah satu node. Keberhasilan node kedua mempertahankan koneksi dengan <i>Universe UUID</i> klaster utama menandakan komunikasi antar-node berjalan tanpa hambatan. Langkah ini memastikan klaster berada dalam kondisi sehat untuk menerima penambahan node ketiga pada tahapan selanjutnya.</p>

### Menjalankan dan Menggabungkan Node Ketiga ke dalam Klaster

<img src="images/gambar 15_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kesembilan belas adalah menjalankan node ketiga pada alamat <code>127.0.0.3</code> dan menggabungkannya ke klaster utama menggunakan perintah <code>yugabyted start</code>. Konfigurasi node ketiga menggunakan direktori penyimpanan tersendiri di <code>${HOME}/var/node3</code>, lokasi zona ketersediaan ketiga yaitu <code>aws.us-east-2.us-east-2c</code>, serta parameter <code>--join 127.0.0.1</code>. Tujuan penambahan node ketiga pada zona <code>us-east-2c</code> adalah melengkapi arsitektur klaster menjadi tiga node yang tersebar merata di tiga zona ketersediaan berbeda. Saat proses dijalankan, node ketiga mengambil konfigurasi klaster dari node pertama dan langsung bergabung ke dalam klaster dengan <i>Universe UUID</i> yang identik. Layanan antarmuka web dan titik akses basis data YSQL serta YCQL untuk node ketiga turut diaktifkan pada alamat <code>127.0.0.3</code>. Dengan hadirnya tiga node yang aktif secara bersamaan, sistem konsensus Raft pada YugabyteDB memiliki jumlah anggota ganjil yang ideal untuk pemilihan pemimpin tablet (<i>tablet leader</i>) dan pencapaian kuorum replikasi. Arsitektur tiga node lintas zona ini menjadi syarat utama agar klaster mampu bertahan apabila terjadi gangguan pada salah satu zona ketersediaan. Keberhasilan penggabungan node ketiga menandai terbentuknya topologi klaster multi-node yang utuh untuk praktikum sharding.</p>

### Pengecekan Status Operasional Node Ketiga dan Faktor Replikasi

<img src="images/gambar 15a_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedua puluh menampilkan verifikasi status node ketiga melalui perintah <code>yugabyted status --base_dir=${HOME}/var/node3</code> setelah seluruh ketiga node aktif. Keluaran status memperlihatkan perubahan penting pada parameter <code>Replication Factor</code> yang kini otomatis meningkat menjadi <code>3</code>. Peningkatan faktor replikasi dari 1 menjadi 3 terjadi secara otomatis oleh koordinator klaster setelah mendeteksi bahwa jumlah node aktif dalam satu <i>universe</i> telah mencapai tiga node. Dengan faktor replikasi bernilai 3, setiap tablet data yang dibuat di dalam basis data akan memiliki tiga salinan replika (satu pemimpin dan dua pengikut) yang disinkronkan menggunakan protokol konsensus Raft. Selain itu, status <code>yugabyted</code> tercatat <code>Running.</code> dan <code>YSQL Status</code> berstatus <code>Ready</code>, yang menandakan node ketiga siap memproses transaksi SQL terdistribusi. Informasi alamat antarmuka web <code>http://127.0.0.3:15433</code> dan lokasi berkas log di <code>/home/ezraapra8/var/node3/logs</code> juga terverifikasi lengkap. Pemeriksaan ini membuktikan bahwa seluruh anggota klaster telah terintegrasi secara penuh dengan kemampuan replikasi data tiga arah. Klaster kini siap untuk dikonfigurasi kebijakan toleransi kesalahannya dan dipantau melalui dashboard web.</p>

### Pemantauan Awal Klaster melalui Antarmuka Web YugabyteDB

<img src="images/gambar 16_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedua puluh satu ini menampilkan pemantauan visual kondisi klaster YugabyteDB melalui peramban web pada alamat <code>http://localhost:15433</code>. Tujuan penggunaan dashboard web UI ini adalah untuk memeriksa kesehatan node, distribusi sumber daya komputasi, serta status tablet sistem secara menyeluruh dalam satu tampilan grafis. Pada halaman <i>Universe Overview</i> terlihat ringkasan bahwa klaster menjalankan versi <code>v2025.2.3.0</code> dengan total <code>3 Nodes</code> yang seluruhnya berstatus <code>RUNNING</code> serta <code>0 DOWN</code>. Bagian informasi <i>Tablets</i> menunjukkan terdapat total <code>13 Tablets</code> sistem yang aktif dengan status <code>0 UNDER-REPLICATED</code> dan <code>0 UNAVAILABLE</code>, menandakan seluruh replika data berada dalam kondisi sinkron. Pada panel distribusi sumber daya terlihat ketiga node beserta zona masing-masing, yakni <code>127.0.0.1 (us-east-2a)</code>, <code>127.0.0.2 (us-east-2b)</code>, dan <code>127.0.0.3 (us-east-2c)</code>. Pada tampilan awal ini, bagian <i>Fault Tolerance</i> masih tercatat pada tingkat node dan nilai <i>Replication Factor</i> sudah menunjukkan angka 3. Dashboard ini juga menyajikan metrik performa langsung seperti grafik operasi per detik (<i>Operations/Sec</i>) dan rata-rata latensi (<i>Average Latency</i>). Pemantauan visual ini memberikan bukti konkret bahwa arsitektur 3-node lintas zona telah berjalan harmonis sebelum pengaturan kebijakan penempatan data diterapkan.</p>

### Konfigurasi Penempatan Data (`fault_tolerance=zone`)

<img src="images/gambar 17_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedua puluh dua adalah mengonfigurasi kebijakan penempatan data pada klaster menggunakan perintah <code>yugabyted configure data_placement --base_dir=${HOME}/var/node1 --fault_tolerance=zone</code>. Tujuan utama dari perintah ini adalah menetapkan aturan penempatan replika tablet agar disebarkan berdasarkan batas zona ketersediaan (<i>availability zone</i>), bukan sekadar antar-node. Dengan opsi <code>--fault_tolerance=zone</code>, koordinator <code>yb-master</code> menjamin bahwa tiga salinan replika dari setiap tablet ditempatkan secara terpisah di zona <code>us-east-2a</code>, <code>us-east-2b</code>, dan <code>us-east-2c</code>. Keluaran terminal menampilkan konfirmasi <code>Status : Configuration successful.</code> disertai keterangan <code>Fault Tolerance : Primary Cluster can survive at most any 1 availability zone failure</code>. Penjelasan tersebut berarti klaster tetap dapat beroperasi secara penuh dan menjaga konsistensi data meskipun salah satu zona ketersediaan mengalami kegagalan total. Fungsi kebijakan ini sangat vital dalam arsitektur basis data terdistribusi modern untuk mencapai ketersediaan tinggi (<i>high availability</i>) dan ketahanan terhadap gangguan infrastruktur. Pengaturan cukup dijalankan melalui direktori <code>node1</code> karena konfigurasi metadata klaster langsung disebarkan ke seluruh anggota klaster. Setelah konfigurasi ini berhasil diterapkan, klaster memiliki jaminan ketahanan tingkat zona sebelum pengujian tabel sharding dimulai.</p>

## 3. Sharding

### Verifikasi Kebijakan Fault Tolerance pada Dashboard Web UI

<img src="images/gambar 18_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedua puluh tiga ini memperlihatkan penyegaran tampilan antarmuka web YugabyteDB di <code>http://localhost:15433</code> setelah kebijakan <code>fault_tolerance=zone</code> diterapkan. Tujuan pemeriksaan ulang ini adalah memverifikasi bahwa perubahan konfigurasi dari terminal telah diperbarui dan tercermin secara akurat pada metadata klaster. Pada bagian atas ringkasan <i>Universe</i>, kolom <i>FAULT TOLERANCE</i> kini menampilkan keterangan <code>Availability Zone Level</code> dengan nilai <code>REPLICATION FACTOR</code> tetap sebesar <code>3</code>. Status ketiga node pada panel <i>Nodes</i> tetap menunjukkan angka <code>3 RUNNING</code> tanpa ada proses yang terganggu akibat perubahan konfigurasi penempatan data. Demikian pula pada panel <i>Tablets</i>, seluruh <code>13 Tablets</code> tetap sehat tanpa ada tablet yang mengalami kekurangan replika (<i>under-replicated</i>) maupun tidak tersedia. Pemantauan ini memastikan bahwa <code>yb-master</code> telah menyelaraskan peta penempatan tablet sesuai dengan topologi tiga zona ketersediaan yang dikonfigurasi. Verifikasi visual pada dashboard web melengkapi bukti konfirmasi baris perintah bahwa infrastruktur klaster telah siap sepenuhnya. Dengan selesainya seluruh tahap konfigurasi infrastruktur dan toleransi kesalahan, praktikum berlanjut ke tahap pembuatan skema dan pengujian sharding pada lapisan YSQL.</p>

### Membuka Koneksi Klien SQL Interaktif (`ysqlsh`)

<img src="images/gambar 19_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedua puluh empat adalah membuka sesi antarmuka klien SQL interaktif YugabyteDB menggunakan perintah <code>ysqlsh -h 127.0.0.1</code> pada terminal Ubuntu WSL. Utilitas <code>ysqlsh</code> merupakan klien baris perintah yang kompatibel dengan <code>psql</code> milik PostgreSQL dan berfungsi sebagai jembatan interaksi antara pengguna dengan mesin eksekusi YSQL. Parameter <code>-h 127.0.0.1</code> mengarahkan klien untuk membuka koneksi jaringan ke layanan YSQL yang berjalan pada node pertama di alamat IP loopback lokal. Setelah koneksi terautentikasi ke basis data bawaan <code>yugabyte</code> dengan peran pengguna <code>yugabyte</code>, terminal menampilkan informasi versi server <code>15.12-YB-2025.2.3.0-b0</code>. Munculnya prompt interaktif <code>yugabyte=#</code> menandakan bahwa sesi SQL telah aktif dan siap menerima pernyataan DDL maupun DML dari pengguna. Melalui prompt ini, seluruh perintah pembuatan tabel sharding, penyisipan data, pembacaan data, serta analisis rencana eksekusi kueri dapat dijalankan secara langsung. Koneksi yang terbentuk ke node pertama juga bertindak sebagai koordinator kueri yang secara transparan mendistribusikan operasi baca dan tulis ke tablet-tablet di seluruh node klaster. Dengan aktifnya prompt <code>yugabyte=#</code>, pengujian perbandingan metode range sharding dan hash sharding siap dilaksanakan.</p>

### Pembuatan Tabel Range Sharding dan Pengisian Data Uji

<img src="images/gambar 20_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedua puluh lima ini menampilkan eksekusi perintah SQL di dalam prompt <code>yugabyte=#</code> untuk menguji pembuatan dan pengisian tabel dengan strategi <i>range sharding</i>. Pada baris awal terlihat upaya menjalankan perintah <code>CREATE TABLE user_range (id INT, name VARCHAR(50), PRIMARY KEY(id ASC));</code> yang menghasilkan pesan <code>ERROR: relation "user_range" already exists</code> karena tabel tersebut sudah dibuat sebelumnya. Pengecekan awal dengan <code>SELECT * FROM user_range;</code> memperlihatkan bahwa tabel tersebut masih kosong dengan keluaran <code>(0 rows)</code>. Selanjutnya dijalankan perintah <code>INSERT INTO user_range VALUES (1, 'user range 1'), ..., (6, 'user range 6');</code> yang berhasil menyisipkan enam baris data dengan konfirmasi <code>INSERT 0 6</code>. Definisi kunci utama <code>PRIMARY KEY(id ASC)</code> berfungsi menginstruksikan YugabyteDB untuk mempartisi dan mengurutkan baris data secara menaik berdasarkan rentang nilai kolom <code>id</code>. Ketika perintah <code>SELECT * FROM user_range;</code> dijalankan kembali setelah proses penyisipan, seluruh enam baris data tampil secara berurutan dari <code>id</code> 1 hingga 6. Keterurutan alami ini terjadi karena pada <i>range sharding</i>, data dengan nilai kunci yang berdekatan disimpan secara berurutan di dalam tablet yang sama. Pengujian ini membuktikan bahwa mekanisme penyimpanan terurut berbasis rentang kunci bekerja dengan akurat pada klaster YugabyteDB.</p>

### Pembuatan Struktur Tabel `user_range` dan `user_hash` serta Verifikasi Relasi

<img src="images/gambar 21_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedua puluh enam ini memperlihatkan pembuatan dua buah tabel pembanding secara terstruktur dalam format multi-baris di dalam sesi <code>ysqlsh</code>. Tabel pertama bernama <code>user_range</code> dibuat menggunakan definisi <code>PRIMARY KEY(id ASC)</code> untuk menerapkan strategi partisi berbasis rentang nilai menaik pada kolom <code>id</code>. Tabel kedua bernama <code>user_hash</code> dibuat dengan struktur kolom yang sama namun menggunakan definisi <code>PRIMARY KEY (id HASH)</code> untuk menerapkan strategi partisi berbasis fungsi hash. Tujuan pembuatan kedua tabel dengan skema identik tetapi strategi kunci utama berbeda adalah untuk membandingkan secara langsung perilaku distribusi data dan rencana eksekusi kuerinya. Pada <code>user_hash</code>, setiap nilai kolom <code>id</code> akan diproses melalui fungsi hash internal YugabyteDB guna mendistribusikan baris data secara merata ke seluruh tablet dan node klaster. Setelah kedua perintah menghasilkan konfirmasi <code>CREATE TABLE</code>, dijalankan meta-command <code>\dt</code> untuk menampilkan daftar relasi tabel yang tersimpan di dalam skema <code>public</code>. Keluaran perintah <code>\dt</code> mengonfirmasi bahwa tabel <code>user_hash</code>, <code>user_range</code>, serta tabel <code>users</code> telah terdaftar dengan pemilik (<i>Owner</i>) <code>yugabyte</code>. Keberhasilan pembuatan kedua struktur tabel ini menjadi dasar pengujian distribusi data dan performa pemindaian indeks pada langkah-langkah berikutnya.</p>

### Pengisian Ulang Data Uji pada Tabel `user_range`

<img src="images/gambar 22_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedua puluh tujuh adalah memasukkan enam baris data uji ke dalam tabel <code>user_range</code> yang baru saja dibuat ulang menggunakan perintah <code>INSERT INTO user_range VALUES</code>. Data yang dimasukkan terdiri atas pasangan nilai kunci primer <code>id</code> dari angka 1 sampai 6 beserta keterangan teks <code>'user range 1'</code> hingga <code>'user range 6'</code>. Tujuan dari pengisian data berurutan ini adalah menyimulasikan pola pemasukan data sekuensial yang umum dijumpai pada aplikasi berbasis nomor urut atau deret waktu. Saat pernyataan SQL dieksekusi oleh lapisan YSQL, mesin penyimpanan DocDB menulis setiap baris ke dalam tablet yang bertanggung jawab atas rentang nilai kunci tersebut. Karena menggunakan <code>PRIMARY KEY(id ASC)</code>, seluruh baris data disusun secara fisik dalam urutan menaik berdasarkan nilai kunci aslinya tanpa melalui pengacakan hash. Keluaran terminal berupa pesan <code>INSERT 0 6</code> menandakan bahwa seluruh enam baris data telah berhasil disisipkan dan direplikasi ke seluruh tiga node klaster tanpa galat. Penyisipan data yang konsisten pada skema <i>range sharding</i> ini memastikan ketersediaan himpunan data yang valid untuk diuji pembacaannya. Tahapan ini mempersiapkan tabel <code>user_range</code> untuk pengujian pengurutan hasil dan analisis rencana kueri rentang.</p>

### Pembacaan Data Terurut pada Tabel `user_range`

<img src="images/gambar 23_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedua puluh delapan menampilkan pembacaan seluruh baris data dari tabel <code>user_range</code> menggunakan pernyataan kueri <code>SELECT * FROM user_range ORDER BY id;</code>. Tujuan dari eksekusi kueri ini adalah memverifikasi integritas isi data yang telah dimasukkan sekaligus mengamati bagaimana skema <i>range sharding</i> menyajikan hasil pembacaan terurut. Keluaran tabel di terminal menampilkan seluruh enam baris data secara rapi mulai dari baris dengan <code>id</code> 1 (<code>user range 1</code>) hingga <code>id</code> 6 (<code>user range 6</code>). Karena tabel <code>user_range</code> dirancang dengan <code>PRIMARY KEY(id ASC)</code>, data pada lapisan penyimpanan memang sudah tertata secara menaik mengikuti urutan indeks kunci utamanya. Keterurutan penyimpanan ini memberikan keuntungan efisiensi yang tinggi saat sistem melayani kueri pengurutan (<code>ORDER BY</code>) maupun pencarian rentang nilai tertentu karena tidak memerlukan proses pengurutan ulang yang berat di memori. Hasil keluaran yang utuh sebanyak <code>(6 rows)</code> juga membuktikan bahwa koordinasi pembacaan data oleh node pertama berjalan sinkron dengan replika tablet yang tersebar di klaster. Pengamatan perilaku baca pada tabel <code>user_range</code> ini selanjutnya akan diperdalam melalui analisis rencana eksekusi kueri.</p>

### Analisis Rencana Eksekusi Kueri Rentang menggunakan `EXPLAIN`

<img src="images/gambar 24_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses kedua puluh sembilan ini menguji cara perencana kueri YSQL memproses pencarian rentang nilai pada tabel <code>user_range</code> menggunakan perintah <code>EXPLAIN SELECT * FROM user_range WHERE id BETWEEN 2 AND 5;</code>. Tujuan penggunaan perintah <code>EXPLAIN</code> adalah melihat strategi akses indeks dan estimasi biaya eksekusi yang dipilih oleh basis data tanpa harus mengeksekusi pengambilan data penuh. Hasil <i>QUERY PLAN</i> yang ditampilkan menunjukkan bahwa mesin SQL menggunakan metode <code>Index Scan using user_range_pkey on user_range</code>. Pada baris rincian kondisi indeks tertulis <code>Index Cond: ((id >= 2) AND (id <= 5))</code> yang membuktikan bahwa filter rentang <code>BETWEEN 2 AND 5</code> langsung dipetakan menjadi pemindaian berurutan pada kunci utama. Kemampuan melakukan <i>Index Scan</i> langsung untuk kondisi pertidaksamaan (<code>>=</code> dan <code><=</code>) merupakan keunggulan utama strategi <i>range sharding</i> dibandingkan metode hash. Dengan penataan kunci <code>ASC</code>, mesin basis data dapat langsung melompat ke titik awal rentang (<code>id = 2</code>) dan membaca secara berurutan hingga batas akhir (<code>id = 5</code>) tanpa memindai keseluruhan tabel. Informasi estimasi biaya dan jumlah baris (<code>rows=5</code>) membantu administrator memahami efisiensi jalur eksekusi kueri pada arsitektur terdistribusi. Analisis rencana eksekusi ini memperjelas alasan teknis pemilihan <i>range sharding</i> untuk beban kerja kueri berbasis rentang.</p>

### Pengisian Data Uji ke dalam Tabel `user_hash`

<img src="images/gambar 25_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses ketiga puluh adalah mengisi data uji ke dalam tabel pembanding <code>user_hash</code> menggunakan perintah <code>INSERT INTO user_hash VALUES</code>. Enam baris data dimasukkan dengan nilai <code>id</code> 1 sampai 6 dan nilai kolom nama <code>'user hash 1'</code> hingga <code>'user hash 6'</code> agar sebanding dengan data pada tabel <code>user_range</code>. Tujuan utama pengujian ini adalah mengamati bagaimana mesin YugabyteDB menangani penulisan data ketika kolom kunci utama dikonfigurasi menggunakan partisi <code>HASH</code>. Saat pernyataan <code>INSERT</code> diproses, setiap nilai <code>id</code> terlebih dahulu dikonversi menjadi nilai hash 16-bit melalui fungsi pemetaan internal sebelum disimpan ke tablet. Mekanisme hashing ini berfungsi mencegah terjadinya penumpukan beban tulis pada satu tablet atau satu node tertentu (<i>write hotspot</i>) meskipun nilai kunci yang dimasukkan berurutan. Konfirmasi <code>INSERT 0 6</code> yang tampil di layar terminal memastikan bahwa seluruh enam baris data telah berhasil dipetakan, ditulis, dan direplikasi lintas zona. Penyisipan data pada tabel <code>user_hash</code> ini menjadi tahap krusial untuk membuktikan perbedaan tata letak fisik data dibandingkan dengan tabel <code>user_range</code>. Dengan masuknya enam baris data tersebut, tabel <code>user_hash</code> siap diuji perilaku pembacaannya pada langkah berikutnya.</p>

### Pengamatan Distribusi Acak Data pada Tabel `user_hash`

<img src="images/gambar 26_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses ketiga puluh satu ini memperlihatkan eksekusi perintah <code>SELECT * FROM user_hash;</code> tanpa klausa pengurutan <code>ORDER BY</code> untuk mengamati urutan alami penyimpanan data pada tabel <i>hash sharding</i>. Keluaran terminal menampilkan enam baris data dengan urutan nilai <code>id</code> yang tidak berurutan secara numerik, yakni <code>5, 1, 6, 4, 2, 3</code>. Fenomena urutan yang tampak acak tersebut merupakan bukti visual langsung dari cara kerja strategi <code>PRIMARY KEY (id HASH)</code> pada YugabyteDB. Berbeda dengan <code>user_range</code> yang menyimpan data berdasarkan nilai asli kunci, <code>user_hash</code> menyimpan baris data berdasarkan urutan nilai hasil kalkulasi hash dari masing-masing <code>id</code>. Karena hasil fungsi hash untuk angka 1 hingga 6 tersebar di berbagai rentang ruang hash, letak penyimpanan fisiknya di dalam tablet pun mengikuti urutan nilai hash tersebut. Distribusi acak yang terukur ini memiliki fungsi strategis untuk menyeimbangkan beban penyimpanan dan lalu lintas kueri secara merata ke seluruh node dalam klaster. Jika pengguna tetap membutuhkan tampilan hasil yang terurut secara numerik pada tabel ber-hash, klausa <code>ORDER BY id</code> harus ditambahkan secara eksplisit pada perintah <code>SELECT</code>. Pengamatan ini memberikan pemahaman empiris yang jelas mengenai perbedaan karakteristik penyimpanan antara <i>hash sharding</i> dan <i>range sharding</i>.</p>

### Analisis Rencana Eksekusi Pencarian Kunci Tunggal pada Tabel `user_hash`

<img src="images/gambar 27_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses ketiga puluh dua ini menampilkan analisis rencana eksekusi kueri pencarian kunci tunggal pada tabel <code>user_hash</code> menggunakan perintah <code>EXPLAIN SELECT * FROM user_hash WHERE id = 3;</code>. Tujuan pengujian ini adalah mengevaluasi bagaimana perencana kueri YSQL memproses pencarian kesetaraan (<i>point lookup</i>) pada tabel yang menggunakan partisi <code>HASH</code>. Keluaran rencana eksekusi memperlihatkan penggunaan operasi <code>Index Scan using user_hash_pkey on user_hash</code> dengan estimasi jumlah baris hasil <code>rows=1</code>. Pada bagian kondisi indeks tercantum <code>Index Cond: (id = 3)</code> yang menunjukkan bahwa nilai kunci pencarian langsung dihitung nilai hash-nya untuk menuju lokasi tablet yang tepat. Dengan mengetahui nilai hash dari <code>id = 3</code>, koordinator kueri dapat langsung mengarahkan permintaan baca ke node dan tablet spesifik yang menyimpan baris tersebut tanpa memindai node lain. Mekanisme pencarian titik (<i>point query</i>) seperti ini memberikan performa latensi yang sangat rendah dan skalabilitas tinggi pada klaster terdistribusi berskala besar. Hasil <i>EXPLAIN</i> ini melengkapi perbandingan teknis bahwa <i>hash sharding</i> sangat optimal untuk pencarian nilai pasti (<code>=</code>) dan pemerataan beban tulis, sedangkan <i>range sharding</i> unggul untuk pemindaian rentang. Seluruh eksperimen pengujian kueri SQL pada modul ini telah selesai diverifikasi dengan hasil yang konsisten.</p>

## 4. Shutdown YugabyteDB

### Menutup Sesi Klien Interaktif `ysqlsh`

<img src="images/gambar 28_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses ketiga puluh tiga adalah keluar dari lingkungan antarmuka klien SQL interaktif <code>ysqlsh</code> menggunakan meta-command <code>\q</code>. Perintah <code>\q</code> merupakan singkatan dari <i>quit</i> yang berfungsi memutus sesi koneksi klien YSQL secara tertib dan mengembalikan kendali terminal ke shell Bash Ubuntu. Penutupan sesi klien secara eksplisit merupakan praktik administrasi basis data yang baik agar tidak meninggalkan koneksi soket TCP yang menggantung pada server YugabyteDB. Setelah perintah <code>\q</code> dijalankan, prompt terminal berubah kembali dari <code>yugabyte=#</code> menjadi <code>ezraapra8@LAPTOP-G4KFUE67p:~$</code>. Kembalinya prompt sistem operasi menandakan bahwa seluruh transaksi dan perintah SQL yang dieksekusi sebelumnya telah selesai diproses oleh server basis data. Pada kondisi ini, proses latar belakang klaster YugabyteDB pada ketiga node masih tetap berjalan hingga dihentikan secara manual oleh administrator. Keluar dari sesi <code>ysqlsh</code> menjadi langkah transisi yang diperlukan sebelum menjalankan perintah penghentian layanan klaster pada tingkat sistem operasi. Dengan tertutupnya klien SQL secara bersih, terminal kini siap digunakan untuk mematikan node-node YugabyteDB.</p>

### Menghentikan Seluruh Node Klaster YugabyteDB

<img src="images/gambar 28_m10.png" width="700">

#### Pembahasan :

<p align ="justify">Proses ketiga puluh empat merupakan tahap penutup praktikum, yaitu menghentikan seluruh layanan node klaster YugabyteDB secara berurutan di terminal Ubuntu WSL. Perintah yang dijalankan adalah <code>yugabyted stop --base_dir=${HOME}/var/node1</code>, diikuti dengan perintah yang sama untuk direktori <code>node2</code> dan <code>node3</code>. Tujuan penghentian satu per satu berdasarkan parameter <code>--base_dir</code> adalah memastikan setiap proses <code>yb-master</code>, <code>yb-tserver</code>, dan pengawas <code>yugabyted</code> pada masing-masing node berhenti secara aman. Pada keluaran terminal muncul pesan konfirmasi <code>Stopped yugabyted using config /home/ezraapra8/var/node1/conf/yugabyted.conf</code> beserta konfirmasi serupa untuk node kedua dan ketiga. Penghentian layanan secara tertib berfungsi memastikan seluruh data yang masih berada di dalam memori (<i>memtable</i>) ditulis ke penyimpanan disk (<i>flush</i>) agar tidak terjadi kerusakan data. Berbeda dengan perintah <code>destroy</code> yang menghapus seluruh data dan konfigurasi, perintah <code>stop</code> tetap mempertahankan seluruh berkas tabel dan metadata klaster di dalam folder <code>var/node1</code> hingga <code>var/node3</code>. Dengan demikian, apabila klaster dijalankan kembali di kemudian hari, seluruh struktur tabel <code>user_range</code> dan <code>user_hash</code> beserta datanya tetap tersimpan utuh. Berhentinya ketiga node secara bersih menandai selesainya seluruh rangkaian praktikum instalasi, konfigurasi klaster multi-node, dan pengujian sharding pada YugabyteDB.</p>

## Kesimpulan

<p align ="justify">Berdasarkan praktikum Modul 10 tentang Data Terdistribusi, dapat dipahami bahwa data terdistribusi merupakan konsep pengelolaan data yang disimpan pada beberapa node dalam satu cluster untuk mendukung skalabilitas dan ketersediaan sistem. YugabyteDB menjadi salah satu contoh penerapan distributed database yang memungkinkan data dikelola dan didistribusikan melalui beberapa node. Proses pembagian data atau sharding dilakukan dengan membagi tabel menjadi beberapa tablet menggunakan metode range sharding dan hash sharding. Kedua metode tersebut memiliki cara kerja dan kegunaan yang berbeda, terutama dalam menangani kebutuhan pencarian data. Selain itu, distribusi data juga berpengaruh terhadap performa query, seperti jumlah data yang dibaca dan waktu yang dibutuhkan dalam proses pencarian. Melalui materi ini, dapat dipahami pentingnya pemilihan arsitektur dan metode distribusi data agar pengelolaan basis data dapat berjalan secara efektif sesuai kebutuhan sistem.