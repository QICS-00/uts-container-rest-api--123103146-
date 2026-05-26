<<<<<<< HEAD
# 🚀 Node Express Server REST API with Docker

REST API sederhana menggunakan **Node.js** dan **Express.js** yang dijalankan menggunakan **Docker Container**. Project ini dibuat untuk demonstrasi implementasi REST API serta containerization menggunakan Docker.

---

# 📌 Fitur

* REST API menggunakan Express.js
* Mendukung method GET, POST, dan DELETE
* Containerized menggunakan Docker
* Mudah dijalankan menggunakan Docker Desktop
* Support WSL2 pada Windows

---

# 📂 Endpoint API

| Method | Endpoint        | Deskripsi                      |
| ------ | --------------- | ------------------------------ |
| GET    | `/messages`     | Mengambil semua data pesan     |
| GET    | `/messages/:id` | Mengambil pesan berdasarkan ID |
| POST   | `/messages`     | Menambahkan pesan baru         |
| DELETE | `/messages/:id` | Menghapus pesan berdasarkan ID |
| GET    | `/users`        | Mengambil semua data user      |
| GET    | `/users/:id`    | Mengambil user berdasarkan ID  |

---

# 🐳 Menjalankan Project Menggunakan Docker

## 1. Persiapan

Pastikan software berikut sudah terinstall:

* Docker Desktop
* WSL2
* Git

Cek instalasi:

```bash
Docker --version
wsl --status
git --version
```

---

## 2. Clone Repository

```bash
git clone https://github.com/rwieruch/node-express-server-rest-api.git
cd node-express-server-rest-api
```

---

## 3. Build Docker Image

Jalankan perintah berikut pada folder project:

```bash
docker build -t node-express-rest-api .
```

Keterangan:

* `docker build` → membuat image Docker
* `-t` → memberi nama image
* `.` → menggunakan Dockerfile pada direktori saat ini

Jika berhasil akan muncul output:

```bash
Successfully tagged node-express-rest-api:latest
```

---

## 4. Menjalankan Container

```bash
docker run -d \
--name rest-api-container \
-p 3000:3000 \
node-express-rest-api
```

Keterangan:

| Command        | Fungsi                              |
| -------------- | ----------------------------------- |
| `-d`           | Menjalankan container di background |
| `--name`       | Memberi nama container              |
| `-p 3000:3000` | Mapping port host ke container      |

---

## 5. Verifikasi Container

Untuk memastikan container berjalan:

```bash
docker ps
```

Jika berhasil akan muncul container dengan status:

```bash
Up
```

---

# 🧪 Pengujian REST API

## Menggunakan Browser

Buka browser lalu akses:

```text
http://localhost:3000/messages
```

atau:

```text
http://localhost:3000/users
```

---

## Menggunakan CURL

### GET Semua Pesan

```bash
curl http://localhost:3000/messages
```

---

### GET Pesan Berdasarkan ID

```bash
curl http://localhost:3000/messages/1
```

---

### GET Semua User

```bash
curl http://localhost:3000/users
```

---

### POST Tambah Pesan

```bash
curl -X POST \
-H "Content-Type: application/json" \
http://localhost:3000/messages \
-d '{"text":"Hello Docker"}'
```

---

### DELETE Pesan

```bash
curl -X DELETE http://localhost:3000/messages/1
```

---

# 🖥️ Akses Dari Dalam Container

Masuk ke shell container:

```bash
docker exec -it rest-api-container sh
```

Kemudian jalankan:

```bash
curl http://localhost:3000/messages
```

Keluar dari container:

```bash
exit
```

---

# 🛑 Menghentikan Container

```bash
docker stop rest-api-container
```

---

# 🗑️ Menghapus Container

```bash
docker rm rest-api-container
```

---

# 🧹 Menghapus Docker Image

```bash
docker rmi node-express-rest-api
```

---

# ⚙️ Konfigurasi Port

Secara default aplikasi berjalan pada port `3000`.

Jika ingin mengganti port:

```bash
docker run -d \
--name rest-api-container \
-p 8080:8080 \
-e PORT=8080 \
node-express-rest-api
```

Akses aplikasi melalui:

```text
http://localhost:8080
```

---

# 📦 Struktur Dockerfile

Dockerfile pada project ini menggunakan:

* Base image Node.js
* Multi-stage build
* Optimasi ukuran image
* Install dependency otomatis

---

# 📸 Hasil Pengujian

Tambahkan screenshot berikut pada laporan:

* Hasil `docker build`
* Hasil `docker ps`
* Hasil endpoint API di browser
* Hasil pengujian menggunakan curl
* Docker Desktop running

---

# 👨‍💻 Teknologi yang Digunakan

* Node.js
* Express.js
* Docker
* WSL2
* Docker Desktop

---

# 📚 Referensi

* [https://nodejs.org/](https://nodejs.org/)
* [https://expressjs.com/](https://expressjs.com/)
* [https://docs.docker.com/](https://docs.docker.com/)
* [https://learn.microsoft.com/windows/wsl/](https://learn.microsoft.com/windows/wsl/)

---

# ✅ Kesimpulan

Project REST API berhasil dijalankan menggunakan Docker Container pada Windows 10 dengan bantuan WSL2. Docker mempermudah proses deployment dan memastikan aplikasi berjalan konsisten di berbagai environment.
=======
# uts-container-rest-api--123103146-
UTS_Cloud Computing_123103146
>>>>>>> 8c3fff3e2f397e5af27d5240c3a29aad3c394c43
