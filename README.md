# Toko Cart App — State Management, Dynamic Rendering, Komponen Berbasis Data

Project ini merupakan pengembangan dari source project **PAW-ANTARA-WEEK11** dengan fokus pada penerapan **state management sederhana**, **dynamic rendering**, dan **komponen berbasis data** seperti badge dan card.

Aplikasi menggunakan **Express.js**, **EJS**, **Tailwind CSS**, **Sequelize**, dan **PostgreSQL**. Fitur utama yang tersedia meliputi katalog produk, filter produk, pencarian produk, keranjang belanja dengan badge dinamis, serta dark/light mode.

## Fitur

* Menampilkan katalog produk
* Filter produk berdasarkan status stok
* Search produk berdasarkan nama atau deskripsi
* Keranjang belanja
* Badge jumlah item keranjang secara dinamis
* Penambahan dan pengurangan jumlah item keranjang
* Perhitungan total harga otomatis
* Badge status stok produk
* Dark/light mode
* Penyimpanan state keranjang dan tema menggunakan `localStorage`
* Dynamic rendering tanpa reload halaman

## Struktur Folder

```text
toko-cart-app/
├── app.js
├── config/
│   └── database.js
├── models/
│   ├── admin.model.js
│   ├── product.model.js
│   └── index.js
├── controllers/
│   ├── admin.controller.js
│   ├── product.controller.js
│   └── page.controller.js
├── middlewares/
│   └── auth.middleware.js
├── routes/
│   ├── admin.routes.js
│   ├── product.routes.js
│   └── page.routes.js
├── seeders/
│   └── seed.js
├── utils/
│   └── response.js
├── views/
│   ├── index.ejs
│   └── partials/
│       ├── badge.ejs
│       └── product-card.ejs
└── public/
    └── js/
        ├── store.js
        ├── theme.js
        ├── cart.js
        └── products.js
```

## Cara Install dan Menjalankan

### 1. Buat Database PostgreSQL

```sql
CREATE DATABASE toko_cart_db;
```

### 2. Konfigurasi Environment

Copy file:

```text
.env.example
```

menjadi:

```text
.env
```

Kemudian sesuaikan konfigurasi database.

Contoh:

```env
PORT=3000

DB_HOST=localhost
DB_PORT=5432
DB_NAME=toko_cart_db
DB_USER=postgres
DB_PASS=postgres

SESSION_SECRET=ganti-dengan-secret-yang-random

STORE_NAME=Toko Kita
```

### 3. Install Dependency

```bash
npm install
```

### 4. Jalankan Seeder

```bash
npm run seed
```

Seeder akan membuat admin dan beberapa data produk dummy.

Login admin default:

```text
Username: admin
Password: admin123
```

### 5. Jalankan Project

```bash
npm run dev
```

Kemudian buka:

```text
http://localhost:3000
```

melalui browser.

## Endpoint API

| Method | Endpoint            | Auth  | Keterangan                                |
| ------ | ------------------- | ----- | ----------------------------------------- |
| POST   | `/api/admin/login`  | -     | Login admin menggunakan session           |
| POST   | `/api/admin/logout` | Admin | Logout admin                              |
| GET    | `/api/products`     | -     | Menampilkan daftar produk dalam JSON      |
| POST   | `/api/products`     | Admin | Menambahkan produk                        |
| PUT    | `/api/products/:id` | Admin | Mengubah produk                           |
| DELETE | `/api/products/:id` | Admin | Menghapus produk                          |
| GET    | `/`                 | -     | Menampilkan halaman utama menggunakan EJS |

## Konsep yang Diterapkan

### 1. State Management Sederhana

State management dibuat melalui `public/js/store.js`.

Store menyediakan fungsi:

```text
getState()
setState()
subscribe()
```

Satu object `state` digunakan sebagai sumber data utama. Ketika nilai state berubah melalui `setState()`, fungsi yang telah didaftarkan melalui `subscribe()` akan dijalankan kembali.

Pola state management digunakan pada beberapa bagian aplikasi:

* `themeStore` untuk menyimpan state tema
* `cartStore` untuk menyimpan isi keranjang
* `productStore` untuk menyimpan filter produk dan `searchQuery`

