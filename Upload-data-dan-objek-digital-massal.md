ini perintahnya ya 

import daftar inventaris dalam format csv
=========================================
`docker exec -it 6d533785c8ee php symfony csv:import /atom/csv-import/upload_csv.csv --source-name=padi`


memeriksa pasangan antara lokasi objek digital dan nama file 
==============================================================
`docker exec -it 6d533785c8ee php symfony csv:digital-object-path-check --csv-column-name="filename" /atom/src/uploads/padi /atom/src/csv_digitalObject/upload.csv`

upload objek digital secara masal 
=================================
`docker exec -it 6d533785c8ee php symfony digitalobject:load --path="/atom/src/uploads/padi/" /atom/src/csv_digitalObject/upload.csv`

`search populate`