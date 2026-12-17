# Praktik 11 - Sistem Terdesentralisasi, Blockchain dan Web 3.0

Judul Modul : Sistem Terdesentralisasi, Blockchain dan Web 3.0<br>
Mata Kuliah : **Praktikum Sistem Terdistribusi dan Terdesentralisasi**

| Field    | Keterangan             |
| :------- | :--------------------- |
| **Nama** | Ezra Adyatma Pranantio |
| **NIM**  | 255410002              |

---

## 📌 Tujuan Praktikum

1. Memahami konsep sistem terdesentralisasi serta hubungannya dengan teknologi blockchain dan Web 3.0.

2. Memahami cara kerja blockchain, fungsi hash SHA-256, serta hubungan antarblok dalam membentuk rantai blok.

3. Mempelajari penerapan blockchain sederhana menggunakan Python melalui pembuatan blok genesis dan penambahan blok baru.

4. Mengetahui jenis-jenis blockchain, yaitu public, private, dan consortium, serta mengenal Ethereum sebagai salah satu implementasi public blockchain.

5. Mempraktikkan penggunaan MetaMask sebagai wallet Ethereum dan jaringan testnet Sepolia sebagai persiapan untuk praktikum smart contract, serta mengenal konsep DApps dan istilah terkait.

## 📖 Dasar Teori

**1. Sistem Terdesentralisasi**

<p align ="justify">
Sistem terdesentralisasi merupakan arsitektur sistem yang membagi kontrol dan pengambilan keputusan kepada sekumpulan node yang saling terhubung, bukan bergantung pada satu otoritas pusat. Setiap node menjadi bagian dari jaringan yang berperan dalam menjalankan sistem. Konsep ini memungkinkan pengelolaan informasi dilakukan tanpa harus sepenuhnya bergantung pada satu pihak. Sistem terdesentralisasi juga menjadi dasar dalam pengembangan teknologi blockchain dan Web 3.0. Selain blockchain, penerapan sistem terdesentralisasi dapat menggunakan teknologi lain, seperti jaringan Peer-to-Peer (P2P) dan Holochain.

**2. Blockchain dan Fungsi Hash**

<p align ="justify">Blockchain merupakan salah satu teknologi yang digunakan untuk menerapkan sistem terdesentralisasi. Teknologi ini bekerja dengan menyimpan sekumpulan data ke dalam blok-blok yang saling terhubung menggunakan nilai hash. Hash merupakan rangkaian karakter berupa angka dan huruf yang dihasilkan melalui algoritma tertentu berdasarkan suatu masukan data. Dalam modul ini, algoritma SHA-256 digunakan untuk menghasilkan nilai hash dari data yang dimasukkan. Nilai hash memiliki karakteristik bahwa perubahan sekecil apa pun pada data masukan dapat menghasilkan nilai hash yang berbeda. Oleh karena itu, fungsi hash digunakan untuk membantu menjaga integritas data dan mendeteksi perubahan informasi dalam blockchain.

**3. Struktur Blok dan Rantai Blok**

<p align ="justify">Blockchain terdiri atas kumpulan blok yang saling terhubung sehingga membentuk sebuah rantai data. Setiap blok memiliki beberapa komponen, yaitu indeks, timestamp, data, previous hash, nonce, dan hash. Indeks digunakan untuk menunjukkan urutan blok, timestamp menunjukkan waktu pembentukan blok, sedangkan data berisi informasi yang disimpan. Previous hash merupakan nilai hash dari blok sebelumnya yang digunakan untuk menghubungkan ant blok. Nonce merupakan angka yang digunakan dalam proses kriptografi, sedangkan hash merupakan hasil perhitungan dari gabungan informasi yang terdapat dalam blok. Blok pertama dalam blockchain disebut genesis block, yaitu blok awal yang menjadi dasar pembentukan rantai. Pada modul ini, proses pembentukan blockchain diperagakan menggunakan bahasa pemrograman Python melalui kelas CoreBlockchain dan UtdiBlockchain.

**4. Jenis-Jenis Blockchain**

<p align ="justify">Blockchain memiliki tiga jenis utama berdasarkan hak akses dan keanggotaan jaringan, yaitu public blockchain, private blockchain, dan consortium blockchain. Public blockchain merupakan jaringan terbuka yang memungkinkan siapa saja untuk bergabung tanpa batasan keanggotaan tertentu. Private blockchain merupakan jaringan yang digunakan dalam lingkungan tertentu dan hanya dapat diakses oleh node yang berada dalam jaringan tersebut. Sementara itu, consortium blockchain merupakan jaringan yang digunakan oleh lebih dari satu organisasi, tetapi keanggotaannya dibatasi hanya untuk organisasi atau pihak yang telah mendapatkan izin. Ketiga jenis blockchain tersebut memiliki karakteristik yang berbeda dalam hal akses dan pengelolaan jaringan. Dalam praktikum ini, jenis blockchain yang digunakan adalah public blockchain melalui platform Ethereum.

**5. Ethereum**

<p align ="justify">Ethereum merupakan salah satu platform blockchain publik yang digunakan untuk menjalankan berbagai aktivitas berbasis teknologi blockchain. Ethereum memungkinkan pengguna melakukan transaksi menggunakan aset kripto serta mendukung pengembangan teknologi smart contract dan aplikasi terdesentralisasi. Dalam penggunaannya, Ethereum memerlukan account yang dapat dibuat dan dikelola melalui wallet. Aset kripto yang digunakan dalam jaringan Ethereum disebut Ether (ETH). Pada praktikum ini, Ethereum diperkenalkan sebagai platform untuk memahami penggunaan account, wallet, transaksi cryptocurrency, serta jaringan pengujian blockchain.

**6. Wallet dan Testnet**

<p align ="justify">Wallet merupakan perangkat yang digunakan untuk membuat dan mengelola account pada jaringan blockchain. Salah satu wallet yang digunakan dalam ekosistem Ethereum adalah MetaMask. Melalui MetaMask, pengguna dapat membuat account, melihat alamat account, serta melakukan pengiriman dan penerimaan cryptocurrency. Dalam proses pembuatan wallet, terdapat Recovery Phrase yang berfungsi untuk memulihkan akses account sehingga harus disimpan dengan aman dan tidak diketahui orang lain.

<p align ="justify">Testnet merupakan jaringan pengujian yang digunakan untuk mencoba aktivitas blockchain tanpa harus menggunakan cryptocurrency yang memiliki nilai ekonomi sebenarnya. Dalam modul ini, jaringan pengujian yang digunakan adalah Ethereum Sepolia. Pengguna dapat memperoleh ETH testnet melalui layanan faucet untuk mengisi wallet dan mencoba proses transaksi. ETH yang diperoleh dari testnet tidak memiliki nilai ekonomi dan hanya digunakan untuk keperluan pengujian. Dengan adanya testnet, pengguna dapat mempelajari proses penggunaan jaringan Ethereum tanpa harus membeli ETH asli.

**7. Smart Contract**

<p align ="justify">Smart contract merupakan program komputer yang disimpan dan dijalankan pada jaringan blockchain untuk melaksanakan aturan atau perjanjian secara otomatis berdasarkan ketentuan yang telah ditentukan dalam program. Smart contract memungkinkan suatu proses dijalankan tanpa harus selalu melibatkan pihak perantara. Dalam ekosistem Ethereum, smart contract menjadi salah satu teknologi penting yang mendukung pengembangan aplikasi berbasis blockchain. Pada modul ini, penggunaan wallet MetaMask yang telah diisi dengan ETH testnet dipersiapkan sebagai kebutuhan untuk melanjutkan praktikum mengenai smart contract.

**8. Decentralized Applications (DApps)**

<p align ="justify">Decentralized Applications atau DApps merupakan aplikasi terdesentralisasi yang memanfaatkan teknologi blockchain sebagai bagian dari sistem operasionalnya. Aplikasi ini dapat menggunakan smart contract untuk menjalankan fungsi dan aturan tertentu dalam jaringan blockchain. DApps memiliki konsep yang berbeda dari aplikasi konvensional yang umumnya bergantung pada server pusat karena memanfaatkan jaringan terdesentralisasi. Dalam modul ini, DApps diperkenalkan sebagai salah satu istilah penting dalam ekosistem blockchain. Mahasiswa juga diarahkan untuk mempelajari perangkat pengembangan yang dapat digunakan apabila ingin membangun DApps pada platform Ethereum.

