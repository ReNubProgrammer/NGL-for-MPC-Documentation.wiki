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
    <!--- Odometry --->
        <tr>
            <td rowspan=3>Odometry</td>
            <td><a href="#move-by-distance">Move by Distance</a></td>
        </tr>
        <tr>
            <td><a href="#move-until-sensor-activated">Move until Sensor Activated</a></td>
        </tr>
        <tr>
            <td><a href="#move-with-velocity-without-distance">Move by Velocity</a></td>
        </tr>
    <!--- Balance Position --->
        <tr>
            <td rowspan=3>Balance Position</td>
            <td><a href="#balance-the-robot">Balance the Robot</a></td>
        </tr>
        <tr>
            <td><a href="#balance-for-further-reference">Balance for Further Reference</a></td>
        </tr>
        <tr>
            <td><a href="#reset-the-robot-heading">Reset the Robot Heading</a></td>
        </tr>
    <!--- Image Processing --->
        <tr>
            <td rowspan=2>Object Manipulator</td>
            <td><a href="#forklift">Forklift</a></td>
        </tr>
        <tr>
            <td><a href="#line-following">Line Following</a></td>
        </tr>
    </tbody>
</table>

# Introduction

Fungsi robot berisi berbagai perintah yang dapat menjalankan dan mendapatkan data dari berbagai peripheral robot, seperti gerakan, sensor, dan aktuator.

<details>
    <summary>
        <h1>Odometry</h1>
    </summary>

## Move by Distance
Move merupakan perintah yang dibuat untuk menggerakkan robot berdasarkan jarak. Satuan setiap nilai yang diberikan adalah centimeter (cm).

Pergerakan robot dibagi menjadi 3 gerakan (_Axis_) yang berkaitan dengan koordinat kartesius: 
1. $x$ (maju/mundur), 
2. $y$ (kanan/kiri), 
3. $\omega$ (omega untuk rotasi).

Untuk menentukan nilai positif atau negatif dapat melakukan dengan instruksi berikut:
1. Letakkan robot di tengah koordinat kartesius
2. Arahkan robot kebagian depan sejajar dengan sumbu $x$ positif. 
3. Maka dapat didapat bahwa : 
   - Nilai $x$ positif untuk maju, negatif untuk mundur; 
   - $y$ positif untuk kanan, negatif untuk kiri; 
   - $\omega$ negatif untuk rotasi searah jarum jam, kanan berlawanan arah jarum jam.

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
move x60 
move y-25
move x-60 y25 w-180
```

Penjelasan:
<br>
Program diatas digunakan untuk menggerakan robot ke depan 60cm, lalu bergerak ke kanan 25cm tanpa merubah arah hadap robot, dan kembali ke posisi semula secara diagonal dan menghadap arah robot 180° ke belakang. 
<br>

## Move until Sensor Activated

Movesens merupakan perintah yang akan menggerakkan robot dan berhenti jika parameter exit yang dipilih sudah memenuhi nilainya. Robot bergerak berdasarkan satuan kecepatan (cm/s) dan hanya untuk sumbu x dan y.

**1. Syntax:**

```
movesens xvalue yvalue parameter exit
```

Penjelasan:
<br>
- `value` - Kecepatan yang akan diberikan ke robot (cm/s).  
- `parameter` - Peripheral yang digunakan, yaitu sensor jarak dengan `dn` dan sensor garis `ln`. Bisa merubah `n` dengan urutan sensor yang diinginkan.  
- `exit` - Nilai syarat berakhirnya perintah, e.g., jarak (cm) untuk sensor jarak atau sejumlah garis yang ingin dituju (bilangan bulat) untuk sensor garis.
<br>

**2. Example:**

```
movesens x5 d0 15
movesens y-15 l3 2 
```

Penjelasan:
<br>
Program diatas digunakan untuk menggerakan robot ke depan dengan kecepatan 5cm/s, dan akan berhenti ketika sensor 0 sudah menyentuh nilai jarak 15cm. Lalu, robot bergerak ke kanan dengan kecepatan 15cm/s, dan berhenti jika sensor garis ke 4 sudah melewati 2 garis hitam.
<br>

## Move with Velocity without Distance

Mirip dengan Move, tapi berdasarkan kecepatan (bukan jarak).

**1. Syntax:**

```
delay parameter
movevel xvalue yvalue wvalue
```

Penjelasan:
<br>
`parameter` - Diinputkan dengan sebuah nilai atau variable
`value` - Kecepatan di sumbu x, y, dan w (cm/s).
<br>

**2. Example:**

```
delay 2000
 movevel x20
