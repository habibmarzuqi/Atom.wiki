1. Masuk ke Sudo su

'docker exec -it 6d533785c8ee bash'

2. rename file yang ada di atom/images/logo.png ke logoatom.png

'mv logo.png logoanri.png'

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/24bd1777-9e25-4899-9824-0ad964319bc2)

3. masukkan logo anri ke habib/logoanri.png ( copy biasa dari lokal )
4. copy file dari habib ke docker atom/images

![image](https://github.com/habibmarzuqi/Atom/assets/23160852/5379d972-582e-4c7b-bbe3-5b5cfc0c50c6)

'docker cp /home/habib/logo.png 6d533785c8ee:/atom/src/images'
6d533785c8ee > id kontainer
