<h1>Image Processing</h1>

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
    <!--- Scan --->
        <tr>
            <td rowspan=3>Object Detection</td>
            <td><a href="#a-qr-detection">QR Detection</a></td>
        </tr>
        <tr>
            <td><a href="#b-scan-table-5x5">Table 5x5</a></td>
        </tr>
        <tr>
            <td><a href="#c-scan-table-1x3">Table 1x3</a></td>
        </tr>
    <!--- Color --->
        <tr>
            <td rowspan=2>Color Detection</td>
            <td><a href="#a-one-object-color">Single Object Color</a></td>
        </tr>
        <tr>
            <td><a href="#b-multi-object-color">Multi Object Color </a></td>
        </tr>
    </tbody>
</table>

## Introduction
...

## Object Detection

Membaca data dari barcode atau QR code dengan preset format, ada beberapa format yang telah ditentukan diantaranya:

### A. QR Detection

**1. Syntax**  
```
scan :3 varroom varobj varorder
```
**Penjelasan**

- `:3`- Format QR 
- `varroom`, `varobj`, `varorder` - Variabel untuk menyimpan data ruangan, objek, dan order.

### B. Scan Table 5x5

(Upcoming)

### C. Scan Table 1x3

(Upcoming)

<h2></h2>

## Color Detection (Unfinished)
Mendeteksi warna menggunakan sensor

### A. One Object Color
**1. Syntax**  
```
color variable
```
**Penjelasan**

- `variable` - Nama variabel untuk menyimpan data warna.

### B. Multi Object Color
(Upcoming)