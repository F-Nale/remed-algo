---
date: 2026-12-28T11:00:10+07:00
title: "CSS Tooltips, Image Styling, dan Image Modal"
group: "CSS UI Components"
sorts: 36
terms: "programing"
owner: Muhamad Rayhan Athallah
description: "Dokumentasi mengenai pembuatan tooltip beserta panahnya, teknik styling gambar dan efek hover overlay, serta implementasi image modal menggunakan HTML, CSS, dan sedikit JavaScript."
---

## General
Dalam pengembangan antarmuka web modern, penyajian informasi yang interaktif dan estetis sangat penting untuk meningkatkan pengalaman pengguna (*user experience*). CSS menyediakan berbagai properti tata letak, transisi, dan *pseudo-element* untuk membangun komponen visual tanpa bergantung sepenuhnya pada *library* eksternal.

- **CSS Tooltips** adalah teks informasi tambahan yang muncul secara otomatis saat pengguna mengarahkan kursor (*hover*) ke suatu elemen tertentu. Penambahan **Tooltip Arrows** (panah kecil) menggunakan *pseudo-element* `::after` dan trik `border` CSS membantu memperjelas elemen mana yang sedang dirujuk oleh tooltip tersebut.
- **CSS Image Styling** mencakup teknik memodifikasi tampilan gambar, seperti membulatkan sudut (*rounded corners*), membuat gambar responsif, serta menerapkan filter visual. Dengan menambahkan **Hover Overlays**, pengembang dapat menampilkan lapisan teks, warna, atau efek *zoom* secara halus di atas gambar saat kursor diarahkan ke atasnya.
- **CSS Image Modal** adalah jendela *pop-up* atau kotak dialog yang ditampilkan di atas halaman web saat ini ketika pengguna mengklik sebuah gambar. Teknik ini umumnya digunakan untuk memperbesar tampilan gambar secara fokus dengan meredupkan latar belakang halaman.

## Attribute
Berikut adalah properti CSS utama yang digunakan dalam pembuatan Tooltip, Image Styling, dan Image Modal:

- **`position`** (`relative`, `absolute`, `fixed`): Mengatur posisi elemen pembungkus (`relative`), teks tooltip/overlay (`absolute`), dan jendela modal yang menutupi layar (`fixed`).
- **`visibility` & `opacity`**: Digunakan untuk menyembunyikan (`hidden` / `0`) dan menampilkan (`visible` / `1`) tooltip atau overlay secara halus saat dipadukan dengan properti `transition`.
- **`z-index`**: Menentukan urutan tumpukan elemen pada sumbu Z agar tooltip dan modal selalu muncul di lapisan paling atas di atas konten lain.
- **`border-width` & `border-color`**: Properti kunci untuk membentuk segitiga kecil sebagai panah pada tooltip (*Tooltip Arrows*).
- **`border-radius`**: Mengatur tingkat kelengkungan sudut gambar atau membentuk gambar menjadi lingkaran (`50%`).
- **`object-fit`**: Mengontrol bagaimana gambar menyesuaikan ukurannya di dalam wadah tanpa merusak rasio aspek (misalnya `cover`).
- **`transition` & `transform`**: Memberikan efek animasi halus saat terjadi perubahan status (`:hover`), seperti efek memudar (*fade*) atau pergeseran posisi.
- **`filter`**: Menerapkan efek grafis seperti *blur*, *grayscale*, atau tingkat kecerahan (*brightness*) pada gambar.
- **`background-color` (RGBA)**: Memberikan latar belakang semi-transparan pada *hover overlay* maupun layar belakang modal (*backdrop*).

## Example

Berikut adalah lima potongan kode implementasi untuk setiap materi yang dibahas.

### code snipet 1: Basic CSS Tooltip
Membuat tooltip dasar yang muncul tepat di atas teks saat kursor diarahkan ke elemen `.tooltip`.

```html
<!DOCTYPE html>
<html lang="id">
<head>
<style>
  .tooltip {
    position: relative;
    display: inline-block;
    border-bottom: 1px dotted #333;
    cursor: pointer;
  }

  .tooltip .tooltiptext {
    visibility: hidden;
    width: 140px;
    background-color: #222;
    color: #fff;
    text-align: center;
    border-radius: 6px;
    padding: 6px;
    position: absolute;
    z-index: 1;
    bottom: 125%;
    left: 50%;
    margin-left: -70px;
    opacity: 0;
    transition: opacity 0.3s;
  }

  .tooltip:hover .tooltiptext {
    visibility: visible;
    opacity: 1;
  }
</style>
</head>
<body>
  <div class="tooltip">Arahkan kursor ke sini
    <span class="tooltiptext">Teks informasi tooltip</span>
  </div>
</body>
</html>
```

### code snipet 2: Tooltip with Arrow (Panah di Bawah)
Menambahkan panah kecil di bagian bawah kotak tooltip menggunakan *pseudo-element* `::after`.

