# Praktik 12 - Teknologi P2P (Peer-to-Peer)

Judul Modul : Teknologi P2P (Peer-to-Peer)<br>
Mata Kuliah : **Praktikum Sistem Terdistribusi dan Terdesentralisasi**

| Field    | Keterangan             |
| :------- | :--------------------- |
| **Nama** | Ezra Adyatma Pranantio |
| **NIM**  | 255410002              |

---

## 📌 Tujuan Praktikum

1. Memahami konsep dasar teknologi Peer-to-Peer (P2P) dan cara kerja komunikasi antar-node dalam sistem terdistribusi.

2. Memahami mekanisme koneksi dan pertukaran pesan secara langsung antar-node tanpa melalui server pusat.

3. Mempelajari konsep Distributed Hash Table (DHT) sebagai mekanisme penyimpanan dan pencarian data yang tersebar pada beberapa node.

4. Memahami teknologi Torrent sebagai metode berbagi dan mendistribusikan file menggunakan jaringan Peer-to-Peer.

5. Mengetahui cara kerja metadata pada file Torrent, termasuk informasi file, ukuran potongan data (piece), dan hash sebagai identitas data.

## 📖 Dasar Teori

### **1. Teknologi Peer-to-Peer (P2P)**

<p align ="justify">Peer-to-Peer (P2P) merupakan teknologi jaringan yang menghubungkan beberapa perangkat atau node secara langsung tanpa membutuhkan server pusat sebagai perantara. Setiap node dapat berperan sebagai client sekaligus server, sehingga dapat mengirim maupun menerima data dari node lainnya. Teknologi ini banyak digunakan untuk berbagai kebutuhan, seperti berbagi file, aplikasi chat, dan permainan daring. Dengan konsep tersebut, komunikasi dan pertukaran data dapat berlangsung secara langsung antarperangkat dalam jaringan.

### **2. Koneksi Antar-Node**

<p align ="justify">Koneksi antar-node merupakan proses menghubungkan satu perangkat dengan perangkat lainnya agar dapat melakukan komunikasi dan pertukaran pesan. Dalam teknologi P2P, setiap node dapat membuka koneksi untuk menerima maupun mengirimkan data. Komunikasi ini dapat memanfaatkan protokol TCP melalui mekanisme socket. Dengan adanya koneksi tersebut, setiap node dapat bertukar pesan secara langsung tanpa harus melewati server pusat.

### **3. Distributed Hash Table (DHT)**

<p align ="justify">Distributed Hash Table (DHT) merupakan mekanisme penyimpanan dan pencarian data yang tersebar pada beberapa node dalam jaringan P2P. DHT menggunakan fungsi hash untuk menghasilkan identitas atau key dari suatu data maupun node. Key tersebut digunakan untuk menentukan node yang bertanggung jawab menyimpan data. Melalui mekanisme ini, proses pencarian dapat diarahkan ke node yang sesuai tanpa memerlukan satu server pusat untuk menyimpan seluruh informasi. DHT juga membantu proses distribusi dan pengelolaan data dalam jaringan terdesentralisasi.

### **4. Teknologi Torrent**

<p align ="justify">Torrent merupakan teknologi berbagi file berbasis Peer-to-Peer yang memungkinkan pengguna mengunduh dan mengunggah file secara langsung antarperangkat. Teknologi ini sering digunakan untuk mendistribusikan file berukuran besar secara lebih efisien. Dalam prosesnya, file dibagi menjadi beberapa bagian kecil yang disebut pieces. Pengguna yang sudah memiliki bagian file dapat membagikannya kepada pengguna lain. Proses pertukaran data ini melibatkan beberapa istilah, seperti seed, leech, peer, tracker, dan swarm yang memiliki peran dalam proses distribusi file.

### **5. Metadata File Torrent**

<p align ="justify">Metadata file Torrent merupakan informasi yang menjelaskan isi dan karakteristik file yang akan dibagikan melalui jaringan BitTorrent. File dengan ekstensi `.torrent` menyimpan informasi seperti alamat tracker, nama file, ukuran file, ukuran setiap potongan data (piece), serta info hash. Info hash berfungsi sebagai identitas unik berdasarkan informasi file yang digunakan dalam proses pengenalan dan verifikasi data. Metadata tersebut membantu aplikasi Torrent mengetahui informasi file serta mengatur proses pertukaran bagian-bagian file antar-peer.

