1.  biasanya terjadi karena file csv salah format, solusinya ambil slug dari db dengan menggunakan like
![image](https://github.com/user-attachments/assets/57a4a5e5-6b3d-4162-a34f-e54f322ea6b7)

![image](https://github.com/user-attachments/assets/6adf8d36-f9b8-4715-b979-46539a0ea744)

`SELECT *from slug WHERE object_id in (select target_id from keymap where source_id LIKE '250520%');`

![image](https://github.com/user-attachments/assets/308a67f7-f747-41cf-a01c-7a9dd31c9c4b)

2. copy taruh di excel
3. buat file.sh

`#!/bin/bash`
`CONTAINER_ID="7acf6a02c114"`
`SLUGS=("zairin-zain" "zairin-zain-2" "duta-ri-untuk-jerman-barat-duta-luar-biasa-di-washington" "zairin-zain-3" "zakua-ardjabrata" "keluarga-kecirebonan-bersama-istri") # Tambahkan slug lain di sini`

`for SLUG in "${SLUGS[@]}"; do`
    `echo "Menghapus slug: $SLUG"`
    `docker exec -it $CONTAINER_ID php symfony tools:delete-description -B "$SLUG"`
`done`

4. ubah slug nya apa saja, seperti dicontoh
5. taruh di root habib
6. beri permission pada file `chmod +x file.sh`
7. jalankan file nya di root `./file.sh`
