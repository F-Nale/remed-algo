---
date: 2026-12-28T10:18:00+07:00
title: "Raspberry Pi GPIO: LED & Pushbutton serta Flowing LEDs"
group: "Hardware & IoT Programming"
sorts: 36
terms: "programing"
owner: Muhamad Rayhan Athallah
description: "Dokumentasi lengkap pemrograman GPIO Raspberry Pi menggunakan Node.js dan modul onoff untuk mengontrol LED dengan tombol tekan (pushbutton) serta membuat efek lampu mengalir (flowing LEDs)."
---

## General

Pada Raspberry Pi, pin **GPIO (General Purpose Input/Output)** memungkinkan papan komputer mikro ini berinteraksi langsung dengan komponen elektronik eksternal seperti LED (*Light Emitting Diode*) dan tombol tekan (*pushbutton*). Dengan menggunakan **Node.js** dan pustaka eksternal `onoff`, pengembang dapat membaca sinyal input digital (seperti status tombol yang ditekan) serta mengirimkan sinyal output digital (seperti menyalakan atau mematikan LED).

Dokumentasi ini mencakup dua materi utama dari W3Schools:
1. **RasPi LED & Pushbutton**: Konsep dasar membaca input dari *pushbutton* untuk mengontrol nyala dan padamnya sebuah LED secara interaktif.
2. **RasPi Flowing LEDs**: Teknik mengontrol beberapa LED secara berurutan menggunakan *array* dan fungsi pewaktuan (*timer*) untuk menciptakan efek visual lampu yang menyala mengalir dari satu sisi ke sisi lain.

## Attribute

Berikut adalah atribut dan komponen utama yang digunakan dalam pemrograman GPIO Raspberry Pi dengan Node.js dan modul `onoff`:

* **`onoff` Module**: Pustaka Node.js yang digunakan untuk mengakses dan mengontrol pin GPIO pada sistem berbasis Linux seperti Raspberry Pi.
* **`new Gpio(pin, direction, edge)`**: Konstruktor untuk membuat objek GPIO baru.
  * `pin`: Nomor pin BCM (*Broadcom*) pada Raspberry Pi (contoh: `4`, `17`, `18`, dll.).
  * `direction`: Arah sinyal pin, dapat berupa `'in'` (input, misalnya untuk *pushbutton*) atau `'out'` (output, misalnya untuk LED).
  * `edge`: (Opsional, khusus input) Mendefinisikan pemicu interupsi seperti `'rising'`, `'falling'`, atau `'both'` (mendeteksi perubahan saat tombol ditekan dan dilepas).
* **`writeSync(value)`**: Menulis nilai digital secara sinkron ke pin output (`1` untuk menyala/HIGH, `0` untuk mati/LOW).
* **`readSync()`**: Membaca status digital saat ini dari pin GPIO (`1` atau `0`).
* **`watch(callback)`**: Mendengarkan perubahan status pada pin input (seperti saat tombol ditekan atau dilepas) secara asinkron.
* **`unexport()`**: Melepaskan sumber daya pin GPIO dari sistem operasi saat program selesai dijalankan atau dihentikan (`SIGINT`).
* **`setInterval()` & `clearInterval()`**: Fungsi bawaan JavaScript untuk menjalankan fungsi berulang kali dalam interval waktu tertentu (milidetik) dan menghentikannya, sangat berguna pada efek *Flowing LEDs*.

## Example

Berikut adalah kumpulan contoh kode (*code snippet*) dalam JavaScript (Node.js) untuk mengimplementasikan **LED & Pushbutton** serta **Flowing LEDs** pada Raspberry Pi.

### code snipet 1: Instalasi Modul `onoff` dan Inisialisasi Dasar

Sebelum menjalankan skrip, pastikan modul `onoff` telah terpasang pada direktori proyek melalui terminal Raspberry Pi.

```bash
npm install onoff
```

Inisialisasi dasar pin GPIO untuk satu LED (pin 4 sebagai output) dan satu *pushbutton* (pin 17 sebagai input):

```javascript
var Gpio = require('onoff').Gpio; // Mengimpor kelas Gpio dari modul onoff
var LED = new Gpio(4, 'out');     // Menggunakan GPIO 4 sebagai output untuk LED
var pushButton = new Gpio(17, 'in', 'both'); // Menggunakan GPIO 17 sebagai input dengan deteksi 'both'
```

### code snipet 2: Mengontrol LED dengan Pushbutton (Basic Watch)

Kode ini akan menyalakan LED ketika tombol ditekan dan mematikannya kembali ketika tombol dilepas dengan memanfaatkan metode `watch()`.

