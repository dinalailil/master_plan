# Master Plan App

## Deskripsi
Master Plan App adalah aplikasi sederhana berbasis Flutter yang digunakan untuk membuat daftar rencana (to-do list).  
Setiap rencana memiliki deskripsi tugas dan status penyelesaian berupa checkbox.  
Aplikasi ini dikembangkan sebagai latihan State Management dan Dynamic UI menggunakan konsep StatefulWidget di Flutter.

## Hasil Output Praktikum 1

Berikut tampilan hasil dari praktikum 1:

<p align="center">
  <img src="images/01.png" width="250">
  <img src="images/02.png" width="250">
</p>
soal!

1. Jelaskan maksud dari langkah 4 pada praktikum tersebut!Mengapa dilakukan demikian?
2. Mengapa perlu variabel plan di langkah 6 pada praktikum tersebut? Mengapa dibuat konstanta ?
3. Lakukan capture hasil dari Langkah 9 berupa GIF, kemudian jelaskan apa yang telah Anda buat!
4. Apa kegunaan method pada Langkah 11 dan 13 dalam lifecyle state ?

JAWABAN

1.Langkah 4 bertujuan untuk menyederhanakan proses impor model data dalam proyek Flutter. Dengan membuat file data_layer.dart yang mengekspor file plan.dart dan task.dart, kita dapat mengimpor semua model hanya melalui satu file saja. Cara ini membuat kode lebih rapi, efisien, dan mudah dikelola, terutama ketika jumlah model bertambah seiring berkembangnya aplikasi.

2.Variabel plan pada langkah 6 berfungsi untuk menyimpan data utama dari daftar rencana (tasks) yang sedang dibuat atau dikelola dalam aplikasi. Variabel ini berperan sebagai state yang akan terus berubah seiring pengguna menambahkan, menghapus, atau mengubah tugas. Variabel tersebut dibuat sebagai konstanta (const Plan()) untuk memberikan nilai awal yang konsisten dan menginisialisasi objek Plan saat pertama kali aplikasi dijalankan sebelum ada input dari pengguna. 

3.<p align="center"><img src="gif/output1.gif" alt="Demo Aplikasi" width="350">
</p>
4. Pada langkah 11, method initState() digunakan untuk melakukan inisialisasi awal pada stateful widget, yaitu ketika widget pertama kali dibuat. Hal ini membantu menjaga tampilan antarmuka tetap rapi dan responsif saat pengguna selesai mengetik.
Sementara itu, pada langkah 13, method dispose() berfungsi untuk membersihkan resource ketika widget sudah tidak digunakan lagi atau akan dihapus dari tampilan. 
Jadi, dapat disimpulkan bahwa initState() digunakan untuk menyiapkan komponen di awal, sedangkan dispose() digunakan untuk membersihkan resource saat lifecycle widget berakhir.

## Hasil Output Praktikum 2

Berikut tampilan hasil dari praktikum 2:

<p align="center">
  <img src="images/01.png" width="250">
</p>