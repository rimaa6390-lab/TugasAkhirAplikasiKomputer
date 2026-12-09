# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan tentang cara menggambar berbagai kurva dan grafik 2D dengan
software EMT. EMT menyediakan fungsi plot2d() untuk menggambar berbagai kurva dan grafik
dua dimensi (2D).


## Plot Dasar (Basic Plots)

Terdapat fungsi-fungsi plot yang sangat mendasar. Ada koordinat layar, yang selalu
memiliki rentang dari 0 hingga 1024 pada setiap sumbunya, tidak peduli apakah layarnya
berbentuk persegi atau tidak. Dan ada koordinat plot, yang dapat diatur dengan setplot().
Pemetaan di antara kedua koordinat tersebut bergantung pada jendela plot saat ini. Misalnya,
shrinkwindow() bawaan menyisakan ruang untuk label sumbu dan judul plot.


Pada contoh berikut, kita hanya menggambar beberapa garis acak dalam berbagai warna. Untuk
detail mengenai fungsi-fungsi ini, pelajari fungsi-fungsi inti EMT.


\>clg; // bersihkan layar

\>window(0,0,1024,1024); // gunakan seluruh jendela

\>setplot(0,1,0,1); // atur koordinat plot

\>hold on; // mulai mode timpa (overwrite)

\>n=100; X=random(n,2); Y=random(n,2);  // dapatkan titik-titik acak

\>colors=rgb(random(n),random(n),random(n)); // dapatkan warna-warna acak

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot

\>hold off; // akhiri mode timpa

\>insimg; // sisipkan ke notebook


![images/EMT4Plot2D-001.png](images/EMT4Plot2D-001.png)

\>reset;


Grafik perlu ditahan (hold), karena perintah plot() akan membersihkan jendela plot.


Untuk menghapus semua yang telah kita lakukan, kita menggunakan reset().


Untuk menampilkan gambar hasil plot di layar notebook, perintah plot2d() dapat diakhiri
dengan titik dua (:). Cara lain adalah perintah plot2d() diakhiri dengan titik koma (;),
kemudian menggunakan perintah insimg() untuk menampilkan gambar hasil plot.


Sebagai contoh lain, kita menggambar sebuah plot sebagai sisipan (inset) di dalam plot lain.
Hal ini dilakukan dengan mendefinisikan jendela plot yang lebih kecil. Perhatikan bahwa jendela
ini tidak menyediakan ruang untuk label sumbu di luar jendela plot. Kita harus menambahkan
sejumlah margin untuk ini sesuai kebutuhan. Perhatikan bahwa kita menyimpan dan memulihkan
jendela penuh, serta menahan plot saat ini ketika kita menggambar plot sisipan.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/EMT4Plot2D-002.png](images/EMT4Plot2D-002.png)

\>hold off;

\>window(ow);


Plot dengan beberapa gambar (multiple figures) dicapai dengan cara yang sama. Terdapat
fungsi utilitas figure() untuk keperluan ini.


## Aspek Plot (Plot Aspect)

Plot bawaan menggunakan jendela plot berbentuk persegi. Anda dapat mengubahnya dengan fungsi
aspect(). Jangan lupa untuk mereset aspeknya nanti. Anda juga dapat mengubah pengaturan
bawaan ini di menu dengan "Set Aspect" ke rasio aspek tertentu atau ke ukuran jendela
grafik saat ini.


Namun, Anda juga dapat mengubahnya hanya untuk satu plot. Untuk ini, ukuran area plot saat
ini diubah, dan jendela diatur sedemikian rupa sehingga label memiliki ruang yang cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/EMT4Plot2D-003.png](images/EMT4Plot2D-003.png)

\>aspect();

\>reset;


Fungsi reset() memulihkan pengaturan bawaan plot termasuk rasio aspeknya.


# Plot 2D di Euler

EMT Math Toolbox memiliki plot dalam 2D, baik untuk data maupun fungsi. EMT menggunakan fungsi
plot2d. Fungsi ini dapat memplot fungsi dan data.


Dimungkinkan juga untuk memplot di Maxima menggunakan Gnuplot atau di Python menggunakan
Math Plot Lib.


Euler dapat menggambar plot 2D dari:


* 
ekspresi,

* 
fungsi, variabel, atau kurva terparameterisasi,

* 
vektor nilai x-y,

* 
sebaran titik-titik (clouds of points) di bidang,

* 
kurva implisit dengan garis ketinggian (levels) atau daerah ketinggian (level regions),

* 
fungsi kompleks.


Gaya plot mencakup berbagai gaya untuk garis dan titik, plot batang, serta plot berarsir.


# Plot Ekspresi atau Variabel

Satu ekspresi tunggal dalam "x" (misalnya "4*x^2") atau nama sebuah fungsi (misalnya "f")
menghasilkan grafik dari fungsi tersebut.


Berikut adalah contoh paling dasar, yang menggunakan rentang bawaan dan mengatur rentang-y
yang sesuai agar pas dengan plot fungsi tersebut.


Catatan: Jika Anda mengakhiri baris perintah dengan titik dua ":", plot akan disisipkan ke
dalam jendela teks. Jika tidak, tekan TAB untuk melihat plot jika jendela plot tertutup.


\>plot2d("x^2"):


![images/EMT4Plot2D-004.png](images/EMT4Plot2D-004.png)

\>aspect(1.5); plot2d("x^3-x"):


![images/EMT4Plot2D-005.png](images/EMT4Plot2D-005.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 30 baris


![images/EMT4Plot2D-006.png](images/EMT4Plot2D-006.png)

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya gambar plot
menggunakan sumbu X dengan rentang nilai dari -2 sampai dengan 2. Untuk mengubah
rentang nilai X dan Y, Anda dapat menambahkan nilai-nilai batas X (dan Y) di
belakang ekspresi yang digambar.


Rentang plot diatur dengan parameter-parameter berikut:


* 
a,b: rentang-x (bawaan -2,2)

* 
c,d: rentang-y (bawaan: menskalakan dengan nilai fungsi)

* 
r: alternatif berupa jari-jari di sekitar pusat plot

* 
cx,cy: koordinat pusat plot (bawaan 0,0)


\>plot2d("x^3-x",-1,2):


![images/EMT4Plot2D-007.png](images/EMT4Plot2D-007.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]


![images/EMT4Plot2D-008.png](images/EMT4Plot2D-008.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/EMT4Plot2D-009.png](images/EMT4Plot2D-009.png)

Alternatif selain titik dua adalah perintah insimg(lines), yang menyisipkan plot dengan
menempati sejumlah baris teks yang ditentukan.


Di dalam pengaturan (options), plot dapat diatur agar muncul:


* 
di jendela terpisah yang ukurannya dapat diubah,

* 
di dalam jendela notebook.


Gaya yang lebih beragam dapat dicapai dengan perintah plot tertentu.


Bagaimanapun, tekan tombol tabulator (TAB) untuk melihat plot jika tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah figure(). Pada contoh ini,
kita memplot x^1 hingga x^4 ke dalam 4 bagian jendela. figure(0) mereset jendela ke bawaan.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/EMT4Plot2D-010.png](images/EMT4Plot2D-010.png)

Di dalam plot2d(), tersedia gaya alternatif dengan grid=x. Sebagai gambaran umum, kita
menampilkan berbagai gaya kisi (grid) dalam satu gambar (lihat di bawah untuk perintah
figure()). Gaya grid=0 tidak disertakan karena tidak menampilkan kisi maupun bingkai.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/EMT4Plot2D-011.png](images/EMT4Plot2D-011.png)

Jika argumen untuk plot2d() berupa ekspresi yang diikuti oleh empat angka, angka-angka
tersebut adalah rentang-x dan rentang-y untuk plot.


Sebagai alternatif, a, b, c, d dapat ditentukan sebagai parameter yang ditetapkan seperti
a=... dst.


Pada contoh berikut, kita mengubah gaya kisi, menambahkan label, dan menggunakan label
vertikal untuk sumbu-y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/EMT4Plot2D-012.png](images/EMT4Plot2D-012.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/EMT4Plot2D-013.png](images/EMT4Plot2D-013.png)