# 📝Pembahasan Praktikum

## 0. Pengantar Teknologi P2P

<p align ="justify">Teknologi Peer-to-Peer (P2P) merupakan teknologi jaringan yang terdiri atas sekumpulan node yang saling terhubung secara langsung tanpa adanya server pusat sebagai perantara. Dalam sistem ini, setiap node dapat berfungsi sebagai _client_ sekaligus server, sehingga mampu mengirim dan menerima data secara langsung dari node lainnya. Teknologi P2P memungkinkan proses komunikasi dan pertukaran informasi berlangsung secara terdesentralisasi. Beberapa contoh penerapan teknologi ini antara lain:

1. Berbagi file (_File Sharing_)
2. Aplikasi _Chat_
3. Aplikasi _Games_

<p align ="justify">Melalui teknologi P2P, proses distribusi data dan komunikasi dapat dilakukan oleh perangkat yang saling terhubung dalam jaringan. Materi praktikum ini membahas teknologi P2P dari berbagai aspek, mulai dari koneksi antar-node, Distributed Hash Table (DHT), hingga teknologi Torrent sebagai salah satu penerapan P2P dalam proses berbagi dan distribusi file.

## 1. Koneksi antar nodes

Teknologi Peer-to-Peer (P2P) merupakan teknologi jaringan
yang terdiri atas sekumpulan node yang saling terhubung
secara langsung tanpa adanya server pusat.

```Python
import socket
import sys
import threading
import time


def terima_pesan(port_saya: int) -> None:
    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    try:
        server_socket.bind(("0.0.0.0", port_saya))
        server_socket.listen(1)
        print(f"\n[SERVER] Mendengarkan di port {port_saya}...", file=sys.stderr)
        koneksi, alamat_peer = server_socket.accept()
        print(f"\n[SERVER] Terhubung dengan peer: {alamat_peer}", file=sys.stderr)
        while True:
            data = koneksi.recv(1024)
            if not data:
                print("\n[SERVER] Peer memutuskan koneksi.", file=sys.stderr)
                break
            print(f"\n[Peer]: {data.decode('utf-8')}")
    except Exception as e:
        print(f"\n[SERVER] Error: {e}", file=sys.stderr)
    finally:
        server_socket.close()


def kirim_pesan(ip_tujuan: str, port_tujuan: int) -> None:
    client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    print(f"[CLIENT] Mencoba terhubung ke {ip_tujuan}:{port_tujuan}...", file=sys.stderr)
    try:
        client_socket.connect((ip_tujuan, port_tujuan))
        print("[CLIENT] Sukses terhubung!", file=sys.stderr)
        print("Silakan ketik pesan dan tekan Enter (Ketik 'keluar' untuk berhenti):")
        while True:
            pesan = input()
            if pesan.lower() == "keluar":
                break
            client_socket.sendall(pesan.encode("utf-8"))
    except Exception as e:
        print(f"[CLIENT] Gagal terhubung atau mengirim pesan: {e}", file=sys.stderr)
    finally:
        client_socket.close()


if __name__ == "__main__":
    print("=== Praktikum Modul 12 Sub 01 ===")
    port_lokal = int(input("Masukkan PORT LOKAL untuk server Anda (contoh: 5001): "))
    thread_server = threading.Thread(target=terima_pesan, args=(port_lokal,), daemon=True)
    thread_server.start()
    time.sleep(1)

    print("\n--- Konfigurasi Hubungan ke Peer Lain ---")
    ip_target = input("Masukkan IP TARGET (Peer tujuan, contoh: 192.168.1.10 atau localhost): ")
    port_target = int(input("Masukkan PORT TARGET (Port server peer tujuan): "))
    kirim_pesan(ip_target, port_target)
    print("\nProgram Selesai.")
```


**Pembuatan Kode Program Komunikasi P2P (`simple_chat.py`)**

<img src="images/gambar1_m12.png" width="600">

