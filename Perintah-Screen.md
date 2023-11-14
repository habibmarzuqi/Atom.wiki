<html>
<body>
<!--StartFragment-->

Deskripsi | Perintah
-- | --
Memulai sesi screen baru | screen
Memulai sesi dengan nama tertentu | screen -S nama_sesi
Menampilkan daftar sesi screen | screen -ls
Masuk ke sesi screen yang ada | screen -r nama_sesi
Meninggalkan sesi screen | screen -d nama_sesi
Menutup sesi screen | screen -X -S nama_sesi quit
Keluar dari sesi screen | Ctrl + A, D
Membuat jendela baru | Ctrl + A, C
Berpindah ke jendela berikutnya | Ctrl + A, N
Berpindah ke jendela sebelumnya | Ctrl + A, P
Menampilkan daftar jendela | Ctrl + A, "
Mode scrollback | Ctrl + A, [
Keluar dari sesuatu dalam screen | (Biasa seperti di terminal)
Mengirim perintah ke sesi screen | screen -S nama_sesi -X command
Mematikan sesi tertentu | screen -S nama_sesi -X quit
Mematikan semua sesi | `screen -ls

<!--EndFragment-->
</body>
</html>