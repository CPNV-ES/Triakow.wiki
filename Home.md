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
![display-sequence-diagram](https://user-images.githubusercontent.com/44669187/78894532-7f0ffe80-7a6d-11ea-9c44-36da0316d792.jpg)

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

Après une rapide investigation des différentes librairies nous avons décider de partir sur i18next étant donné sa popularité, son plugin de détection de la langue préférée de l'utilisateur, son plugin de chargement des traductions en ajax ansi que ses hooks nous permettant de générer toutes les traductions directement dans le composant ***App*** pour pouvoir limiter la dépendances des sous composant a cette librairie. 

### Sequence Diagram
![sequence-diagram](https://user-images.githubusercontent.com/44669187/78894449-57b93180-7a6d-11ea-9aa5-9b440a8b7ae4.jpg)

## Class Diagram
![class-diagram](https://user-images.githubusercontent.com/44669187/78894560-8df6b100-7a6d-11ea-984a-f364f92057b6.jpg)

## Multi-Device Sequence Diagram
![multidevicesequencediagram](https://user-images.githubusercontent.com/44669187/78115455-1f797980-7403-11ea-856b-dd255ec37a89.png)
* Pour déplacer le logo de place de **Headline** à **Navigation** et vice versa, changer de texte dans le **Headline** et le bouton dans le **Search** et pour changer le menu en menu burger dans **Navigation**, nous avons utilisé un **const** pour contenir un **useMediaQuery** où l’on a paramétré la résolution d’affichage avec les **theme.breakpoints** et les **keys**. 
Ensuite on utilise les **props** pour isoler chaque élément qui doivent bouger, ces éléments sont stockés dans **App**.
* Pour les changements de place des grids dans le **Search**, on utilise système de grille fluide.