#### Pembahasan :
<p align ="justify">Pada tahap ini, dirancang kode sumber `simple_chat.py` yang menjadi fondasi komunikasi dua arah tanpa peladen terpusat dalam arsitektur *Peer-to-Peer* (P2P). Tujuan utama dari pembuatan skrip ini adalah memungkinkan satu *node* bertindak ganda sebagai peladen (*server*) yang menerima pesan masuk sekaligus klien (*client*) yang mengirimkan pesan keluar secara simultan. Fungsi `terima_pesan()` menggunakan soket TCP (`AF_INET`, `SOCK_STREAM`) untuk mengikat alamat `0.0.0.0` pada port lokal pilihan pengguna dan terus mendengarkan koneksi masuk dari *peer* lain. Setelah koneksi diterima melalui `accept()`, perulangan `while True` membaca aliran byte sebesar maksimal 1024 byte menggunakan `recv(1024)` lalu mendekodenya dengan format UTF-8 agar dapat terbaca di layar. Di sisi lain, fungsi `kirim_pesan()` bertugas menginisiasi koneksi keluar ke alamat IP dan port target menggunakan `connect()` lalu mengirim teks masukan pengguna lewat `sendall()`. Agar kedua aktivitas ini tidak saling memblokir (*blocking*), proses `terima_pesan()` dijalankan di dalam utas terpisah (*thread*) dengan atribut `daemon=True`. Pengaturan *daemon thread* memastikan bahwa utas penerima akan otomatis berhenti ketika program utama diakhiri oleh pengguna melalui kata kunci `'keluar'`. Selain itu, blok `try-except-finally` diterapkan pada kedua fungsi untuk menangani kesalahan jaringan secara aman sekaligus menjamin soket selalu ditutup untuk mencegah kebocoran sumber daya. Skrip ini juga menyisipkan jeda singkat `time.sleep(1)` setelah peladen mulai berjalan agar pengguna melihat status inisialisasi port lokal dengan jelas sebelum diminta memasukkan konfigurasi *peer* tujuan.</p>

## Tugas

#### 1. Jalankan program tersebut sehingga muncul chat antar node satu dengan node lainnya. SIla bereksperimen dengan cara menjalankan program tersebut. Capture hasilnya dan masukkan dalam laporan.

<img src="images/gambar1a_m12.png" width="600">

<br>
<img src="images/gambar1b_m12.png" width="600">

<br>
<img src="images/gambr1c_m12.png" width="600">

#### 2.Jelaskan bagian dalam program tersebut yang digunakan untuk: <br>a. Membuka port yang akan menerima dan mengirim pesan  <br>b. Menerima pesan <br>c. Mengirim pesan

**Pengujian Koneksi Awal Gagal (*Connection Refused*) pada `simple_chat.py`**

ksekusi awal skrip `simple_chat.py` pada port lokal `5002` yang mencoba terhubung ke port target `5001` sebelum *peer* tujuan aktif.

<p align ="justify">Pengujian pertama ini memperlihatkan perilaku aplikasi ketika sebuah *node* mencoba membangun sesi TCP ke *peer* tujuan yang belum menjalankan proses *listening*. Program terlebih dahulu berhasil membuka soket peladen di port lokal `5002` dan mencetak status `[SERVER] Mendengarkan di port 5002...` sebagai bukti bahwa utas latar belakang bekerja dengan baik. Selanjutnya, pengguna memasukkan alamat `localhost` dengan port target `5001` untuk memicu pemanggilan fungsi `kirim_pesan()`. Karena tidak ada proses yang mendengarkan pada port `5001` saat itu, sistem operasi secara otomatis menolak permintaan *handshake* TCP yang dikirim oleh klien. Penolakan tersebut tertangkap oleh blok `except Exception as e` dan menghasilkan pesan kesalahan `[WinError 10061] No connection could be made because the target machine actively refused it`. Pesan ini memiliki fungsi diagnostik yang sangat penting karena membuktikan bahwa kesalahan bukan berasal dari logika kode, melainkan dari ketidaksiapan layanan pada sisi *peer* tujuan. Setelah kegagalan koneksi tertangani, blok `finally` menutup soket klien sehingga program berhenti secara teratur dengan menampilkan `Program Selesai.`. Percobaan ini menegaskan konsep dasar protokol TCP yang bersifat *connection-oriented*, di mana komunikasi baru dapat dimulai apabila kedua ujung jaringan sama-sama aktif dan siap melakukan jabat tangan (*three-way handshake*). Dari hasil ini, dapat disimpulkan bahwa untuk pengujian P2P lokal di satu perangkat, kedua terminal harus diaktifkan terlebih dahulu pada port yang saling bersilangan sebelum koneksi klien dimulai.</p>