```html
<!DOCTYPE html>
<html lang="id">
<head>
<style>
  .tooltip {
    position: relative;
    display: inline-block;
    border-bottom: 1px dotted #000;
  }

  .tooltip .tooltiptext {
    visibility: hidden;
    width: 120px;
    background-color: #000;
    color: #fff;
    text-align: center;
    border-radius: 6px;
    padding: 5px 0;
    position: absolute;
    z-index: 1;
    bottom: 150%;
    left: 50%;
    margin-left: -60px;
  }

  .tooltip .tooltiptext::after {
    content: "";
    position: absolute;
    top: 100%;
    left: 50%;
    margin-left: -5px;
    border-width: 5px;
    border-style: solid;
    border-color: #000 transparent transparent transparent;
  }

  .tooltip:hover .tooltiptext {
    visibility: visible;
  }
</style>
</head>
<body>
  <div class="tooltip">Tooltip Berpanah
    <span class="tooltiptext">Posisi di atas</span>
  </div>
</body>
</html>
```

### code snipet 3: Image Styling & Effects (Responsive + Filter)
Mengatur gambar agar responsif, memiliki sudut membulat, bayangan, serta efek perubahan warna saat disentuh kursor.

```html
<!DOCTYPE html>
<html lang="id">
<head>
<style>
  .styled-img {
    max-width: 100%;
    height: auto;
    border-radius: 12px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
    filter: grayscale(80%);
    transition: transform 0.3s ease, filter 0.3s ease;
  }

  .styled-img:hover {
    filter: grayscale(0%);
    transform: scale(1.03);
  }
</style>
</head>
<body>
  <img src="gambar.jpg" alt="Contoh Gambar" class="styled-img" width="400">
</body>
</html>
```

### code snipet 4: Image Hover Overlay (Efek Fade In Text)
Menampilkan lapisan gelap semi-transparan dan teks keterangan di tengah gambar saat pengguna melakukan *hover*.

```html
<!DOCTYPE html>
<html lang="id">
<head>
<style>
  .container {
    position: relative;
    width: 300px;
  }

  .image {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 8px;
  }

  .overlay {
    position: absolute;
    top: 0;
    bottom: 0;
    left: 0;
    right: 0;
    height: 100%;
    width: 100%;
    opacity: 0;
    transition: 0.4s ease;
    background-color: rgba(0, 0, 0, 0.65);
    border-radius: 8px;
  }

  .container:hover .overlay {
    opacity: 1;
  }

  .text {
    color: white;
    font-size: 18px;
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    text-align: center;
  }
</style>
</head>
<body>
  <div class="container">
    <img src="gambar.jpg" alt="Foto Produk" class="image">
    <div class="overlay">
      <div class="text">Lihat Detail</div>
    </div>
  </div>
</body>
</html>
```

### code snipet 5: CSS Image Modal (Lightbox Sederhana)
Implementasi jendela modal untuk memperbesar gambar ketika diklik, dilengkapi tombol tutup (`&times;`).

```html
<!DOCTYPE html>
<html lang="id">
<head>
<style>
  #myImg {
    border-radius: 5px;
    cursor: pointer;
    transition: 0.3s;
  }
  #myImg:hover { opacity: 0.8; }

  .modal {
    display: none;
    position: fixed;
    z-index: 100;
    padding-top: 80px;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.9);
  }

  .modal-content {
    margin: auto;
    display: block;
    width: 80%;
    max-width: 700px;
  }

  .close {
    position: absolute;
    top: 20px;
    right: 35px;
    color: #f1f1f1;
    font-size: 40px;
    font-weight: bold;
    cursor: pointer;
  }
</style>
</head>
<body>
  <img id="myImg" src="gambar.jpg" alt="Pratinjau" width="250">

  <div id="myModal" class="modal">
    <span class="close">&times;</span>
    <img class="modal-content" id="img01">
  </div>

  <script>
    const modal = document.getElementById("myModal");
    const img = document.getElementById("myImg");
    const modalImg = document.getElementById("img01");
    const closeBtn = document.getElementsByClassName("close")[0];

    img.onclick = function() {
      modal.style.display = "block";
      modalImg.src = this.src;
    };
    closeBtn.onclick = function() {
      modal.style.display = "none";
    };
  </script>
</body>
</html>
```

## Compability
Kompatibilitas fitur-fitur CSS yang digunakan pada materi Tooltips, Image Styling, dan Image Modal terhadap berbagai *browser* modern:

| Fitur / Properti CSS | Google Chrome | Mozilla Firefox | Apple Safari | Microsoft Edge | Opera |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `position` (`relative`, `absolute`, `fixed`) | Ya | Ya | Ya | Ya | Ya |
| `::after` (*Pseudo-element*) | Ya | Ya | Ya | Ya | Ya |
| `border-radius` | Ya | Ya | Ya | Ya | Ya |
| `opacity` & `visibility` | Ya | Ya | Ya | Ya | Ya |
| `transition` & `transform` | Ya | Ya | Ya | Ya | Ya |
| `filter` (Effects) | Ya | Ya | Ya | Ya | Ya |
| `object-fit` | Ya | Ya | Ya | Ya | Ya |

## Reference
- Refsnes Data. (2024). *CSS Tutorial: CSS Tooltip, Styling Images, and Image Modal*. W3Schools. https://www.w3schools.com/css/
