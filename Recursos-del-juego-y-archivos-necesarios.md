Lo primero que se debe hacer antes de crear un juego es ser consciente de todos los archivos que están involucrados en este proceso.  

Todos los archivos necesarios para el funcionamiento de los juegos creados con MMOTFG se encuentran en la carpeta Assets. A su vez, dentro de la carpeta Assets se encuentran varias subcarpetas, cada una de las cuales alberga un tipo de archivo distinto. El cometido de cada una de estas carpetas se indica a continuación.

## Private

En esta carpeta irán dos archivos con el [token de Telegram](https://github.com/El-AMPA/MMOTFG/wiki/Conexi%C3%B3n-con-un-bot-de-Telegram) y el [token de Firebase](https://github.com/El-AMPA/MMOTFG/wiki/Conexi%C3%B3n-con-la-base-de-datos-de-Firebase), respectivamente.  

- El token de Telegram deberá ir escrito en un archivo token.txt. Lo más recomendable es crear el archivo, copiar la cadena de texto del token, guardarlo y cerrarlo. El token es lo único que debe ir escrito en ese archivo.

- El token de firebase será el archivo que hemos obtenido en su sección correspondiente. Lo único que hay que hacer es copiarlo en esta carpeta y cambiar su nombre a firebase-admin.json. Es muy importante realizar este cambio para que el programa pueda leer el archivo.

## GameFiles

En esta carpeta irán los archivos de datos esenciales para el funcionamiento del juego. La forma en la que se han de editar se explicará en las siguientes secciones. De momento, es muy importante cercionarse de que en esta carpeta se encuentran los siguientes archivos:  

- attacks.json
- directionSynonyms.json
- enemies.json
- items.json
- map.json
- player.json

## Audios / Images

En estas carpetas irán colocados los archivos multimedia que vayan a ser necesarios en el funcionamiento del juego (y que irán referenciados en los archivos .json del juego).  

En la carpeta Audios irán los archivos de audio (los cuales es recomendable que estén en formato mp3 por cuestiones de compatibilidad) y en la carpeta Images irán las imágenes (que pueden estar en formato .jpg, .png o .gif).