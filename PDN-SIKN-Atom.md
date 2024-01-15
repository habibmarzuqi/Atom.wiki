1. Connect Protect Global VPN PDN
2. Masukkan Username : serversiknjikn1 Password : anrisiknjikn
3. Buat Folder agar tidak tercampur

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/64243f44-c5f2-4cb4-9c13-e4b6f8196a82)

4. copy file lokal laptop ke server di folder /tmp

`cp /tmp/metadatacovid/covidgabungan.csv /home/serversiknjikn1/metadatacovid`

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/f8dfd4b6-b6b4-4d8c-9be3-a858ed87cb59)

5. lakukan import 

`php symfony csv:import  /home/serversiknjikn1/metadatacovid/covidgabungan.csv --source-name=covid | tee covidgabungan.txt`

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/98742486-fe2e-49ef-b9ad-59eb544fed82)