Gambar yang dihasilkan dengan menyisipkan plot ke dalam jendela teks disimpan di direktori
yang sama dengan notebook, secara bawaan di dalam subdirektori bernama "images". Gambar
tersebut juga digunakan oleh fitur ekspor HTML.


Anda cukup menandai gambar mana saja dan menyalinnya ke papan klip (clipboard) dengan Ctrl-C.
Tentu saja, Anda juga dapat mengekspor grafik saat ini dengan fungsi-fungsi di menu File.


Fungsi atau ekspresi di dalam plot2d dievaluasi secara adaptif. Untuk kecepatan lebih tinggi,
matikan plot adaptif dengan &lt;adaptive dan tentukan jumlah subinterval dengan n=... Hal ini
seharusnya hanya diperlukan pada kasus-kasus yang jarang terjadi.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/EMT4Plot2D-014.png](images/EMT4Plot2D-014.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/EMT4Plot2D-015.png](images/EMT4Plot2D-015.png)

Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. Fungsi plot2d menangkap galat ini, dan
mulai memplot segera setelah fungsi tersebut terdefinisi. Ini berlaku untuk semua fungsi
yang mengembalikan nilai NAN di luar daerah definisinya.


\>plot2d("log(x)",-0.1,2):


![images/EMT4Plot2D-016.png](images/EMT4Plot2D-016.png)

Parameter square=true (atau &gt;square) memilih rentang-y secara otomatis sehingga hasilnya
berupa jendela plot berbentuk persegi. Perhatikan bahwa secara bawaan, Euler menggunakan
ruang persegi di dalam jendela plot.


\>plot2d("x^3-x",\>square):


![images/EMT4Plot2D-017.png](images/EMT4Plot2D-017.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/EMT4Plot2D-018.png](images/EMT4Plot2D-018.png)

Jika Anda membutuhkan lebih banyak ruang untuk label-y, panggil shrinkwindow() dengan
parameter smaller, atau atur nilai positif untuk "smaller" di dalam plot2d().


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


![images/EMT4Plot2D-019.png](images/EMT4Plot2D-019.png)

Ekspresi simbolik juga dapat digunakan, karena disimpan sebagai ekspresi string sederhana.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/EMT4Plot2D-020.png](images/EMT4Plot2D-020.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a; // definisikan ekspresi

\>plot2d(expr,-2,2): // plot dari -2 hingga 2


![images/EMT4Plot2D-021.png](images/EMT4Plot2D-021.png)

\>plot2d(expr,r=1,thickness=2): // plot dalam persegi di sekitar (0,0)


![images/EMT4Plot2D-022.png](images/EMT4Plot2D-022.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // tambahkan plot lain


![images/EMT4Plot2D-023.png](images/EMT4Plot2D-023.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot dalam persegi panjang


![images/EMT4Plot2D-024.png](images/EMT4Plot2D-024.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // pertahankan plot berbentuk persegi


![images/EMT4Plot2D-025.png](images/EMT4Plot2D-025.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/EMT4Plot2D-026.png](images/EMT4Plot2D-026.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/EMT4Plot2D-027.png](images/EMT4Plot2D-027.png)

# Fungsi dalam Satu Parameter

Fungsi pemlotan terpenting untuk plot bidang datar adalah plot2d(). Fungsi ini
diimplementasikan dalam bahasa Euler di file "plot.e", yang dimuat saat program dimulai.


Berikut adalah beberapa contoh menggunakan sebuah fungsi. Seperti biasa di EMT, untuk fungsi
yang bekerja pada fungsi atau ekspresi lain, Anda dapat meneruskan parameter tambahan (selain
x) yang bukan merupakan variabel global ke fungsi tersebut menggunakan parameter titik koma
atau dengan koleksi panggilan (call collection).


\>function f(x,a) := x^2/a+a\*x^2-x; // definisikan sebuah fungsi

\>a=0.3; plot2d("f",0,1;a): // plot dengan a=0.3


![images/EMT4Plot2D-028.png](images/EMT4Plot2D-028.png)

\>plot2d("f",0,1;0.4): // plot dengan a=0.4


![images/EMT4Plot2D-029.png](images/EMT4Plot2D-029.png)

\>plot2d({{"f",0.2}},0,1): // plot dengan a=0.2


![images/EMT4Plot2D-030.png](images/EMT4Plot2D-030.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot dengan 0.1


![images/EMT4Plot2D-031.png](images/EMT4Plot2D-031.png)

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/EMT4Plot2D-032.png](images/EMT4Plot2D-032.png)

Berikut adalah ringkasan fungsi yang diterima:


* 
ekspresi atau ekspresi simbolik dalam x

* 
fungsi atau fungsi simbolik berdasarkan namanya seperti "f"

* 
fungsi simbolik cukup dengan namanya saja seperti f


Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik, namanya saja sudah
cukup untuk memplotnya.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/EMT4Plot2D-033.png](images/EMT4Plot2D-033.png)

Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabelnya sudah cukup untuk
memplotnya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/EMT4Plot2D-034.png](images/EMT4Plot2D-034.png)

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/EMT4Plot2D-035.png](images/EMT4Plot2D-035.png)

Untuk gaya garis, terdapat berbagai pilihan:


* 
style="...". Pilih dari "-", "--", "-.", ".", ".-.", "-.-".

* 
color: Lihat di bawah untuk pilihan warna.

* 
thickness: Bawaannya adalah 1.


Warna dapat dipilih sebagai salah satu warna bawaan, atau sebagai warna RGB.


* 
0..15: indeks warna bawaan.

* 
konstanta warna: white, black, red, green, blue, cyan, olive,
* lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue,
* lightorange, yellow

* 
rgb(red,green,blue): parameternya adalah bilangan real dalam [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/EMT4Plot2D-036.png](images/EMT4Plot2D-036.png)

Berikut adalah tampilan warna-warna yang telah didefinisikan sebelumnya di EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/EMT4Plot2D-037.png](images/EMT4Plot2D-037.png)

Namun, Anda dapat menggunakan warna apa pun.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/EMT4Plot2D-038.png](images/EMT4Plot2D-038.png)

# Menggambar Beberapa Kurva pada Bidang Koordinat yang Sama

Memplot lebih dari satu fungsi (multiple functions) ke dalam satu jendela dapat dilakukan
dengan berbagai cara. Salah satu metodenya adalah menggunakan &gt;add untuk beberapa panggilan
ke plot2d pada semua panggilan kecuali panggilan pertama. Kita telah menggunakan fitur ini
pada contoh-contoh di atas.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/EMT4Plot2D-039.png](images/EMT4Plot2D-039.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/EMT4Plot2D-040.png](images/EMT4Plot2D-040.png)

Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/EMT4Plot2D-041.png](images/EMT4Plot2D-041.png)

Kita menambahkan titik potong dengan sebuah label (pada posisi "cl" untuk tengah kiri /
center left), dan menyisipkan hasilnya ke dalam notebook. Kita juga menambahkan judul pada
plot tersebut.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/EMT4Plot2D-042.png](images/EMT4Plot2D-042.png)

Dalam demo berikut, kita memplot fungsi sinc(x)=sin(x)/x beserta ekspansi Taylor ke-8 dan
ke-16-nya. Kita menghitung ekspansi ini menggunakan Maxima melalui ekspresi simbolik.


Plot ini dilakukan dalam perintah multi-baris berikut dengan tiga panggilan ke plot2d().
Panggilan kedua dan ketiga memiliki flag &gt;add yang diaktifkan, sehingga plot tersebut
menggunakan rentang dari plot sebelumnya.


Kita menambahkan kotak label (label box) yang menjelaskan fungsi-fungsi tersebut.


\>$taylor(sin(x)/x,x,0,4)


$$\frac{x^4}{120}-\frac{x^2}{6}+1$$\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/EMT4Plot2D-044.png](images/EMT4Plot2D-044.png)

Pada contoh berikut, kita menghasilkan Polinomial Bernstein.


$$B_i(x) = inom{n}{i} x^i (1-x)^{n-i}$$
\>plot2d("(1-x)^10",0,1); // plot fungsi pertama

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


![images/EMT4Plot2D-045.png](images/EMT4Plot2D-045.png)

Metode kedua adalah menggunakan sepasang matriks nilai-x dan matriks nilai-y dengan ukuran
yang sama.


