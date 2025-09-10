select dg.object_id, identifier, name, ii.title from digital_object dg 
LEFT JOIN information_object_i18n ii on ii.id=dg.object_id 
LEFT JOIN information_object io on io.id=dg.object_id where name in ('1908.jpg',
'1552.jpg',
'1326.jpg',
'1717.jpg',
'1565.jpg',
'1608.jpg') AND identifier like '5.%'

<img width="706" height="713" alt="image" src="https://github.com/user-attachments/assets/c27d8fef-9ed9-4268-9b2a-58230e6eb1d3" />
