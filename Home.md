#  INTRODUCTION TO ALGORITHMS

##  A.Simple Search dan Binary Search

1.Pengertian Algoritma
* Algoritma adalah sekumpulan instruksi untuk menyelesaikan tugas tertentu, algoritma dapat menyelesaikan beberapa masalah dan tersedia dalam berbagai bahasa
	
2.Simple Search
* Mencari sesuatu “ searching problem “, dapat menggunakan algoritma simple search.Simple search sendiri adalah algoritma dengan inputan list atau elemen yang terurut.
* Ketika sesuatu yang kita cari berada dalam list yang terurut maka simple search akan mengembalikan posisi dari elemen dalam list yang kita cari, jika tidak simple search akan mengembalikan nilai  kosong
* Contoh kasus : 
* Tersedia angka antara 1 sampai 100, kita harus mencoba menebak angka dengan tebakan sesedikit mungkin.Untuk tiap tebakan, akan diberikan output apakah tebakan terlalu tinggi atau rendah atau sudah benar.
* Jika menggunakan simple search  : Kita bisa menebak dapat menebak angka tetapi di tiap tebakan hanya mengeliminasi 1 angka ( memakan waktu )

3.Binary Search ( A Better Way )
* Jika menggunakan binary search akan memulai dari tengah dan mengeliminasi setengah list ( lebih efisien ).sehingga di tebakan berikutnya kemungkinan salah berkurang dan mengurangi jumlah tebakan.
* Binary search akan menebak elemen list dari tengah dan mengeliminasi setengah dari list.
* Performa binary search memungkinkan kita mempersempit tebakan.
* Contoh kasus : 
> Mencari kata dari sebuah kamus dengan 240.000 kata, berapa banyak tebakan yang diperlukan jika menggunakan simple search dan binary search.Simple search akan melakukan 240.000 tebakan jika kata yang dicai ada di akhir kamus.Sedangkan jika binary search akan mengeliminasi setengah kata dari kamus di tahap awal juga di tiap tebakan dan dalam kondisi terburuk hanya membutuhkan 8x tebakan untuk menemukan kata tersebut dari 240.000 kata.
* Secara umum jika menggunakan binary search akan untuk mencari n membutuhkan log2n tahapan dalam kemungkinan terburuk, sedangkan jika menggunakan simple search membutuhkan n tahapan untuk menemukan tebakan yang dicari.

4.Memahami Logaritma
* Logaritma adalah kebalikan dari perpangkatan atau eksponensial.
* Ketika memahami Big O Notation maka akan menemukan log dimana log akan selalu mengacu pada log basis 2.
* Ketika mencari elemen menggunakan simple search, maka kondisi terburuk kita akan mengecek tiap elemen.Sedangkan pada binary search dalam kondisi terburuk dan ketika jumlah elemen dalam list besar kita hanya akan mencari log n element.
* Binary search hanya akan bekerja jika list kita sudah terurut.
* Contoh kasus dengan konsep index : 
> Pada sebuah kasus dimana posisi pertama memiliki index 0, posisi kedua memiliki index 1 lalu posisi ketiga memiliki index 2,dst.Terdapat sebuah fungsi dengan binary search, fungsi akan menerima 2 parameter.Parameter pertama akan menerima sortir array atau list, parameter kedua berisi item yang dicari.Bila item ditemukan dalam list, fungsi akan mengembalikan item ke dalam posisi yang sesuai pada list.Pada tiap tahapan pencarian, posisi array akan dipantau.Posisi awal disebut dengan **index low** dan posisi akhir adalah **index high**.Low index berarti 0, sedangkan mencari high index dapat menggunakan _high = len(list) - 1_ dimana len  akan mengembalikan ukuran list sehingga melalui ukuran list kita dapat mengetahui index high.Dalam tiap tebakan atau iterasi binary search kita perlu tahu nilai tengah atau  **mid index**.Cara menemukan mid index yaitu `( low index + high index ) / 2`.Setelah menemukan index mid makan elemen yang akan kita periksa adalah list index ke - mid dan kita simpan dalam variabel `guess`.Nilai mid akan akan otomatis dibulatkan ke bawah oleh python jika hasil low + high bukan bilangan bulat.Jika guess terlalu low maka perlu mengupdate  dan menyesuaikan nilai low yaitu `if guess < item : low = mid + 1` dan sebaliknya jika guess terlalu high perlu mengupdate high.

