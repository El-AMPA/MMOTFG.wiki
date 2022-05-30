Los objetos se definen en la clase "items.json". Existen dos tipos de objetos, consumibles y equipables. Los objetos consumibles tienen los siguientes campos:

```javascript
{
  "ItemType": "ConsumableItem",
  "Name": "ItemName",
  "MaxStackQuantity": 1,
  "Key_Words" [
      "Action1" : [
          {
          "EventType": ...
          ...
          }
      ],
      "Action2: [
          {
              "EventType": ...
              ...
          }
      ]
  ]
}
```
* **“ItemType”**: Campo obligatorio que indica el tipo de objeto que és.
En este caso, tiene que ser “ConsumableItem”.
* **“Name”**: Campo obligatorio que indica el nombre del objeto. Este
nombre debe ser único entre los nombres de los objetos.
* **“MaxStackQuantity”**: Campo opcional que indica el tamaño máximo del stack que se puede producir con este objeto. Su valor por defecto
es 1.
* **“Key_Words”**: Campo opcional que contiene una lista de triggers.
Cada trigger se define por una palabra clave que contiene una lista de
eventos a ejecutar cuando se invoque dicho trigger mediante la palabra
clave.

Al ser objetos, los equipables requieren los campos “Name” y “MaxStackQuantity” que cumplen la misma función que en los consumibles. El modelo que los objetos equipables siguen es el siguiente:

```javascript
{
  "ItemType": "EquipableItem",
  "Name": "ItemName",
  "MaxStackQuantity": 1,
  "GearSlot" : "WEAPON",
  "StatModifiers" : {
    "ATK" : 1
  },
  "OnEquipEvents" : [
    {
      "EventType" : ...
      ...
    }
  ],
  "OnUnequipEvents" : [
    {
      "EventType" : ...
    }
  ]
}
```

* **“ItemType”**: Campo obligatorio que indica el tipo de objeto que és.
En este caso, tiene que ser “EquipableItem”.
* **“GearSlot”**: Campo obligatorio que indica la ranura de equipamiento
asignada al objeto. Las ranuras disponibles son Head, Feet, Hands, Wrists, Finger, Trinket, Weapon, Chest, Legs, Waist, Back y Neck.
* **“StatModifiers”**: Campo opcional que guarda una lista de estadísticas
a modificar cuando se equipa el objeto. Las estadísticas disponibles se
describen en 3.6.1. El valor por defecto de cada estadística es 0.
* **“OnEquipEvents”**: Campo opcional que guarda un trigger con una
lista de eventos a ejecutar cuando se equipe el objeto.
* **“OnUnequipEvents”**: Campo opcional que guarda un trigger con una
lista de eventos a ejecutar cuando se desequipe el objeto.
