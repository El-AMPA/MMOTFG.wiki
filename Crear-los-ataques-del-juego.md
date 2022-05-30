Los ataques se definen en el archivo "attacks.json". Un ataque se define por los siguientes campos:

```javascript
{
  "Name": "AttackName",
  "Power": 0.0,
  "MpCost": 0,
  "StatToScale": "ATK",
  "FixedDamage": 0,
  "AffectsSelf": false,
  "OnHit": [
    {
      "EventType": ...
    }
  ]
}
```

* **“Name”**: Campo obligatorio que guarda el nombre por el que se identifica el ataque. Debe ser único entre los nombres de los ataques.
* **“Power”**: Campo opcional que guarda el poder del ataque. Su valor
por defecto es 0. Puede ser un valor no entero.
* **“MpCost”**: Campo opcional que guarda el coste de MP. Su valor por
defecto es 0.
* **“StatToScale”**: Campo opcional que indica la estadística del combatiente usuario a partir de la cual se calcula el daño del ataque. Su valor
por defecto es ATK.
* **“FixedDamage”**: Campo opcional que indica el daño fijo que realiza
el ataque. Su valor por defecto es 0.
* **“AffectsSelf”**: Campo opcional que indica si el daño del ataque se
realiza sobre el usuario. Su valor por defecto es false.
* **“OnHit”**: Campo opcional que indica los eventos que se lanzarán cuando se use el ataque.