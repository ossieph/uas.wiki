Membuat Aplikasi CRUD untuk mendata **Persediaan Barang di Koperasi** dengan menggunakan Angular dan Rest Api Ci4

A. Membuat Rest Api dengan CodeIgniter 4

   REST Api adalah standar arsitektur komunikasi berbasis web yang sering diterapkan dalam layanan berbasis web. REST server menyediakan 
   resource(sumberdaya/data) dan REST client mengakses dan menampilkan resource tersebut untuk penggunaan selanjutnya. Berikut langkah - langkah
   untuk membuat REST Api dengan menggunakan CodeIgniter 4:
   
   1. Menginstall terlebih dahulu CodeIgniter 4, https://codeigniter.com/en/download

   2. Selanjutnya mempersiapkan Database dan Environment. 
      
      Untuk konfigurasi Environmentnya, saat pertama kali download pada Environmennya yang aktif adalah Production. Oleh karena itu, mengubah 
      bagian Environmennya yang tadi nya Production menjadi **Development**. Dengan mengganti menjadi Development maka memudahkan saat memanajement 
      developmentnya.

      ![2](https://user-images.githubusercontent.com/62318886/88452632-888d6d00-ce8a-11ea-89cd-7242da774e9e.PNG)

      Untuk konfigurasi Database, mengapus tanda # nya, kemudian mengganti mengisikan bagian database dengan nama "login" dan pada bagian password 
      dikosongi, seperti gambar dibawah ini:

      ![1](https://user-images.githubusercontent.com/62318886/88452637-8f1be480-ce8a-11ea-9184-f22904a6a55e.PNG)

   3. Membuat UsersModel.php pada folder App\Models

      ![7](https://user-images.githubusercontent.com/62318886/88458179-66a9df80-ceb6-11ea-8536-318b4ec0ba7c.PNG)

   4. Membuat file baru didalam folder App\Controller dengan nama User.php. Pada bagian Controller ini terdapat fungsi Read, Create, Update, dan 
      Delete.
     
      ![3](https://user-images.githubusercontent.com/62318886/88458205-9c4ec880-ceb6-11ea-8a4f-0a7275ea53ec.PNG)

      ![4](https://user-images.githubusercontent.com/62318886/88458206-9d7ff580-ceb6-11ea-87aa-2bc058899bd7.PNG)

      ![5](https://user-images.githubusercontent.com/62318886/88458193-893bf880-ceb6-11ea-8c80-3a0f4c185874.PNG)
    
      ![6](https://user-images.githubusercontent.com/62318886/88458195-8b9e5280-ceb6-11ea-89b3-36f4b6a488a2.PNG)


     Hasil Testing menggunakan Postman

     ![Capture1](https://user-images.githubusercontent.com/62318886/88674622-3a8b9a00-d114-11ea-8e2d-21aaa5d92557.PNG)

     ![Capture2](https://user-images.githubusercontent.com/62318886/88674477-0f08af80-d114-11ea-9235-48ee5a0630b2.PNG)

     ![Capture3](https://user-images.githubusercontent.com/62318886/88674578-2fd10500-d114-11ea-8d95-952551a110ae.PNG)

      ![Capture4](https://user-images.githubusercontent.com/62318886/88674608-35c6e600-d114-11ea-90a0-6601a6c1c35d.PNG)
B. Membuat Tampilan Aplikasi

   1. Melakukan Instalasi Angular terlebih dahulu.

   2. Membuat projek angular dengan menggunakan perintah "ng new persediaan-barang".

   3. Memasang template, pada projek dengan menggunakan material desain sebagai framework UI. Untuk mengintegrasikan MD dalam projek angular dengan menggunkan perintah "ng add @angular/material.

  5. Membuat tampilan untuk login.

     ![b1](https://user-images.githubusercontent.com/62318886/88558079-48c6b100-d055-11ea-965a-00d2d6956c31.PNG)

  4. Memasukkan modul komponen material ke dalam modul app.component.ts

     ![3](https://user-images.githubusercontent.com/62318886/88458345-9d342a00-ceb7-11ea-8cdb-5ea51d601e61.PNG)

     ![4](https://user-images.githubusercontent.com/62318886/88458335-8988c380-ceb7-11ea-99f5-04b3b7e51ee0.PNG)

     ![5](https://user-images.githubusercontent.com/62318886/88458337-8ab9f080-ceb7-11ea-8a7a-398c9759c10e.PNG)

  5. Kemudian membuat tampilan pada file app.component.html

     ![2](https://user-images.githubusercontent.com/62318886/88458274-197a3d80-ceb7-11ea-837d-0c5ff33eb919.PNG)

  6. Memasukan code dibawah ini kedalam file app.module.ts

     ![6](https://user-images.githubusercontent.com/62318886/88458452-585cc300-ceb8-11ea-9c54-50ba0afd8cd8.PNG)

     ![7](https://user-images.githubusercontent.com/62318886/88458454-5a268680-ceb8-11ea-8321-ff200071c262.PNG)    

  7. Kemudian membuat komponen detail alamat dengan menggunakan perintah "ng g c detail-barang".

  8. Saat komponen detail-barang dibuat maka pada sistem angular otomatis akan muncul code import dari tambah-barang dan pada declaration akan 
     muncul DetailBarangComponent.

  9. Membuat tampilan dari detail-barang, menambahkan code seperti gambar dibawah ini pada file detail-barang.html.

     ![8](https://user-images.githubusercontent.com/62318886/88471630-a532af00-cf35-11ea-9ce6-a51e784f56c9.PNG)

  10. Menambahkan kode dibawah ini didalam file detail-barang.component.ts. Dan menambahkan fungsi detailBarang() didalama app.component.ts

      ![9](https://user-images.githubusercontent.com/62318886/88471684-3570f400-cf36-11ea-9195-3e85e9d89fd7.PNG)

  11. Selanjutnya, membuat tampilan dari dialog-konfirmasi.html seperti gambar dibawah ini.

      ![10](https://user-images.githubusercontent.com/62318886/88471624-9ea43780-cf35-11ea-8e4e-f581e3c83c03.PNG)

  12. Manambahkan kode dibawah ini pada file dialog.konfirmasi.html. Dan menambahkan fungsi dari dialogKonfirmasi() pada app.component.ts.

      ![11](https://user-images.githubusercontent.com/62318886/88471627-a1069180-cf35-11ea-9d5a-2ada839fd0d8.PNG)

  13. Setelah itu, membuat tampilan daru tambah barang, seperti gambar dibawah ini pada file tambah-barang.html.
 
      ![12](https://user-images.githubusercontent.com/62318886/88471628-a237be80-cf35-11ea-8968-0e880293ae92.PNG)

  14. Menambahkan kode dibawah ini di dalam tambah-barang.component.ts.Dan menambahkan fungsi dari tambahBarang() di file app.component.ts
 
      ![13](https://user-images.githubusercontent.com/62318886/88471629-a368eb80-cf35-11ea-86cd-a833aa30b93d.PNG)

      ![14](https://user-images.githubusercontent.com/62318886/88471636-aebc1700-cf35-11ea-8483-44dc986b10ee.PNG)

   15. Membuat api.service.ts dengan menjalankan perintah "ng g service.ts melalui terminal. Dari menjalankan perintah tersebut menghasilkan dua file yaitu api.service.ts dan api.service.spec.ts.

   16. Menambahkan kode berikut ini kedalam file api.service.ts
  
       ![15](https://user-images.githubusercontent.com/62318886/88472499-b8497d00-cf3d-11ea-989b-ad5822703b29.PNG)

   17. Untuk konfigurasi databasenya sudah dijalankan di atas.

   18. Dan berikut merupakan hasilnya.
 
       ![b2](https://user-images.githubusercontent.com/62318886/88558065-4401fd00-d055-11ea-89db-edb0b1c63e2b.PNG)
 
       ![16](https://user-images.githubusercontent.com/62318886/88472500-ba134080-cf3d-11ea-985c-6c7223febcae.PNG)

       ![17](https://user-images.githubusercontent.com/62318886/88472502-bbdd0400-cf3d-11ea-8ded-de51ee6c4c6d.PNG)

       ![18](https://user-images.githubusercontent.com/62318886/88472503-be3f5e00-cf3d-11ea-836a-495e81b7c204.PNG)

       ![19](https://user-images.githubusercontent.com/62318886/88472504-c0092180-cf3d-11ea-953d-7463fdff2e5e.PNG)

       ![20](https://user-images.githubusercontent.com/62318886/88472505-c26b7b80-cf3d-11ea-9edc-9cb8291d5361.PNG)

       ![21](https://user-images.githubusercontent.com/62318886/88472506-c39ca880-cf3d-11ea-919d-63c8f7a7ccc2.PNG)
 
        ![22](https://user-images.githubusercontent.com/62318886/88472507-c5666c00-cf3d-11ea-9856-05d9f3ca7104.PNG)


Permasalahan yang terdapat dalam pengerjaan projek:
   
   1. Dalam pembuatan rest api dengan codeigniter 4 pada bagian controllernya belum begitu paham.
 
   2. Saat menghubungkan Login ke projek, terdapat eror yang belum bisa saya selesaikan. Saya sudah samakan script saya dengan yang diberikan Bapak 
      Farid namun tetap eror.
   
   3. Saat membuat validasi di Angular.

   4. Projek yang ini masih menggunakan rest api ci3, karena untuk menghubungkan projek ini dengan rest api ci4 belum bisa, terdapat eror.

   5. Folder rest-api4 tidak bisa di upload, ada eror seperti gambar dibawah ini 
      
      ![Capture](https://user-images.githubusercontent.com/62318886/88674197-b9cc9e00-d113-11ea-8a43-1b10d48edb0a.PNG)
 