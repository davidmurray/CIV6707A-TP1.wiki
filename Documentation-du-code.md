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

// Créer un agence fictive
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