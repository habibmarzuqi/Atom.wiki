1. Buka atau Buat Environment File untuk MinIO
Biasanya, Anda bisa membuat file environment khusus untuk MinIO di lokasi seperti /etc/default/minio atau /etc/minio/minio.env sesuai preferensi instalasi Anda.

Buka atau buat file tersebut:

bash
Copy code
sudo nano /etc/default/minio
2. Tambahkan atau Ubah Konfigurasi
Di dalam file environment, tambahkan atau ubah baris berikut untuk mengatur MinIO dan MinIO Console ke port yang diinginkan:

bash
Copy code
MINIO_OPTS="--address 10.46.0.153:9000"
MINIO_CONSOLE_ADDRESS=":9001"
Pastikan bahwa formatnya tepat tanpa tanda Environment="..." seperti pada file systemd, karena ini adalah file environment langsung.

3. Muat File Environment di Konfigurasi Layanan MinIO
Jika belum terdaftar, pastikan file systemd yang menjalankan MinIO juga memuat file ini. Tambahkan atau pastikan ada baris berikut di file /etc/systemd/system/minio.service:

bash
Copy code
EnvironmentFile=/etc/default/minio
4. Reload dan Restart MinIO
Setelah memastikan konfigurasi benar, reload dan restart MinIO dengan perintah berikut:

bash
Copy code
sudo systemctl daemon-reload
sudo systemctl restart minio