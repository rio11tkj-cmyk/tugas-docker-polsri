# Proyek Docker Kelompok 1 - Containerisasi Web Server Statik

## 📋 Deskripsi Proyek
Proyek ini bertujuan untuk membangun sebuah web server statis yang menampilkan halaman website kampus (Polsri) menggunakan teknologi Docker. Proyek ini menggantikan penggunaan Virtual Machine tradisional dengan Container yang lebih ringan dan efisien.

## 👥 Anggota Kelompok
* **Nama:** Arrio Yazid Busthami
* **NPM:** 062430701465
* 
* **Nama:** Faiza Naila Shifa
* **NPM:** 062430701468
* 
* **Nama:** Valenza
* **NPM:** 062430701484
* 


## 🛠️ Teknologi yang Digunakan
* **Docker Engine:** Platform containerisasi.
* **Nginx/Apache:** Web Server service (Container Image).
* **HTML/CSS:** Bahasa pemograman untuk halaman statis website.

## 🚀 Cara Instalasi & Menjalankan

1.  **Clone Repository:**
    ```bash
    git clone [https://github.com/username-lu/tugas-docker-polsri.git](https://github.com/username-lu/tugas-docker-polsri.git)
    cd tugas-docker-polsri
    ```

2.  **Build Docker Image:**
    ```bash
    docker build -t polsri-web:v1 .
    ```

3.  **Jalankan Container:**
    ```bash
    docker run -d -p 80:80 --name web-polsri polsri-web:v1
    ```

4.  **Akses Website:**
    Buka browser dan akses alamat IP server (contoh: `http://192.168.137.65`).

## 📂 Struktur File
* `Dockerfile`: Konfigurasi image Docker.
* `src/`: Folder berisi file HTML & CSS website Polsri.
* `README.md`: Dokumentasi proyek.