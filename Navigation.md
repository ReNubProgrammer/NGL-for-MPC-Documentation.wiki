
[Fungsi Kerja](fungsi-kerja.html)

| Table of Contents |
|---|
| [Fungsi Kerja](#fungsi-kerja)   |
| [Call](#call) |
| [Delay](#delay)  | 
| [Stop](#stop) |  





Welcome to the NGL-for-MPC-Documentation wiki!
 <a name="fungsi-kerja"/>
# 1. Fungsi Kerja 


 <a name="call"/>

## A. Call


###  Memanggil Sebuah fungsi yang terdapat pada "Program Entry" untuk dijalankan. Perintah ini dapat dilakukan didalam fungsi manapun.

***

 ## Syntax :  

>`call namafungsi` 

  ### Penjelasan : 
**namafungsi** - Nama dari sebuah fungsi yang terdapat di "Function Name" pada "Program Entry"

***

<a name="delay"/>

 ## B. Delay


  ### Memberikan jeda waktu pada suatu program dalam satuan mikrosenkon (ms).

***

 ## Syntax :  
>`delay parameter`

  ### Penjelasan : 
**parameter** - Di inputkan dengan sebuah nilai atau variable 

***

<a name="stop"/>

 ## C. Stop

  ### Memberhentikan keseluruhan program NGL di LabView

***

 ## Syntax :  
> // Program
>> `stop`

# 2. Fungsi Robot 
 Fungsi robot berisi berbagia perintah yang dapat menjalankan dan mendapat data dari berbagai peripheral robot. 

## A. Move. 

### Move merupakan perintah yang dibuat untuk menggerakan robot berdasarkan jarak yang satuan setiap nilai yang diberikan adalah centimeter (cm).

### Pergerakan robot dibagi menjadi 3 gerakan (Axis) yang ada kaitannya dengan koordinat kartesius yaitu x,y, dan w (Ω | ω). Dimana x mewakili gerak maju mundur, y mewakili gerak kanan kiri dan w (omega) mewakili gerak rotasi.

### Untuk mengetahui nilai yang akan dimasukkan positif atau negatif, maka letakkan robot ditengah tengah koordinat kartesius dimana bagian depan robot sejajar dengan sumbu x positif. 

### Jika robot bergerak maju maka nilai x positf akan terlihat, jika bergerak mundur nilai negatif, begitu dengan sumbu y. Untuk gerakan rotasi atau omega robot akan menyesuaikan rotasi searah jarum jam untuk nilai negatif dan rotasi kearah yang berlawanan untuk nilai negatif.

 ## Syntax :  
>`move xvalue yvalue wvalue`
  ### Penjelasan : 
**value** - Jarak yang akan ditempuh oleh robot (cm) 

***

## B. movesens 

### Movesens merupakan perintah yang akan menggerakkan robot dan berhenti jika parameter exit yang dipilih sudah memenuhi nilainya. 
### Robot akan bergerak berdasarkan satuan kecepatan yaitu cm/s atau centimeter per second dan hanya bisa bergerak ke dua sumbu saja yaitu x dan y.

 ## Syntax : 
> `movesens xvalue yvalue wvalue parametar exit`
  ### Penjelasan : 
**value** - Kecepatan yang akan diberikan ke robot (cm/s).

**parameter** - Peripheral yang akan digunakan oleh robot untuk berhernti atau mengakhiri gerakan movesens. Peripheral tersebut adalah sensor jarak yang dideklarasikan dengan huruf d dan sensor garis yang dideklarasikan dengan huruf l(L). Untuk memilih sensor mana yang dipakai sebagai acuan maka dideklarasikan dengan angka setelah abjad. Contoh : d3, maka sensor yang dipakai adalah sensor jarak kelima. l2 maka sensor garis yang dipakai adalah sensor garis kedua. 

**exit** - Nilai yang ingin menjadi syarat berakhirnya perintah/fungsi movesens, jika menggunakann sensor jarak maka gunakan jarak (cm). Jika menggunakakan snsor garis maka gunakan bilangan biner 0 / 1.