**9. Web 3.0**

<p align ="justify">Web 3.0 merupakan visi perkembangan internet generasi ketiga yang berfokus pada sistem terdesentralisasi, transparansi, dan kendali penuh pengguna terhadap data pribadi. Konsep ini berbeda dengan Web 2.0 yang banyak dikuasai oleh perusahaan teknologi besar dalam pengelolaan platform dan data pengguna. Web 3.0 memanfaatkan teknologi yang menerapkan sistem terdesentralisasi, salah satunya blockchain, untuk mendukung perkembangan internet yang lebih terbuka. Dengan konsep tersebut, pengguna diharapkan memiliki kontrol yang lebih besar terhadap informasi dan aktivitas digital mereka.

<br>

# 📝Pembahasan Praktikum

## 0. Pengantar

<p align ="justify">1. Sistem terdesentralisasi: merupakan arsitektur yang mendelegasikan kontrol dan pengambilan keputusan ke sekumpulan node yang saling terhubung, bukan ke otoritas pusat tunggal. Jadi, sistem terdesentralisasi merupakan konsep abstrak suatu domain pengetahuan tertentu.
<p align ="justify">2. Blockchain: merupakan salah satu teknologi yang digunakan untuk mengimplementasikan dan merealisasikan sistem terdesentralisasi. Sistem terdesentralisasi tidak identik dengan hanya blockchain. Blockchain hanya merupakan salah satu teknologi untuk merealisasikan sistem yang terdesentralisasi. Selain blockchain, masih ada lainnya lagi (misalnya: jaringan P2P, Holochain, dan lain-lain).
<p align ="justify">3. Web 3.0: suatu visi dalam ruang lingkup sistem terdesentralisasi untuk Internet. Pada visi Web 3.0 ini, evolusi internet sudah memasuki generasi ketiga yang berfokus pada sistem terdesentralisasi, transparansi, dan kontrol penuh pengguna atas data pribadi. Hal ini berbeda dari Web 2.0 yang dikuasai perusahaan teknologi besar, Web 3.0 memanfaatkan teknologi yang mengimplementasikan sistem terdesentralisasi untuk pencapaian visinya.

## 1. Cara Kerja Blockchain

### Pembuatan Hash Kriptografi dengan Algoritma SHA-256

<img src="images/gambar1_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini merupakan tahap pengujian fungsi kriptografi <i>hashing</i> menggunakan algoritma SHA-256 pada <i>interactive shell</i> Python melalui pustaka bawaan <code>hashlib</code>. Tujuan utama dari proses ini adalah untuk memahami bagaimana sebuah data teks diubah menjadi deretan karakter unik dengan panjang tetap sebagai fondasi keamanan pada teknologi blockchain. Fungsi dari metode <code>.encode('utf-8')</code> adalah mengonversi string teks seperti "UTDI" dan "Fakultas Teknologi Informasi" menjadi format byte agar dapat diproses secara matematis oleh algoritma <i>hashing</i>. Selanjutnya, fungsi <code>.hexdigest()</code> digunakan untuk menampilkan hasil ringkasan kriptografi tersebut dalam bentuk string heksadesimal sepanjang 64 karakter. Melalui percobaan ini, terlihat bahwa kedua teks yang berbeda menghasilkan nilai hash yang sama sekali berbeda secara acak dan tidak dapat dikembalikan ke bentuk teks aslinya. Sifat satu arah ini menjamin integritas data karena perubahan satu karakter saja pada input akan menghasilkan keluaran hash yang berubah secara drastis (<i>avalanche effect</i>). Dalam konteks sistem terdesentralisasi, mekanisme ini sangat krusial untuk memverifikasi keaslian data transaksi tanpa perlu mengekspos isi mentahnya secara langsung. Oleh karena itu, pemahaman mengenai pembentukan hash SHA-256 menjadi prasyarat teknis sebelum membangun struktur rantai blok yang saling terkunci. Proses ini berhasil mendemonstrasikan keandalan kriptografi dasar dalam menciptakan sidik jari digital yang unik bagi setiap entitas data.</p>

## Tugas 1

#### Kerjakan potongan script di atas dan buatlah simpulan terkait dengan hasil proses hash.

<p align ="justify">Hasil eksekusi skrip Python menggunakan hashlib.sha256() pada masukan "UTDI" dan "Fakultas Teknologi Informasi" menunjukkan bahwa keduanya selalu menghasilkan nilai digest heksadesimal sepanjang 64 karakter (256 bit) dengan isi yang sepenuhnya berbeda, serta keluaran yang identik di lingkungan Linux (Python 3.14.5) maupun Windows (Python 3.15.0). Hal ini membuktikan tiga sifat utama fungsi hash kriptografis dalam blockchain: bersifat deterministik (masukan sama selalu menghasilkan keluaran sama), memiliki panjang keluaran tetap (fixed-length) berapa pun ukuran datanya, dan menerapkan efek avalanche sehingga perubahan kecil pada data akan merombak total nilai hash serta memudahkan deteksi manipulasi.

### Pembuatan Kelas Inti Blok (`CoreBlockchain.py`)

<img src="images/gambar2_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini menunjukkan penulisan kode sumber <code>CoreBlockchain.py</code> yang berfungsi sebagai cetak biru (<i>blueprint</i>) atau struktur dasar dari setiap blok di dalam jaringan blockchain sederhana. Tujuan dari pembuatan kelas <code>CoreBlockchain</code> ini adalah untuk membungkus seluruh atribut penting yang harus dimiliki oleh sebuah blok agar dapat saling terhubung dengan aman. Pada metode konstruktor <code>__init__</code>, setiap blok diinisialisasi dengan lima komponen utama, yaitu indeks urutan (<code>idx</code>), penanda waktu pembuatan (<code>timestamp</code>), muatan transaksi (<code>data</code>), hash milik blok sebelumnya (<code>previous_hash</code>), serta angka sekali pakai (<code>nonce</code>) yang bernilai awal nol. Penanda waktu diambil secara otomatis menggunakan fungsi <code>time.time()</code> guna mencatat waktu penciptaan blok secara presisi. Atribut <code>previous_hash</code> memegang peranan vital sebagai rantai pengunci kriptografi yang menghubungkan blok saat ini dengan blok yang berada tepat di belakangnya. Sementara itu, metode <code>count_hash()</code> berfungsi menggabungkan seluruh atribut blok menjadi satu kesatuan string, lalu memprosesnya menggunakan algoritma SHA-256. Hasil dari perhitungan metode tersebut langsung disimpan ke dalam atribut <code>self.hash</code> sebagai identitas unik dari blok yang bersangkutan. Dengan pendekatan pemrograman berorientasi objek ini, kode menjadi lebih modular, rapi, dan mudah dikembangkan untuk menambahkan fitur keamanan lanjutan di masa mendatang. Keberadaan berkas ini menjadi fondasi utama yang memungkinkan sistem blockchain mampu mendeteksi segala bentuk manipulasi data pada blok yang telah terbentuk.</p>

### Pembuatan Kelas Pengelola Rantai Blok (`UtdiBlockchain.py`)