Kita menghasilkan matriks nilai dengan satu Polinomial Bernstein pada setiap barisnya.
Untuk ini, kita cukup menggunakan vektor kolom i. Lihat pengantar mengenai bahasa matriks
untuk mempelajari detail lebih lanjut.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n adalah vektor baris, k adalah vektor kolom

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y kemudian menjadi sebuah matriks

\>plot2d(x,y):


![images/EMT4Plot2D-046.png](images/EMT4Plot2D-046.png)

Perhatikan bahwa parameter warna dapat berupa vektor. Maka setiap warna akan digunakan untuk
masing-masing baris matriks tersebut.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/EMT4Plot2D-047.png](images/EMT4Plot2D-047.png)

Metode lainnya adalah menggunakan vektor ekspresi (string). Anda kemudian dapat menggunakan
larik warna, larik gaya, dan larik ketebalan dengan panjang yang sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 


![images/EMT4Plot2D-048.png](images/EMT4Plot2D-048.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vektor ekspresi


![images/EMT4Plot2D-049.png](images/EMT4Plot2D-049.png)

Kita dapat memperoleh vektor seperti itu dari Maxima menggunakan makelist() dan mxm2str().  


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // buat daftar


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // dapatkan vektor string dari vektor simbolik


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot fungsi-fungsi


![images/EMT4Plot2D-050.png](images/EMT4Plot2D-050.png)

Alternatif lainnya adalah menggunakan bahasa matriks dari Euler.


Jika sebuah ekspresi menghasilkan matriks fungsi, dengan satu fungsi pada setiap barisnya,
semua fungsi ini akan diplot ke dalam satu plot.


Untuk keperluan ini, gunakan vektor parameter dalam bentuk vektor kolom. Jika larik warna
ditambahkan, larik tersebut akan digunakan untuk setiap baris pada plot.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/EMT4Plot2D-051.png](images/EMT4Plot2D-051.png)

Ekspresi dan fungsi satu baris dapat membaca variabel global.


Jika Anda tidak dapat menggunakan variabel global, Anda perlu menggunakan fungsi dengan
parameter tambahan, dan meneruskan parameter ini sebagai parameter titik koma.


Berhati-hatilah untuk meletakkan semua parameter yang ditetapkan di bagian akhir perintah
plot2d. Pada contoh ini, kita meneruskan a=5 ke fungsi f, yang kita plot dari -10 hingga 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/EMT4Plot2D-052.png](images/EMT4Plot2D-052.png)

Sebagai alternatif, gunakan koleksi yang berisi nama fungsi dan semua parameter tambahannya.
Daftar khusus ini disebut koleksi panggilan (call collections), dan merupakan cara yang
disarankan untuk meneruskan argumen ke suatu fungsi yang juga diteruskan sebagai argumen ke
fungsi lain.


Pada contoh berikut, kita menggunakan perulangan (loop) untuk memplot beberapa fungsi (lihat
tutorial tentang pemrograman untuk perulangan).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/EMT4Plot2D-053.png](images/EMT4Plot2D-053.png)

Kita dapat mencapai hasil yang sama dengan cara berikut menggunakan bahasa matriks EMT.
Setiap baris dari matriks f(x,a) adalah satu fungsi. Selain itu, kita dapat mengatur warna
untuk setiap baris matriks. Klik dua kali pada fungsi getspectral() untuk penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/EMT4Plot2D-054.png](images/EMT4Plot2D-054.png)

## Label Teks

Dekorasi sederhana dapat berupa:


* 
judul dengan title="..."

* 
label-x dan label-y dengan xl="...", yl="..."

* 
label teks lainnya dengan label("...",x,y)


Perintah label akan memplot ke dalam plot saat ini pada koordinat plot (x,y). Perintah ini
dapat menerima argumen posisi.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/EMT4Plot2D-055.png](images/EMT4Plot2D-055.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


![images/EMT4Plot2D-056.png](images/EMT4Plot2D-056.png)

Terdapat juga fungsi labelbox(), yang dapat menampilkan fungsi beserta teksnya. Fungsi ini
menerima vektor string dan vektor warna, satu item untuk setiap fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


![images/EMT4Plot2D-057.png](images/EMT4Plot2D-057.png)

Kotak tersebut secara bawaan tertambat di pojok kanan atas, tetapi &gt;left menambatkannya di
pojok kiri atas. Anda dapat memindahkannya ke tempat mana pun yang Anda suka. Posisi tambatan
adalah pojok kanan atas kotak, dan angkanya merupakan pecahan dari ukuran jendela grafik.
Lebarnya diatur secara otomatis.


Untuk plot titik, kotak label juga berfungsi. Tambahkan parameter &gt;points, atau vektor flag,
satu untuk setiap label.


Pada contoh berikut, hanya ada satu fungsi. Jadi kita dapat menggunakan string alih-alih
vektor string. Kita mengatur warna teks menjadi hitam untuk contoh ini.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/EMT4Plot2D-058.png](images/EMT4Plot2D-058.png)

Gaya plot ini juga tersedia di statplot(). Seperti pada plot2d(), warna dapat diatur untuk
setiap baris plot. Terdapat lebih banyak plot khusus untuk keperluan statistik (lihat
tutorial tentang statistika).


\>statplot(1:10,random(2,10),color=[red,blue]):


![images/EMT4Plot2D-059.png](images/EMT4Plot2D-059.png)

Fitur serupa adalah fungsi textbox().


Lebarnya secara bawaan adalah lebar maksimal dari baris-baris teks. Namun, lebarnya juga
dapat diatur oleh pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/EMT4Plot2D-060.png](images/EMT4Plot2D-060.png)

Label teks, judul, kotak label, dan teks lainnya dapat berisi string Unicode (lihat sintaks
EMT untuk informasi lebih lanjut mengenai string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/EMT4Plot2D-061.png](images/EMT4Plot2D-061.png)

Label pada sumbu-x dan sumbu-y dapat dibuat vertikal, begitu juga dengan sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/EMT4Plot2D-062.png](images/EMT4Plot2D-062.png)

## LaTeX

Anda juga dapat memplot rumus LaTeX jika Anda telah menginstal sistem LaTeX. Saya
merekomendasikan MiKTeX. Path ke biner "latex" dan "dvipng" harus berada di dalam path
sistem, atau Anda harus mengatur LaTeX di menu opsi (Options).


Perhatikan bahwa penguraian (parsing) LaTeX berjalan lambat. Jika Anda ingin menggunakan
LaTeX dalam plot animasi, Anda harus memanggil latex() sekali sebelum perulangan dan
menggunakan hasilnya (berupa gambar dalam matriks RGB).


Pada plot berikut, kita menggunakan LaTeX untuk label-x dan label-y, sebuah label, kotak
label, serta judul plot.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/EMT4Plot2D-063.png](images/EMT4Plot2D-063.png)

Sering kali kita menginginkan jarak yang tidak seragam dan label teks pada sumbu-x. Kita
dapat menggunakan xaxis() dan yaxis() seperti yang akan kita tunjukkan nanti.


Cara termudah adalah membuat plot kosong dengan bingkai menggunakan grid=4, lalu menambahkan
kisi dengan ygrid() dan xgrid(). Pada contoh berikut, kita menggunakan tiga string LaTeX
untuk label pada sumbu-x dengan xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/EMT4Plot2D-064.png](images/EMT4Plot2D-064.png)

Tentu saja, fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter "map" membantu penggunaan fungsi untuk vektor. Untuk plot ini, hal tersebut


sebenarnya tidak diperlukan. Namun, untuk menunjukkan bahwa vektorisasi berguna, kita


menambahkan beberapa titik penting ke plot pada x=-1, x=0, dan x=1.


Pada plot berikut, kita juga memasukkan beberapa kode LaTeX. Kita menggunakannya untuk


dua label dan sebuah kotak teks. Tentu saja, Anda hanya dapat menggunakan LaTeX jika LaTeX


telah terinstal dengan benar.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


![images/EMT4Plot2D-065.png](images/EMT4Plot2D-065.png)

## Interaksi Pengguna (User Interaction)

Saat memplot sebuah fungsi atau ekspresi, parameter &gt;user memungkinkan pengguna untuk
memperbesar/memperkecil (zoom) dan menggeser plot dengan tombol kursor atau tetikus (mouse).
Pengguna dapat:


* 
memperbesar/memperkecil dengan + atau -

* 
menggeser plot dengan tombol kursor

* 
memilih jendela plot dengan tetikus

* 
mereset tampilan dengan tombol spasi

* 
keluar dengan tombol return (Enter)


Tombol spasi akan mereset plot ke jendela plot aslinya.


Saat memplot data, flag &gt;user hanya akan menunggu penekanan tombol apa saja.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):


![images/EMT4Plot2D-066.png](images/EMT4Plot2D-066.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


![images/EMT4Plot2D-067.png](images/EMT4Plot2D-067.png)

Berikut ini mendemonstrasikan cara interaksi pengguna tingkat lanjut (lihat tutorial tentang
pemrograman untuk detailnya).


Fungsi bawaan mousedrag() menunggu kejadian tetikus atau papan ketik. Fungsi ini melaporkan
tombol tetikus ditekan (mouse down), tetikus digerakkan (mouse moved) atau dilepas (mouse
up), dan penekanan tombol. Fungsi dragpoints() memanfaatkan hal ini, dan memungkinkan
pengguna menyeret titik mana pun di dalam plot.


Kita memerlukan fungsi plot terlebih dahulu. Sebagai contoh, kita melakukan interpolasi pada
5 titik dengan sebuah polinomial. Fungsi tersebut harus memplot ke dalam area plot yang
tetap.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter titik koma di dalam plot2d (d dan xp), yang diteruskan ke evaluasi
fungsi interp(). Tanpa ini, kita harus menulis fungsi plotinterp() terlebih dahulu, dengan
mengakses nilai-nilainya secara global.


Sekarang kita menghasilkan beberapa nilai acak, dan membiarkan pengguna menyeret titik-titik
tersebut.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/EMT4Plot2D-068.png](images/EMT4Plot2D-068.png)

Terdapat juga fungsi yang memplot fungsi lain yang bergantung pada vektor parameter, dan
memungkinkan pengguna menyesuaikan parameter-parameter tersebut.


Pertama, kita memerlukan fungsi plotnya.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Kemudian kita memerlukan nama untuk parameter-parameter tersebut, nilai awal, dan matriks
rentang berukuran nx2, serta baris judul (heading) secara opsional.


Terdapat penggeser (slider) interaktif yang nilainya dapat diatur oleh pengguna. Fungsi
dragvalues() menyediakan fitur ini.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


![images/EMT4Plot2D-069.png](images/EMT4Plot2D-069.png)

Nilai yang diseret juga dapat dibatasi hanya pada bilangan bulat. Sebagai contoh, kita menulis
fungsi plot yang memplot polinomial Taylor berderajat n untuk fungsi kosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang kita membiarkan derajat n bervariasi dari 0 hingga 20 dalam 20 langkah. Hasil dari
dragvalues() digunakan untuk memplot sketsa dengan nilai n ini, dan menyisipkan plot ke
dalam notebook.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


![images/EMT4Plot2D-070.png](images/EMT4Plot2D-070.png)

Berikut adalah demonstrasi sederhana dari fungsi tersebut. Pengguna dapat menggambar di atas
jendela plot, meninggalkan jejak titik-titik.


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Gaya Plot 2D (Styles of 2D Plots)

Secara bawaan, EMT menghitung tanda skala (ticks) sumbu secara otomatis dan menambahkan
label pada setiap tanda skala. Hal ini dapat diubah dengan parameter grid. Gaya bawaan
sumbu dan label dapat dimodifikasi. Selain itu, label dan judul dapat ditambahkan secara
manual. Untuk mereset ke gaya bawaan, gunakan reset().


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // tanpa kisi, bingkai, atau sumbu

\> figure(2); plot2d("x^3-x",grid=1); ... // sumbu x-y

\> figure(3); plot2d("x^3-x",grid=2); ... // tanda skala bawaan

\> figure(4); plot2d("x^3-x",grid=3); ... // sumbu x-y dengan label di dalam

\> figure(5); plot2d("x^3-x",grid=4); ... // tanpa tanda skala, hanya label

\> figure(6); plot2d("x^3-x",grid=5); ... // bawaan, tetapi tanpa margin

\> figure(7); plot2d("x^3-x",grid=6); ... // hanya sumbu

\> figure(8); plot2d("x^3-x",grid=7); ... // hanya sumbu, tanda skala pada sumbu

\> figure(9); plot2d("x^3-x",grid=8); ... // hanya sumbu, tanda skala lebih rapat pada sumbu

\> figure(10); plot2d("x^3-x",grid=9); ... // bawaan, tanda skala kecil di dalam

\> figure(11); plot2d("x^3-x",grid=10); ...// tanpa tanda skala, hanya sumbu

\> figure(0):


![images/EMT4Plot2D-071.png](images/EMT4Plot2D-071.png)

Parameter &lt;frame mematikan bingkai, dan framecolor=blue mengatur warna bingkai menjadi biru.


Jika Anda menginginkan tanda skala sendiri, Anda dapat menggunakan style=0, lalu menambahkan
semuanya kemudian.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // tambahkan bingkai dan kisi


![images/EMT4Plot2D-072.png](images/EMT4Plot2D-072.png)

Untuk judul plot dan label sumbu, lihat contoh berikut.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // atur warna teks menjadi hitam

\>title(latex("y=e^x")); // judul di atas plot

\>xlabel(latex("x")); // "x" untuk sumbu-x

\>ylabel(latex("y"),\>vertical); // "y" vertikal untuk sumbu-y

\>label(latex("(0,1)"),0,1,color=blue): // beri label pada suatu titik


![images/EMT4Plot2D-073.png](images/EMT4Plot2D-073.png)

Sumbu dapat digambar secara terpisah dengan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/EMT4Plot2D-074.png](images/EMT4Plot2D-074.png)

Teks pada plot dapat diatur dengan label(). Pada contoh berikut, "lc" berarti tengah bawah
(lower center). Ini mengatur posisi label relatif terhadap koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // hitung titik minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // tambahkan label di sana


![images/EMT4Plot2D-075.png](images/EMT4Plot2D-075.png)

Terdapat juga kotak teks (text boxes).


\>plot2d(&f(x),-1,1,-2,2); // fungsi

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // turunan

\>labelbox(["f","f'"],["-","--"],[black,red]): // kotak label


![images/EMT4Plot2D-076.png](images/EMT4Plot2D-076.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/EMT4Plot2D-077.png](images/EMT4Plot2D-077.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


![images/EMT4Plot2D-078.png](images/EMT4Plot2D-078.png)

Untuk kontrol yang lebih leluasa, sumbu-x dan sumbu-y dapat dibuat secara manual.


Perintah fullwindow() memperluas jendela plot karena kita tidak lagi memerlukan tempat untuk
label di luar jendela plot. Gunakan shrinkwindow() atau reset() untuk kembali ke pengaturan
bawaan.


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


![images/EMT4Plot2D-079.png](images/EMT4Plot2D-079.png)

Berikut adalah contoh lain, di mana string Unicode digunakan dan sumbu-sumbunya berada di
luar area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/EMT4Plot2D-080.png](images/EMT4Plot2D-080.png)

# Memplot Data 2D

Jika x dan y adalah vektor data, data ini akan digunakan sebagai koordinat-x dan koordinat-y
dari sebuah kurva. Dalam hal ini, a, b, c, dan d, atau jari-jari r dapat ditentukan, atau
jendela plot akan menyesuaikan secara otomatis dengan data. Sebagai alternatif, &gt;square
dapat diatur untuk mempertahankan rasio aspek persegi.


Memplot ekspresi hanyalah singkatan untuk plot data. Untuk plot data, Anda memerlukan satu
atau lebih baris nilai-x, dan satu atau lebih baris nilai-y. Dari rentang dan nilai-x
tersebut, fungsi plot2d akan menghitung data yang akan diplot, secara bawaan dengan
evaluasi fungsi secara adaptif. Untuk plot titik gunakan "&gt;points", untuk campuran garis
dan titik gunakan "&gt;addpoints".


Namun, Anda dapat memasukkan data secara langsung.


* 
Gunakan vektor baris untuk x dan y untuk satu fungsi.