**Pengiriman Pesan dari Peer A (Port 5001 ke Port 5002)**

Menjalankan *instance* pertama `simple_chat.py` pada port lokal `5001` dan berhasil terhubung ke *peer* tujuan pada `localhost:5002` untuk mengirim pesan teks.

<p align="justify">Pada tahap ini, *instance* pertama aplikasi dijalankan sebagai peladen lokal di port `5001` sambil bertindak sebagai klien yang mengarah ke `localhost` port `5002`. Tujuan dari langkah ini adalah membuktikan keberhasilan *handshake* TCP ketika *peer* tujuan sudah berada dalam status *listening*. Setelah perintah `connect()` dieksekusi, program menampilkan pesan `[CLIENT] Sukses terhubung!` yang menandakan saluran komunikasi dua arah telah terbentuk secara valid. Pengguna kemudian mengetikkan dua baris pesan teks, yaitu `"Halo Ezra"` dan `"UTDI Terbaik"`, yang masing-masing dienkode menjadi format byte UTF-8 sebelum dikirim melalui `sendall()`. Pengiriman pesan menggunakan `sendall()` menjamin seluruh byte data terkirim tanpa terpotong selama koneksi TCP tetap terbuka. Fungsi interaktif ini memperlihatkan bagaimana lapisan aplikasi memanfaatkan antarmuka soket untuk memindahkan data teks secara waktu nyata antar-proses yang terpisah. Ketika pengguna mengetikkan `'keluar'`, kondisi `pesan.lower() == 'keluar'` terpenuhi sehingga perulangan pengiriman dihentikan dengan `break`. Pemutusan loop ini memicu blok `finally` untuk menutup soket klien secara bersih dan mengakhiri program dengan pesan `Program Selesai.`. Keberhasilan sesi ini menunjukkan bahwa arsitektur P2P dapat bekerja secara stabil di lingkungan lokal tanpa memerlukan peladen perantara untuk meneruskan pesan.</p>

**Penerimaan Pesan pada Peer B (Port 5002)**

Tampilan terminal *peer* penerima yang mendengarkan pada port lokal `5002` dan menerima pesan teks secara langsung dari Peer A.

<p align="justify">Tangkapan layar ini merekam sisi penerima pesan pada *instance* kedua yang berjalan di port lokal `5002` saat menerima koneksi dari `127.0.0.1` dengan port efemeral klien `63732`. Tujuan dari pengujian ini adalah memverifikasi keutuhan data yang diterima oleh utas `terima_pesan()` selama sesi komunikasi TCP berlangsung. Begitu jabat tangan TCP selesai, fungsi `accept()` mengembalikan objek koneksi baru beserta identitas alamat *peer* pengirim yang langsung dicetak ke `stderr`. Selanjutnya, perulangan `while True` secara konsisten menangkap paket byte masuk menggunakan `recv(1024)` dan mendekodenya kembali menjadi string UTF-8. Pesan `"Halo Ezra"` dan `"UTDI Terbaik"` tampil secara berurutan dan identik dengan teks yang dikirim oleh Peer A, membuktikan sifat *reliable* dan *ordered delivery* milik protokol TCP. Penggunaan *port* efemeral `63732` pada alamat pengirim menunjukkan mekanisme otomatis sistem operasi dalam mengalokasikan port sementara bagi setiap koneksi klien keluar. Hal ini menjelaskan mengapa alamat *peer* yang tertera di sisi peladen berbeda dari port lokal `5001` milik Peer A yang digunakan untuk mendengarkan. Dengan demikian, fungsi peladen pada setiap *node* terbukti mampu melayani penerimaan pesan secara *real-time* sekaligus menjaga keterpisahan antarmuka antara jalur terima dan jalur kirim. Secara keseluruhan, rangkaian pengujian sub-modul pertama ini sukses mendemonstrasikan prinsip dasar komunikasi dua arah dalam jaringan *Peer-to-Peer*.</p>

