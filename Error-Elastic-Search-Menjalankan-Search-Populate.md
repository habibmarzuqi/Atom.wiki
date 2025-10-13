1. Masuk menggunakan Putty dengan kredensial akun sudo su
2. Masuk kontainer docker_atom 
3. Jalan kan search populate dengan menjalankan `docker exec -it 6d533785c8ee php symfony search:populate`

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/4eef8130-ad07-44b7-9f9f-5a2e39aeb5fd)

`docker exec -it 6d533785c8ee php symfony search:populate --slug="kementerian-penerangan-republik-indonesia-serikat-kempen-ris"`
![image](https://github.com/habibmarzuqi/Atom/assets/23160852/4a828a62-547c-4c4f-aecb-f80499fd1150)


https://www.accesstomemory.org/en/docs/2.5/admin-manual/maintenance/populate-search-index/#maintenance-populate-search-index

Lihat Status Elastic search
`php symfony search:status`
https://www.accesstomemory.org/en/docs/2.5/admin-manual/maintenance/populate-search-index/