* 
Matriks untuk x dan y diplot baris demi baris.


Berikut adalah contoh dengan satu baris untuk x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/EMT4Plot2D-081.png](images/EMT4Plot2D-081.png)

Data juga dapat diplot sebagai titik-titik. Gunakan points=true untuk ini. Plot ini bekerja
seperti poligon, tetapi hanya menggambar titik-titik sudutnya.


* 
style="...": Pilih dari "[]", "&lt;&gt;", "o", ".", "..", "+", "*", "[]#", "&lt;&gt;#", "o#",
* "..#", "#", "|".


Untuk memplot himpunan titik gunakan &gt;points. Jika warnanya berupa vektor warna, setiap titik


mendapatkan warna yang berbeda. Untuk matriks koordinat dan vektor kolom, warna diterapkan
pada baris-baris matriks.


Parameter &gt;addpoints menambahkan titik-titik ke segmen garis untuk plot data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // garis

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // tambahkan titik


![images/EMT4Plot2D-082.png](images/EMT4Plot2D-082.png)

\>p=polyfit(xdata,ydata,1); // dapatkan garis regresi

\>plot2d("polyval(p,x)",\>add,color=red): // tambahkan plot garis


![images/EMT4Plot2D-083.png](images/EMT4Plot2D-083.png)

# Menggambar Daerah yang Dibatasi Kurva

Plot data sebenarnya adalah poligon. Kita juga dapat memplot kurva atau kurva yang diisi
(diarsir/diwarnai).


* 
filled=true mengisi area plot.

* 
style="...": Pilih dari "#", "/", "", "\/".

* 
fillcolor: Lihat di atas untuk warna yang tersedia.


Warna isian ditentukan oleh argumen "fillcolor", dan parameter opsional &lt;outline mencegah
penggambaran garis batas untuk semua gaya kecuali gaya bawaan.


\>t=linspace(0,2pi,1000); // parameter untuk kurva

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) dan y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot kurva

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // isi kurva

\>figure(0):


![images/EMT4Plot2D-084.png](images/EMT4Plot2D-084.png)

Pada contoh-contoh berikut kita memplot elips terisi dan dua segi enam terisi menggunakan
kurva tertutup dengan 6 titik dengan gaya isian yang berbeda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/EMT4Plot2D-085.png](images/EMT4Plot2D-085.png)

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/EMT4Plot2D-086.png](images/EMT4Plot2D-086.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/EMT4Plot2D-087.png](images/EMT4Plot2D-087.png)

Contoh lainnya adalah segi tujuh (septagon), yang kita buat dengan 7 titik pada lingkaran
satuan.


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/EMT4Plot2D-088.png](images/EMT4Plot2D-088.png)

Berikut adalah himpunan nilai maksimal dari empat syarat linear yang kurang dari atau sama
dengan 3. Ini adalah A[k].v&lt;=3 untuk semua baris A. Untuk mendapatkan sudut yang rapi, kita
menggunakan n yang relatif besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/EMT4Plot2D-089.png](images/EMT4Plot2D-089.png)

Inti utama dari bahasa matriks adalah kemampuannya untuk menghasilkan tabel fungsi dengan
mudah.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);




Sekarang kita memiliki vektor nilai x dan y. plot2d() dapat memplot nilai-nilai ini


sebagai kurva yang menghubungkan titik-titik tersebut. Plot ini dapat diisi. Dalam hal ini


hasilnya terlihat bagus karena aturan lilitan (winding rule), yang digunakan untuk


pengisian area.


\>plot2d(x,y,<grid,<frame,\>filled):


![images/EMT4Plot2D-090.png](images/EMT4Plot2D-090.png)

Vektor interval diplot terhadap nilai-x sebagai daerah terisi


di antara nilai batas bawah dan batas atas interval tersebut.


Hal ini dapat berguna untuk memplot galat perhitungan, tetapi dapat


juga digunakan untuk memplot galat statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/EMT4Plot2D-091.png](images/EMT4Plot2D-091.png)

Jika x adalah vektor yang terurut, dan y adalah vektor interval, maka plot2d akan memplot
rentang interval yang terisi di bidang. Gaya isiannya sama dengan gaya pada poligon.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/EMT4Plot2D-092.png](images/EMT4Plot2D-092.png)

Dimungkinkan juga untuk mengisi daerah nilai untuk fungsi tertentu. Untuk


ini, level harus berupa matriks 2xn. Baris pertama adalah batas bawah


dan baris kedua berisi batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // definisikan ekspresi f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/EMT4Plot2D-093.png](images/EMT4Plot2D-093.png)



Kita juga dapat mengisi rentang nilai seperti


$$-1 \le (x^2+y^2)^2-x^2+y^2 \le 0.$$
\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/EMT4Plot2D-094.png](images/EMT4Plot2D-094.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/EMT4Plot2D-095.png](images/EMT4Plot2D-095.png)

# Grafik Fungsi Parametrik

Nilai-x tidak harus terurut. (x,y) cukup mendeskripsikan sebuah kurva. Jika x terurut,
kurva tersebut merupakan grafik dari suatu fungsi.


Pada contoh berikut, kita memplot spiral


$$\gamma(t) = t \cdot (\cos(2\pi t),\sin(2\pi t))$$
Kita perlu menggunakan titik yang sangat banyak agar terlihat mulus atau menggunakan fungsi
adaptive() untuk mengevaluasi ekspresinya (lihat fungsi adaptive() untuk detail lebih
lanjut).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/EMT4Plot2D-096.png](images/EMT4Plot2D-096.png)

Sebagai alternatif, dimungkinkan untuk menggunakan dua ekspresi untuk kurva. Perintah
berikut memplot kurva yang sama seperti di atas.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):


![images/EMT4Plot2D-097.png](images/EMT4Plot2D-097.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/EMT4Plot2D-098.png](images/EMT4Plot2D-098.png)

Pada contoh berikutnya, kita memplot kurva


$$\gamma(t) = (r(t) \cos(t), r(t) \sin(t))$$
dengan


$$r(t) = 1 + \dfrac{\sin(3t)}{2}.$$
\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/EMT4Plot2D-099.png](images/EMT4Plot2D-099.png)

# Menggambar Grafik Bilangan Kompleks

Larik bilangan kompleks juga dapat diplot. Titik-titik kisinya kemudian akan dihubungkan.
Jika jumlah garis kisi ditentukan (atau vektor 1x2 dari garis kisi) dalam argumen cgrid,
hanya garis-garis kisi tersebut yang terlihat.


Matriks bilangan kompleks akan otomatis diplot sebagai kisi di bidang kompleks.


Pada contoh berikut, kita memplot bayangan lingkaran satuan di bawah fungsi eksponensial.
Parameter cgrid menyembunyikan sebagian kurva kisi.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/EMT4Plot2D-100.png](images/EMT4Plot2D-100.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/EMT4Plot2D-101.png](images/EMT4Plot2D-101.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/EMT4Plot2D-102.png](images/EMT4Plot2D-102.png)

Vektor bilangan kompleks secara otomatis diplot sebagai kurva di bidang kompleks dengan
bagian real dan bagian imajiner.


Pada contoh ini, kita memplot lingkaran satuan dengan


$$\gamma(t) = e^{it}$$
\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/EMT4Plot2D-103.png](images/EMT4Plot2D-103.png)

# Plot Statistik (Statistical Plots)

Terdapat banyak fungsi yang dikhususkan untuk plot statistik. Salah satu plot yang sering
digunakan adalah plot kolom (column plot).


Jumlah kumulatif dari nilai-nilai berdistribusi normal 0-1 menghasilkan jalan acak (random
walk).


\>plot2d(cumsum(randnormal(1,1000))):


![images/EMT4Plot2D-104.png](images/EMT4Plot2D-104.png)

Menggunakan dua baris menunjukkan jalan acak dalam dua dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):


![images/EMT4Plot2D-105.png](images/EMT4Plot2D-105.png)

\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/EMT4Plot2D-106.png](images/EMT4Plot2D-106.png)

Fungsi ini juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):


![images/EMT4Plot2D-107.png](images/EMT4Plot2D-107.png)

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):


