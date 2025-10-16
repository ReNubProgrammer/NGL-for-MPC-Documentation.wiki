<table>
<thead>
        <tr>
            <th colspan=2 align="left">Table of Contents</th>
        </tr>
        <tr>
           <th>Chapters</th>
           <th>Subchapters</th>
        </tr>
    </thead>
    <tbody>
    <!--- Balance Position --->
        <tr>
            <td rowspan=2>Balance Position</td>
            <td>Item1</td>
        </tr>
        <tr>
            <td>Item2</td>
        </tr>
    <!--- Odometry --->
        <tr>
            <td rowspan=3>Odometry</td>
            <td>Item1</td>
        </tr>
        <tr>
            <td>Item2</td>
        </tr>
        <tr>
            <td>Item3</td>
        </tr>
    <!--- Image Processing --->
        <tr>
            <td rowspan=2>Image Processing</td>
            <td>Item1</td>
        </tr>
        <tr>
            <td>Item2</td>
        </tr>
    <!--- Image Processing --->
        <tr>
            <td>Object Manipulator</td>
            <td>Item1</td>
        </tr>
    </tbody>
</table>

<details>

<summary> <h1>Tips for collapsed sections</h1> </summary>

### You can add a header

You can add text within a collapsed section.

You can add an image or a code block, too.

```ruby
   puts "Hello World"
```

</details>

<a name="fungsi-kerja"/>

## Introduction
Fungsi robot berisi berbagai perintah yang dapat menjalankan dan mendapatkan data dari berbagai peripheral robot, seperti gerakan, sensor, dan aktuator.

<a name="move"/>

## A. Move
Move merupakan perintah yang dibuat untuk menggerakkan robot berdasarkan jarak. Satuan setiap nilai yang diberikan adalah centimeter (cm).
Pergerakan robot dibagi menjadi 3 gerakan (Axis) yang berkaitan dengan koordinat kartesius: x (maju/mundur), y (kanan/kiri), dan w (omega untuk rotasi).

<br>
Untuk menentukan nilai positif atau negatif, letakkan robot di tengah koordinat kartesius di mana bagian depan sejajar dengan sumbu x positif. Nilai x positif untuk maju, negatif untuk mundur; y positif untuk kanan, negatif untuk kiri; w negatif untuk rotasi searah jarum jam.

**1. Syntax:**  
```
move xvalue yvalue wvalue
```
Penjelasan:
<br>
```value``` - Jarak yang akan ditempuh oleh robot (cm).
<br>
**2. Example:**
```

```
Penjelasan:
<br>
Program diatas digunakan untuk ...
<br>

<a name="movesens"/>

## B. Movesens

Movesens merupakan perintah yang akan menggerakkan robot dan berhenti jika parameter exit yang dipilih sudah memenuhi nilainya. Robot bergerak berdasarkan satuan kecepatan (cm/s) dan hanya untuk sumbu x dan y.

**1. Syntax:** 
```
movesens xvalue yvalue parameter exit
```

Penjelasan:
<br>
`value` - Kecepatan yang akan diberikan ke robot (cm/s).  
`parameter` - Peripheral yang digunakan, e.g., `d5` untuk sensor jarak ke-5 atau `l2` untuk sensor garis ke-2.  
`exit` - Nilai syarat berakhirnya perintah, e.g., jarak (cm) untuk sensor jarak atau bilangan biner (0/1) untuk sensor garis.
<br>
**2. Example:**
```

```
Penjelasan:
<br>
Program diatas digunakan untuk ...
<br>

<a name="movevel"/>

## C. Movevel

Mirip dengan Move, tapi berdasarkan kecepatan (bukan jarak).

**1. Syntax:**
```
movevel xvalue yvalue wvalue
```
Penjelasan:
<br> 
`value` - Kecepatan di sumbu x, y, dan w (cm/s).
<br>
**2. Example:**
```

```
Penjelasan:
<br>
Program diatas digunakan untuk ...
<br>

<a name="fklift"/>

## D. Fklift

Mengendalikan forklift atau aktuator terkait (z untuk ketinggian, p untuk pergelangan, g untuk gripper, m untuk magazine).

**1. Syntax:**  
```
fklift zvalue pvalue gvalue mvalue
```

Penjelasan:
<br> 
`zvalue` - Ketinggian forklift (mm, 0-315).  
`pvalue` - Sudut pergelangan (derajat, -90 hingga 90).  
`gvalue` - Sudut gripper (derajat, -90 hingga 90).  
`mvalue` - Posisi magazine (derajat, 0-130).
<br>
**2. Example:**
```

```
Penjelasan:
<br>
Program diatas digunakan untuk ...
<br>

<a name="linefol"/>

## E. Linefol

Membuat robot mengikuti garis menggunakan sensor garis.

**1. Syntax:**  
```
linefol xvalue parameter exit
```
<br>
Penjelasan:
<br>
`xvalue` - Kecepatan (cm/s).
`parameter` - Sensor yang digunakan, e.g., `ds` untuk sensor jarak depan.
`exit` - Nilai akhir untuk berhenti.
<br>

**2. Example:**
```

```
Penjelasan:
<br>
Program diatas digunakan untuk ...
<br>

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


