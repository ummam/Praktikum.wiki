Nama 	: Mochammad Chairu Ummam
Kelas 	: D3RPLA 43-02 GAB1

1.	Library adalah tempat sekumpulan kode yang terkumpul dalam sebuah package yang dapat dipanggil ke dalam program lain untuk membuat program tersebut.
2. 1. Maintenance = melihat versi update terbaru dari library yang ingin dipakai.
   2. Know issues = melihat issu yang sudah dijalankan lebih banyak dari pada yang belum dijalankan
   3. Features = library bisa menjalankan sesuai dengan kebutuhan
   4. License = gratis dan bisa dipakai untuk komersial
   5. Search = cari dan bandingkan dengan library lainnya.  
3. 1. Retrofit issue yang selesai jauh lebih banyak
  https://github.com/dev-labs-bg/transitioner
  know issues ok
  2. Retrofit bisa melakukan banyak hal. Tertulis jelas di webnya.
  https://square.github.io/retrofit/
  Features OK
  3. Retrofit berlisensi Apache 2.0, artinya dapat dipakai untuk komersial.
  https://tldrlegal.com/license/apache-license-2.0-(apache-2.0)
  Licence OK
4. 1. Klik File > New > New Module.
   2. Di jendela Create New Module yang muncul, klik Android Library, lalu klik Next.
   3. Beri nama library Anda dan pilih versi SDK minimum untuk kode dalam library, lalu klik Finish.
   4.  kemudian Buka file build.gradle level modul.
   5. Hapus baris untuk applicationId. Hanya modul aplikasi Android yang dapat menentukan baris ini.
   6. Di bagian atas file, ubah kode implementation project(path: ':example-library') menjadi   apply plugin: 'com.android.library'
   7. Simpan file, lalu klik File > Sync Project with Gradle Files.
  