## B.Big O Notation
1.Running Time
* Kita dihadapkan pada kebutuhan memilih algoritma yang paling efisien dimana kita akan berusaha untuk terus mengoptimasi waktu dan ukuran.
* Dengan menerapkan binary search akan menambahkan efisiensi waktu dibandingkan simple search.
* Dalam contoh kasus sebelumnya jumlah pengecekan atau tebakan maximum dari suatu algoritma itulah yang disebut dengan linear time.
* Dengan menggunakan binary search hanya membutuhkan sedikit pengecekan dalam tiap kasus, binary search akan menerapkan logaritma time atau log time.
* Jika dibandingkan antara simple search dan binary search maka, apabila ada 100 elemen simple search butuh 100x tebakan dan binary search butuh 7x tebakan.Lalu bila ada 4.000.000.000 elemen simple search butuh 4.000.000.000 tebakan dan binary search hanya butuh 32 tebakan.Sehingga simple search menerapkan linear time atau O(n) dan binary search menggunakan logaritma time atau O(Log n).

2.Big O Notation
* Big O Notation adalah notasi khusus yang memberi tahu kita seberapa cepat sebuah algoritma.
* Big O Notation diperhatikan karena dalam kehidupan sehari - hari kita menggunakan algoritma hasil develop orang lain, sehingga penting memperhatikan dan membandingkan kecepatan antar algoritma tersebut.
* Contoh kasus : 
	> Seseorang diminta menuliskan algoritma untuk NASA dimana algoritma tersebut akan dijalankan ketika melakukan pendaratan roket di bulan, algoritma akan membantu perkiraan lokasi pendaratan roket, orang tersebut hanya punya waktu 10 detik untuk menggunakan algoritma dalam memprediksinya.
	Orang tersebut akan mempertimbangkan penggunaan simple search atau binary search untuk efisiensi.Algoritma yang dipakai harus cepat dan tepat, sehingga di satu sisi binary search lebih unggul.Di sisi lain, algoritma simple search lebih mudah untuk diimplementasikan, sehingga ketika orang itu membuat simple search kecil kesalahan terdapat kesalahan dalam pembuatan algoritma.Orang tersebut tidak ingin ada kemungkinan kesalahan dalam pendaratan roket.
	Jika diperkirakan membutuhkan 1 milidetik untuk mengecek elemen, maka orang tersebut memutuskan mengecek kedua algoritma untuk kalkulasi menggunakan list yang mempunyai 100 elemen.Dengan simple search, dalam pengoperasian harus mengecek 100 dari 100 elemen yang ada dan butuh waktu 100 milidetik untuk berjalan sedangkan binary search hanya mengecek 7 dari 100 elemen  yang ada dengan total waktu 7 milidetik.
	Dalam realita, list yang ada akan mempunyai miliaran elemen.Jika menggunakan binary search hanya perlu 30 milidetik untuk pengecekan.Binary search lebih cepat 15x dari simple search.Jika dihitung binary search akan perlu 7 milidetik dalam kasus ini sedangkan simple search perlu 450 milidetik, sehingga keduanya masih dibawah ambang batas ketentuan 10 detik.Orang tersebut kemudian algoritma memilih simple search.
	Ternyata pilihan orang itu salah, running time dari simple search ketika terdapat 1 miliar elemen adalah 1 miliar milidetik atau 11 hari.setelah dilihat run time pada simple search dan binary search tidak berkembang dengan kecepatan yang diperkirakan.Jika diperhatikan binary search butuh waktu lebih sedikit untuk run dibandingkan simple search.Seiring peningkatan jumlah elemen dalam list binary menjadi lebih cepat dari simple search.
* Sehingga melalui contoh tersebut dapat disimpulkan bahwa tidaklah cukup untuk hanya mengetahui jumlah waktu running sebuah algoritma tapi perlu juga mengetahui peningkatan running time algoritma yang digunakan.Inilah fungsi dari big o notation.
* Big o notation menunjukkan seberapa cepat suatu algoritma.Jika kamu memiliki list dengan ukuran s simple search akan memeriksa tiap elemen sehingga akan membutuhkan n operasi atau big o notation-nya O(n).
* Big o notation tidak menunjukkan secara langsung kecepatan algoritma dalam satuan detik, tapi memberikan perbandingan dari tiap pertumbuhan algoritma ketika running.
* Binary search butuh log n operasi untuk mengecek list dengan size n.Big o notation-nya adalah O(log n).
* Disebut big o notation karena diletakkan sebuah”Big o” sebelum menuliskan jumlah suatu operasi.

