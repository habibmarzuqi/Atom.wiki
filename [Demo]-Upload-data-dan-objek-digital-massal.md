## # Import Metadata
aKUN : h4bib21103

1. masukkan data csv ke /home/habib/metadata ( copy biasa)
2. copy dari home/habib ke csv-import 
`cp Pidato_Presiden_Soekarno_5.csv /atom/csv-import/`<br>
![image](https://github.com/habibmarzuqi/Atom/assets/23160852/e033d8b7-150f-41fc-b58d-b6de21f0cdba)
3. import metadata 
> 
* Masuk ke container id docker atom
`docker exec -it 1753259878c0 sh`<br>
![image](https://github.com/habibmarzuqi/Atom/assets/99158759/dae8bc3a-0a8f-407e-80a7-12cca756160a)
* Jalankan perintah
`php symfony csv:import /atom/src/csv-import/Pidato_Presiden_Soekarno_5.csv --source-name=pidatosoekarno`<br>
![image](https://github.com/habibmarzuqi/Atom/assets/99158759/ff99ce10-3bf4-4438-9a21-f10bee0466b4)
4. import Identifier Filename
* Kopi Image Digital dari home/habib/05pidatosoekarno ke /atom/05pidatosoekarno
`cp -r . /atom/uploads/05pidatosoekarno`
![image](https://github.com/habibmarzuqi/Atom/assets/150328018/22da4024-e2e1-4207-8e57-c761ee856ad9)

* Kopi File csv Identifier Filename ke / atom
`cp PIDATO_SOEKARNO_IDENTIFIER_FILENAME_5.csv /atom/csv-digitalObject/`
![image](https://github.com/habibmarzuqi/Atom/assets/150328018/9bf3c765-d554-4fec-9236-924006709530)

* Lakukan Pengecekan Kolom Identifier
`php symfony csv:digital-object-path-check --csv-column-name="identifier" /atom/src/uploads/05pidatosoekarno /atom/src/csv-digitalObject/PIDATO_SOEKARNO_IDENTIFIER_FILENAME_5.csv`
![image](https://github.com/habibmarzuqi/Atom/assets/150328018/c028ead1-ccaa-4575-9125-0bf6a2751aa0)

* Pasangkan Image digital dengan File CSV Identifier filename
`php symfony digitalobject:load --link-source --path="/atom/src/uploads/05pidatosoekarno/" /atom/src/csv-digitalObject/PIDATO_SOEKARNO_IDENTIFIER_FILENAME_5.csv`

![image](https://github.com/habibmarzuqi/Atom/assets/150328018/5f769929-96a1-4cb8-bdd4-3bfec8476a81)

* Cek Ulang, apabila ada image yg tidak dapat dipasang kan atau tidak ditemukan, buat csv sesuai jumlah yg eror, dan pasangkan ulan
`php symfony digitalobject:load --link-source --path="/atom/src/uploads/05pidatosoekarno/" /atom/src/csv-digitalObject/PIDATO_SOEKARNO_IDENTIFIER_FILENAME_5_Ulang.csv`
![image](https://github.com/habibmarzuqi/Atom/assets/150328018/51be6bb3-16ce-4dae-bc64-82b5e5450aef)


search populate / indexing <br>
![image](https://github.com/habibmarzuqi/Atom/assets/99158759/af587ff2-88f6-4470-bbd6-a35a583d1ccc)

* jika sudah selalu hapus data
`php symfony tools:purge --demo`