## 2. DHT (Distributed Hash Table)

### Inisialisasi Simulasi dan Skenario Pengujian DHT (`dht.py` Bagian 2) dan Hasil Eksekusi Simulasi Distributed Hash Table (`dht.py`)

<img src="images/gambar2_m12.png" width="600">

<img src="images/gambar2a_m12.png" width="600">


#### Pembahasan :

<p align="justify">Bagian pertama kode `dht.py` membangun fondasi teoretis *Distributed Hash Table* (DHT) dengan mengimplementasikan fungsi `hitung_hash_8bit()`, kelas `NodeP2P`, dan kelas `LingkaranDHT`. Fungsi `hitung_hash_8bit()` memanfaatkan algoritma kriptografis SHA-1 lalu mengambil dua digit heksadesimal terakhir untuk memetakan teks sembarang ke ruang identitas 8-bit bernilai 0 hingga 255. Pemetaan ini bertujuan menyeragamkan ruang ID antara simpul jaringan (`node`) dan kunci data (`key_data`) agar keduanya dapat dibandingkan di dalam satu topologi cincin logis. Kelas `NodeP2P` merepresentasikan setiap simpul otonom yang memiliki atribut nama, ID hasil *hashing*, serta kamus `penyimpanan_lokal` untuk menyimpan pasangan kunci dan konten data. Sementara itu, kelas `LingkaranDHT` mengelola daftar seluruh simpul aktif dan secara otomatis mengurutkannya berdasarkan `node.id` setiap kali simpul baru ditambahkan melalui `tambah_node()`. Logika perutean inti berada pada metode `cari_node_terdekat()` yang mencari simpul pertama dengan ID lebih besar atau sama dengan `key_data`. Apabila tidak ada simpul dengan ID lebih besar, pencarian akan melingkar kembali ke simpul ber-ID terkecil (`self.daftar_node[0]`) sesuai konsep *consistent hashing ring*. Metode `simpan_data()` memanfaatkan perutean tersebut untuk menempatkan konten pada simpul penanggung jawab yang tepat tanpa indeks terpusat. Sebaliknya, metode `cari_data()` menghitung ulang *hash* nama berkas dan mengarahkan permintaan ke simpul yang sama guna memastikan efisiensi pencarian data dalam jaringan terdistribusi.</p>

p align="justify">Blok utama pada berkas `dht.py` berfungsi sebagai penggerak simulasi yang mempraktikkan siklus hidup data di dalam jaringan *Distributed Hash Table*. Tahap awal dimulai dengan menginstansiasi objek `LingkaranDHT` beserta tiga simpul jaringan, yaitu `Node A`, `Node B`, dan `Node C`. Ketiga simpul tersebut kemudian didaftarkan ke dalam cincin menggunakan `tambah_node()` sehingga posisinya langsung terurut menaik sesuai ID hasil *hashing* SHA-1. Program selanjutnya menampilkan urutan simpul dalam lingkaran DHT agar pengguna dapat memvisualisasikan distribusi rentang tanggung jawab masing-masing simpul secara jelas. Setelah struktur topologi terbentuk, dilakukan simulasi penyimpanan tiga berkas uji (`tugas_jaringan.pdf`, `foto_makrab.jpg`, dan `source_code.py`) beserta isi konten teksnya ke dalam jaringan. Masing-masing pemanggilan `simpan_data()` akan memicu perhitungan ID unik berkas sekaligus menentukan simpul mana yang berhak menyimpan data tersebut. Untuk memvalidasi akurasi mekanisme perutean, program menutup skenario dengan tiga pemanggilan `cari_data()` menggunakan nama berkas yang tersedia maupun yang belum pernah disimpan. Dua pencarian pertama bertujuan menguji skenario sukses (*cache hit*), sedangkan pencarian berkas `"praktikum.py"` dirancang untuk menguji penanganan data tidak ditemukan (*cache miss*). Dengan pendekatan ini, skrip mampu memperlihatkan cara kerja DHT secara menyeluruh dan mudah diamati tanpa memerlukan banyak komputer fisik.</p>

**Hasil Eksekusi Simulasi Distributed Hash Table (`dht.py`)**