delay 1000
 movevel y-15 
```

Penjelasan:
<br>
Program diatas digunakan untuk menggerakan robot ke depan dengan kecepatan 20cm/s selama 2 detik. Lalu, robot bergerak ke kanan 15cm/s selama 1 detik.
<br>

<br>

---

</details>

<details>
    <summary> <h1>Balance Position</h1></summary>

## Balance the Robot

Mendekatkan posisi robot dengan jarak terhadap dinding atau obstacle menggunakan sensor

**1. Syntax**  
```
bal parameter offset
```
**Penjelasan**
- ``parameter`` - Arah, e.g., `back`, `left`, atau kombinasi seperti `backleft`.  
- ``offset`` (optional) - Penyesuaian jarak (positif/negatif).


**2. Example:**

```
bal back
 delay 1000
bal right
 delay 1000
bal backleft
 delay 1000
```

Penjelasan:
<br>
Program diatas digunakan untuk mendekatkan robot terhadap dinding belakang, lalu dinding kanan, dan kembali mendekatkan robot terhadap dinding belakang dan kiri.
<br>

## Balance for Further Reference

Menyeimbangkan arah hadap robot untuk akurasi gerakan, menggunakan sensor jarak dan IMU

**1. Syntax**  
```
balref parameter offset
```

**Penjelasan**
- `parameter` - Arah, e.g., `back`, `left`.  
- `offset` - Penyesuaian jarak.

**2. Example:**

```
balref backleft
```

Penjelasan:
<br>
Program diatas digunakan untuk menyeimbangkan/mensejajarkan posisi arah hadap robot dengan acuan dinding belakang dan kiri.


## Reset the Robot Heading
Mengatur ulang arah hadap robot berdasarkan posisi saat ini

**1. Syntax**  
```
rstheading
```
**Penjelasan**
- `rstheading` - Mengatur arah hadap sekarang sebagai referensi baru.

**2. Example:**

```
rstheading
```

Penjelasan:
<br>
Program diatas digunakan untuk mengatur titik/derajat arah hadap robot saat ini sebagai titik arah hadap robot baru
<br>

---
</details>

<details>
    <summary> <h1>Object Manipulator</h1></summary>

## Forklift

Mengendalikan forklift atau aktuator terkait (`z` untuk ketinggian, `p` untuk pergelangan, `g` untuk gripper, `r` untuk Rotasi).

**1. Syntax:**  

```
fklift zvalue pvalue gvalue rvalue
```

Penjelasan:
- `zvalue` - Ketinggian forklift (mm, 0-315).  
- `pvalue` - Sudut pergelangan (-90° hingga 90°).  
- `gvalue` - Sudut gripper (-90° hingga 90°).  
- `rvalue` - Posisi rotasi (-45° hingga 90°).

**2. Example:**

```
fklift z300 p0 g180 r0
fklift z100
fklift g40 
fklift z200
```

Penjelasan:
<br>
Program diatas digunakan untuk menggerakan forklift ke posisi aman , lalu turun diketinggian 10cm dari lantai, dan menjapit benda kerja, lalu diangkat hingga 20cm diatas lantai
<br>

## Magazine

Program ini berfungsi mengendalikan posisi Storage yang terpasang pada Robot MPC v.4.

**1. Syntax:**  

```
mag rvalue lvalue 
```

Penjelasan:
- `rvalue` - posisi Panjang Magazine Kanan (mm, 0-250).  
- `lvalue` - posisi Panjang Magazine Kiri (mm, 0-250).  

**2. Example:**

```
mag r100 l100
```

Penjelasan:
<br>
Program diatas digunakan untuk menggerakan magazine kanan dan kiri pada titik koordinat 10cm
<br>

## Line Following

Membuat robot mengikuti garis menggunakan sensor garis.

**1. Syntax:**  

```
 linefol vvalue parameter exit.

 linefolw vvalue parameter exit.
```
Penjelasan:
- `linefol` - Mengikuti garis tanpa mengubah arah robot
- `linefolw` - Mengikuti garis dengan merubah arah robot terhadap arah garis
- `vvalue` - Kecepatan (cm/s).
- `parameter` - Sensor yang digunakan, e.g., `ds` untuk sensor jarak depan.
- `exit` - Nilai akhir untuk berhenti.
<br>

**2. Example:**

```
linefol v5 ds 8
```

Penjelasan:
<br>
Program diatas digunakan untuk mengikuti garis dengan kecepatan robot 5cm/s,  dan berhenti jika sensor depan(0) sudah menyentuh nilai jarak 8cm
<br>

---

</details>