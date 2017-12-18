Sphinx adalah engine indexing data yang menggunakan bantuan ( menempel ) engine database ( Contoh : Mysql, Oracle ).
Kenapa menggunakan sphinx? Beberapa waktu yang lalu kami coba untuk diskusi dengan mas Digit tentang engine storage yg memudahkan pencarian data, terkompress dan mudah di manage. Lalu beberapa obrolan product XYZ sedang mendevelop dengan menggunakan Engine ini.

Next, terus kenapa sphinx?
Ini kami sadur dari presentasi nya mas Andrew Aksyonoff.
Yaitu orang Russian yang membuat Sphinx di tahun 2001.
[https://www.youtube.com/watch?v=KY_EKcuboaI](https://www.youtube.com/watch?v=KY_EKcuboaI)

Faster as in?

* 10-1000x !!! faster thank MySql on fulltext
1. Just because MySQL degrades heavily when fulltext indexes start to hit the disk
* 2-3x Faster than MySql on scans
1. On s single core
2. Less overheads, but less dinamycs
* 2-4x Faster than Lucene on fulltext
1. At least on our internal benchmarks

POC
1. Install Sphinx di VM
2. Kolaborasikan dengan database. Kebetulan menggunakan MySql. 
3. Config dan check sphinx apakah sudah running atau belum.
4. Posisikan index table sesuai yang diinginkan dengan pencarian fulltext.
5. Sphinx search
6. Done

Kesimpulan:
Kelebihan.


