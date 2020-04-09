Welcome to the Triakow wiki!

[Dev Environment setup](https://github.com/CPNV-ES/Triakow/wiki/Environment-setup)

# Trivago 

## Mockup
![Trivago Home Page](https://user-images.githubusercontent.com/44669187/78112042-eb4f8a00-73fd-11ea-8cef-0ca0fffc1a02.png)

### Point 1
Le menu Trivago détient en premier lieu un lien menant à une page d'authentification.
La création d'un compte permet d'utiliser les pages présentent dans la liste *Menu* placée à coté de *Se connecter*.  
À l'extrémité droite du menu se trouve une liste déroulante permettant de sélectionner la monnaie souhaitée.

### Point 2
Afin de définir l'identité du site, la page contient le logo de son propriétaire ainsi qu'une phrase de description et une phrase appelant à l'action.

### Point 3
Cette section de recherche permet de filtrer des résultats en fonction de plusieurs paramètres.
Le nom d'un hôtel ou d'une destination. Les dates du voyages et le type de chambre souhaitée.

### Point 4
Ici se trouve l'historique des dernières recherche ainsi que les hôtels/chambres récemments consultées.
Cette fonctionnalité est aussi fonctionnel pour les utilisateurs non-authentifié.

## DOM tree
![Trivago Home Page DOM Tree](https://user-images.githubusercontent.com/44669187/78112126-0b7f4900-73fe-11ea-84e3-ed53c24ecafb.png)

## Display Sequence Diagram 
![Display Squence Diagram](https://user-images.githubusercontent.com/44669187/78112192-294cae00-73fe-11ea-8ac3-44f0b9893555.png)

## Traduction 
Pour mettre en place l'internationalisation de nos component nous avons utilisé la libraire i18next.
Pour comprendre son utilisation je vous recommandes de suivre ce rapide tutoriel : [Link](https://react.i18next.com/getting-started)
 
### Pourquoi avoir utilisé i18n next
Au moment de prendre la décision nous avions le choix entre : 
* le faire a la main, ce qui est souvent une mauvaise idée pour une multitude de raison
* react-intl 
* react-intl-universal
* @lingui/react
* i18next

Après une rapide investigation des différentes libraries nous avons décider de partire sur i18next étant donné sa popularité, son plugin de détection de la langue préférée de l'utilisateur, son plugin de chargement des traductions en ajax ansi que ses hooks nous permettant de générer toutes les traductions directement dans le composant ***App*** pour pouvoir limites la dépendances des sous composant a cette librarie. 

### Sequence Diagram
![language_seq](https://user-images.githubusercontent.com/25158748/78880518-d013f880-7a55-11ea-92ce-7200428a6ed6.png)

## Class Diagram

![class](https://user-images.githubusercontent.com/25158748/78882087-f175e400-7a57-11ea-9f31-22207e129e81.png)

## Multi-Device Sequence Diagram
![multidevicesequencediagram](https://user-images.githubusercontent.com/44669187/78115455-1f797980-7403-11ea-856b-dd255ec37a89.png)