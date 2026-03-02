DAFTAR ENDPOINT API

1 Tambah User
Endpoint
POST /api/users
Fungsi

Menambahkan user baru ke database.

Response

Status: 201 Created

{
"data": {
"id": "d823f19e-929f-4727-8cd4-1b2d2ad28069",
"name": "Alex Kompresor",
"age": 21
},
"status": "success"
}
Kenapa 201 Created?

Karena server berhasil membuat data baru.

2️ Ambil Semua User
Endpoint
GET /api/users
Fungsi

Mengambil semua data user.

Response

Status: 200 OK

{
"data": [
{
"id": "d823f19e-929f-4727-8cd4-1b2d2ad28069",
"name": "Alex Kompresor",
"age": 21
}
],
"status": "success"
}
3️ Ambil User Berdasarkan ID
Endpoint
GET /api/users/{id}
Fungsi

Mengambil satu user berdasarkan ID.

Response

Status: 200 OK

{
"data": {
"id": "d823f19e-929f-4727-8cd4-1b2d2ad28069",
"name": "Alex Kompresor",
"age": 21
},
"status": "success"
}
4️ Update User
Endpoint
PUT /api/users/{id}
Fungsi

Mengubah data user berdasarkan ID.

Response

Status: 200 OK

{
"data": {
"id": "d823f19e-929f-4727-8cd4-1b2d2ad28069",
"name": "Alex Kompresor UPDATE",
"age": 21
},
"status": "success"
}
5️ Hapus User
Endpoint
DELETE /api/users/{id}

Fungsi:
Menghapus user berdasarkan ID.

Response

Status: 200 OK

{
"status": "success delete user with id 272159e2-ec12-4a60-b5e4-5c2371bf0b60"
}

SS Website
![img_1.png](img_1.png)