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

1. Langkah 4 bertujuan untuk menyederhanakan proses impor model data dalam proyek Flutter. Dengan membuat file data_layer.dart yang mengekspor file plan.dart dan task.dart, kita dapat mengimpor semua model hanya melalui satu file saja. Cara ini membuat kode lebih rapi, efisien, dan mudah dikelola, terutama ketika jumlah model bertambah seiring berkembangnya aplikasi.

2. Variabel plan pada langkah 6 berfungsi untuk menyimpan data utama dari daftar rencana (tasks) yang sedang dibuat atau dikelola dalam aplikasi. Variabel ini berperan sebagai state yang akan terus berubah seiring pengguna menambahkan, menghapus, atau mengubah tugas. Variabel tersebut dibuat sebagai konstanta (const Plan()) untuk memberikan nilai awal yang konsisten dan menginisialisasi objek Plan saat pertama kali aplikasi dijalankan sebelum ada input dari pengguna. 

3. ini adalah hasil dari langkah 9(output) 
<p align="center"><img src="gif/output1.gif" alt="Demo Aplikasi" width="350">
</p>

4. Pada langkah 11, method initState() digunakan untuk melakukan inisialisasi awal pada stateful widget, yaitu ketika widget pertama kali dibuat. Hal ini membantu menjaga tampilan antarmuka tetap rapi dan responsif saat pengguna selesai mengetik.
Sementara itu, pada langkah 13, method dispose() berfungsi untuk membersihkan resource ketika widget sudah tidak digunakan lagi atau akan dihapus dari tampilan. 
Jadi, dapat disimpulkan bahwa initState() digunakan untuk menyiapkan komponen di awal, sedangkan dispose() digunakan untuk membersihkan resource saat lifecycle widget berakhir.

## Hasil Output Praktikum 2
Soal!
1. Jelaskan mana yang dimaksud InheritedWidget pada langkah 1 tersebut! Mengapa yang digunakan InheritedNotifier?
2. Jelaskan maksud dari method di langkah 3 pada praktikum tersebut! Mengapa dilakukan demikian?
3. Lakukan capture hasil dari Langkah 9 berupa GIF, kemudian jelaskan apa yang telah Anda buat!

JAWABAN

1. kita menggunakan InheritedNotifier karena kita ingin aplikasi secara otomatis memperbarui tampilan ketika ada perubahan data dalam Plan (melalui ValueNotifier), tanpa harus memanggil setState() secara manual di setiap widget.
2. Getter pertama, completedCount, berfungsi untuk menghitung jumlah task yang sudah selesai dengan cara memfilter daftar tasks menggunakan kondisi task.complete == true, kemudian mengambil jumlahnya menggunakan .length.
Getter kedua, completenessMessage, digunakan untuk membuat pesan ringkasan tentang kemajuan tugas. Pesan ini akan menampilkan teks seperti "3 out of 5 tasks", yang artinya 3 dari total 5 tugas sudah berhasil diselesaikan.
3. ini adalah gif langkah 9(output)
<p align="center"><img src="gif/output2.gif" alt="Demo Aplikasi" width="350">
</p>
Kesimpulan dari Praktikum 2 – State Management dengan InheritedNotifier adalah bahwa penggunaan InheritedNotifier dapat mempermudah proses berbagi dan memperbarui data antar widget tanpa perlu mengoper variabel secara manual melalui konstruktor. Dengan pendekatan ini, data seperti daftar rencana (Plan) dapat diakses dan diperbarui oleh banyak widget secara reaktif, yang berarti setiap kali data berubah, tampilan (UI) akan otomatis menyesuaikan diri.

Selain itu, praktikum ini juga memberikan pemahaman tentang cara mengelola state secara efisien menggunakan konsep ValueNotifier, ValueListenableBuilder, dan getter dinamis seperti completedCount dan completenessMessage untuk menampilkan progres tugas secara real time. Dengan begitu, aplikasi menjadi lebih responsif dan mudah dipelihara.

## Hasil Output Praktikum 3
Soal!
1. Berdasarkan Praktikum 3 yang telah Anda lakukan, jelaskan maksud dari gambar diagram berikut ini!
<img src="images/03.png" width="250">
2. Lakukan capture hasil dari Langkah 14 berupa GIF, kemudian jelaskan apa yang telah Anda buat!

JAWABAN

1. Diagram tersebut menjelaskan alur navigasi dan hierarki widget dalam aplikasi Master Plan pada Praktikum 3 Flutter.
Bagian kiri menunjukkan tampilan awal aplikasi, yaitu halaman PlanCreatorScreen yang berfungsi untuk menampilkan daftar semua plan (rencana). Struktur widget-nya dimulai dari MaterialApp,PlanProvider (penyedia data global),PlanCreatorScreen, lalu di dalamnya terdapat Column yang berisi TextField (untuk menambah plan baru) dan Expanded,ListView (untuk menampilkan daftar plan).
Sedangkan bagian kanan menunjukkan halaman PlanScreen yang ditampilkan setelah pengguna memilih salah satu plan. Perpindahan dari kiri ke kanan terjadi menggunakan Navigator.push(), yaitu mekanisme navigasi Flutter untuk membuka halaman baru.
Di halaman PlanScreen, struktur widget dimulai dari MaterialApp,PlanScreen,Scaffold,Column, yang di dalamnya terdapat Expanded (berisi ListView untuk menampilkan daftar tugas) dan SafeArea (berisi Text untuk menampilkan progress atau status penyelesaian tugas).
Jadi, diagram ini menjelaskan perpindahan antar layar (navigasi) dari tampilan daftar plan ke tampilan detail plan, serta memperlihatkan peran masing-masing widget dalam membangun antarmuka aplikasi Flutter.

2. Praktikum 3 membahas tentang penerapan state management tingkat lanjut di Flutter menggunakan InheritedNotifier dan ValueNotifier.
Tujuannya adalah agar data (seperti daftar rencana dan tugas) bisa dibagikan dan diperbarui antar widget tanpa harus mengoper variabel secara manual melalui konstruktor. 

<p align="center"><img src="gif/output3.gif" alt="Demo Aplikasi" width="350">
</p>