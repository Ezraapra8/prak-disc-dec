# Praktik 9 - Arsitektur Microservices untuk Sistem Terdistribusi: GraphQL dan gRPC

Judul Modul : Arsitektur Microservices untuk Sistem Terdistribusi: GraphQL dan gRPC<br>
Mata Kuliah : **Praktikum Sistem Terdistribusi dan Terdesentralisasi**


| Field | Keterangan |
| :--- | :--- |
| **Nama** | Ezra Adyatma Pranantio |
| **NIM** | 255410002 |

---

## 📌 Tujuan Praktikum

1. Memahami peran arsitektur microservices pada sistem terdistribusi dalam memisahkan lapisan client (frontend) dan server (backend) menjadi komponen layanan yang terdistribusi dan saling berkomunikasi melalui jaringan.

2. Menganalisis dan mengimplementasikan GraphQL sebagai mekanisme komunikasi client-server berbasis kueri terstruktur pada satu endpoint untuk pengambilan data yang terarah sesuai kebutuhan client.

3. Menganalisis dan mengimplementasikan gRPC sebagai mekanisme komunikasi client-server antar-node berbasis Remote Procedure Call dan Protocol Buffers untuk pertukaran data biner yang ketat tipe serta penanganan status respons layanan.

4. Membandingkan karakteristik komunikasi client-server antara GraphQL dan gRPC dalam konteks sistem terdistribusi agar dapat memilih mekanisme komunikasi yang sesuai dengan kebutuhan interaksi layanan.


## 📖 Dasar Teori

<p align ="justify">Arsitektur Microservices merupakan pendekatan pengembangan perangkat lunak yang membagi aplikasi menjadi beberapa layanan kecil yang saling berkomunikasi. Dalam sistem terdistribusi, komunikasi antar layanan dapat menggunakan teknologi seperti GraphQL dan gRPC.

<p align ="justify">GraphQL merupakan bahasa query yang digunakan untuk mengambil data dari server sesuai dengan kebutuhan client. GraphQL memungkinkan client menentukan data yang ingin diperoleh melalui query. Komunikasi ini melibatkan GraphQL Server yang memproses permintaan dan GraphQL Client yang mengakses data dari server.

<p align ="justify">gRPC merupakan teknologi komunikasi antar komputer atau layanan menggunakan mekanisme Remote Procedure Calls. gRPC memanfaatkan Protocol Buffers untuk mendefinisikan struktur dan melakukan serialisasi data agar dapat dikirimkan antara client dan server. Komunikasi ini berlangsung melalui proses pengiriman request dan penerimaan response.

<p align ="justify">GraphQL dan gRPC memiliki cara kerja yang berbeda, tetapi keduanya digunakan untuk mendukung pertukaran data antara client dan server. GraphQL menggunakan query untuk mengambil data sesuai kebutuhan, sedangkan gRPC menggunakan pemanggilan prosedur jarak jauh untuk menjalankan layanan yang tersedia pada server.


<br>

# 📝Pembahasan Praktikum

## 0. Persyaratan

```
src/
├── graphql/
│   ├── client/
│   │   ├── .python-version
│   │   ├── graphql-client.py
│   │   └── requirements.txt
│   └── server/
│       ├── .python-version
│       ├── departemen-sdm.db
│       ├── graphql-server.py
│       └── requirements.txt
└── grpc/
    ├── client/
    │   ├── .python-version
    │   ├── client.py
    │   ├── requirements.txt
    │   ├── service.proto
    │   ├── service_pb2.py
    │   └── service_pb2_grpc.py
    └── server/
        ├── .python-version
        ├── departemen-sdm.db
        ├── requirements.txt
        ├── server.py
        ├── service.proto
        ├── service_pb2.py
        └── service_pb2_grpc.py
```

#### Pembahasan : 
<p align ="justify">Struktur direktori tersebut menunjukkan pembagian proyek menjadi dua implementasi komunikasi layanan, yaitu GraphQL dan gRPC. Masing-masing memiliki direktori client dan server yang berfungsi untuk memisahkan bagian pengguna layanan dengan bagian penyedia layanan. Pada direktori graphql, bagian client berisi file graphql-client.py untuk menjalankan komunikasi dengan server menggunakan GraphQL. Sementara itu, bagian server memiliki file graphql-server.py dan database departemen-sdm.db untuk mengelola layanan serta penyimpanan data.

<p align ="justify">Pada direktori grpc, bagian client berisi file client.py, service.proto, serta file hasil generate seperti service_pb2.py dan service_pb2_grpc.py untuk mendukung komunikasi menggunakan gRPC. Bagian server memiliki file server.py beserta file pendukung dan database yang digunakan dalam layanan. File requirements.txt berisi daftar dependensi Python yang dibutuhkan, sedangkan .python-version digunakan untuk menentukan versi Python pada masing-masing lingkungan.Secara keseluruhan, struktur direktori ini dibuat agar implementasi GraphQL dan gRPC dapat dikelola secara terpisah, sehingga memudahkan proses pengembangan, pengujian, dan perbandingan kedua metode komunikasi layanan.

