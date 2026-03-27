# 1. Fungsi Kerja

Fungsi kerja mencakup perintah untuk mengelola alur program, seperti pemanggilan fungsi, jeda waktu, penghentian, dan lompat ke label. Ini digunakan untuk mengontrol eksekusi program di NGL.

<a name="call"/>

## A. Call
### Memanggil sebuah fungsi yang terdapat pada "Program Entry" untuk dijalankan. Perintah ini dapat dilakukan di dalam fungsi manapun.

***

### Syntax:  
>`call namafungsi`

#### Penjelasan: 
**namafungsi** - Nama dari sebuah fungsi yang terdapat di "Function Name" pada "Program Entry".

***

<a name="delay"/>

## B. Delay

### Memberikan jeda waktu pada suatu program dalam satuan mikrosekon (ms).

***

### Syntax:  
>`delay parameter`

#### Penjelasan: 
**parameter** - Diinputkan dengan sebuah nilai atau variabel (1000ms = 1second). 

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
