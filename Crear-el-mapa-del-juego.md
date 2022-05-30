El mapa se define en el archivo "map.json". Consiste en una serie de salas conectadas a través de aristas unidireccionales llamadas direcciones. El jugador podrá moverse en estas direcciones para explorar el mapa. Los campos necesarios para definir una sala son los siguientes:

```javascript
[
  {
    "Name": "Room1",
    "NodeConnections": {
      "Dir1": {
        "ConnectingNode" : "Room2"
      }
    },
    "OnArriveEvent": [
      {
        "EventType":
        ...
      }
    ],
    "OnExitEvent": [
      {
        "EventType":
        ...
      }
    ],
    "OnInspectEvent": [
      {
        "EventType":
        ...
      }
    ]
  }
]
```

* **“Name”**: Indica el nombre del nodo. Este debe ser único entre los
nombres de nodos.
* **“NodeConnections”**: Lista que indica los otros nodos a los que se
puede acceder desde el mismo. Cada elemento de esta lista debe ser
descrito por una cadena de texto. Este nombre indica la dirección que
hay que tomar desde el nodo original para llegar al apuntado por la
dirección.
    * **“ConnectingNode”**: Indica el nombre del nodo accesible desde
la dirección descrita.
* **“OnArriveEvent”**: Campo opcional que contiene los eventos del
trigger que se ejecuta cuando el usuario llega al nodo.
* **“OnExitEvent”**: Campo opcional que contiene los eventos del
trigger que se ejecuta cuando el usuario sale del nodo.
* **“OnInspectEvent”**: Campo opcional que contiene los eventos
del trigger que se ejecuta cuando el usuario inspecciona el nodo.

Como algunas direcciones pueden ser muy comunes en algunos juegos (por ejemplo las direcciones cardinales), el framework permite definir sinónimos para ellas en el archivo "directionSynonyms.json". Este archivo es una lista de sinónimos, donde cada uno se define de la siguiente manera:

```javascript
[
  {
    "Direction": "name",
    "Synonyms": [
        "n",
        "nombre"
    ]
  }
]
```
* **“Direction”**: Indica el nombre de la dirección a la que se traducirán
todos sus sinónimos. Debe ser único.
* **“Synonyms”**: Es una lista que contiene nombres de direcciones que
traducirán a las del campo “Direction”. Deben ser únicas.