```javascript
var Gpio = require('onoff').Gpio;
var LED = new Gpio(4, 'out');
var pushButton = new Gpio(17, 'in', 'both');

pushButton.watch(function (err, value) {
  if (err) {
    console.error('Terjadi kesalahan:', err);
    return;
  }
  LED.writeSync(value); // Menyalakan/mematikan LED sesuai nilai input tombol (1 atau 0)
});

function unexportOnClose() {
  LED.writeSync(0);      // Mematikan LED sebelum keluar
  LED.unexport();        // Melepaskan pin LED
  pushButton.unexport(); // Melepaskan pin tombol
}

process.on('SIGINT', unexportOnClose); // Menangani penghentian program (Ctrl+C)
```

### code snipet 3: Inisialisasi Array LED untuk Flowing LEDs

Untuk membuat efek lampu mengalir, beberapa LED (misalnya 8 buah LED) diinisialisasi ke dalam sebuah *array* objek `Gpio`.

```javascript
var Gpio = require('onoff').Gpio;

var LED04 = new Gpio(4, 'out'),
    LED17 = new Gpio(17, 'out'),
    LED27 = new Gpio(27, 'out'),
    LED22 = new Gpio(22, 'out'),
    LED18 = new Gpio(18, 'out'),
    LED23 = new Gpio(23, 'out'),
    LED24 = new Gpio(24, 'out'),
    LED25 = new Gpio(25, 'out');

// Menyimpan seluruh objek LED ke dalam satu array
var leds = [LED04, LED17, LED27, LED22, LED18, LED23, LED24, LED25];
var indexCount = 0; // Indeks LED yang sedang aktif
var dir = "up";     // Arah aliran lampu ('up' atau 'down')
```

### code snipet 4: Efek Flowing LEDs Menggunakan `setInterval()`

Kode berikut menyalakan LED satu per satu secara bergantian dari kiri ke kanan (`up`) lalu berbalik arah dari kanan ke kiri (`down`) setiap 100 milidetik.

```javascript
var flowInterval = setInterval(flowingLeds, 100);

function flowingLeds() {
  leds.forEach(function(currentValue) {
    currentValue.writeSync(0); // Mematikan semua LED terlebih dahulu
  });

  if (indexCount == 0) dir = "up";             // Ubah arah ke atas di ujung awal
  if (indexCount >= leds.length - 1) dir = "down"; // Ubah arah ke bawah di ujung akhir

  leds[indexCount].writeSync(1); // Menyalakan LED pada indeks saat ini

  if (dir == "down") {
    indexCount--;
  } else {
    indexCount++;
  }
}
```

### code snipet 5: Membersihkan Resource GPIO pada Flowing LEDs

Kode lengkap untuk menghentikan efek *Flowing LEDs* secara aman setelah durasi tertentu (misalnya 10 detik) atau saat pengguna menekan `Ctrl+C`, sehingga tidak meninggalkan pin dalam kondisi aktif.

```javascript
function unexportOnClose() {
  clearInterval(flowInterval); // Menghentikan timer interval
  leds.forEach(function(currentValue) {
    currentValue.writeSync(0); // Memastikan semua LED mati
    currentValue.unexport();   // Melepaskan sumber daya setiap pin GPIO
  });
}

process.on('SIGINT', unexportOnClose);
```

## Compability

Berikut adalah tabel kompatibilitas teknologi dan komponen yang digunakan dalam dokumentasi RasPi LED, Pushbutton, dan Flowing LEDs:

| Komponen / Teknologi | Versi / Spesifikasi yang Didukung | Catatan Kompatibilitas |
| :--- | :--- | :--- |
| **Perangkat Keras** | Raspberry Pi 1, 2, 3, 4, Zero (40-pin GPIO) | Memerlukan penyesuaian nomor pin BCM (*Broadcom*) jika menggunakan model revisi lama (26-pin). |
| **Sistem Operasi** | Raspberry Pi OS (Raspbian) / Linux berbasis Debian | Modul `onoff` memanfaatkan antarmuka `/sys/class/gpio` pada kernel Linux. |
| **Runtime Environment** | Node.js (v10 ke atas) | Pastikan versi Node.js kompatibel dengan pustaka *native* yang digunakan `onoff`. |
| **Library / Modul** | `onoff` (via NPM) | Tidak berjalan langsung di Windows atau macOS karena ketergantungan pada antarmuka GPIO Linux. |
| **Komponen Elektronik** | LED 3mm/5mm, Resistor ($220\,\Omega$–$330\,\Omega$), Pushbutton 4-pin | Resistor wajib dipasang seri dengan LED untuk membatasi arus dan mencegah kerusakan pin 3.3V Pi. |

## Reference

- Refsnes Data. (n.d.). *Node.js and Raspberry Pi - LED & Pushbutton / Flowing LEDs*. W3Schools. https://www.w3schools.com/nodejs/nodejs_raspberrypi_led_pushbutton.asp
