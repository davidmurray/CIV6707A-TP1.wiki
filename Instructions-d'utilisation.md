**1) UTILISER L'APPLICATION** 

Pour commencer, inscrire «node main.js»
Les options présentées sont les suivantes : 
 - Créer une nouvelle agence
 - Choisir une agence existante
 - Quitter l'application


Lorsque plus d'un choix s'offre à l'usager, celui-ci peut naviger entre les choix à l'aide des flèches du clavier et confirmer à l'aide de la touche «retour». À tout moment, l'usager peut utiliser les touches Ctrl+c pour quitter si l'option «Quitter l'application» n'est pas disponible. 

1.1) Si l'option «créer un nouvelle agence» est sélectionnée, l'usagers peut ajouter le nom complet et l'abbréviation du nom de l'agence. Il n'est pas possible de créer deux agences avec la même abbréviation. Par la suite les options de gestion de flotte suivantes seront proposées:
- Ajouter un autobus
- Supprimer un autobus
- Modifier un autobus
- Faire un recherche
- Visualiser la flotte **(TODO)**
- Quitter l'application

Pour plus d'information concernant les options de gestion de flotte se retrouve à la section 2.
 
1.2) Si l'option « choisir une agence existante» est sélectionnée, l'usagers peut sélection l'agence souhaite parmis la liste des agences présentée par abrréviation. Lorsqu'une agence est choisie, les options de gestion de flotte suivantes seront proposées:
- Ajouter un autobus
- Supprimer un autobus
- Modifier un autobus
- Faire un recherche
- Visualiser la flotte **(TODO)**

Pour plus d'information concernant les options de gestion de flotte se retrouve à la section 2.

1.3) L'option « Quitter l'application » peut aussi être sélectionnée pour quitter l'interface de gestion de la base de donnée. 


**2) OPTION DE GESTION DE FLOTTE**

Les options de gestions de flotte suivantes sont proposées suite à la création d'une agence ou suite à la sélection d'une agence existante.
2.1) Ajouter un autobus
2.2) Supprimer un autobus
2.3) Modifier un autobus
2.4) Faire une recherche
2.5) Visualiser la flotte **(TODO)**

Voici une description de chacune de ces options:

2.1) Lorsque l'option «Ajouter un autobus» est sélectionnée, les questions suivantes seront posées. Les types de réponses sont aussi fournises ci-dessous.
- Quel est le numéro l\'identifiant de l\'autobus (sans espaces ni charactères spéciaux)? : _Nombre_
- Quel est le numéro de plaque d\'immatriculation de l\'autobus (sans espaces ni charactères spéciaux)? : _La lettre «A» suivi de chiffres_
- Quel est le fabriquant de l\'autobus? : _Lettres_
- Quel est le modèle de l\'autobus? : _Mélange de lettres et de chiffres_
- Combien y a-t-il de places assises? : _Nombre_
- Combien y a-t-il de places debout? : _Nombre_
- Combien y a-t-il de portes? : _Nombre_
- Combien y a-t-il d\'accès? : _Nombre_

À la fin de la série de question, l'autobus est ajouté avec les autres autobus de la même agence s'il y a lieu. Les informations de l'autobus peuvent être consultées ou modifiées **et l'autobus peut être supprimé à partir du menu des options de gestion de flotte**(à valider).

2.2) **TODO**

2.3) Lorsque l'option «Modifier un autobus» est sélectionnée, les autobus de la flotte sont présentées et l'usagers sélectionne l'autobus à modifier. Les attributs de l'autobus seront alors présentés avec les attributs et les valeurs existantes entre parenthèses. Les types de réponses doivent correspondre à celle initialement requise (section 2.1). Une fois l'attribut à modifier sélectionnée, la question «Quelle est la nouvelle valeur?» est posée.
- Numéro d'identifiant
- Numéro d'immatriculation
- Fabriquant
- Modèle
- Nombre de places assises
- Nombre de places debout
- Nombre de portes

Le message « La modification a été enregistrée» s'affichera et l'usager retourne au menu principale (section 1).

2.4) Si l'usager souhaite recherche un autobus pour consulter les informations associées, l'option «Faire une recherche» est disponible. L'usager peut alors faire une recherche par «numéro d'identifiant» ou par «numéro de plaque d'immatriculation». Le format du numéro d'identifiant ou du numéro de plaque d'immatriculation doit correspondre à celle requise à la section 2.1. L'application retournera les informations sous forme de liste ainsi que les options du menu principal (section 1).