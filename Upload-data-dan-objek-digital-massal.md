ini perintahnya ya 
#####  Import Metadata Deskripsi
Pastikan File berupa format csv
1. masukkan data csv ke /home/habib ( copy biasa)
2. copy dari home/habib ke csv-import

`docker cp /home/habib/IPPHOS_ATOM_IDENTIFIER.csv 7acf6a02c114:/atom/src/csv-import`

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/ee2bd81e-e737-49b3-831e-6f995d6c38f0)

3. import daftar inventaris dalam format csv


`docker exec -it 7acf6a02c114 php symfony csv:import /atom/src/csv-import/IPPHOS_ATOM_IDENTIFIER.csv --index --source-name=ipphos  |  tee ipphos.txt` 

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/5874fdad-8a05-4962-9142-b47e367206f1)
#####  Import Objek Digital
1. copy file digital ke home/habib ( copy biasa )
2. buat folder di uploads/padi untuk simpan image setiap khazanah `mkdir` 
3. copy file digital dari home/habib ke /atom/uploads/padi/02ipphos

`docker cp /home/habib/02ipphos/. 7acf6a02c114:/atom/src/uploads/padi/02ipphos`

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/d248292e-a527-4f1f-a51e-9390a595a546)

3. masukkkan data pasangan filename dan identifier.csv ke home/habib
4. copy data tersebut ke csv_digitalObject/

`docker cp /home/habib/IPPHOS_IDENTIFIER_FILENAME.csv 7acf6a02c114:/atom/src/csv_digitalObject`
![image](https://github.com/habibmarzuqi/Atom/assets/23160852/9e90f0bb-e41d-4cd0-8034-e72c050f309c)

5. Periksa pasangan antara lokasi objek digital dan filename


`docker exec -it 7acf6a02c114 php symfony csv:digital-object-path-check --csv-column-name="identifier" /atom/src/uploads/padi/02ipphos /atom/src/csv_digitalObject/IPPHOS_IDENTIFIER_FILENAME.csv  |  tee ipphos.txt`

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/a97e4825-25e2-4d9a-aa23-60f695c8adbf)


![image](https://github.com/habibmarzuqi/Atom/assets/23160852/157b4060-ca14-4368-be8a-a0c95f3ba709)

6. Upload csv identifier dan filename

`docker exec -it 7acf6a02c114 php symfony digitalobject:load --path="/atom/src/uploads/padi/02ipphos/" /atom/src/csv_digitalObject/IPPHOS_IDENTIFIER_FILENAME_2.csv`

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/e15e2bb4-4bf5-4309-860d-262670eb7dab)

7. Indexing

`docker exec -it 7acf6a02c114 php symfony search:populate --slug="indonesian-press-photo-service-ipphos"`

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/40a3a608-a3c2-4ec6-8dd7-da8b35737f94)


`search populate`