<img src="images/gambar3_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini memperlihatkan implementasi berkas <code>UtdiBlockchain.py</code> yang bertugas mengelola sekumpulan blok agar tersusun rapi menjadi sebuah rantai data (<i>chain</i>). Tujuan utama dari kelas <code>UtdiBlockchain</code> adalah menyediakan mekanisme otomatis untuk inisialisasi blok pertama serta penambahan blok-blok transaksi baru secara berurutan. Pada saat objek <code>UtdiBlockchain</code> pertama kali dibuat, konstruktor akan menyiapkan sebuah struktur data <i>list</i> kosong bernama <code>self.chain</code> dan langsung memanggil metode <code>init_genesis_block()</code>. Metode tersebut berfungsi untuk menciptakan Blok Genesis, yaitu blok pertama berindeks 0 yang secara konvensional memiliki nilai <code>previous_hash</code> berupa string "0" karena tidak ada blok yang mendahuluinya. Selanjutnya, metode <code>add_block()</code> dirancang untuk memfasilitasi pencatatan data baru ke dalam rantai blockchain dengan cara mengambil referensi blok terakhir melalui sintaksis <code>self.chain[-1]</code>. Indeks untuk blok baru ditetapkan secara dinamis berdasarkan panjang list saat ini (<code>len(self.chain)</code>), sedangkan atribut <code>previous_hash</code> diisi menggunakan nilai <code>last_block.hash</code> dari blok sebelumnya. Pengaitan nilai hash secara berantai inilah yang memastikan setiap blok baru terkunci secara matematis dengan blok pendahulunya. Setelah seluruh atribut lengkap dan hash blok baru selesai dihitung, blok tersebut kemudian ditambahkan ke akhir list menggunakan fungsi <code>append()</code>. Secara keseluruhan, berkas ini merepresentasikan logika inti buku besar terdistribusi (<i>ledger</i>) yang menjaga konsistensi dan urutan kronologis seluruh riwayat transaksi.</p>

### Pembuatan Skrip Simulasi Transaksi (`blockchain_demo_01.py`)

<img src="images/gambar4_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini merupakan tahap pembuatan skrip pengujian bernama <code>blockchain_demo_01.py</code> yang berfungsi untuk mensimulasikan cara kerja sistem <code>UtdiBlockchain</code> dalam skenario transaksi nyata. Tujuan dari penulisan kode ini adalah menguji apakah kelas pengelola rantai blok dan kelas inti blok dapat berintegrasi dengan baik saat menerima masukan data baru. Pada baris awal, skrip mengimpor modul <code>UtdiBlockchain</code> dan melakukan instansiasi objek baru bernama <code>informatika_blockchain</code> yang secara otomatis langsung membangkitkan Blok Genesis. Selanjutnya, metode <code>add_block()</code> dipanggil sebanyak dua kali untuk mencatat simulasi transaksi perpindahan aset digital, yaitu dari Bambang ke Zaky sebesar 5 koin dan dari Zaky ke Didik sebesar 10 koin. Agar struktur rantai blok yang telah terbentuk dapat diamati secara visual oleh pengguna, skrip memanfaatkan perulangan <code>for</code> untuk menelusuri setiap elemen blok di dalam list <code>informatika_blockchain.chain</code>. Di dalam perulangan tersebut, perintah <code>print()</code> digunakan untuk menampilkan informasi krusial meliputi nomor indeks blok, isi data transaksi, nilai hash blok sebelumnya, serta nilai hash blok saat ini. Penggunaan karakter pemisah berupa garis putus-putus (<code>"-" * 40</code>) bertujuan untuk memisahkan tampilan antarkeluaran blok sehingga mudah dibaca dan dianalisis. Melalui skrip demo sederhana ini, alur pencatatan transaksi berantai dari awal hingga akhir dapat diverifikasi secara transparan. Proses ini menjadi jembatan antara teori konseptual blockchain dengan pembuktian praktis melalui eksekusi program.</p>

### Hasil Eksekusi Simulasi Blockchain pada Terminal

<img src="images/gambar4a_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini menampilkan keluaran (<i>output</i>) pada terminal setelah skrip <code>blockchain_demo_01.py</code> berhasil dieksekusi menggunakan interpreter Python. Tujuan utama dari tampilan ini adalah memverifikasi secara langsung keterhubungan nilai hash antarblok yang telah dibangun oleh sistem <code>UtdiBlockchain</code>. Pada Blok #0 yang merupakan Blok Genesis, terlihat data awal berupa "Blok Genesis / Awal" dengan <code>Hash Sebelumnya</code> bernilai 0 dan menghasilkan <code>Hash Sekarang</code> berawalan <code>1f7f0038...</code>. Jika diamati dengan saksama pada Blok #1 yang mencatat transaksi Bambang ke Zaky, nilai <code>Hash Sebelumnya</code> yang tercatat ternyata identik persis dengan <code>Hash Sekarang</code> milik Blok #0. Pola penguncian kriptografi yang serupa kembali terlihat pada Blok #2 yang mencatat transaksi Zaky ke Didik, di mana nilai <code>Hash Sebelumnya</code> sama persis dengan <code>Hash Sekarang</code> milik Blok #1 yakni berawalan <code>3ebb5db2...</code>. Pembuktian ini menegaskan fungsi utama arsitektur blockchain dalam menciptakan sifat <i>immutability</i> atau kekekalan data. Apabila terdapat pihak yang mencoba mengubah isi transaksi pada Blok #1 secara ilegal, maka nilai hash Blok #1 akan berubah total dan secara otomatis membuat tautan pada Blok #2 menjadi tidak valid. Dengan demikian, hasil eksekusi terminal ini sukses menunjukkan mekanisme keamanan berantai yang menjadi tulang punggung integritas data pada jaringan blockchain. Seluruh alur simulasi pembuatan blockchain lokal telah selesai dan siap dilanjutkan ke tahap pengenalan ekosistem blockchain publik.</p>

## Tugas 2

#### Jelaskan berbagai source code di atas.

<p align ="justify">Pada percobaan ini, pembentukan rantai blok diwujudkan melalui tiga skrip Python yang saling terhubung, yaitu `CoreBlockchain.py`, `UtdiBlockchain.py`, dan `blockchain_demo_01.py`.

<p align ="justify">Struktur setiap blok dirancang di dalam `CoreBlockchain.py` melalui kelas `CoreBlockchain`, yang menyatukan `idx`, `timestamp`, `data`, `previous_hash`, serta `nonce`, lalu memanggil `count_hash()` guna menggabungkan seluruh nilai tersebut dan menghitung hash SHA-256 sebagai pengunci integritas blok.

<p align ="justify">Pengaturan urutan blok dilakukan oleh `UtdiBlockchain.py` melalui list `self.chain`, yang diawali pembentukan blok awal berindeks `0` dengan `previous_hash` `"0"` lewat `init_genesis_block()`, kemudian dilanjutkan penambahan blok baru lewat `add_block()` dengan menyematkan hash blok terakhir (`last_block.hash`) sebagai `previous_hash`.

<p align ="justify">Eksekusi simulasi dijalankan dari `blockchain_demo_01.py` dengan membentuk objek `informatika_blockchain`, menambahkan dua data transaksi transfer koin antara Bambang, Zaky, dan Didik, lalu menampilkan indeks, muatan data, serta keterkaitan `Hash Sebelumnya` dan `Hash Sekarang` di terminal.

<p align ="justify">Pada hasil keluaran di terminal, `Hash Sekarang` dari `Blok #0` muncul kembali sebagai `Hash Sebelumnya` pada `Blok #1`, demikian pula `Hash Sekarang` dari `Blok #1` menjadi `Hash Sebelumnya` pada `Blok #2`, sehingga tautan hash antarblok dapat diamati secara langsung.

<p align ="justify">Secara keseluruhan, ketiga berkas tersebut membagi peran secara jelas antara representasi blok (`CoreBlockchain.py`), pengelolaan rantai dan genesis block (`UtdiBlockchain.py`), serta pengujian pencetakan rantai transaksi (`blockchain_demo_01.py`). Melalui `count_hash()` di `CoreBlockchain.py`, seluruh atribut blok diolah menjadi hash SHA-256, sementara `add_block()` di `UtdiBlockchain.py` menghubungkan tiap blok baru ke `last_block.hash` agar rangkaian blok tersusun secara runtut. Ketika `blockchain_demo_01.py` dijalankan, dua transaksi koin dimasukkan ke rantai dan seluruh detail blok dicetak ke layar terminal sebagai bukti bahwa struktur rantai blok berjalan sesuai alur yang dirancang.

## 2. Pengenalan Blockchain dan Ethereum

### Mengakses Situs Resmi Ethereum (`ethereum.org`)