![images/EMT4Plot2D-108.png](images/EMT4Plot2D-108.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/EMT4Plot2D-109.png](images/EMT4Plot2D-109.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):


![images/EMT4Plot2D-110.png](images/EMT4Plot2D-110.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/EMT4Plot2D-111.png](images/EMT4Plot2D-111.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


![images/EMT4Plot2D-112.png](images/EMT4Plot2D-112.png)

Untuk memplot distribusi statistik eksperimental, Anda dapat menggunakan distribution=n
dengan plot2d.


\>w=randexponential(1,1000); // distribusi eksponensial

\>plot2d(w,\>distribution): // atau distribution=n dengan n interval


![images/EMT4Plot2D-113.png](images/EMT4Plot2D-113.png)

Atau Anda dapat menghitung distribusi dari data dan memplot hasilnya dengan &gt;bar di dalam
plot3d, atau dengan plot kolom.


\>w=normal(1000); // distribusi normal 0-1

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // batas-batas interval v

\>plot2d(x,y,\>bar):


![images/EMT4Plot2D-114.png](images/EMT4Plot2D-114.png)

Fungsi statplot() mengatur gaya dengan string sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):


![images/EMT4Plot2D-115.png](images/EMT4Plot2D-115.png)

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/EMT4Plot2D-116.png](images/EMT4Plot2D-116.png)

Selain itu, data dapat diplot sebagai batang (bars). Dalam hal ini, x harus terurut dan
satu elemen lebih panjang daripada y. Batang akan membentang dari x[i] hingga x[i+1] dengan
nilai y[i]. Jika x memiliki ukuran yang sama dengan y, x akan diperpanjang satu elemen
dengan jarak terakhir.


Gaya isian dapat digunakan persis seperti di atas.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/EMT4Plot2D-117.png](images/EMT4Plot2D-117.png)

Data untuk plot batang (bar=1) dan histogram (histogram=1) dapat diberikan secara eksplisit
di xv dan yv, atau dapat dihitung dari distribusi empiris di xv dengan &gt;distribution (atau
distribution=n). Histogram dari nilai xv akan dihitung secara otomatis dengan &gt;histogram.
Jika &gt;even ditentukan, nilai xv akan dihitung dalam interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):


![images/EMT4Plot2D-118.png](images/EMT4Plot2D-118.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/EMT4Plot2D-119.png](images/EMT4Plot2D-119.png)

\>columnsplot(m,k):


![images/EMT4Plot2D-120.png](images/EMT4Plot2D-120.png)

\>plot2d(random(600)\*6,histogram=6):


![images/EMT4Plot2D-121.png](images/EMT4Plot2D-121.png)

Untuk distribusi, terdapat parameter distribution=n, yang menghitung nilai secara otomatis
dan mencetak distribusi relatif dengan n sub-interval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/EMT4Plot2D-122.png](images/EMT4Plot2D-122.png)

Dengan parameter even=true, ini akan menggunakan interval bilangan bulat.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/EMT4Plot2D-123.png](images/EMT4Plot2D-123.png)

Perhatikan bahwa terdapat banyak plot statistik yang mungkin berguna. Lihat tutorial tentang
statistika.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):


![images/EMT4Plot2D-124.png](images/EMT4Plot2D-124.png)

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


![images/EMT4Plot2D-125.png](images/EMT4Plot2D-125.png)

Terdapat juga banyak plot khusus untuk statistika. Boxplot menampilkan kuartil dari
distribusi ini beserta banyak pencilan (outliers). Berdasarkan definisi, pencilan dalam
boxplot adalah data yang melebihi 1,5 kali rentang 50% tengah dari plot tersebut.


\>M=normal(5,1000); boxplot(quartiles(M)):


![images/EMT4Plot2D-126.png](images/EMT4Plot2D-126.png)

# Fungsi Implisit

Plot implisit menampilkan garis ketinggian (level lines) yang menyelesaikan f(x,y)=level, di
mana "level" dapat berupa nilai tunggal atau vektor nilai. Jika level="auto", akan ada
sebanyak nc garis ketinggian, yang akan tersebar merata di antara nilai minimum dan maksimum
fungsi tersebut. Warna yang lebih gelap atau lebih terang dapat ditambahkan dengan &gt;hue
untuk menunjukkan nilai fungsi. Untuk fungsi implisit, xv harus berupa fungsi atau ekspresi
dari parameter x dan y, atau sebagai alternatif, xv dapat berupa matriks nilai.


Euler dapat menandai garis-garis ketinggian


$$f(x,y) = c$$
dari fungsi apa pun.


Untuk menggambar himpunan f(x,y)=c untuk satu atau lebih konstanta c, Anda dapat menggunakan
plot2d() dengan plot implisitnya di bidang datar. Parameter untuk c adalah level=c, di mana
c dapat berupa vektor garis ketinggian. Selain itu, skema warna dapat digambar di latar
belakang untuk menunjukkan nilai fungsi pada setiap titik di dalam plot. Parameter "n"
menentukan kehalusan plot.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):


![images/EMT4Plot2D-127.png](images/EMT4Plot2D-127.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // definisikan ekspresi f(x,y)

\>plot2d(expr,level=0): // Solusi dari f(x,y)=0


![images/EMT4Plot2D-128.png](images/EMT4Plot2D-128.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // bagus


![images/EMT4Plot2D-129.png](images/EMT4Plot2D-129.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // lebih bagus


![images/EMT4Plot2D-130.png](images/EMT4Plot2D-130.png)

Cara ini juga berlaku untuk plot data. Namun, Anda harus menentukan rentang


untuk label sumbunya.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/EMT4Plot2D-131.png](images/EMT4Plot2D-131.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):


![images/EMT4Plot2D-132.png](images/EMT4Plot2D-132.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/EMT4Plot2D-133.png](images/EMT4Plot2D-133.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/EMT4Plot2D-134.png](images/EMT4Plot2D-134.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/EMT4Plot2D-135.png](images/EMT4Plot2D-135.png)

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/EMT4Plot2D-136.png](images/EMT4Plot2D-136.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/EMT4Plot2D-137.png](images/EMT4Plot2D-137.png)

Dimungkinkan juga untuk mengisi himpunan


$$a \le f(x,y) \le b$$
dengan rentang level.


Daerah nilai untuk fungsi tertentu dapat diisi. Untuk keperluan ini, level harus berupa
matriks 2xn. Baris pertama merupakan batas bawah dan baris kedua berisi batas atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/EMT4Plot2D-138.png](images/EMT4Plot2D-138.png)

Plot implisit juga dapat menampilkan rentang level. Maka level harus berupa matriks 2xn dari
interval level, di mana baris pertama berisi awal dan baris kedua berisi akhir dari setiap
interval. Sebagai alternatif, vektor baris sederhana dapat digunakan untuk level, dan
parameter dl memperluas nilai level tersebut menjadi interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/EMT4Plot2D-139.png](images/EMT4Plot2D-139.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/EMT4Plot2D-140.png](images/EMT4Plot2D-140.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/EMT4Plot2D-141.png](images/EMT4Plot2D-141.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


![images/EMT4Plot2D-142.png](images/EMT4Plot2D-142.png)

Dimungkinkan juga untuk menandai suatu daerah


$$a \le f(x,y) \le b.$$
Hal ini dilakukan dengan menambahkan level yang memiliki dua baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/EMT4Plot2D-143.png](images/EMT4Plot2D-143.png)

Dimungkinkan untuk menentukan level tertentu. Misalnya, kita dapat memplot solusi dari
persamaan seperti


$$x^3-xy+x^2y^2=6$$
\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/EMT4Plot2D-144.png](images/EMT4Plot2D-144.png)

\>function starplot1 (v, style="/", color=green, lab=none) ...


      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Tidak ada kisi atau tanda skala sumbu di sini. Selain itu, kita menggunakan jendela penuh
untuk plot ini.


Kita memanggil reset sebelum menguji plot ini untuk memulihkan pengaturan bawaan grafik. Hal
ini tidak diperlukan jika Anda yakin plot Anda berfungsi dengan baik.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/EMT4Plot2D-145.png](images/EMT4Plot2D-145.png)

Terkadang, Anda mungkin ingin memplot sesuatu yang tidak dapat dilakukan oleh plot2d, tetapi
hampir bisa.


