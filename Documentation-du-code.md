# Utilisation des classes `Bus` et `Agency`
Les classes `Bus` et `Agency` peuvent être utilisées pour représenter respectivement un bus et une agence de transport.

```node
import { Bus, Agency } from '../model.js';

// Créer un bus fictif
const myBus = new Bus({
  id: 432,
  license: 20219,
  make: 'NovaBus',
  model: 'LFSe',
  seatCount: 46,
  standingCapacity: 30,
  doorCount: 2,
  accessCount: 2
});

// Créer une agence fictive
const stm = new Agency({
  name: "Société de Transport de Montréal",
  shortName: "stm",
});

// Ajouter le bus à la liste des bus de l'agence
stm.addBusToInventory(myBus);

// Lister les bus de l'agence
console.log(stm.busInventory);
```
La sortie du programme sera ainsi:
```node
[
  Bus {
    id: 432,
    license: 20219,
    make: 'NovaBus',
    model: 'LFSe',
    seatCount: 46,
    standingCapacity: 30,
    doorCount: 2,
    accessCount: 2
  }
]
```

# Utilisation du module `database`
On peut ensuite enregistrer l'agence dans un fichier JSON en utilisant le module `database`:

```node
import { writeAgencyToDatabase } from '../database.js';

// Enregistrer l'agence dans un fichier JSON. Ce fichier sera enregistré au chemin suivant: data/stm.json.
// Le "shortName" (nom court) de l'agence est utilisé pour le nom du fichier.
writeAgencyToDatabase(stm);
```

On peut ensuite lire l'agence à partir du fichier JSON

```node
import { loadAgencyFromDatabase } from '../database.js';

const stm2 = loadAgencyFromDatabase(fakeAgencyShortName);

console.log(stm2);
```

La sortie du programme sera ainsi:
```node
Agency {
  name: 'Société de Transport de Montréal',
  shortName: 'stm',
  busInventory: [
    Bus {
      id: 432,
      license: 20219,
      make: 'NovaBus',
      model: 'LFSe',
      seatCount: 46,
      standingCapacity: 30,
      doorCount: 2,
      accessCount: 2
    }
  ]
}
```