<p align ="justify">Secara umum, blockchain terbagi menjadi tiga jenis utama, yakni public, private, dan consortium blockchain. Public blockchain terbuka bagi node dari berbagai belahan dunia tanpa pembatasan siapa pun yang ingin masuk ke dalam jaringannya. Sebaliknya, private blockchain beroperasi pada ruang lingkup internal tertentu yang secara arsitektur teknis menyerupai public blockchain, tetapi keanggotaannya dibatasi hanya untuk node di jaringan lokal yang bersangkutan. Sementara itu, consortium blockchain dimanfaatkan oleh lebih dari satu entitas organisasi dengan akses keanggotaan yang dikhususkan bagi pihak-pihak dari organisasi tersebut yang telah memperoleh izin. Dalam kegiatan praktikum ini, jaringan yang digunakan adalah Ethereum sebagai wujud public blockchain, meskipun Ethereum juga memiliki varian implementasi private besutan tim Consensys yang dapat ditelusuri melalui Hyperledger Besu di https://besu.hyperledger.org/private-networks.

<img src="images/gambar5_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini merupakan langkah awal untuk mengenal ekosistem <i>public blockchain</i> nyata dengan mengunjungi situs web resmi Ethereum di alamat <code>ethereum.org</code>. Tujuan dari proses ini adalah memberikan pemahaman mengenai peran Ethereum sebagai jaringan komputer global terdesentralisasi yang memungkinkan pengguna mengontrol aset, data, dan identitas mereka sendiri. Berbeda dengan simulasi Python sebelumnya yang bersifat lokal, Ethereum merupakan platform publik terbuka yang melibatkan ribuan node di seluruh dunia tanpa otoritas pusat. Pada halaman utama situs tersebut, tersedia berbagai menu navigasi penting seperti <i>Learn</i> untuk mempelajari konsep dasar, <i>Use</i> untuk melihat aplikasi terdesentralisasi, serta <i>Build</i> bagi para pengembang <i>smart contract</i>. Ethereum juga dikenal luas karena kemampuannya mengeksekusi kode program secara otomatis di atas blockchain melalui <i>Ethereum Virtual Machine</i> (EVM). Dengan mengunjungi situs resminya, mahasiswa dapat memperoleh referensi akurat mengenai arsitektur Web 3.0, standar token, hingga perkembangan jaringan uji coba (<i>testnet</i>). Informasi ini berfungsi sebagai landasan konseptual sebelum praktikan membuat akun dan berinteraksi langsung dengan jaringan Ethereum menggunakan dompet digital. Pengenalan terhadap dokumentasi resmi sangat penting agar pengembang pemula terbiasa merujuk pada sumber yang valid dan aman. Langkah ini menandai transisi praktikum dari simulasi kode dasar menuju pemanfaatan infrastruktur blockchain skala global.</p>

### Mengakses Situs Resmi Dompet Digital MetaMask

<img src="images/gambar6_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini menunjukkan aktivitas mengakses halaman utama situs resmi MetaMask di <code>metamask.com</code> sebagai persiapan pembuatan akun pada jaringan Ethereum. Tujuan dari kunjungan ini adalah untuk mengunduh perangkat lunak dompet kripto (<i>crypto wallet</i>) yang aman dan resmi guna menghindari risiko penipuan atau <i>phishing</i>. MetaMask berfungsi sebagai jembatan atau gerbang interaksi antara peramban web biasa (Web 2.0) dengan aplikasi terdesentralisasi (DApps) yang berjalan di atas jaringan blockchain Ethereum (Web 3.0). Pada tampilan antarmuka situsnya, diperlihatkan ilustrasi fitur-fitur utama yang dimiliki MetaMask, seperti <i>Buy</i> untuk membeli aset, <i>Swap</i> untuk menukar token, <i>Send</i> untuk mengirim koin, dan <i>Receive</i> untuk menerima transaksi. Selain itu, terdapat tombol <i>Get MetaMask</i> di sudut kanan atas yang mengarahkan pengguna langsung ke halaman pengunduhan aplikasi. Sebagai dompet bertipe <i>non-custodial</i>, MetaMask memberikan kendali penuh atas kunci privat (<i>private key</i>) kepada penggunanya tanpa melibatkan pihak ketiga seperti bank atau bursa terpusat. Dalam konteks praktikum ini, keberadaan dompet digital mutlak diperlukan karena setiap transaksi maupun pengujian <i>smart contract</i> harus ditandatangani secara kriptografi oleh pemilik akun. Oleh sebab itu, pemilihan dompet resmi seperti MetaMask yang dikembangkan oleh Consensys menjadi standar industri bagi para pengembang Web 3.0. Proses ini menjadi langkah pendahuluan yang esensial sebelum masuk ke tahapan instalasi ekstensi pada peramban.</p>

### Memilih Ekstensi Browser pada Halaman Unduhan MetaMask

<img src="images/gambar7_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini memperlihatkan halaman unduhan resmi MetaMask di mana pengguna memilih jenis instalasi dalam bentuk ekstensi peramban (<i>Browser Extension</i>). Tujuan dari pemilihan opsi ekstensi browser adalah agar dompet digital dapat terintegrasi secara langsung dengan lingkungan kerja web saat melakukan pengembangan maupun pengujian aplikasi terdesentralisasi. Pada halaman tersebut, MetaMask menyediakan dua kategori utama yaitu <i>Mobile App</i> untuk perangkat seluler dan <i>Browser Extension</i> untuk komputer desktop. Berbagai ikon peramban populer yang didukung turut ditampilkan di bagian bawah halaman, meliputi Google Chrome, Mozilla Firefox, Brave, Opera, dan Microsoft Edge. Fungsi dari pemilihan peramban yang sesuai adalah untuk memastikan ekstensi yang dipasang kompatibel dengan mesin peramban yang sedang digunakan oleh praktikan. Dengan menggunakan ekstensi browser, setiap kali pengguna membuka situs DApps atau layanan <i>faucet</i>, jendela pop-up MetaMask akan muncul secara otomatis untuk meminta persetujuan koneksi atau tanda tangan transaksi. Kemudahan integrasi ini sangat meningkatkan efisiensi alur kerja praktikum dibandingkan menggunakan aplikasi terpisah. Pastikan pengguna hanya mengunduh ekstensi melalui tautan resmi yang disediakan oleh situs MetaMask agar terhindar dari perangkat lunak berbahaya. Setelah memilih ikon peramban Chrome, sistem akan secara otomatis mengarahkan pengguna menuju toko ekstensi resmi Chrome Web Store.</p>

### Membuka Halaman MetaMask di Chrome Web Store

<img src="images/gambar8_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini menampilkan halaman resmi ekstensi MetaMask pada platform Chrome Web Store sebelum dilakukan pemasangan ke dalam peramban Google Chrome. Tujuan dari tahap ini adalah memverifikasi keaslian penerbit ekstensi dan memulai proses pengunduhan dengan menekan tombol "Tambahkan ke Chrome". Pada informasi detail di bawah judul ekstensi, terlihat tanda centang biru yang menunjukkan pengembang resmi yaitu <i>Consensys Software Inc.</i> beserta statistik jumlah pengguna yang mencapai 12 juta pengguna. Verifikasi identitas pengembang ini memiliki fungsi krusial untuk melindungi pengguna dari ekstensi palsu yang dapat mencuri frasa pemulihan maupun aset kripto. Selain itu, halaman ini menyajikan pratinjau visual mengenai antarmuka dan kapabilitas keamanan yang ditawarkan oleh ekstensi MetaMask. Dengan menekan tombol "Tambahkan ke Chrome", peramban akan mengambil paket berkas ekstensi dari server resmi Google untuk diverifikasi integritasnya. Langkah ini merupakan bagian dari praktik keamanan siber yang baik sebelum memasang perangkat lunak tambahan yang berhubungan langsung dengan identitas digital dan aset kriptografi. Ekstensi yang telah diverifikasi ini nantinya akan menyuntikkan objek <code>window.ethereum</code> ke dalam peramban agar situs web dapat berkomunikasi dengan jaringan blockchain. Setelah tombol ditekan, peramban akan memunculkan kotak dialog konfirmasi izin akses ekstensi.</p>

### Konfirmasi Izin Pemasangan Ekstensi MetaMask

