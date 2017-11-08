# Konsep dan Metode Pengembangan
## Konsep
Nama Organisasi Perangkat Daerah ini dikembangkan secara komprehensif agar dapat memenuhi kebutuhan semua sistem informasi / aplikasi yang dibangun / dikembangkan.

### MVC
**MVC** merupakan singakatan dari _**model view controller**_, adapun Pengertian **MVC** adalah sebuah bentuk pemrograman yang memisahkan berdasarkan logika penanganan tampilan, logika pengontrolan dan logika model. 
**MVC** bertujuan supaya pada pengembangan perangkat lunak yang besar mudah untuk dilakukan _maintenance_ (perbaikan/penambahan atau pengurangan code).
1. **Model**,
adalah bagian kode program yang menangani query atau database. Jadi isi dari model merupakan bagian (fungsi-fungsi) yang berhubungan langsung dengan database untuk memanipulasi data seperti memasukkan data, pembaruan data, hapus data, dan lain-lain, namun tidak dapat berhubungan langsung dengan bagian view.

2. **View**, 
adalah bagian kode prgram yang mengatur tampilan website. Pada aplikasi web bagian view biasanya berupa file template HTML, yang diatur oleh controller. Bagian ini tidak memiliki akses langsung terhadap bagian model namu berhubungan langsung dengan controller. View berfungsi untuk menerima dan merepresentasikan data kepada pengguna. Jadi bisa di katakan bahwa viiew merupakan halaman web.

3. **Controller** ,
merupakan bagian yang menjembatani model dan view. Controller berisi perintah-perintah yang berfungsi untuk memproses suatu data dan mengirimkannya ke halaman web. Controller berfungsi untuk menerima request dan data dari user kemudian menentukan apa yang akan diproses oleh aplikasi.

### Satu Data
Sejalan dengan rencana penyelenggaraan satu data, maka konsep yang digunakan dalam pengembangan paket ini adalah bahwa:
1. Kode unit kerja dan Nama unit kerja diproduksi oleh lembaga yang berwenang untuk keperluan tersebut dalam hal ini Biro XXX yang diimplementasikan pada Sistem Informasi YYY;
2. Biro XXX melalui Sistem Informasi YYY menyimpan kode unit kerja dan nama unit kerja pada _repository_ satu data ( akan dibuat [Dataset Nama OPD](http://dataset.bantenprov.go.id) disini );

3. Lembaga - lembaga lain hanya mencantumkan kode unit kerja pada tabel tabel dalam sistem informasi / aplikasi yang digunakan;
3. Nama unit kerja yang ditampilkan pada sistem informasi / aplikasi selain daripada Sistem Informasi YYY diambil dari repository satu data pada [Dataset Nama OPD](http://dataset.bantenprov.go.id) dengan menggunakan relasi kode unit kerja yang sesuai. 

## Metode Pengembangan
Dikarenakan aplikasi yang dikembangan menggunakan framework laravel, maka pengembangannya juga mengikuti standar penulisan kode pada framework laravel. Pengembangan pada framework selain laravel misalnya pada aplikasi untuk perangkat bergerak diharuskan mengikuti metode pengembangan yang telah dirintis pada tulisan ini.

1. Model
Model yang digunakan untuk mengolah data **Organisasi Perangkat Daerah** ini dinamakan **Opd**.disimpan dalam tabel yang diberi nama opd.
field - field yang digunakan dalam adalah sebagai kerikut:

  ![Model OPD](https://developer-banten.net/file/github/laravel-opd/opd-nama-table.png)

  * id : nomor id OPD 
  * timestamps : waktu yang menunjukan 
  * softDeletes : flag penghapusan record
  * name : nama unit kerja
  * kunkerja; adalah kode unit kerja yang digunakan pada Sistem Informasi Kepegawaian (**SIMPEG**)
  * as_unkerja; adalah kode unit kerja yang digunakan pasa Sistem Informasi Penganggaran dan Pelaporan (**SIMRAL**)

Terdapat perbedaan antara kode unit kerja yang digunakan pada **SIMPEG** dan **SIMRAL**, untuk keperluan integrasi, maka kedua field tersebut dicantumkan pada satu table sebagai alat pemetaan, sampai pada waktu dimana integrasi sudah selesai dilakukan

2. View
3. Controller

## Tree
Data Unit Kerja ini akan memiliki tree dalam satu model, relasinya berdasarkan ***parent_id*** dimana suatu ***leaf*** berada. 