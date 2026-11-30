# LKP 4A - RESTful API Sederhana dengan Express

REST API CRUD untuk data `items` yang disimpan di memori (array). Data kembali
ke kondisi awal setiap server dimulai ulang.

- Nama: Haris Rizki Saefullah
- NIM: 240511047
- Mata kuliah: Pemrograman Berbasis Platform

## Teknologi

- Node.js
- Express
- Nodemon (dev dependency)

## Cara Menjalankan

```bash
npm install
npm run dev     # mode pengembangan (nodemon)
# atau
npm start       # mode biasa
```

Server berjalan di `http://localhost:3000`.

## Dokumentasi Endpoint

Base URL: `http://localhost:3000`

| Method | Endpoint         | Deskripsi            | Status sukses |
| :----- | :--------------- | :------------------- | :------------ |
| GET    | `/api/items`     | Ambil semua item     | 200           |
| GET    | `/api/items/:id` | Ambil satu item      | 200           |
| POST   | `/api/items`     | Tambah item baru     | 201           |
| PUT    | `/api/items/:id` | Ubah item            | 200           |
| DELETE | `/api/items/:id` | Hapus item           | 200           |

### Format data

```json
{ "id": 1, "nama": "Laptop", "harga": 8000000 }
```

### GET /api/items

Response `200`:

```json
{
  "sukses": true,
  "data": [
    { "id": 1, "nama": "Laptop", "harga": 8000000 },
    { "id": 2, "nama": "Mouse", "harga": 150000 }
  ]
}
```

### GET /api/items/:id

Response `200`:

```json
{ "sukses": true, "data": { "id": 1, "nama": "Laptop", "harga": 8000000 } }
```

Response `404` jika id tidak ada:

```json
{ "sukses": false, "pesan": "Item tidak ditemukan" }
```

### POST /api/items

Request body (JSON):

```json
{ "nama": "Keyboard", "harga": 300000 }
```

Response `201`:

```json
{ "sukses": true, "data": { "id": 3, "nama": "Keyboard", "harga": 300000 } }
```

Response `400` jika `nama` atau `harga` kosong, atau `harga` bukan angka >= 0:

```json
{ "sukses": false, "pesan": "nama dan harga wajib diisi" }
```

### PUT /api/items/:id

Request body (JSON), semua field opsional:

```json
{ "harga": 7500000 }
```

Response `200`:

```json
{ "sukses": true, "data": { "id": 1, "nama": "Laptop", "harga": 7500000 } }
```

Response `404` jika id tidak ada, `400` jika `harga` tidak valid.

### DELETE /api/items/:id

Response `200`:

```json
{ "sukses": true, "pesan": "Item berhasil dihapus" }
```

Response `404` jika id tidak ada.

## Pengujian

Diuji dengan Postman. Screenshot ada di folder `screenshots/`.