Keluaran terminal Git Bash saat menjalankan `python dht.py` yang menampilkan pembentukan cincin node, distribusi penyimpanan berkas, dan hasil perutean pencarian.

<img src="images/gambar2b_m12.png" width="700">

#### Pembahasan :

<p align="justify">Hasil eksekusi `python dht.py` membuktikan bahwa mekanisme pemetaan SHA-1 8-bit berhasil membagi beban penyimpanan secara deterministik ke tiga simpul jaringan. Dari proses inisialisasi, diperoleh ID masing-masing simpul yaitu `Node C` (92), `Node A` (129), dan `Node B` (217) yang kemudian tersusun membentuk cincin terurut `92 -> 129 -> 217`. Saat penyimpanan berlangsung, berkas `tugas_jaringan.pdf` (Key ID: 115) dan `foto_makrab.jpg` (Key ID: 124) diarahkan ke `Node A` karena 129 merupakan ID simpul terdekat yang lebih besar atau sama dengan kedua kunci tersebut. Sementara itu, berkas `source_code.py` (Key ID: 159) secara tepat ditempatkan pada `Node B` (Node ID: 217) mengikuti aturan suksesor searah jarum jam pada cincin DHT. Pada fase pencarian, permintaan untuk `tugas_jaringan.pdf` dan `source_code.py` langsung diarahkan ke simpul yang tepat dan berhasil mengembalikan konten aslinya tanpa memindai seluruh simpul. Sebaliknya, pencarian `praktikum.py` menghasilkan Key ID 68 yang dirutekan ke `Node C` (Node ID: 92) sebagai suksesor terdekatnya, namun berujung pada status `[GAGAL] Data tidak ditemukan di jaringan.`. Kegagalan terencana ini menegaskan keandalan logika validasi karena berkas tersebut memang tidak pernah disimpan pada `penyimpanan_lokal` milik `Node C`. Melalui keluaran ini, terbukti bahwa DHT mampu menyeimbangkan penyimpanan serta memangkas ruang pencarian data dalam arsitektur terdesentralisasi. Konsep pemetaan kunci ke simpul suksesor inilah yang menjadi landasan jaringan P2P modern seperti BitTorrent Mainline DHT dalam menemukan *peer* tanpa *tracker* tunggal.</p>

### Pembuatan Kode Pembaca Metadata BitTorrent (`read_torrent.py`)

**Deskripsi singkat :** Penulisan skrip Python `read_torrent.py` menggunakan pustaka `bcoding` dan `hashlib` untuk mendekode struktur metadata berkas `.torrent` serta menghitung *info hash*.

<img src="images/gambar3_m12.png" width="700">

#### Pembahasan :

<p align="justify">Skrip `read_torrent.py` dirancang untuk mengurai isi metadata berkas `.torrent` yang dikodekan dalam format *bencode* menggunakan pustaka `bcoding` dan `hashlib`. Tujuan utamanya adalah mengekstraksi parameter krusial yang dibutuhkan klien BitTorrent sebelum memulai proses pengunduhan *peer-to-peer*, seperti alamat *tracker*, nama berkas, ukuran total, dan jumlah potongan data. Pada fungsi `baca_metadata_torrent()`, berkas target dibuka dalam mode baca biner (`"rb"`) karena format *bencode* dapat memuat urutan byte mentah seperti daftar *hash* SHA-1 pada kunci `pieces`. Setelah aliran berkas berhasil didekode oleh `bcoding.bdecode(f)` menjadi struktur kamus Python, program mengambil URL *tracker* melalui `data_torrent.get('announce')`. Selanjutnya, kamus `info` diperiksa untuk mencetak nama berkas, ukuran total dalam byte, serta panjang tiap potongan (`piece length`). Untuk menghasilkan identitas unik torrent (`info_hash`), kamus `info` dikodekan ulang ke format bencode dengan `bcoding.bencode(info)` lalu dihitung nilai ringkasan SHA-1 menggunakan `hashlib.sha1()`. Nilai `info_hash` inilah yang digunakan oleh jaringan BitTorrent dan DHT untuk mengenali berkas yang sama secara global tanpa bergantung pada nama berkasnya. Sementara itu, jumlah total potongan berkas dihitung dari `len(pieces) // 20` karena setiap potongan diwakili oleh tepat 20 byte *digest* SHA-1 biner. Terakhir, blok penanganan kesalahan `FileNotFoundError` dan `Exception` memastikan skrip tetap memberikan informasi diagnostik yang jelas apabila jalur berkas keliru atau struktur data mengalami kerusakan.</p>

