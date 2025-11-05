# 🛍️ E-commerce Product Card Core Component

Sebuah komponen inti Vue.js (`ProductCard.vue`) yang dirancang untuk menampilkan detail produk dengan implementasi *state management* sederhana (loading/unavailable) dan desain yang dinamis berdasarkan kategori.

Proyek ini telah menerapkan desain final yang meliputi pemisahan elemen, penyesuaian warna, dan penanganan UX untuk produk yang tidak tersedia.

---
## ✨ Fitur Utama yang Telah Diterapkan

* **Tampilan Dinamis Berdasarkan Kategori:** Komponen secara otomatis menyesuaikan warna tema (tombol, bintang rating, garis pemisah) berdasarkan kategori produk:
    * **Men's Clothing:** Tema Biru Navy (`#002D62`)
    * **Women's Clothing:** Tema Ungu Tua (`#720060`)
* **Struktur Detail Rapi:** Kategori dan Rating ditampilkan sejajar di baris yang sama, dengan rating berada di **sebelah kanan** kategori.
* **Pemisahan Konten Jelas:** Deskripsi produk dipisahkan dari elemen di atas (rating) dan di bawah (harga) menggunakan dua **garis horizontal (`<hr>`)** yang mengikuti warna tema.
* **Loading State (Skeleton Loader):** Menampilkan *skeleton loader* saat data produk sedang diambil (fetching).
* **Unavailable Product Handling:** Menampilkan kartu khusus dengan ikon sedih dan tombol "Next product" jika produk tidak ditemukan atau tidak sesuai kategori.

---

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd) 
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```
Aplikasi akan berjalan di http://localhost:5173.
