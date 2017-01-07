Sebelum melakukan instalasi pastikan NodeJS, dan MongoDB server sudah terinstall dengan baik dan berjalan dengan baik. Jika sudah maka lakukan langkah instalasi berikut : 

* Clone `git clone https://github.com/nipeharefa/inventory-happiness`atau download repository ini
* `cd inventory-happiness`
* Jalankan perintah `npm install` atau `yarn` untuk menginstall depedencies yang digunakan di aplikasi ini. Proses akan memakan waktu 5-10 menit tergantung kecepatan internet.
* Sesuaikan konfigurasi database pada file `config/database.js`, sesuaikan ip yang digunakan **MongoDB Server** 
* Jalankan perintah `gulp` untuk mengcompile asset yang dibutuhkan oleh aplikasi ini.
* Jalankan Server inventory dengan menjalankan perintah `npm run dev`
* Akses di browser dengan alamat [localhost:3000](http://localhost:3000)