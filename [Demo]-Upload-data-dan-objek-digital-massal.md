## # Import Metadata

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

search populate / indexing <br>
![image](https://github.com/habibmarzuqi/Atom/assets/99158759/af587ff2-88f6-4470-bbd6-a35a583d1ccc)