## 1. Pembentukan Lingkungan Virtual (.venv) dan Instalasi Dependensi

<img src="images/gambar 1_m 9.png" width="680">

<br>
<img src="images/gambar12_m 9.png" width="680">

<br>
<img src="images/gambar 13_m 9.png" width="680">

<br>
<img src="images/gambar14_m 9.png" width="680">

<br>
<img src="images/gambar 15_m 9.png" width="680">

#### Pembahasan :
<p align ="justify">Proses ini membentuk lingkungan virtual terisolasi (.venv) dan memasang paket yang tercantum pada requirements.txt di dalam keempat subdirektori bagian praktik. Perintah uv venv membaca berkas .python-version pada direktori aktif dan menyusun struktur folder .venv/Scripts/ beserta salinan interpreter python.exe yang disesuaikan dengan sistem operasi Windows. Ketika source .venv/Scripts/activate dijalankan di Git Bash, skrip aktivasi mengubah variabel lingkungan PATH dan VIRTUAL_ENV pada memori sesi terminal saat ini sehingga utilitas Python dan uv pip mengarah ke lingkungan virtual direktori tersebut. Perintah uv pip install -r requirements.txt memproses daftar pustaka dari berkas masukan, mengunduh roda biner yang sesuai, dan mengekstraknya ke .venv/Lib/site-packages, sedangkan deactivate mengembalikan variabel lingkungan shell ke kondisi awal sebelum berpindah ke direktori berikutnya. Pemisahan empat lingkungan virtual ini merupakan prasyarat penting agar pustaka peladen seperti strawberry-graphql dan sqlmodel tidak tercampur dengan pustaka klien seperti gql dan aiohttp maupun pustaka grpcio saat layanan dijalankan.

## 2. Menjalankan GraphQL Server, Menguji Kueri di GraphiQL Explorer, dan Mengeksekusi GraphQL Client

<img src="images/gambar2_m9.png" width="680">

<br>
<img src="images/gambar21_m9.png" width="680">

<br>
<img src="images/gambar22_m9.png" width="680">

<br>
<img src="images/gambar23_m9.png" width="680">


#### Pembahasan :
<p align ="justify">Pada sesi terminal pertama di /c/prak-disc-dec/09/src/graphql/server, pengaktifan .venv (source .venv/Scripts/activate) memunculkan prefiks (server) yang mengarahkan lingkungan ke dependensi server terisolasi. Perintah strawberry dev graphql-server kemudian memuat model Sdm dan resolver get_sdms dari graphql-server.py, menghubungkan SQLModel ke basis data SQLite departemen-sdm.db, serta membuka soket server pada (http://0.0.0.0:8000/graphql) agar siap menerima permintaan jaringan.

<p align ="justify">Pengujian interaktif dilakukan melalui peramban di http://localhost:8000/graphql pada antarmuka GraphiQL Explorer. Ketika kueri { sdms { id npp nama } } dijalankan, peramban mengirim permintaan HTTP POST ke server, resolver mengambil data dari departemen-sdm.db, dan panel kanan menampilkan respons JSON berisi data karyawan id 1 sampai 3.

<p align ="justify">Pada sesi terminal kedua di /c/prak-disc-dec/09/src/graphql/client, setelah .venv aktif dengan prefiks (client), perintah python graphql-client.py menjalankan fungsi asinkron main() menggunakan AIOHTTPTransport menuju http://localhost:8000/graphql. Klien mengirimkan kueri getSdms dan mencetak hasil deserialisasi data karyawan ke terminal, yang sesuai dengan hasil pada GraphiQL Explorer sehingga membuktikan layanan GraphQL berfungsi dengan baik.

## 3.Perbaikan Kode gRPC Server, Kompilasi service.proto, dan Pengujian gRPC Client

<img src="images/gambar 5_m 9.png" width="680">

<p align ="justify">Pada bagian praktik untuk layanan gRPC, proses diawali dengan memperbaiki referensi user_pb2.SdmResponse() menjadi service_pb2.SdmResponse() pada src/grpc/server/server.py menggunakan sed -i agar penanganan kondisi data kosong (id=10000) merujuk pada modul stub service_pb2 yang diimpor dan tidak memicu pengecualian NameError. Setelah perbaikan berkas sumber tersimpan, perintah python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. service.proto dijalankan pada direktori src/grpc/server dan src/grpc/client untuk memproses kontrak service.proto (SdmRequest, SdmResponse, dan SdmService) serta membangkitkan ulang berkas service_pb2.py dan service_pb2_grpc.py sesuai lingkungan Windows. Kompilasi ulang stub ini menjadi prasyarat sebelum menjalankan proses karena menjamin kesamaan definisi serialisasi biner Protocol Buffers antara peladen dan klien. Selanjutnya, pada sesi Git Bash pertama, python server.py menginisialisasi ThreadPoolExecutor(max_workers=10) dan mendengarkan panggilan RPC pada port [::]:50051 menggunakan basis data departemen-sdm.db, sedangkan pada sesi Git Bash kedua, python client.py mengirimkan permintaan id=1 yang mencetak nama karyawan serta id=10000 yang mengembalikan StatusCode.NOT_FOUND - User not found.

