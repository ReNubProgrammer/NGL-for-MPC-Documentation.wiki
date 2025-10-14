<table>
    <thead>
        <tr>
            <th>Layer 1</th>
            <th>Layer 2</th>
            <th>Layer 3</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4>L1 Name</td>
            <td rowspan=2>L2 Name A</td>
            <td>L3 Name A</td>
        </tr>
        <tr>
            <td>L3 Name B</td>
        </tr>
        <tr>
            <td rowspan=2>L2 Name B</td>
            <td>L3 Name C</td>
        </tr>
        <tr>
            <td>L3 Name D</td>
        </tr>
    </tbody>
</table>


| Table of Contents | |
|:---|---|
| [Fungsi Kerja](#fungsi-kerja)   | |
| [A. Call](#call) | |
| [B. Delay](#delay)  | | 
| [C. Stop](#stop) | |
| [D. Jump](#jump) | |
| [Fungsi Robot](#fungsi-robot) | |
| [A. Move](#move) | |
| [B. Movesens](#movesens) | |
| [C. Movevel](#movevel) | |
| [D. Fklift](#fklift) | |
| [E. Linefol](#linefol) | |
| [F. Bal](#bal) | |
| [G. Balref](#balref) | |
| [H. Scan](#scan) | |
| [I. Color](#color) | |
| [J. Rstheading](#rstheading) |

Welcome to the NGL-for-MPC-Documentation wiki!

<a name="fungsi-kerja"/>

# 1. Fungsi Kerja

Fungsi kerja mencakup perintah untuk mengelola alur program, seperti pemanggilan fungsi, jeda waktu, penghentian, dan lompat ke label. Ini digunakan untuk mengontrol eksekusi program di NGL.

<a name="call"/>

## A. Call

### Memanggil sebuah fungsi yang terdapat pada "Program Entry" untuk dijalankan. Perintah ini dapat dilakukan di dalam fungsi manapun.

***

## Syntax:  
>`call namafungsi`

### Penjelasan: 
**namafungsi** - Nama dari sebuah fungsi yang terdapat di "Function Name" pada "Program Entry".

***

<a name="delay"/>

## B. Delay

### Memberikan jeda waktu pada suatu program dalam satuan mikrosekon (ms).

***

## Syntax:  
>`delay parameter`

### Penjelasan: 
**parameter** - Diinputkan dengan sebuah nilai atau variabel.

***

<a name="stop"/>

## C. Stop

### Memberhentikan keseluruhan program NGL di LabVIEW.

***

## Syntax:  
> // Blok program  
>> `stop`

***

<a name="jump"/>

## D. Jump

### Melakukan lompat ke label tertentu dalam program untuk pengulangan tanpa kondisi.

***

## Syntax:  
>`label: //Blok program`  
>> `jump label`

### Penjelasan: 
**label** - Nama label sebagai tanda lompat.

***

<a name="fungsi-robot"/>

# 2. Fungsi Robot

Fungsi robot berisi berbagai perintah yang dapat menjalankan dan mendapatkan data dari berbagai peripheral robot, seperti gerakan, sensor, dan aktuator.

<a name="move"/>

## A. Move

### Move merupakan perintah yang dibuat untuk menggerakkan robot berdasarkan jarak. Satuan setiap nilai yang diberikan adalah centimeter (cm).

### Pergerakan robot dibagi menjadi 3 gerakan (Axis) yang berkaitan dengan koordinat kartesius: x (maju/mundur), y (kanan/kiri), dan w (omega untuk rotasi).

### Untuk menentukan nilai positif atau negatif, letakkan robot di tengah koordinat kartesius di mana bagian depan sejajar dengan sumbu x positif. Nilai x positif untuk maju, negatif untuk mundur; y positif untuk kanan, negatif untuk kiri; w negatif untuk rotasi searah jarum jam.

***

## Syntax:  
>`move xvalue yvalue wvalue`

### Penjelasan: 
**value** - Jarak yang akan ditempuh oleh robot (cm).

***

<a name="movesens"/>

## B. Movesens

### Movesens merupakan perintah yang akan menggerakkan robot dan berhenti jika parameter exit yang dipilih sudah memenuhi nilainya. Robot bergerak berdasarkan satuan kecepatan (cm/s) dan hanya untuk sumbu x dan y.

***

## Syntax:  
>`movesens xvalue yvalue parameter exit`

### Penjelasan: 
**value** - Kecepatan yang akan diberikan ke robot (cm/s).  
**parameter** - Peripheral yang digunakan, e.g., `d5` untuk sensor jarak ke-5 atau `l2` untuk sensor garis ke-2.  
**exit** - Nilai syarat berakhirnya perintah, e.g., jarak (cm) untuk sensor jarak atau bilangan biner (0/1) untuk sensor garis.

***

<a name="movevel"/>

## C. Movevel

### Mirip dengan Move, tapi berdasarkan kecepatan (bukan jarak).

***

## Syntax:  
>`movevel xvalue yvalue wvalue`

### Penjelasan: 
**value** - Kecepatan di sumbu x, y, dan w (cm/s).

***

<a name="fklift"/>

## D. Fklift

### Mengendalikan forklift atau aktuator terkait (z untuk ketinggian, p untuk pergelangan, g untuk gripper, m untuk magazine).

***

## Syntax:  
>`fklift zvalue pvalue gvalue mvalue`

### Penjelasan: 
**zvalue** - Ketinggian forklift (mm, 0-315).  
**pvalue** - Sudut pergelangan (derajat, -90 hingga 90).  
**gvalue** - Sudut gripper (derajat, -90 hingga 90).  
**mvalue** - Posisi magazine (derajat, 0-130).

***

<a name="linefol"/>

## E. Linefol

### Membuat robot mengikuti garis menggunakan sensor garis.

***

## Syntax:  
>`linefol xvalue parameter exit`

### Penjelasan: 
**xvalue** - Kecepatan (cm/s).  
**parameter** - Sensor yang digunakan, e.g., `ds` untuk sensor jarak depan.  
**exit** - Nilai akhir untuk berhenti.

***

<a name="bal"/>

## F. Bal

### Menyeimbangkan posisi robot terhadap dinding atau obstacle menggunakan sensor.

***

## Syntax:  
>`bal parameter offset`

### Penjelasan: 
**parameter** - Arah, e.g., `back`, `left`, atau kombinasi seperti `backleft`.  
**offset** - Penyesuaian jarak (positif/negatif).

***

<a name="balref"/>

## G. Balref

### Menyeimbangkan arah hadap robot untuk akurasi gerakan, menggunakan sensor jarak dan IMU.

***

## Syntax:  
>`balref parameter offset`

### Penjelasan: 
**parameter** - Arah, e.g., `back`, `left`.  
**offset** - Penyesuaian jarak.

***

<a name="scan"/>

## H. Scan

### Membaca data dari barcode atau QR code dengan preset format.

***

## Syntax:  
>`scan :n varroom varobj varorder`

### Penjelasan: 
**:n** - Format QR, e.g., `:1`.  
**varroom**, **varobj**, **varorder** - Variabel untuk menyimpan data ruangan, objek, dan order.

***

<a name="color"/>

## I. Color

### Mendeteksi warna menggunakan sensor.

***

## Syntax:  
>`color variable`

### Penjelasan: 
**variable** - Nama variabel untuk menyimpan data warna.

***

<a name="rstheading"/>

## J. Rstheading

### Mengatur ulang arah hadap robot berdasarkan posisi saat ini.

***

## Syntax:  
>`rstheading`

### Penjelasan: 
Mengatur arah hadap sekarang sebagai referensi baru.

---
