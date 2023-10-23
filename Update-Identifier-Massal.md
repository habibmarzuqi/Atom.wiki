1. Buka Navicat
2. Copy kolom id dan identifier semua khazanah
3. Paste di Excel
4. Buat gabungan kolom untuk query
`= "update information_object set identifier = '" & F1 & "' where id = '" & A1 & "';"`

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/5cc283f7-07d5-464c-98ec-a7c6fbc820a9)


5. Pastikan testing terlebih dahulu beberapa row, dan dump sql 