## 1) Utilisation de l'application

Pour commencer, inscrire `node main.js`.
Les options présentées sont les suivantes : 
 - Créer une nouvelle agence
 - Choisir une agence existante
 - Quitter l'application

L'application supporte plusieurs agences.

Lorsque plus d'un choix s'offre à l'usager, celui-ci peut naviguer entre les choix à l'aide des flèches du clavier et confirmer à l'aide de la touche `retour`. À tout moment, l'usager peut utiliser les touches `Ctrl+c` pour quitter si l'option « Quitter l'application » n'est pas disponible dans le menu actuel.

1.1) Si l'option «créer une nouvelle agence» est sélectionnée, l'usager peut ajouter le nom complet et l'abréviation du nom de l'agence. Il n'est pas possible de créer deux agences avec la même abréviation. Par la suite les options de gestion de flotte suivantes seront proposées:
- Ajouter un autobus
- Supprimer un autobus
- Modifier un autobus
- Montrer l'inventaire d'autobus
- Effectuer une recherche
- Quitter l'application

Pour plus d'information concernant les options de gestion de flotte se retrouve à la section 2.
 
1.2) Si l'option « choisir une agence existante» est sélectionnée, l'usager peut sélection l'agence souhaite parmi la liste des agences dans la base de données.

Lorsqu'une agence est choisie, les options de gestion de flotte suivantes seront proposées:
- Ajouter un autobus
- Supprimer un autobus
- Modifier un autobus
- Montrer l'inventaire d'autobus
- Effectuer une recherche
- Quitter l'application

Plus d'information concernant les options de gestion de flotte se retrouve à la section 2.

1.3) L'option « Quitter l'application » peut aussi être sélectionnée pour quitter l'interface de gestion de la base de données. 

## 2) Options de gestion de flotte

Les options de gestions de flotte suivantes sont proposées suite à la création d'une agence ou suite à la sélection d'une agence existante.
2.1) Ajouter un autobus
2.2) Supprimer un autobus
2.3) Modifier un autobus
2.4) Montrer l'inventaire d'autobus
2.5) Faire une recherche
2.6) Quitter l'application

Voici une description de chacune de ces options:

2.1) Lorsque l'option `Ajouter un autobus` est sélectionnée, les questions suivantes seront posées. Les _types de réponses_ sont aussi montrées ci-dessous.
- Quel est le numéro l\'identifiant de l\'autobus (sans espaces ni caractères spéciaux)? : _Nombre_
- Quel est le numéro de plaque d\'immatriculation de l\'autobus (sans espaces ni caractères spéciaux)? : _La lettre «A» suivi de chiffres_
- Quel est le fabriquant de l\'autobus? : _Au moins une lettre_
- Quel est le modèle de l\'autobus? : _Lettres et/ou de chiffres_
- Combien y a-t-il de places assises? : _Nombre_
- Combien y a-t-il de places debout? : _Nombre_ (À noter que le nombre total de places assises et debout ne dépasse pas 210.)
- Combien y a-t-il de portes? : _Nombre_
- Combien y a-t-il d\'accès? : _Nombre_ (À noter que le nombre d'accès ne dépasse pas le nombre de portes)

À la fin de la série de questions, l'autobus est ajouté avec les autres autobus de la même agence s'il y a lieu. Les informations de l'autobus peuvent être consultées ou modifiées et l'autobus peut être supprimé à partir du menu des options de gestion de flotte. SI les attributs de l'autobus ne respectent pas le format et les critères attendus, le message d'erreur `Le format des données ne respecte pas les consignes, veuillez entrez les informations à nouveau`. sera affiché. 

2.2) L'option `Supprimer un autobus` permet de retirer un autobus de la base de données. Lors que sélectionné, la liste d'autobus de l'agence sera affichée avec les attributs numéro de l'identifiant, plaque d'immatriculation, fabriquant et modèle). Par exemple : 
```
? Veuillez choisir l'autobus à supprimer: 
❯ Bus #2910: B29101, GM Classic 
  Bus #433: 20219, NovaBus LFSe+ 
  Bus #102: B4020, New Flyer Xcelsior AV 
```

L'usager peut alors choisir l'autobus qu'il souhaite supprimer. Attention, aucune validation du choix n'est effectuée.


2.3) Lorsque l'option `Modifier un autobus` est sélectionnée, les autobus de la flotte sont présentés et l'usager peut sélectionner l'autobus à modifier. Les attributs de l'autobus seront alors présentés avec les attributs et les valeurs existantes entre parenthèses. Les types de réponses doivent correspondre à celle initialement requise (section 2.1). Une fois l'attribut à modifier sélectionné, la question `Quelle est la nouvelle valeur?` est posée.
- Numéro d'identifiant
- Numéro d'immatriculation
- Fabriquant
- Modèle
- Nombre de places assises
- Nombre de places debout
- Nombre de portes

Le message `La modification a été enregistrée` s'affichera et l'application permet à l'usager de retourner au menu principal (section 1).
Voici un exemple d'utilisation:

```
? Veuillez choisir l'autobus à modifier: Bus #433: 20219, NovaBus LFSe+
? Quel attribut voulez-vous modifier? 
❯ Numéro d'identification (433) 
  Numéro d'immatriculation (20219) 
  Fabriquant (NovaBus) 
  Modèle (LFSe+) 
  Nombre de places assises (46) 
  Nombre de places debout (30) 
  Nombre de portes (2) 
(Move up and down to reveal more choices)

? Quel attribut voulez-vous modifier? Modèle (LFSe+)
? Quelle est la nouvelle valeur? LFS CNG
La modification a été enregistrée.
```

2.4) Si l'usager souhaite rechercher un autobus pour consulter les informations associées, l'option `Effectuer une recherche` est disponible. L'usager peut alors faire une recherche par numéro d'identifiant ou par numéro de plaque d'immatriculation. Le format du numéro d'identifiant ou du numéro de plaque d'immatriculation doit correspondre à celle requise à la section 2.1. L'application retournera, sous forme de liste, les informations de l'autobus qui répond au critère de recherche.

2.5) Le programme peut également afficher tous les bus de l'agence à l'écran avec l'option `Montrer l'inventaire d'autobus`. Après avoir sélectionné ce menu, les différents bus de l'agence seront affichés à l'écran. Ensuite, des options permettant à l'usager de choisir l'attribut de tri et l'ordre de tri seront présentées. Voici un exemple d'utilisation:

```
? Que voulez-vous faire? (utilisez les flèches et la touche « retour » pour sélectionner): Montrer l'inventaire d'autobus
Bus #102
Numéro d'immatriculation #B4020
New Flyer
Modèle Xcelsior AV
25 places assises
23 places debout
2 portes
4 voies d'accès

Bus #2910
Numéro d'immatriculation #B29101
GM
Modèle Classic
23 places assises
20 places debout
2 portes
3 voies d'accès

Bus #433
Numéro d'immatriculation #20219
NovaBus
Modèle LFS CNG
46 places assises
30 places debout
2 portes
2 voies d'accès

? Que voulez-vous faire? (Use arrow keys)
❯ Trier par numéro d'identification 
  Trier par numéro d'immatriculation 
  Trier par fabriquant 
  Trier par modèle 
  Trier par nombre de places assises 
  Trier par nombre de places debout 
  Trier par nombre de portes 
(Move up and down to reveal more choices)
```