<img src="images/gambar9_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini merupakan tahap konfirmasi akhir pemasangan ekstensi MetaMask melalui jendela <i>pop-up</i> keamanan yang ditampilkan oleh peramban Google Chrome. Tujuan dari kotak dialog ini adalah memberikan transparansi penuh kepada pengguna mengenai hak akses sistem yang dibutuhkan oleh ekstensi agar dapat berfungsi secara optimal. Di dalam peringatan tersebut tertulis bahwa MetaMask dapat membaca dan mengubah data pada situs web yang dikunjungi serta menampilkan notifikasi kepada pengguna. Secara teknis, izin membaca dan mengubah data situs web ini bukan bertujuan untuk mencuri informasi pribadi, melainkan berfungsi untuk menyuntikkan penyedia layanan Web 3.0 (<i>Web3 provider</i>) ke halaman web yang mendukung blockchain. Hal ini memungkinkan situs DApps seperti Chainlink Faucets atau aplikasi DeFi untuk mendeteksi keberadaan dompet pengguna dan mengajukan permintaan transaksi. Sementara itu, izin menampilkan notifikasi berfungsi untuk memberi tahu pengguna secara waktu nyata apabila sebuah transaksi blockchain telah berhasil dikonfirmasi atau mengalami kegagalan. Dengan menekan tombol "Add extension", pengguna menyetujui pemberian izin tersebut sehingga peramban akan menyelesaikan proses instalasi MetaMask secara permanen. Memahami alasan di balik permintaan izin ekstensi sangat penting untuk membangun kesadaran keamanan bagi pengembang sistem terdesentralisasi. Sesaat setelah proses ini selesai, halaman selamat datang MetaMask akan terbuka secara otomatis pada tab baru peramban.</p>

### Persetujuan Pengumpulan Data Penggunaan MetaMask

<img src="images/gambar10_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini menampilkan halaman awal konfigurasi MetaMask setelah ekstensi berhasil terpasang, yaitu layar persetujuan pengumpulan data untuk peningkatan produk (<i>Help us improve MetaMask</i>). Tujuan dari tahapan ini adalah memberikan pilihan privasi kepada pengguna terkait apakah mereka bersedia membagikan data penggunaan dasar secara anonim kepada tim pengembang MetaMask. Pada layar tersebut terdapat dua opsi persetujuan yang dapat diatur secara bebas, yaitu <i>Basic usage data</i> untuk data interaksi produk dasar dan <i>Marketing data</i> untuk komunikasi pemasaran serta pembaruan fitur. MetaMask menegaskan bahwa pengguna dapat memilih untuk tidak ikut serta (<i>opt out</i>) atau menghapus data penggunaan tersebut kapan saja di kemudian hari melalui menu pengaturan. Dalam praktik keamanan dan privasi Web 3.0, pengguna dianjurkan untuk selalu membaca dengan saksama kebijakan privasi setiap layanan sebelum menekan tombol persetujuan. Fungsi dari menekan tombol <i>Continue</i> adalah menyelesaikan tahap orientasi awal dan mengarahkan pengguna ke proses pembuatan dompet baru menggunakan frasa pemulihan rahasia (<i>Secret Recovery Phrase</i>). Tahapan ini mencerminkan prinsip transparansi sistem terdesentralisasi di mana pengguna diberikan kontrol dan informasi yang jelas terkait pengelolaan data mereka. Setelah memilih opsi yang diinginkan dan menekan <i>Continue</i>, sistem akan bersiap untuk mengonfigurasi kredensial keamanan lokal dompet. Langkah ini menjadi gerbang utama menuju pembuatan akun kriptografi pribadi milik praktikan.</p>

### Pembuatan Kata Sandi Lokal Dompet MetaMask

<img src="images/gambar11_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini merupakan tahapan krusial pembuatan kata sandi lokal pada perangkat yang sedang digunakan (<i>MetaMask password</i>) setelah pengguna memilih opsi pembuatan dompet baru. Tujuan utama dari pembuatan kata sandi ini adalah untuk mengunci dan mengenkripsi akses aplikasi MetaMask secara lokal di dalam peramban komputer agar tidak dapat dibuka oleh pihak lain yang tidak berwenang. Pada formulir tersebut, sistem mewajibkan pengguna memasukkan kata sandi baru minimal 8 karakter dan mengetikkannya kembali pada kolom konfirmasi guna menghindari kesalahan penulisan. Hal penting yang harus dipahami oleh pengguna adalah kata sandi ini berbeda dengan <i>Secret Recovery Phrase</i>, karena kata sandi ini hanya berfungsi untuk membuka kunci MetaMask pada perangkat ini saja. Di bagian bawah terdapat kotak centang persetujuan yang menegaskan bahwa jika kata sandi ini hilang, pihak MetaMask tidak memiliki wewenang atau kemampuan untuk mengatur ulang (<i>reset</i>) kata sandi tersebut. Kondisi ini terjadi karena arsitektur MetaMask bersifat terdesentralisasi dan tidak menyimpan kredensial pengguna di server pusat mana pun. Apabila pengguna lupa kata sandi lokal, satu-satunya cara untuk memulihkan akses dompet adalah dengan mengimpor ulang menggunakan 12 kata <i>Secret Recovery Phrase</i> yang sebelumnya telah dicatat. Setelah mencentang kotak persetujuan dan menekan tombol <i>Create password</i>, seluruh enkripsi brankas lokal (<i>vault</i>) akan langsung dibentuk oleh ekstensi. Langkah ini menjamin lapisan keamanan pertama dalam melindungi identitas digital praktikan di atas jaringan Ethereum.</p>

### Konfirmasi Dompet MetaMask Telah Siap Digunakan

<img src="images/gambar12_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini menampilkan layar pemberitahuan "Your wallet is ready!" yang menandakan bahwa seluruh rangkaian instalasi, pembuatan kata sandi, serta pencadangan frasa pemulihan MetaMask telah berhasil diselesaikan. Tujuan dari tampilan ini adalah memberikan konfirmasi visual kepada pengguna bahwa kunci kriptografi (<i>public key</i> dan <i>private key</i>) akun blockchain mereka telah aktif dan siap digunakan. Di bagian tengah terdapat tombol utama <i>Open wallet</i> yang berfungsi untuk membuka dasbor manajemen aset serta pengaturan jaringan di dalam ekstensi MetaMask. Selain itu, terdapat pula tautan <i>Manage default settings</i> bagi pengguna tingkat lanjut yang ingin menyesuaikan konfigurasi privasi, deteksi token, atau parameter jaringan sejak awal. Pada tahap ini, dompet digital praktikan sudah memiliki alamat publik unik yang dapat menerima maupun mengirimkan berbagai mata uang kripto. Secara arsitektural, keberhasilan tahap ini berarti mahasiswa telah resmi memiliki identitas kriptografi di atas jaringan blockchain global tanpa perlu melakukan registrasi identitas diri seperti pada sistem Web 2.0. Dompet ini selanjutnya akan menjadi alat utama untuk berinteraksi dengan jaringan pengujian (<i>testnet</i>) serta mengeksekusi kontrak pintar pada praktikum mendatang. Pengguna sangat diingatkan kembali untuk selalu menyimpan <i>Secret Recovery Phrase</i> di tempat luring yang aman dan tidak pernah membagikannya kepada siapa pun. Dengan menekan tombol <i>Open wallet</i>, antarmuka utama pengelolaan akun MetaMask akan segera terbuka.</p>

### Tampilan Antarmuka Utama (Dasbor) MetaMask