---

### Verifikasi Keberadaan Berkas `.torrent` di Direktori Praktikum

**Deskripsi singkat :** Pengecekan berkas metadata `.torrent` di dalam folder `/c/prak-disc-dec/12/03-torrent/` menggunakan perintah `ls -la` pada terminal Git Bash.

<img src="images/gambar3a_m12.png" width="700">

#### Pembahasan :

<p align="justify">Perintah `ls -la /c/prak-disc-dec/12/03-torrent/*.torrent` dijalankan sebagai tahap verifikasi awal (*pre-flight check*) sebelum mengeksekusi skrip pembaca metadata Python. Tujuan dari langkah ini adalah memastikan bahwa berkas masukan berekstensi `.torrent` benar-benar telah tersimpan di direktori kerja praktikum dan memiliki izin baca yang sesuai. Keluaran terminal mengonfirmasi keberadaan berkas `linuxmint-27-cinnamon-64bit.iso.torrent` dengan atribut izin `-rw-r--r--` dan ukuran fisik sebesar 16.115 byte. Ukuran berkas yang relatif kecil tersebut mencerminkan sifat berkas `.torrent` yang hanya memuat struktur metadata *bencode* serta *hash* potongan, bukan citra ISO sistem operasi berukuran gigabyte secara utuh. Selain memastikan lokasi berkas, verifikasi ini juga berfungsi untuk mencegah terjadinya `FileNotFoundError` akibat kesalahan penulisan nama berkas maupun ketidakcocokan direktori kerja saat skrip dijalankan. Informasi tanggal dan waktu modifikasi pada keluaran `ls -la` turut menjadi bukti bahwa berkas telah berhasil disalin ke sistem berkas lokal pada sesi praktikum yang sedang berlangsung. Dengan terkonfirmasinya keberadaan berkas `linuxmint-27-cinnamon-64bit.iso.torrent`, seluruh prasyarat input eksternal telah terpenuhi untuk melanjutkan ke tahap dekode metadata oleh `bcoding.bdecode()`. Langkah pengecekan berbasis perintah POSIX ini merupakan praktik baik dalam pengembangan dan *debugging* sistem karena memisahkan masalah ketersediaan berkas dari potensi galat pada logika kode program. Hasil verifikasi ini menjadi dasar yang valid untuk menyesuaikan parameter berkas masukan saat menjalankan skrip pada tahap pengujian CLI selanjutnya.</p>

# Kesimpulan

<p align="justify">Praktikum Modul 12 berhasil memperlihatkan bagaimana arsitektur terdesentralisasi bekerja secara bertahap melalui tiga komponen utama yang saling melengkapi, yaitu komunikasi langsung antar-peer, perutean penyimpanan berbasis Distributed Hash Table (DHT), dan analisis metadata BitTorrent. Pada implementasi simple_chat.py, pemisahan peran peladen dan klien menggunakan soket TCP serta daemon thread terbukti memungkinkan pertukaran pesan dua arah secara konkuren, sekaligus menegaskan bahwa kesiapan port tujuan menjadi syarat mutlak agar koneksi tidak ditolak oleh sistem operasi (WinError 10061). Pada simulasi dht.py, pemetaan identitas 8-bit berbasis SHA-1 dan pengurutan cincin node menunjukkan bahwa penempatan serta pencarian data berlangsung deterministik sesuai successor terdekat, namun tetap bergantung pada ketersediaan kunci di penyimpanan lokal simpul yang dituju. Sementara itu, pada read_torrent.py, dekode bencode, perhitungan info_hash SHA-1, serta pembacaan jumlah pieces memvalidasi integritas metadata berkas .torrent, dan penyesuaian ke argumen baris perintah (sys.argv) menjadi perbaikan penting agar skrip dapat memproses berkas seperti linuxmint-27-cinnamon-64bit.iso.torrent secara dinamis tanpa bergantung pada nama berkas statis.




