Contoh state pada produk:

```js
const productStore = createStore({
  products: window.__INITIAL_PRODUCTS__ || [],
  filter: 'all',
  searchQuery: '',
});
```

## 2. Komponen Berbasis Data

Aplikasi menggunakan komponen badge dan card yang menerima data sebagai input.

### Badge

Komponen `badge.ejs` menerima data:

```text
label
color
```

Badge digunakan untuk menampilkan status stok seperti:

```text
Tersedia
Habis
```

Warna badge berubah berdasarkan data yang diberikan.

### Product Card

Komponen `product-card.ejs` digunakan untuk menampilkan informasi produk seperti:

* Nama produk
* Deskripsi
* Harga
* Stok
* Badge status stok
* Tombol tambah ke keranjang

Card dirender berdasarkan data produk sehingga tampilan dapat digunakan kembali untuk berbagai produk.

## 3. Dynamic Rendering

Dynamic rendering diterapkan agar tampilan dapat berubah tanpa melakukan reload halaman.

### Filter Produk

User dapat memilih:

```text
Semua
Tersedia
Habis
```

Ketika filter dipilih, nilai `filter` pada `productStore` berubah.

Setelah state berubah, `renderProductList()` dijalankan kembali dan menampilkan produk sesuai filter.

### Search Produk

Sebagai pengembangan tambahan, ditambahkan fitur pencarian produk menggunakan state:

```js
searchQuery
```

Ketika user mengetik pada input pencarian:

```js
productStore.setState({
  searchQuery: e.target.value,
});
```

Perubahan tersebut akan memicu render ulang katalog.

Produk difilter berdasarkan:

* Nama produk
* Deskripsi produk

Proses pencarian dilakukan langsung di client tanpa reload halaman.

Search juga dapat digunakan bersamaan dengan filter stok.

Contoh:

```text
Search: Topi
Filter: Tersedia
```

Jika produk yang dicari memiliki stok `0`, aplikasi akan menampilkan empty state karena produk tidak memenuhi filter yang aktif.

### Keranjang Belanja

Ketika tombol **Tambah ke Keranjang** ditekan, data keranjang pada `cartStore` berubah.

Perubahan state secara otomatis memperbarui:

* Badge jumlah item
* Isi drawer keranjang
* Quantity produk
* Total harga

Ketika quantity ditambah atau dikurangi, tampilan keranjang akan dirender ulang berdasarkan state terbaru.

### Dark/Light Mode

Dark/light mode juga menggunakan state.

Ketika tombol tema ditekan:

```text
themeStore berubah
↓
renderTheme()
↓
class dark ditambah/dihapus
↓
icon tema berubah
```

State tema disimpan ke `localStorage` agar pilihan tema tetap digunakan setelah halaman direload.

## LocalStorage

State keranjang dan tema disimpan menggunakan `localStorage`.

Hal ini dilakukan karena keduanya merupakan state pada sisi client.

Keranjang merupakan data sementara milik browser user, sedangkan tema merupakan preferensi tampilan user.

Dengan `localStorage`, data tersebut tidak hilang ketika halaman direload.

Berbeda dengan data produk yang disimpan pada PostgreSQL karena produk merupakan data server yang digunakan oleh aplikasi.

## Pengembangan yang Ditambahkan

Pengembangan yang dilakukan pada project adalah fitur **Search Produk**.

Fitur ini ditambahkan ke `productStore` menggunakan:

```js
searchQuery: ''
```

Nilai pencarian berubah secara dinamis ketika user mengetik dan katalog akan dirender ulang menggunakan `renderProductList()`.

Fitur search dapat digunakan bersama filter:

```text
Semua
Tersedia
Habis
```

Dengan demikian, fitur tambahan ini menerapkan:

* State management
* Dynamic rendering
* Komponen berbasis data

tanpa membangun ulang project dari awal.

## Ide Pengembangan Lanjut

Beberapa fitur yang masih dapat dikembangkan:

* Checkout dengan penyimpanan order ke database
* Halaman admin berbasis EJS untuk mengelola produk
* Riwayat transaksi
* Kategori produk
* Sorting produk berdasarkan harga atau nama
