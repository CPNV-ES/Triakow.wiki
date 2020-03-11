# Analyse Responsive Page Trivago

## Menu

Passé les 980 px le logo disparait de la page

![980](https://user-images.githubusercontent.com/54536712/76397317-27ea1180-637b-11ea-9630-5d354645484e.PNG)

À moins de 980 px, le menu devient un hamburger menu.

![logo](https://user-images.githubusercontent.com/54536712/74316209-5d4e1000-4d79-11ea-8f0f-2f0717dd8fe1.PNG)

Pour les modifications du DOM :
À l'ouverture du menu hamburger le menu prend toute la page.
Le menu **menu** comprend le menu **se connecter** en sous-menu en plus de ses autres sous-menu et maintenant ils peuvent afficher leur page de façon dynamique.
Il y a maintenant le menu **options** qui possède comme sous-menu **Devise** et **Langue** et en plus **Pays** qui était seulement dans le footer.

![hamburger_ouvert](https://user-images.githubusercontent.com/54536712/74316157-43acc880-4d79-11ea-8858-1c565d3f25c1.PNG)

## logo

À moins de 980 px, le logo monte à gauche du menu. Du coup changement au niveau du DOM pour le placement du logo.

![logo](https://user-images.githubusercontent.com/54536712/74316209-5d4e1000-4d79-11ea-8f0f-2f0717dd8fe1.PNG)

## Texte

À moins de 600 px, le texte change il passe de **Trouvez l’hôtel idéal et comparez les prix de différents sites Web** à **Trouvez l’endroit idéal où séjourner** changement du DOM pour le texte

![texte_plus_33](https://user-images.githubusercontent.com/54536712/74316356-ad2cd700-4d79-11ea-9cc6-e0ad4d8fde39.PNG)
![texte_moins_33](https://user-images.githubusercontent.com/54536712/74316347-aa31e680-4d79-11ea-8f5b-fe392d053def.PNG)


## Champ de recherche

Changement du DOM pour les boutons avec du texte ou des icônes qui disparaissent.
À moins de 980 px, dans la saisi d'un nom d'hôtel et du nombre de chambre choisi l'icône disparait et dans le bouton chercher le texte chercher disparait pour laisser un icône.

![search_field_plus_50](https://user-images.githubusercontent.com/54536712/74316320-9dad8e00-4d79-11ea-9886-fa0189eed155.PNG)

![search_field_moins_50](https://user-images.githubusercontent.com/54536712/74316283-925a6280-4d79-11ea-99d9-e3251eb813ba.PNG)


À moins de 720 px, le champs saisi d'un nom d'hôtel se retrouve en haut avec l'icône qui réaparait, ensuite en milieu les champs Arrivé, Départ et Chambre qui retrouve son incône, pour finir en bas c'est le bouton chercher avec le texte.

![search_field_moins_25](https://user-images.githubusercontent.com/54536712/74316266-7eaefc00-4d79-11ea-9edf-f1712ef0f11b.PNG)

À moins de 480 px, le champs Chambre se retrouve en dessous d' Arrivé et de Départ.

![480](https://user-images.githubusercontent.com/54536712/76397270-143eab00-637b-11ea-8c6c-92767eaf3439.PNG)