## 1. Buka atau Buat Environment File untuk MinIO
Biasanya, Anda bisa membuat file environment khusus untuk MinIO di lokasi seperti /etc/default/minio atau /etc/minio/minio.env sesuai preferensi instalasi Anda.

Buka atau buat file tersebut:

bash<br>
Copy code<br>
`sudo nano /etc/default/minio`
## 2. Tambahkan atau Ubah Konfigurasi
Di dalam file environment, tambahkan atau ubah baris berikut untuk mengatur MinIO dan MinIO Console ke port yang diinginkan:

bash<br>
Copy code<br>
`MINIO_OPTS="--address 10.46.0.153:9000"`<br>
`MINIO_CONSOLE_ADDRESS=":9001"`<br>
Pastikan bahwa formatnya tepat tanpa tanda Environment="..." seperti pada file systemd, karena ini adalah file environment langsung.

## 3. Muat File Environment di Konfigurasi Layanan MinIO
Jika belum terdaftar, pastikan file systemd yang menjalankan MinIO juga memuat file ini. Tambahkan atau pastikan ada baris berikut di file /etc/systemd/system/minio.service:

bash<br>
Copy code<br>
`EnvironmentFile=/etc/default/minio`
## 4. Reload dan Restart MinIO
Setelah memastikan konfigurasi benar, reload dan restart MinIO dengan perintah berikut:

bash<br>
Copy code<br>
`sudo systemctl daemon-reload`<br>
`sudo systemctl restart minio`<br>