3.Big O Notation dalam berbagai kasus
* Contoh kasus A : 
> Jika diumpamakan kita harus menggambar 16 kotak	.Temukan algoritma yang cocok untuk menggambar 16 kota tersebut.

> Algoritma 1
> Cara paling sederhana adalah menggambar satu-satu kotak tersebut.Perlu diperhatikan big o notation menghitung jumlah operasi.Jika menggunakan cara ini maka 1x menggambar box adalah 1 operasi sehingga butuh 16 operasi untuk 16 kotak.Algoritma ini dapat dikatakan memiliki running time linear karena jumlah operasi berbanding lurus dengan jumlah kotak yang perlu digambar.

> Algoritma 2
> 	Cara berikut yaitu dengan melipat kertas, artinya melipat kertas adalah satu operasi dan satu operasi itu menghasilkan 2 kotak.Jika lipatan dilakukan berulang sebanyak 4x  maka akan dihasilkan kotak yang sempurna.
> 	Dapat disimpulkan tiap kali melakukan lipatan maka jumlah kotak akan meningkatan 2x dari lipatan sebelumnya.Sehingga algoritma kedua mempunyai running time O(log n).

Contoh kasus B: 
> Jika dalam suatu kondisi kita sedang mencari seseorang dalam daftar kontak.Kita tahu bahwa simple search butuh O(n) waktu untuk run, artinya dalam kasus ini kamu harus melihat satu - satu daftar kontak yang kamu punya.Dalam kasus ini kamu mencari seseorang  bernama Adit dan ia berada di urutan paling atas daftar kontakmu sehingga kamu menemukannya dalam 1x percobaan.Apakah algoritma ini disebut algoritma dengan O(n) waktu atau O(1) waktu karena kamu menemukannya dalam sekali percobaan ?
> Jawabannya adalah tetap O(n) waktu karena dalam pencarian Adit ini memang ditemukan dalam sekali coba, ini merupakan best-case scenario karena adit berada di urutan paling atas.Tetapi big o notation adalah tentang pertumbuhan cara kerja algoritma dalam kondisi terburuk sekalipun.Dapat dikatakan dalam kemungkinan terburuk kamu harus melihat satu - satu daftar kontak untuk menemukan yang kamu cari.

4.Contoh Big O Notations
* O(log n) atau log time yaitu binary search
* O(n) atau linear time yaitu simple search
* O(n*log n) atau algoritma yang cepat dalam menyortir contohnya quicksort
* O(n2) , algoritma yang lebih lambat dalam menyortir contohnya selection sort
* (O!), algoritma yang sangat lambat 
* Contoh kasus : 
> Jika seumpama kamu menggambar 16 kotak lagi dan kamu diharapkan untuk memilih di antara kelima algoritma tersebut.Untuk mengerjakan 10 operasi kita butuh 10 detik.

> Algoritma 1 : 
> Kita butuh waktu O(log n) untuk menggambar kotak.Dengan O(log n) kita akan butuh 4 operasi untuk menggambar 16 kotak dengan waktu 0,4 detik.Jika kita harus menggambar 1.024 kotak dengan  10 operasi maka kita akan butuh 1 detik untuk menggambar kotak - kotak tersebut.

> Algoritma 2 : 
> Algoritma kedua lebih lambat yaitu butuh waktu O(n).Butuh 16x operasi untuk 16 kotak dan butuh 1.024 untuk 1.024 kotak

* Big o notation masih banyak selain kelima yang sudah disebutkan, tetapi kelima big o notation ini adalah yang paling sering digunakan.

5.Kesimpulan
Kecepatan algoritma tidak dihitung dalam satuan detik tetapi melalui pertumbuhan dari jumlah operasi.
Big o notation mencari tahu peningkatan run time sebuah algoritma seiring meningkat jumlah input.
Run time diekspresikan dengan big o notation
O(log n) lebih cepat dari O (n) dan perbedaan kecepatan akan semakin signifikan seiring meningkat jumlah item.


 
	