<img src="images/gambar13_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini memperlihatkan tampilan antarmuka utama atau dasbor dari ekstensi dompet MetaMask setelah pengguna berhasil masuk ke dalam akun baru bernama "Account 1". Tujuan dari dasbor ini adalah menyediakan pusat kendali yang intuitif bagi pengguna untuk memantau saldo, melihat daftar aset digital, serta mengeksekusi transaksi lintas jaringan blockchain. Di bagian atas terlihat nama akun beserta ringkasan alamat publik dompet (<code>0x13509...e2362</code>) yang dapat disalin dengan satu klik untuk keperluan penerimaan token. Di bagian tengah terdapat tombol-tombol aksi transaksi inti, meliputi <i>Buy</i> (pembelian aset), <i>Swap</i> (penukaran token terdesentralisasi), <i>Send</i> (pengiriman dana), dan <i>Receive</i> (penerimaan dana). Sementara itu, pada bagian bawah tersedia tab navigasi untuk memisahkan kategori aset seperti <i>Tokens</i>, aktivitas keuangan terdesentralisasi (<i>DeFi</i>), serta koleksi aset unik (<i>NFTs</i>). Karena akun ini masih baru, saldo yang ditampilkan pada jaringan utama Ethereum masih bernilai 0 ETH atau $0.00. Melalui dasbor ini pula, pengguna dapat dengan mudah beralih dari jaringan utama (<i>mainnet</i>) menuju jaringan uji coba (<i>testnet</i>) guna keperluan pengembangan dan pembelajaran. Antarmuka yang terstruktur ini mempermudah interaksi pengguna dengan sistem terdesentralisasi yang kompleks di balik layar. Tahap ini memastikan bahwa dompet telah beroperasi secara normal dan siap untuk dikonfigurasi lebih lanjut sesuai kebutuhan praktikum.</p>

### Melihat Daftar Alamat Publik Multi-Jaringan pada Akun

<img src="images/gambar14_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini menunjukkan aktivitas mengklik bagian alamat akun di bawah "Account 1" untuk menampilkan daftar alamat dompet publik yang didukung oleh MetaMask pada berbagai ekosistem blockchain. Tujuan dari fitur ini adalah mempermudah pengguna dalam melihat dan menyalin alamat publik yang tepat sesuai dengan jenis jaringan kripto yang ingin digunakan. Pada menu tarik-turun (<i>dropdown</i>) tersebut, terlihat bahwa satu dompet MetaMask modern dapat mengelola alamat untuk beberapa jaringan berbeda secara bersamaan, seperti Ethereum, Bitcoin, Solana, Tron, dan Stellar. Setiap jaringan memiliki format alamat kriptografi yang khas, misalnya alamat jaringan Ethereum selalu diawali dengan karakter <code>0x</code> seperti <code>0x13509...e2362</code>. Di bagian bawah panel terdapat tombol pengaturan <i>Show default address</i> yang berfungsi untuk menentukan alamat jaringan mana yang ingin ditampilkan secara bawaan pada layar utama dasbor. Kemampuan interoperabilitas multi-jaringan ini sangat membantu pengembang karena tidak perlu memasang banyak ekstensi dompet terpisah untuk bereksperimen di ekosistem yang berbeda. Namun, pengguna harus tetap teliti agar tidak salah menyalin alamat ketika melakukan permintaan token uji coba dari layanan <i>faucet</i> atau pengiriman aset. Untuk keperluan praktikum Sistem Terdistribusi dan Terdesentralisasi yang berbasis Ethereum, alamat yang wajib digunakan adalah alamat pada jaringan Ethereum. Memahami manajemen alamat publik ini menjadi kunci kelancaran transaksi pada tahapan praktikum berikutnya.</p>

### Membuka Menu Pengelolaan dan Pengubahan Nama Akun

<img src="images/gambar15_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini memperlihatkan menu opsi lanjutan yang muncul ketika pengguna mengeklik ikon titik tiga di samping daftar akun pada ekstensi MetaMask. Tujuan dari menu pengelolaan akun ini adalah memberikan fleksibilitas bagi pengguna untuk mengorganisasi identitas akunnya agar lebih mudah dikenali, terutama saat mengelola banyak alamat sekaligus. Di dalam menu tersebut terdapat lima pilihan utama, yaitu <i>Account details</i> (melihat detail informasi serta kunci publik), <i>Rename</i> (mengubah nama label akun), <i>Addresses</i> (menampilkan kode QR dan daftar alamat), <i>Pin to top</i> (menyematkan akun di posisi teratas), serta <i>Hide account</i> (menyembunyikan akun dari tampilan aktif). Dalam praktikum ini, fitur <i>Rename</i> dimanfaatkan untuk mengganti nama bawaan "Account 1" menjadi nama yang lebih deskriptif seperti "SISTEM DISTRIBUSI". Perubahan nama ini hanya bersifat sebagai label lokal di dalam peramban pengguna dan sama sekali tidak mengubah alamat publik maupun kunci privat akun di jaringan blockchain. Pemberian label yang jelas memiliki fungsi praktis untuk mencegah kekeliruan saat pengguna harus memilih akun yang tepat ketika melakukan koneksi ke situs DApps atau pengujian <i>smart contract</i>. Sementara itu, opsi <i>Account details</i> juga dapat digunakan sewaktu-waktu apabila pengguna membutuhkan tampilan kode QR untuk pemindaian alamat yang cepat. Fitur pengelolaan akun yang rapi ini mendukung produktivitas selama proses eksperimen dan pengembangan sistem terdesentralisasi. Setelah nama akun diperbarui, langkah selanjutnya adalah mengonfigurasi jaringan uji coba Ethereum Sepolia.</p>

### Mengaktifkan Jaringan Uji Coba (<i>Testnet</i>) Sepolia

<img src="images/gambar16_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini menampilkan menu pengaturan jaringan (<i>Networks</i>) di dalam MetaMask di mana praktikan mengaktifkan sakelar <i>Show test networks</i> untuk memunculkan daftar jaringan pengujian. Tujuan utama dari langkah ini adalah mengalihkan lingkungan kerja dompet dari jaringan utama (<i>mainnet</i>) yang menggunakan uang sungguhan menuju jaringan uji coba (<i>testnet</i>) Sepolia yang gratis. Pada daftar jaringan pengujian yang muncul, tersedia beberapa pilihan seperti Sepolia, Linea Sepolia, MegaETH Testnet, dan Monad Testnet. Selain itu, pada bagian <i>Additional networks</i> juga terlihat berbagai jaringan lapisan kedua maupun alternatif seperti Avalanche, HyperEVM, dan Sei, serta tombol <i>Add a custom network</i> untuk menambahkan jaringan lokal secara manual. Dalam ekosistem Ethereum, jaringan Sepolia merupakan standar <i>testnet</i> resmi yang paling banyak digunakan oleh pengembang untuk menguji coba transaksi dan <i>smart contract</i> secara aman. Fungsi penggunaan <i>testnet</i> adalah menyimulasikan perilaku jaringan blockchain asli secara identik tanpa risiko kerugian finansial akibat kesalahan kode atau biaya <i>gas fee</i>. Apabila pengembang langsung melakukan uji coba di jaringan utama Ethereum, setiap perubahan state atau pengiriman kontrak akan memakan biaya ETH nyata yang cukup mahal. Oleh karena itu, pengaktifan jaringan Sepolia merupakan prosedur standar yang wajib dilakukan pada tahap pembelajaran dan pengembangan perangkat lunak Web 3.0. Setelah opsi Sepolia dipilih, MetaMask akan secara otomatis memperbarui saldo dan koneksi node ke jaringan uji coba tersebut.</p>

### Tampilan Dasbor MetaMask pada Jaringan Sepolia Testnet

<img src="images/gambar17_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini memperlihatkan tampilan utama dasbor MetaMask yang telah berhasil beralih ke jaringan pengujian Ethereum Sepolia dengan label akun yang juga telah diubah menjadi "SISTEM DISTRIBUSI". Tujuan dari tampilan ini adalah memverifikasi bahwa konfigurasi nama akun serta perpindahan jaringan uji coba telah tersimpan dan aktif dengan benar. Pada bagian indikator saldo utama, kini tertulis <code>0 SepoliaETH</code> yang menandakan bahwa mata uang kripto yang digunakan adalah token pengujian khusus jaringan Sepolia, bukan ETH asli dari <i>mainnet</i>. Di bagian bawah pada tab <i>Tokens</i> juga tertera keterangan eksplisit <code>Network: Sepolia</code> sehingga pengguna dapat selalu memastikan di jaringan mana transaksi mereka akan dieksekusi. Kesadaran terhadap status jaringan aktif ini sangat penting agar pengguna tidak keliru mengirimkan aset asli ke alamat jaringan pengujian maupun sebaliknya. Karena saldo <code>SepoliaETH</code> saat ini masih kosong, akun belum dapat melakukan transaksi pengiriman atau penerapan <i>smart contract</i> karena jaringan Ethereum tetap membutuhkan token uji coba untuk membayar biaya komputasi (<i>gas fee</i>). Untuk mengatasi hal tersebut, pengguna perlu meminta token uji coba secara gratis melalui layanan penyedia token yang disebut <i>faucet</i>. Seluruh parameter akun di MetaMask pada tahap ini sudah sepenuhnya siap untuk dihubungkan ke layanan eksternal seperti Chainlink Faucets. Dengan demikian, praktikan dapat langsung melanjutkan ke tahap pengambilan token uji coba tanpa hambatan teknis.</p>

