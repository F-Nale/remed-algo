---
date: 2026-12-24T22:51:00+07:00
title: "Tailwind Ring Width (Outline Focus)"
group: "Tailwind"
sorts: 33
terms: "programing"
owner: "Muhamad Rayhan Athallah"
description: "Dokumentasi utilitas Ring Width pada Tailwind CSS v2 untuk membuat outline ring berbasis box-shadow, fokus aksesibilitas, inset ring, dan kustomisasi konfigurasi."
---

## General

Utilitas **Ring Width** pada Tailwind CSS v2 digunakan untuk membuat cincin garis tepi (*outline ring*) dengan ketebalan tertentu menggunakan properti CSS `box-shadow`. Berbeda dengan `border` tradisional yang dapat memengaruhi kalkulasi ukuran kotak atau tata letak, ring utilitas bekerja melalui komposisi *variable* CSS (`--tw-ring-inset`, `--tw-ring-offset-width`, dan `--tw-ring-color`) sehingga dapat berdampingan dengan `shadow-{size}` pada elemen yang sama.

Secara bawaan pada Tailwind CSS v2, ring memiliki warna biru semi-transparan yang menyerupai gaya fokus sistem, serta mendukung *variant* `responsive`, `focus`, dan `focus-within`.

## Attribute

| Kelas / Atribut | Properti CSS / Perilaku Utama | Keterangan |
| --- | --- | --- |
| `ring-0` | `box-shadow: var(--tw-ring-inset) 0 0 0 calc(0px + var(--tw-ring-offset-width)) var(--tw-ring-color);` | Menghapus ketebalan ring (0px). |
| `ring-1` | `box-shadow: var(--tw-ring-inset) 0 0 0 calc(1px + var(--tw-ring-offset-width)) var(--tw-ring-color);` | Ring tipis berukuran 1px. |
| `ring-2` | `box-shadow: var(--tw-ring-inset) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color);` | Ring berukuran 2px. |
| `ring` | `box-shadow: var(--tw-ring-inset) 0 0 0 calc(3px + var(--tw-ring-offset-width)) var(--tw-ring-color);` | Ring bawaan (DEFAULT) berukuran 3px pada v2. |
| `ring-4` | `box-shadow: var(--tw-ring-inset) 0 0 0 calc(4px + var(--tw-ring-offset-width)) var(--tw-ring-color);` | Ring berukuran 4px. |
| `ring-8` | `box-shadow: var(--tw-ring-inset) 0 0 0 calc(8px + var(--tw-ring-offset-width)) var(--tw-ring-color);` | Ring tebal berukuran 8px. |
| `ring-inset` | `--tw-ring-inset: inset;` | Memaksa ring tampil di bagian dalam elemen. |

## Example

Contoh penerapan utilitas `ring-*` pada elemen HTML dan konfigurasi Tailwind CSS v2:

### code snipet 1

```html
<button class="ring-2 px-4 py-2 rounded">
  Tombol Ring 2px
</button>
```

### code snipet 2

```html
<button class="px-4 py-2 rounded bg-blue-600 text-white focus:outline-none focus:ring-4">
  Simpan Perubahan
</button>
```

### code snipet 3

```html
<div class="p-4 rounded bg-slate-100 ring-2 ring-inset">
  Konten di tepi layar dengan inset ring
</div>
```

### code snipet 4

```html
<button class="md:ring-4 ring-1 px-4 py-2 rounded">
  Responsif Ring Width
</button>
```

### code snipet 5

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      ringWidth: {
        DEFAULT: '2px',
        '6': '6px',
        '10': '10px',
      },
    },
  },
  variants: {
    extend: {
      ringWidth: ['hover', 'active'],
    },
  },
}
```

## Compability

| Teknologi / Konteks | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| Tailwind CSS v2.x | Penuh (Native) | Fitur utama yang diperkenalkan pada rilis v2.0. |
| Tailwind CSS v3.x | Kompatibel dengan penyesuaian | Mempertahankan kelas `ring-*` dan `ring-inset`, serta menambah dukungan *arbitrary value* `[...]`. |
| CSS Custom Properties (`var()`) | Wajib | Diperlukan untuk komposisi `--tw-ring-inset`, `--tw-ring-offset-width`, dan `--tw-ring-color`. |
| `box-shadow` & `shadow-*` | Kompatibel | Dapat dikombinasikan dengan utilitas bayangan standar. |
| `outline` bawaan browser | Perlu perhatian | Umumnya dipasangkan dengan `focus:outline-none` atau gaya fokus aksesibel yang tetap kontras. |

## Reference

* Tailwind Labs. (n.d.). *Ring Width - Tailwind CSS v2 Documentation*. https://v2.tailwindcss.com/docs/ring-width
