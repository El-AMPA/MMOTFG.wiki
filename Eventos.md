Los eventos se incluyen en triggers que contienen varios elementos de los
juegos: nodos, enemigos, objetos, etc. Cada tipo de evento tiene sus campos
específicos, pero todos tienen en común tres campos:
```javascript
{
  "EventType" : ...
  "TriggerCondition" : ...
  "Chance" : 1.0
  "..."
}
```
* **“EventType”**: Campo obligatorio que indica el tipo de evento que
se describe. (eSendText, eSendImage...) Todos ellos se describirán a
continuación.
* **“TriggerCondition”**: Campo opcional que indica las variables de pro-
greso necesarias para el lanzamiento del evento. Para más detalles de
cómo escribir estas variables de progreso y formar condiciones comple-
jas, visitar la sección 4.4.2.
* **“Chance”**: Campo opcional que indica la probabilidad de que dicho
objeto se ejecute. Sus valores posibles están en el rango [0...1]. Su valor
por defecto es 1.
A continuación se enumerarán todos los eventos y su forma de añadirlos.
La funcionalidad de cada uno de ellos se detalla en la sección 4.2.
- SendText:
```javascript
{
" EventType " : " eSendText " ,
" D e s c r i p t i o n " : " SampleText "
}
```
“Description”: Campo obligatorio que indica el texto que se va a
enviar.
-SendImage:
```javascript
{
" EventType " : " eSendImage " ,
"ImageName" : " SampleImage . j p g " ,
" D e s c r i p t i o n " : " SampleText "
}
```
“ImageName”: Campo obligatorio que indica el nombre del archivo
de la imagen a enviar
“Description”: Campo opcional que contiene el texto que se envía
junto a la imagen.
-SendImageCollection:
```javascript
{
" EventType " : " e S e n d I m a g e C o l l e c t i o n " ,
" ImagesNames " : [
" SampleImage1 . j p g " ,
" SampleImage2 . j p g "
]
}
```
“ImagesNames”: Campo obligatorio que guarda una lista de los nom-
bres de los archivos de imágenes que se van a enviar.
-SetFlag:
```javascript
{
" EventType " : " e S e t F l a g " ,
"Name" : "FlagName " ,
" SetAs " : " True "
}
```
“Name”: Campo obligatorio que indica el nombre de la variable de
progreso a establecer.
“SetAs”: Campo obligatorio que indica el valor booleano a asignar a
la variable de progeso.
-StartBattle:
```javascript
{
" EventType " : " e S t a r t B a t t l e " ,
"Enemy" : "EnemyName"
}
```
Enemy: Campo obligatorio que indica el nombre del enemigo contra
el que pelearán los jugadores.
También se puede definir el evento de la siguiente manera:
```javascript
{
" EventType " : " e S t a r t B a t t l e " ,
" Enemies " : [ " EnemyName1 " , "EnemyName2 ]
}
```
Donde en vez de utilizar el campo “Enemy”, se utiliza “Enemies”, que admi-
te una lista de nombres de enemigos para crear una batalla con múltiples
enemigos.
-GiveItem:
```javascript
{
" EventType " : " eGiveItem "
" ItemLots " : [
" Item " : "ItemName " ,
" Quantity " : 1 ,
" ChanceToObtain " : 1 . 0
]
}
```
* **“ItemLots”**: Campo obligatorio que guarda una lista de objetos que
se otorgarán al jugador. Cada objeto se define por:
* **“Item”**: Campo obligatorio que indica el nombre del objeto a
añadir.
* **“Quantity”**: Campo opcional que indica la cantidad de objetos
de dicho objeto que se otorgarán al usuario. Su valor por defecto
es 1.
• “ChanceToObtain”: Campo opcional que indica la probabilidad
de obtener dicho objeto. Espera valores numéricos en el rango [0,
1]. Su valor por defecto es 1.
-LearnAttack:
```javascript
{
" EventType " : " eLearnAttack " ,
" Attack " : "AttackName"
}
```
Attack: Campo obligatorio que indica el nombre del ataque que el
jugador aprenderá.
-ChangeStat
```javascript
{
" EventType " : " eChangeStat " ,
" StatChanges " : [
{
" StatToChange " : "ATK" ,
"Add" : 0 ,
" M u l t i p l e " : 1 . 0 ,
"ChangeMax" : t r u e ,
" A f f e c t s S e l f " : t r u e
}
] ,
" StatToDepend " : "HP" ,
" T h r e s h o l d " : 1 ,
" Message " : " Sample t e x t " ,
" A c t i v a t i o n s " : −1
}
```
“StatChanges”: Campo opcional que guarda la lista de los cambios
de estadísticas a realizar (ver sección 3.6.1). Cada uno se define por:
• “StatToChange”: Campo obligatorio con la estadística que se
va a cambiar.
• “Add”: Campo opcional con el factor aditivo a aplicar. Su valor
por defecto es 0.
• “Multiple”: Campo opcional con el factor multiplicativo a apli-
car. Su valor por defecto es 1. Puede ser un valor no entero.
A.2. Map.json 125
• “ChangeMax”: Campo opcional que indica si el cambio es limi-
tante o no. Su valor por defecto es false.
• “AffectsSelf ”: Campo opcional que indica si el cambio se realiza
sobre el usuario. Su valor por defecto es false.
• “StatToDepend”: Campo opcional que indica la estadística de
cuyo valor depende la activación de los cambios. Su valor por
defecto es HP.
• “Threshold”: Campo opcional que indica el valor de la estadís-
tica anterior relativo a su valor máximo (un número en el rango
[0, 1]) por debajo del cual se activan los cambios. El valor por
defecto es 1, en cuyo caso los cambios se activarán siempre.
• “Message”: Campo opcional que indica el mensaje de texto que
se enviará si se realizan los cambios.
• “Activations”: Campo opcional que indica el número de activa-
ciones que el evento tendrá. Al llegar a ese número, no se activará
más. El valor por defecto es -1, en cuyo caso se activará de manera
ilimitada.