### Memilih Token Uji Coba pada Layanan Chainlink Faucets

<img src="images/gambar18_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini menunjukkan aktivitas mengakses situs penyedia token uji coba resmi <i>Chainlink Faucets</i> untuk meminta aset kripto gratis pada jaringan pengujian Ethereum Sepolia. Tujuan utama dari layanan <i>faucet</i> ini adalah mendistribusikan token uji coba (<i>testnet tokens</i>) kepada para pengembang agar mereka dapat bereksperimen dengan <i>smart contract</i> dan transaksi blockchain tanpa mengeluarkan biaya nyata. Pada halaman pemilihan tersebut, tersedia berbagai jaringan pengujian seperti ZKsync Sepolia, Arbitrum Sepolia, Avalanche Fuji, Base Sepolia, serta Ethereum Sepolia. Praktikan memilih opsi "Ethereum Sepolia - Drips 25 LINK" yang ditandai dengan centang biru untuk mendapatkan 25 token LINK uji coba pada jaringan Sepolia. Di bagian bawah layar terlihat indikator "1 Faucet selected" beserta tombol biru <i>Continue</i> untuk melanjutkan ke tahapan verifikasi alamat dompet. Penting untuk diketahui bahwa seluruh token yang dibagikan melalui layanan <i>faucet</i> ini tidak memiliki nilai tukar ekonomi atau finansial di dunia nyata dan hanya berfungsi di dalam lingkungan simulasi. Layanan seperti Chainlink Faucets biasanya menerapkan pembatasan kuota waktu atau verifikasi tanda tangan dompet guna mencegah penyalahgunaan oleh bot otomatis. Dengan memperoleh token uji coba ini, praktikan nantinya dapat menguji berbagai skenario pengiriman nilai dan interaksi kontrak pintar secara leluasa. Setelah memastikan pilihan jaringan sudah tepat, tombol <i>Continue</i> ditekan untuk menghubungkan dompet MetaMask ke situs tersebut.</p>

### Menghubungkan Dompet MetaMask dengan Chainlink Faucets

<img src="images/gambar19_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini merupakan tahap otorisasi koneksi antara situs web <code>faucets.chain.link</code> dengan ekstensi dompet MetaMask pada akun "SISTEM DISTRIBUSI". Tujuan dari jendela konfirmasi ini adalah meminta persetujuan eksplisit dari pemilik dompet sebelum situs eksternal diizinkan membaca informasi akun blockchain pengguna. Di dalam bagian <i>Permissions</i>, MetaMask secara transparan menampilkan batasan hak akses yang akan diberikan kepada situs web tersebut. Tanda centang hijau menunjukkan bahwa situs dapat melihat alamat publik, saldo, riwayat aktivitas, serta mengajukan permintaan transaksi untuk ditinjau oleh pengguna. Sementara itu, tanda silang merah menegaskan jaminan keamanan penting bahwa situs web sama sekali tidak dapat memindahkan dana atau mengeksekusi transaksi tanpa izin manual dari pemilik dompet. Mekanisme izin berbasis tanda tangan dan persetujuan granular ini merupakan keunggulan utama arsitektur autentikasi Web 3.0 dibandingkan sistem login kata sandi tradisional Web 2.0. Pengguna tidak perlu menyerahkan alamat email, nomor telepon, maupun kata sandi pribadi untuk membuktikan kepemilikan akun kepada layanan <i>faucet</i>. Apabila pengguna merasa yakin dengan keamanan domain situs yang sedang diakses, tombol <i>Connect</i> dapat ditekan untuk meresmikan koneksi antar-aplikasi. Setelah terhubung, situs Chainlink Faucets akan otomatis mengenali alamat dompet Ethereum Sepolia tujuan pengiriman token uji coba.</p>

### Konfirmasi Keberhasilan Pengiriman Token Uji Coba Sepolia

<img src="images/gambar20_m11.png" width="600">

#### Pembahasan :

<p align ="justify">Proses ini menampilkan layar konfirmasi akhir dari layanan Chainlink Faucets yang menyatakan bahwa permintaan token uji coba pada jaringan Ethereum Sepolia telah selesai dan berhasil diproses. Tujuan dari tampilan ini adalah memberikan bukti transaksi kriptografi kepada pengguna bahwa sejumlah 25 token LINK telah dikirimkan ke alamat dompet tujuan mereka. Pada informasi status yang tertera, sistem mencantumkan ringkasan transaksi berupa <i>Transaction Hash</i> unik yakni <code>0xa04f...778e</code> disertai label centang hijau bertuliskan <i>Success</i>. Keberadaan <i>transaction hash</i> ini memiliki fungsi vital karena berperan sebagai nomor resi digital yang bersifat permanen di atas buku besar blockchain publik. Pengguna dapat menyalin kode hash tersebut dan memeriksanya di penjelajah blok (<i>block explorer</i>) seperti Sepolia Etherscan untuk melihat detail waktu konfirmasi, alamat pengirim, penerima, serta biaya gas yang digunakan. Tahapan ini membuktikan bahwa seluruh alur praktikum—mulai dari pemahaman konsep <i>hashing</i>, simulasi rantai blok lokal dengan Python, instalasi dompet digital MetaMask, hingga eksekusi transaksi nyata di <i>testnet</i> Ethereum—telah berjalan dengan sukses. Token uji coba yang kini telah tersimpan di dalam dompet MetaMask tersebut siap dimanfaatkan sebagai bahan bakar komputasi dan aset simulasi. Pada pertemuan praktikum berikutnya, fasilitas dompet yang sudah terisi ini akan digunakan secara langsung untuk menyusun, mengompilasi, dan menerapkan <i>Smart Contracts</i> di atas jaringan Ethereum. Dengan berakhirnya proses ini, seluruh rangkaian panduan teknis pada Modul 11 telah tuntas dilaksanakan.</p>

## Tugas 3

#### 1. Jelaskan beberapa istilah berikut ini: <br>a. DApps<br>b. NFT<br>c. DEX<br>d. Tokenization<br>e. Stablecoins

**a. DApps (*Decentralized Applications*)**
<p align ="justify">DApps adalah aplikasi perangkat lunak yang berjalan di atas jaringan komputer terdesentralisasi atau *blockchain*, bukan di atas satu server terpusat yang dikelola oleh satu perusahaan atau otoritas tunggal. Logika bisnis inti pada DApps biasanya dijalankan melalui *smart contract* yang bersifat terbuka dan terekam secara permanen di *blockchain*, sedangkan antarmuka pengguna (*frontend*) dapat berupa aplikasi web atau seluler yang berinteraksi langsung dengan dompet kripto (*wallet*) seperti MetaMask. Karena tidak bergantung pada satu titik kendali pusat, DApps memiliki ketahanan tinggi terhadap sensor, minim risiko *downtime* total, dan memberikan kontrol penuh kepada pengguna atas data maupun aset digital mereka saat melakukan transaksi atau berinteraksi dengan aplikasi tersebut.

**b. NFT (*Non-Fungible Token*)**
<p align ="justify">NFT adalah token kriptografis unik yang dicatat di atas *blockchain* untuk merepresentasikan kepemilikan atas suatu aset digital maupun fisik yang tidak dapat dipertukarkan secara setara satu sama lain (*non-fungible*). Berbeda dengan mata uang kripto seperti ETH atau uang tunai yang setiap unitnya memiliki nilai identik, setiap NFT mempunyai identitas, metadata, serta nilai keaslian yang berbeda sehingga dapat dibuktikan siapa pemilik sahnya dan bagaimana riwayat perpindahan kepemilikannya secara transparan. Dalam praktiknya, NFT banyak dimanfaatkan untuk karya seni digital, barang koleksi, item dalam permainan (*game*), sertifikat digital, hingga bukti keanggotaan atau akses ke layanan tertentu.

