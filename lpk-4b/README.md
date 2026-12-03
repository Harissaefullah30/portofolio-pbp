# LKP 4B – REST API Express + MongoDB Atlas

API CRUD untuk koleksi `Item` memakai Express dan Mongoose. Data tersimpan permanen di MongoDB Atlas.

## Menjalankan
1. `npm install`
2. Buat file `.env` di folder ini:
   ```
   MONGODB_URI=mongodb+srv://USER:PASSWORD@cluster0.xxxxx.mongodb.net/pbp_db
   PORT=3000
   ```
3. `npm run dev` (atau `npm start`)

## Endpoint (base: http://localhost:3000)
| Method | URL | Body (JSON) | Status |
|---|---|---|---|
| GET | /api/items | - | 200 |
| GET | /api/items/:id | - | 200 / 404 / 400 |
| POST | /api/items | {"nama":"Keyboard","harga":300000,"kategori":"aksesoris"} | 201 / 400 |
| PUT | /api/items/:id | {"harga":7500000} | 200 / 404 / 400 |
| DELETE | /api/items/:id | - | 200 / 404 / 400 |

## Model Item
`nama` (String, wajib), `harga` (Number, wajib, min 0), `kategori` (String, default "umum"), serta `_id`, `createdAt`, `updatedAt` otomatis.

Catatan: file `.env` tidak boleh di-commit.