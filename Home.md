# Pemrograman PHP

***

## Pada pekan ini kita akan mempelajari tentang Input Form dan Penanganan Input di PHP
## Berikut penjelasan singkatnya:
## Input Form
### Input dalam pemrograman Web dapat dilakukan melalui form dalam halaman HTML.
### Contohnya:
![Capture](https://user-images.githubusercontent.com/62328072/84588474-eb362680-ae51-11ea-80ce-12509b1bdaf1.JPG)
### Hasilnya:
### ![Capture](https://user-images.githubusercontent.com/62328072/84588009-1e76b680-ae4e-11ea-9f08-2212dcc4ae56.JPG)

### - Method Post : mengirimkan variabel ke server dalam bentuk environment variabel yang dikirim ke server (tidak muncul di url)
### - Method Get : mengirimkan variabel ke server dengan menggabungkannya dengan url

## Penanganan Input di PHP
### PHP dapat menangani variabel input melalui dua macam environment variabel yaitu $_GET dan $_POST.
### Contohnya:
### ![Capture](https://user-images.githubusercontent.com/62328072/84587977-e5d6dd00-ae4d-11ea-8bc4-b2c53c77596a.JPG)
### Hasilnya:
### ![Capture](https://user-images.githubusercontent.com/62328072/84588191-5cc0a580-ae4f-11ea-8aed-5b6a2e932224.JPG)
### pada file html sebelumnya saya input bagian form action dengan "http://localhost/mod4/hello.php" karena saat di klik tombol kirim maka data akan terinput ke dalam file php yang berlokasi di:
### ![Capture](https://user-images.githubusercontent.com/62328072/84588555-9646e000-ae52-11ea-87f3-fa5661ce6af8.JPG)
## kita lanjut ke Tugas latihan
### latihan 1
### ![Capture](https://user-images.githubusercontent.com/62328072/84588624-49173e00-ae53-11ea-82ee-79369e22e7cf.JPG)
### Hasilnya:
### ![Capture](https://user-images.githubusercontent.com/62328072/84588693-e1adbe00-ae53-11ea-8d11-5d44ab3a9151.JPG)
### kita bahas bagian - bagian dalam file html latihan 1:
### ![Capture1](https://user-images.githubusercontent.com/62328072/84589262-9695aa00-ae57-11ea-8751-5e68f2cae97a.JPG)
### ![Capture](https://user-images.githubusercontent.com/62328072/84588830-bbd4e900-ae54-11ea-860d-9e687f09a51f.JPG)
### pada gambar di atas  merupakan judul atau title pada sebuah halaman yaitu bagian 1
### ![Capture](https://user-images.githubusercontent.com/62328072/84589310-d2307400-ae57-11ea-95e0-a7d7bbb3af11.JPG)
### kemudian bagian FORM ACTION yang beralamatkan tujuan "http://localhost/lat1/outputlatihan1.php" dengan menggunakan method: POST yang mana akan digunakan untuk button kirim no 5 yang selanjutnya isian yang kita inputkan akan di arahkan ke file outputlatihan1.php melalui button kirim
### ![Capture](https://user-images.githubusercontent.com/62328072/84589572-c0e86700-ae59-11ea-8236-5156ad004343.JPG)
### code diatas akan menghasilkan sebuah input bertipe text yang hasilnya ditunjukan dengan bagian no 2 yaitu NIM dan Nama
### ![Capture](https://user-images.githubusercontent.com/62328072/84589713-b11d5280-ae5a-11ea-975c-577ebaf15aec.JPG)
### code diatas akan mengasilkan bagian no 3 yaitu bagian jenis kelamin dengan button pilihan bertipe RADIO pada kedua pilihan
### ![Capture](https://user-images.githubusercontent.com/62328072/84589819-84b60600-ae5b-11ea-89ad-f2339a759601.JPG)
### code diatas akan menghasilkan bagian no 4 yaitu program studi, fungsi SELECT akan memuat seluruh OPTION yang nanti akan ditampilkan dalam pilihan sejenis dropdown menu
### ![Capture](https://user-images.githubusercontent.com/62328072/84589914-5258d880-ae5c-11ea-9ec3-613066c135fa.JPG)
### code diatas menghasilkan bagian no 5 yaitu button input bertipe SUBMIT yang fungsinya mengirimkan data ke alamat file .php yang dituju yaitu "http://localhost/lat1/outputlatihan1.php"
### ditutup dengan /form,/body, dan /html
### ![Capture](https://user-images.githubusercontent.com/62328072/84590023-2e49c700-ae5d-11ea-99d3-251ba2232845.JPG)
### Hasilnya:
### ![Capture](https://user-images.githubusercontent.com/62328072/84590112-ef684100-ae5d-11ea-9c22-4643ad806e80.JPG)
### selanjunya bagian file php latihan 1 atau file outputlatihan1
### di input
### ![Capture](https://user-images.githubusercontent.com/62328072/84590067-897bb980-ae5d-11ea-9d58-4733f7557f64.JPG)
### outputnya
### ![Capture](https://user-images.githubusercontent.com/62328072/84590084-baf48500-ae5d-11ea-8f21-dfdac4bd5079.JPG)
### ![Capture](https://user-images.githubusercontent.com/62328072/84590201-b41a4200-ae5e-11ea-95c3-eb37d3e8d8a5.JPG)
### code diatas fungsinya membuat border(garis bingkai pada teks atau paragraf) berukuran 1 berposisi di tengah(center)
### ![Capture](https://user-images.githubusercontent.com/62328072/84590262-3a368880-ae5f-11ea-84fd-a573570b4eaf.JPG)
### code diatas berfungsi sebagai tempat untuk menampung input yang telah kita isi di html tadi
### ![Capture](https://user-images.githubusercontent.com/62328072/84590296-8aade600-ae5f-11ea-906f-18d95cbc93b0.JPG)
### code diatas berfungsi membuat sejenis button untuk kembali ke halaman html("latihan1.html")dengan nama BACK berposisi di tengah, yang aslinya hanya teks yang diberi alamat "latihan1.html" sehingga saat di klik akan kembali ke halaman html awal
### ditutup dengan /table, /body, /html
### latihan 2
### ![Capture](https://user-images.githubusercontent.com/62328072/84590461-196f3280-ae61-11ea-84b9-e103a808c931.JPG)
### Hasilnya:
### ![Capture](https://user-images.githubusercontent.com/62328072/84590478-3c014b80-ae61-11ea-8289-c7bef4326db9.JPG)
### tidak jauh berbeda dengan latihan 1 latihan 2 hanya menambahkan bagian Alamat(bertipe TEXTAREA) dan Bahasa Pemrograman Yang Dikuasai(bertipe CHECKBOX)
### ![Capture](https://user-images.githubusercontent.com/62328072/84590512-82ef4100-ae61-11ea-9fdf-6b40458d646e.JPG)
### ![Capture](https://user-images.githubusercontent.com/62328072/84590619-5a1b7b80-ae62-11ea-954e-ba6fc6720bcc.JPG)
### pada bagian php nya juga sama dengan latihan 1 hanya ditambahkan bahian ALAMAT dan BAHASA PEMROGRAMAN YANG DIKUASAI
### ![Capture](https://user-images.githubusercontent.com/62328072/84590740-52100b80-ae63-11ea-88e7-bff7f7968333.JPG)
### Hasilnya:
### ![Capture1](https://user-images.githubusercontent.com/62328072/84590742-563c2900-ae63-11ea-8eca-5d90ef1f82fd.JPG)
### Contoh input:
### ![Capture](https://user-images.githubusercontent.com/62328072/84590822-01e57900-ae64-11ea-9ad9-ed35c56394bf.JPG)
### Outputnya:
### ![Capture1](https://user-images.githubusercontent.com/62328072/84590825-04e06980-ae64-11ea-9019-d63c2d7519df.JPG)
### Sekian postingan kali ini semoga bermanfaat