**c. DEX (*Decentralized Exchange*)**
<p align ="justify">DEX adalah platform pertukaran aset kripto yang beroperasi secara terdesentralisasi tanpa perantara atau lembaga kustodian pusat seperti bursa tradisional. Seluruh proses pencocokan transaksi dan pertukaran token dilakukan secara *peer-to-peer* langsung dari dompet pengguna menggunakan *smart contract* yang secara otomatis mengelola aturan perdagangan dan kumpulan likuiditas (*liquidity pool*). Pendekatan ini memungkinkan pengguna untuk tetap memegang kendali penuh atas kunci privat (*private key*) serta dana mereka sendiri selama bertransaksi, sekaligus meningkatkan transparansi dan aksesibilitas bagi siapa saja yang memiliki dompet digital yang terhubung ke jaringan.

**d. *Tokenization***
<p align ="justify">*Tokenization* adalah proses mengubah hak kepemilikan, nilai ekonomi, atau akses terhadap suatu aset dunia nyata maupun aset digital menjadi token digital yang direpresentasikan dan dikelola di atas jaringan *blockchain*. Melalui tokenisasi, aset yang sebelumnya sulit dipecah atau diperdagangkan secara fleksibel—seperti properti, karya seni, surat berharga, komoditas, atau hak kekayaan intelektual—dapat dibagi menjadi unit-unit digital yang lebih kecil (*fractional ownership*). Proses ini mempermudah pencatatan kepemilikan yang transparan, mempercepat penyelesaian transaksi, menekan kebutuhan perantara administratif, serta membuka akses investasi dan likuiditas pasar yang lebih luas.

**e. *Stablecoins***
<p align ="justify">*Stablecoins* adalah jenis aset kripto yang dirancang untuk mempertahankan nilai tukar yang stabil dengan cara mematok (*pegging*) nilainya terhadap aset acuan yang relatif tidak fluktuatif, seperti mata uang fiat (misalnya dolar AS), komoditas (seperti emas), atau mekanisme algoritmik dan jaminan aset kripto berlebih (*over-collateralized*). Tujuan utama *stablecoins* adalah mengatasi tingkat volatilitas harga yang tinggi pada mata uang kripto konvensional agar lebih praktis digunakan sebagai alat pembayaran, penyimpan nilai sementara, maupun sarana pertukaran di ekosistem keuangan terdesentralisasi (DeFi). Dengan menggabungkan stabilitas nilai aset tradisional dan kecepatan transaksi *blockchain*, pengguna dapat memindahkan dana secara global tanpa harus keluar dari jaringan kripto.

#### 2. Jika anda akan membangun DApps di Ethereum, peranti pengembangan apa yang akan anda gunakan? Jelaskan mengapa anda memilih peranti pengembangan tersebut selengkap mungkin.

<p align ="justify">Untuk membangun DApps secara menyeluruh di jaringan Ethereum—mulai dari penulisan, pengujian, hingga integrasi antarmuka pengguna—berikut adalah rangkaian peranti pengembangan (*tech stack*) yang digunakan beserta alasan pemilihannya:

* **Solidity dan Remix IDE / Visual Studio Code (dengan ekstensi Solidity)**
<p align ="justify">Solidity merupakan bahasa pemrograman utama yang dirancang khusus untuk menulis *smart contract* pada *Ethereum Virtual Machine* (EVM). Untuk tahap eksperimen awal, **Remix IDE** dipilih karena berbasis web, tidak memerlukan instalasi rumit, serta langsung menyediakan kompiler, *debugger*, dan simulasi transaksi bawaan. Sementara itu, untuk proyek skala menengah hingga besar, **Visual Studio Code** digunakan karena mendukung manajemen berkas terstruktur, integrasi kontrol versi Git, serta ekstensi penyorotan sintaksis dan pengecekan kesalahan Solidity yang nyaman digunakan.

*  **Hardhat (Framework Pengembangan Smart Contract)**
<p align ="justify">Hardhat dipilih sebagai kerangka kerja lokal untuk mengompilasi, menjalankan pengujian otomatis (*unit testing*), melakukan *debugging* dengan `console.log` di dalam Solidity, serta men-*deploy* *smart contract* ke jaringan lokal maupun *testnet* seperti Sepolia. Hardhat menyediakan jaringan Ethereum lokal simulasi (*Hardhat Network*) yang berjalan cepat sehingga pengembang dapat memverifikasi logika kontrak secara berulang tanpa menunggu waktu konfirmasi blok di jaringan publik.

* **OpenZeppelin Contracts**
<p align ="justify">OpenZeppelin menyediakan pustaka *smart contract* standar industri (seperti standar token ERC-20 untuk token *fungible* dan ERC-721 untuk NFT) yang telah diaudit secara luas. Penggunaan pustaka ini sangat penting karena keamanan *smart contract* bersifat krusial—kode yang sudah terpasang di *blockchain* umumnya tidak dapat diubah—sehingga memanfaatkan implementasi standar yang teruji dapat meminimalkan celah kerentanan keamanan.

* **Ethers.js (Pustaka Interaksi Blockchain)**
<p align ="justify">Ethers.js digunakan pada sisi *frontend* untuk menjembatani komunikasi antara aplikasi web dan *smart contract* di jaringan Ethereum. Pustaka ini dipilih karena ukurannya yang ringan, dokumentasi yang jelas, serta kemampuannya dalam membaca status *blockchain*, memanggil fungsi *smart contract*, dan mengirim permintaan penandatanganan transaksi (*signature request*) melalui dompet pengguna.

* **React.js / Next.js dan Tailwind CSS (Antarmuka Pengguna / Frontend)**
<p align ="justify">React atau Next.js dipilih untuk membangun antarmuka web modern yang reaktif dan mudah dikelola berbasis komponen, khususnya ketika harus menangani perubahan status dinamis seperti koneksi dompet, perubahan saldo, atau status konfirmasi transaksi yang bersifat asinkron. Tailwind CSS melengkapi sisi antarmuka agar tata letak responsif dapat dibangun secara cepat dan konsisten.

* **MetaMask, Alchemy/Infura (Node Provider), dan Chainlink Faucet**
**MetaMask** 
<p align ="justify">berfungsi sebagai dompet kripto di peramban untuk mengelola akun pengguna sekaligus menandatangani transaksi di DApps. Karena tidak praktis menjalankan *full node* Ethereum sendiri saat pengembangan, layanan penyedia node (*RPC provider*) seperti **Alchemy** atau **Infura** digunakan agar aplikasi dapat terhubung secara stabil ke jaringan Ethereum maupun *testnet* **Sepolia**. Selanjutnya, layanan seperti **Chainlink Faucet** digunakan untuk memperoleh token uji coba (seperti SepoliaETH dan LINK) guna membiayai simulasi *gas fee* selama tahap pengujian sebelum aplikasi diterapkan ke jaringan utama (*mainnet*).

## Kesimpulan

<p align ="justify">Dari Modul 11, teori yang dipelajari mencakup konsep sistem terdesentralisasi yang menyebarkan kontrol dan pengambilan keputusan ke banyak node terhubung tanpa otoritas pusat tunggal, blockchain sebagai salah satu teknologi pengimplementasi sistem terdesentralisasi selain jaringan P2P dan Holochain, serta Web 3.0 sebagai visi internet generasi ketiga yang mengutamakan desentralisasi, transparansi, dan kontrol pengguna atas data, aset, serta identitas pribadinya. Teori juga membahas cara kerja blockchain melalui fungsi hash yang menghasilkan string unik serta keterkaitan blok secara berantai, pembagian tipe blockchain menjadi *public*, *private*, dan *consortium blockchain* beserta contohnya seperti Ethereum dan Hyperledger Besu, serta penggunaan *wallet* (seperti MetaMask) dan jaringan *testnet* (seperti Sepolia) beserta token uji coba untuk berinteraksi dan mempersiapkan tahap *smart contracts*.