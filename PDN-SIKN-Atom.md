1. Connect Protect Global VPN PDN
2. Masukkan Username : serversiknjikn1 Password : anrisiknjikn
3. Buat Folder agar tidak tercampur

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/64243f44-c5f2-4cb4-9c13-e4b6f8196a82)

4. copy file lokal laptop ke server di folder /tmp menggunakan sftp

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/105fcb7d-8e95-4306-b49e-6938ab4d8ac8)

5. lakukan cp ke /home/serversiknjikn1/metadatacovid 
`cp /tmp/metadatacovid/covidgabungan.csv /home/serversiknjikn1/metadatacovid`

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/f8dfd4b6-b6b4-4d8c-9be3-a858ed87cb59)

6. lakukan import pada lokasi atom

`php symfony csv:import  /home/serversiknjikn1/metadatacovid/covidgabunganrev.csv --source-name=covid2 | tee covidgabunganrev.txt`

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/98742486-fe2e-49ef-b9ad-59eb544fed82)

`php symfony csv:import  /home/serversiknjikn1/metadatacovid/covidgabungan.csv --source-name=covid | tee covidgabungan.txt`

7. cek identifier 
`php symfony csv:digital-object-path-check --csv-column-name="identifier" /tmp/metadatacovid/objek /home/serversiknjikn1/metadatacovid/covid_identifier.csv`

8. pasang image
`php symfony digitalobject:load --link-source --path="/tmp/metadatacovid/objek/" /home/serversiknjikn1/metadatacovid/covid_identifier.csv`