Pada fungsi berikut, kita membuat plot impuls logaritmik. plot2d dapat membuat plot
logaritmik, tetapi tidak untuk batang impuls.


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita uji dengan nilai-nilai yang berdistribusi eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/EMT4Plot2D-146.png](images/EMT4Plot2D-146.png)

Mari kita animasikan kurva 2D menggunakan plot langsung. Perintah plot(x,y) hanya
memplot kurva ke dalam jendela plot. setplot(a,b,c,d) mengatur jendela ini.


Fungsi wait(0) memaksa plot agar muncul di jendela grafik. Jika tidak, penggambaran ulang
hanya berlangsung pada selang waktu yang jarang.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan tombol apa saja untuk menghentikan animasi ini.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Plot Logaritmik (Logarithmic Plots)

EMT menggunakan parameter "logplot" untuk skala logaritmik.


Plot logaritmik dapat digambar baik menggunakan skala logaritmik pada y dengan logplot=1,
atau menggunakan skala logaritmik pada x dan y dengan logplot=2, atau pada x dengan
logplot=3.


 - logplot=1: logaritmik-y  
 - logplot=2: logaritmik-x-y  
 - logplot=3: logaritmik-x  

\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/EMT4Plot2D-147.png](images/EMT4Plot2D-147.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/EMT4Plot2D-148.png](images/EMT4Plot2D-148.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/EMT4Plot2D-149.png](images/EMT4Plot2D-149.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/EMT4Plot2D-150.png](images/EMT4Plot2D-150.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/EMT4Plot2D-151.png](images/EMT4Plot2D-151.png)

Hal ini juga berlaku untuk plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/EMT4Plot2D-152.png](images/EMT4Plot2D-152.png)

Contoh 1: Aljabar - Fungsi Kuadrat dan Titik Puncak


 Soal:  

 Gambarlah grafik fungsi kuadrat berikut pada interval [-2, 6]:  

 latex: f(x) = x^2 - 4x + 3  

 Tentukan pula titik potong sumbu-x, titik potong sumbu-y, serta  

koordinat titik puncaknya pada grafik.


\>plot2d("x^2 - 4\*x + 3", -2, 6, grid=6, color=blue, thickness=2, title="Grafik Fungsi Kuadrat f(x) = x^2 - 4x + 3", xl="x", yl="y"); ...  
\>  
\>plot2d([1, 3, 0, 2], [0, 0, 3, -1], \>points, style="o#", color=red, \>add); ...  
\>  
\>label("(1,0)", 1, 0, pos="br", offset=10); ...  
\>  
\>label("(3,0)", 3, 0, pos="bl", offset=10); ...  
\>  
\>label("(0,3)", 0, 3, pos="cl", offset=10); ...  
\>  
\>label("Titik Puncak (2,-1)", 2, -1, pos="tc", offset=15):


![images/EMT4Plot2D-153.png](images/EMT4Plot2D-153.png)

Penjelasan Hasil Output:


Kurva berbentuk parabola terbuka ke atas berwarna biru dengan
koefisien x^2 positif.


Titik-titik merah menunjukkan fitur utama grafik: kurva memotong
sumbu-x di (1,0) dan (3,0), memotong sumbu-y di (0,3), serta mencapai
nilai minimum global di titik puncak (2,-1).


Contoh 2: Trigonometri - Amplitudo dan Pergeseran Fase


  Soal:  

 Gambarkan dalam satu bidang koordinat pada interval [0, 2\pi] kedua  

fungsi trigonometri berikut:


 latex: y_1 = \sin(x) \quad \text{dan} \quad y_2 = 2\sin\left(x -  

\frac{\pi}{3}\right)


 Bandingkan perubahan amplitudo dan pergeseran fasenya.  

\>aspect(1.8); ...  
\>  
\>plot2d(["sin(x)", "2\*sin(x - pi/3)"], 0, 2\*pi, -2.5, 2.5, grid=6, color=[black, red], style=["--", "-"], thickness=[1, 2], xl="x (radian)", yl="y"); ...  
\>  
\>labelbox(["y1 = sin(x)", "y2 = 2 sin(x - pi/3)"], styles=["--", "-"], colors=[black, red], x=0.85, y=0.15):


![images/EMT4Plot2D-154.png](images/EMT4Plot2D-154.png)

\>aspect();


Penjelasan Hasil Output:


 Grafik menampilkan dua gelombang sinusoidal. Kurva hitam putus-putus  

adalah fungsi dasar y1 dengan amplitudo 1 (rentang y dari -1 hingga
1).


 Kurva merah solid adalah fungsi y2 yang mengalami peregangan vertikal  

sehingga amplitudonya menjadi 2 (rentang y dari -2 hingga 2) dan
bergeser ke kanan (pergeseran fase) sejauh \pi/3 satuan radian.


Contoh 3: Kalkulus Diferensial - Titik Ekstrem Lokal dan Garis
Singgung


 Soal:  

 Diberikan fungsi polinomial berderajat tiga:  

 latex: f(x) = x^3 - 3x^2 + 2  

 Gambarlah grafik fungsi f(x) beserta fungsi turunannya f'(x) pada  

interval [-1, 3], serta tandai titik maksimum lokal dan minimum
lokalnya.


\>function f(x) &= x^3 - 3\*x^2 + 2;

\>plot2d(f, -1, 3, -3, 4, grid=6, color=blue, thickness=2, xl="x", yl="y"); ...  
\>  
\>plot2d(&diff(f(x), x), \>add, color=red, style="--", thickness=1.5); ...  
\>  
\>plot2d([0, 2], [f(0), f(2)], \>points, style="o#", color=black, \>add); ...  
\>  
\>label("Maks Lokal (0,2)", 0, 2, pos="bc", offset=12); ...  
\>  
\>label("Min Lokal (2,-2)", 2, -2, pos="tc", offset=12); ...  
\>  
\>labelbox(["f(x) = x^3 - 3x^2 + 2", "f'(x) = 3x^2 - 6x"], styles=["-", "--"], colors=[blue, red], x=0.45, y=0.15):


![images/EMT4Plot2D-155.png](images/EMT4Plot2D-155.png)

Penjelasan Hasil Output:


 Kurva biru menunjukkan fungsi kubik f(x), sedangkan parabola merah  

putus-putus adalah turunan pertamanya f'(x).


 Terlihat jelas hubungan kalkulus di antara keduanya: tepat saat kurva  

turunan f'(x) memotong sumbu-x (bernilai nol) di x = 0 dan x = 2,
kurva asli f(x) mencapai titik stasioner, yaitu maksimum lokal di
(0,2) dan minimum lokal di (2,-2).


 Contoh 4: Kalkulus Integral - Daerah di Antara Dua Kurva  

  Soal:  
  Sketsalah daerah tertutup yang dibatasi oleh kurva parabola dan  

garis lurus berikut:


  latex: y = 4 - x^2 \quad \text{dan} \quad y = x + 2


  Arsirlah daerah di antara kedua kurva tersebut pada interval
perpotongannya [-2, 1].


\>x = linspace(-2, 1, 200);

\>y\_atas = 4 - x^2;


    Variable y not found!
    Error in:
    y_atas = 4 - x^2; ...
           ^

\>y\_bawah = x + 2;


    Variable y not found!
    Error in:
    y_bawah = x + 2; ...
            ^

\>plot2d(["4 - x^2", "x + 2"], -3, 2.5, -1, 5, grid=6, color=[blue, red], thickness=2, xl="x", yl="y"); ...  
\>  
\>plot2d([x, fliplr(x)], [y\_atas, fliplr(y\_bawah)], \>filled, style="/", fillcolor=lightblue, <outline, \>add); ...  
\>  
\>plot2d([-2, 1], [0, 3], \>points, style="o#", color=black, \>add); ...  
\>  
\>label("(-2,0)", -2, 0, pos="br", offset=10); ...  
\>  
\>label("(1,3)", 1, 3, pos="cl", offset=10):


![images/EMT4Plot2D-156.png](images/EMT4Plot2D-156.png)

Penjelasan Hasil Output:


  Grafik memperlihatkan kurva parabola terbuka ke bawah y = 4 - x^2
