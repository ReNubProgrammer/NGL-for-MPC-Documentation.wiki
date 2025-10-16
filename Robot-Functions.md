<h1>Robot Functions</h1> 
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

## Introduction

Fungsi robot berisi berbagai perintah yang dapat menjalankan dan mendapatkan data dari berbagai peripheral robot, seperti gerakan, sensor, dan aktuator.

<details>
    <summary>
        <h2>Odometry</h2>
    </summary>

### Move by Distance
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

```

Penjelasan:
<br>
Program diatas digunakan untuk ...
<br>

### Move until Sensor Activated

Movesens merupakan perintah yang akan menggerakkan robot dan berhenti jika parameter exit yang dipilih sudah memenuhi nilainya. Robot bergerak berdasarkan satuan kecepatan (cm/s) dan hanya untuk sumbu x dan y.

**1. Syntax:**

```
movesens xvalue yvalue parameter exit
```

Penjelasan:
<br>
- `value` - Kecepatan yang akan diberikan ke robot (cm/s).  
- `parameter` - Peripheral yang digunakan, yaitu sensor jarak dengan `dn` dan sensor garis `ln`. Bisa merubah `n` dengan urutan sensor yang diinginkan.  
- `exit` - Nilai syarat berakhirnya perintah, e.g., jarak (cm) untuk sensor jarak atau bilangan biner (0/1) untuk sensor garis.
<br>

**2. Example:**

```

```

Penjelasan:
<br>
Program diatas digunakan untuk ...
<br>

### Move with Velocity without Distance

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

<br>

---

</details>

<details>
    <summary> <h2>Balance Position</h2></summary>

### Balance the Robot

Menyeimbangkan posisi robot terhadap dinding atau obstacle menggunakan sensor

**1. Syntax**  
```
bal parameter offset
```
**Penjelasan**
- ``parameter`` - Arah, e.g., `back`, `left`, atau kombinasi seperti `backleft`.  
- ``offset`` (optional) - Penyesuaian jarak (positif/negatif).


**2. Example:**

```

```

Penjelasan:
<br>
Program diatas digunakan untuk ...
<br>

### Balance for Further Reference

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

```

Penjelasan:
<br>
Program diatas digunakan untuk ...


### Reset the Robot Heading
Mengatur ulang arah hadap robot berdasarkan posisi saat ini

**1. Syntax**  
```
rstheading
```
**Penjelasan**
- `rstheading` - Mengatur arah hadap sekarang sebagai referensi baru.

**2. Example:**

```

```

Penjelasan:
<br>
Program diatas digunakan untuk ...
<br>

---
</details>

<details>
    <summary> <h2>Object Manipulator</h2></summary>

### Forklift

Mengendalikan forklift atau aktuator terkait (`z` untuk ketinggian, `p` untuk pergelangan, `g` untuk gripper, `m` untuk magazine).

**1. Syntax:**  

```
fklift zvalue pvalue gvalue mvalue
```

Penjelasan:
- `zvalue` - Ketinggian forklift (mm, 0-315).  
- `pvalue` - Sudut pergelangan (-90° hingga 90°).  
- `gvalue` - Sudut gripper (-90° hingga 90°).  
- `mvalue` - Posisi magazine (0°-130°).

**2. Example:**

```

```

Penjelasan:
<br>
Program diatas digunakan untuk ...
<br>

### Line Following

Membuat robot mengikuti garis menggunakan sensor garis.

**1. Syntax:**  

```
linefol xvalue parameter exit
```
Penjelasan:

- `xvalue` - Kecepatan (cm/s).
- `parameter` - Sensor yang digunakan, e.g., `ds` untuk sensor jarak depan.
- `exit` - Nilai akhir untuk berhenti.
<br>

**2. Example:**

```

```

Penjelasan:
<br>
Program diatas digunakan untuk ...
<br>

---

</details>