(biru) dan garis miring y = x + 2 (merah) yang berpotongan tepat di
dua titik, yaitu (-2,0) dan (1,3).


  Area berarsir biru muda di antara kedua batas tersebut
merepresentasikan luas daerah yang dihitung oleh integral tentu
\int_{-2}^{1} ((4 - x^2) - (x + 2)) dx.


# Rujukan Lengkap Fungsi plot2d()

  function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..  
  logplot, grid, frame, framecolor, square, color, thickness, style, ..  
  auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..  
  distribution, even, steps, own, adaptive, hue, level, contour,  ..  
  nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..  
  contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..  
  cgrid, vertical, smaller, dl, niveau, levels)  

Fungsi plot serbaguna untuk plot pada bidang datar (plot 2D). Fungsi ini dapat membuat
plot fungsi satu variabel, plot data, kurva pada bidang datar, plot batang, kisi bilangan
kompleks, serta plot implisit fungsi dua variabel.


Parameter




x,y       : persamaan, fungsi, atau vektor data


a,b,c,d   : Area plot (bawaan a=-2,b=2)


r         : jika r diatur, maka a=cx-r, b=cx+r, c=cy-r, d=cy+r


            r dapat berupa vektor [rx,ry] atau vektor [rx1,rx2,ry1,ry2].


xmin,xmax : rentang parameter untuk kurva


auto      : Menentukan rentang-y secara otomatis (bawaan)


square    : jika true, mencoba mempertahankan rentang x-y berbentuk persegi


n         : jumlah interval (bawaannya adaptif)


grid      : 0 = tanpa kisi dan label,


            1 = hanya sumbu,


            2 = kisi normal (lihat di bawah untuk jumlah garis kisi)


            3 = sumbu di dalam


            4 = tanpa kisi


            5 = kisi penuh termasuk margin


            6 = tanda skala pada bingkai


            7 = hanya sumbu


            8 = hanya sumbu, sub-tanda skala


frame     : 0 = tanpa bingkai


framecolor: warna bingkai dan kisi


margin    : angka antara 0 dan 0.4 untuk margin di sekitar plot


color     : Warna kurva. Jika berupa vektor warna,


            akan digunakan untuk setiap baris matriks plot. Dalam kasus


            plot titik, ini harus berupa vektor kolom. Jika vektor baris atau


            matriks warna penuh digunakan untuk plot titik, warna tersebut akan digunakan


            untuk setiap titik data.


thickness : ketebalan garis untuk kurva


            Nilai ini dapat kurang dari 1 untuk garis yang sangat tipis.


style     : Gaya plot untuk garis, penanda, dan isian.


            Untuk titik gunakan


            "[]", "&lt;&gt;", ".", "..", "...",


            "*", "+", "|", "-", "o"


            "[]#", "&lt;&gt;#", "o#" (bentuk terisi)


            "[]w", "&lt;&gt;w", "ow" (tidak transparan)


            Untuk garis gunakan


            "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"


            Untuk poligon terisi atau plot batang gunakan


            "#", "#O", "O", "/", "\", "\/",


            "+", "|", "-", "t"


points    : memplot titik-titik tunggal alih-alih segmen garis


addpoints : jika true, memplot segmen garis sekaligus titik-titiknya


add       : menambahkan plot ke plot yang sudah ada


user      : mengaktifkan interaksi pengguna untuk fungsi


delta     : ukuran langkah untuk interaksi pengguna


bar       : plot batang (x adalah batas interval, y adalah nilai interval)


histogram : memplot frekuensi x dalam n subinterval


distribution=n : memplot distribusi x dengan n subinterval


even      : menggunakan nilai bilangan bulat untuk histogram otomatis.


steps     : memplot fungsi sebagai fungsi tangga (steps=1,2)


adaptive  : menggunakan plot adaptif (n adalah jumlah langkah minimal)


level     : memplot garis ketinggian dari fungsi implisit dua variabel


outline   : menggambar batas dari rentang level.




Jika nilai level adalah matriks 2xn, rentang level akan digambar


dalam warna tersebut menggunakan gaya isian yang diberikan. Jika outline bernilai true,


batasnya akan digambar dalam warna kontur. Dengan fitur ini, daerah


f(x,y) di antara batas-batas tertentu dapat ditandai.




hue       : menambahkan warna rona (hue) pada plot level untuk menunjukkan nilai


            fungsi


contour   : Menggunakan plot level dengan level otomatis


nc        : jumlah garis level otomatis


title     : judul plot (bawaan "")


xl, yl    : label untuk sumbu-x dan sumbu-y


smaller   : jika &gt;0, akan ada lebih banyak ruang di sebelah kiri untuk label.


vertical  :


  Mengaktifkan atau menonaktifkan label vertikal. Ini mengubah variabel global


  verticallabels secara lokal untuk satu plot. Nilai 1 hanya mengatur teks


  vertikal, nilai 2 menggunakan label angka vertikal pada sumbu-y.


filled    : mengisi area plot dari sebuah kurva


fillcolor : warna isian untuk batang dan kurva terisi


outline   : batas untuk poligon terisi


logplot   : mengatur plot logaritmik


            1 = logplot pada y,


            2 = logplot pada xy,


            3 = logplot pada x


own       :


  Sebuah string yang menunjuk ke rutin plot buatan sendiri. Dengan &gt;user, Anda mendapatkan


  interaksi pengguna yang sama seperti di plot2d. Rentangnya akan diatur


  sebelum setiap pemanggilan ke fungsi Anda.


maps      : memetakan ekspresi (0 lebih cepat), fungsi selalu dipetakan.


contourcolor : warna garis kontur


contourwidth : lebar garis kontur


clipping  : mengaktifkan/menonaktifkan pemotongan (clipping, bawaannya true)


title     :


  Dapat digunakan untuk mendeskripsikan plot. Judul akan muncul di atas


  plot. Selain itu, label untuk sumbu x dan y dapat ditambahkan dengan


  xl="string" atau yl="string". Label lain dapat ditambahkan dengan


  fungsi label() atau labelbox(). Judul dapat berupa string Unicode


  atau gambar dari rumus LaTeX.


cgrid     :


  Menentukan jumlah garis kisi untuk plot kisi kompleks.


  Harus merupakan pembagi dari ukuran matriks dikurangi 1 (jumlah


  subinterval). cgrid dapat berupa vektor [cx,cy].


Ikhtisar (Overview)


Fungsi ini dapat memplot:


* 
ekspresi, koleksi panggilan, atau fungsi satu variabel,

* 
kurva parametrik,

* 
data x terhadap data y,

* 
fungsi implisit,

* 
plot batang,

* 
kisi kompleks,

* 
poligon.


Jika fungsi atau ekspresi untuk xv diberikan, plot2d() akan menghitung


nilai-nilai dalam rentang yang diberikan menggunakan fungsi atau ekspresi tersebut.


Ekspresi harus berupa ekspresi dalam variabel x. Rentang harus


didefinisikan pada parameter a dan b kecuali jika rentang bawaan


[-2,2] yang akan digunakan. Rentang-y akan dihitung secara otomatis,


kecuali c dan d ditentukan, atau jari-jari r, yang menghasilkan rentang


[-r,r] untuk x dan y. Untuk plot fungsi, plot2d akan menggunakan


evaluasi adaptif dari fungsi secara bawaan. Untuk mempercepat


plot bagi fungsi yang rumit, matikan fitur ini dengan &lt;adaptive, dan


secara opsional kurangi jumlah interval n. Selain itu, plot2d()


secara bawaan akan menggunakan pemetaan (mapping). Artinya, fungsi ini akan menghitung plot


elemen demi elemen. Jika ekspresi atau fungsi Anda dapat menangani


vektor x, Anda dapat mematikannya dengan &lt;maps untuk evaluasi yang lebih cepat.


Perhatikan bahwa plot adaptif selalu dihitung elemen demi elemen. 


Jika fungsi atau ekspresi untuk xv dan yv keduanya ditentukan,


plot2d() akan menghitung kurva dengan nilai xv sebagai koordinat-x


dan nilai yv sebagai koordinat-y. Dalam kasus ini, rentang harus


didefinisikan untuk parameter menggunakan xmin, xmax. Ekspresi yang terdapat


di dalam string harus selalu berupa ekspresi dalam variabel parameter x.


