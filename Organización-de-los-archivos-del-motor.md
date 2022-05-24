En este artículo se explicará la organización de los archivos de MMOTFG para aquellos desarrolladores que deseen modificar la funcionalidad del framework.

## Directorio raíz

En esta carpeta se encuentran varios archivos importantes:  

- El archivo **.gitignore**, importante para subir el código de proyecto a repositorios de git.
- El script **dockerBuildAndRunBot**, que creará una imagen de Docker a partir del código del proyecto y ejecutará automáticamente un contenedor a partir de ella.
- El script **dockerDeploy**, que creará también una imagen de Docker y la desplegará al servidor de Azure (ver [la sección de despliegue](https://github.com/El-AMPA/MMOTFG/wiki/Despliegue-de-MMOTFG-a-un-servidor-externo)).

## Carpeta MMOTFG_Bot (solución de Visual Studio)

En esta carpeta se encuentra el archivo **MMOTFG_Bot.sln**, correspondiente a la solución de Visual Studio del proyecto. En esta misma carpeta se encuentra otra del mismo nombre en la que se encuentran los archivos de código propiamente dichos.

## Carpeta MMOTFG_Bot (archivos de código)

En esta carpeta se encuentran algunos archivos importantes:  

- **Program.cs**, que contiene el código de entrada del proyecto (la función _main_).
- **RNG.cs**, que contiene una clase que se encarga de la generación de números aleatorios.
- **Dockerfile**, que contiene una serie de instrucciones para compilar el código del proyecto y crear una imagen de Docker a partir de los archivos del programa.

Además, en esta carpeta se encuentran las siguientes subcarpetas:  

- **Assets**, que contiene los archivos necesarios para la creación del juego (ver la sección de [recursos del juego](https://github.com/El-AMPA/MMOTFG/wiki/Recursos-del-juego-y-archivos-necesarios)).
- **obj**, que es la carpeta donde Visual Studio almacena por defecto los ejecutables compilados del programa.
- **Navigation** representa el módulo de navegación del juego. Dentro de ella, **Map.cs** implementa una clase que gestiona el mapa del juego, y cuya representación interna se compone de nodos, que son instancias de la clase Node, presente en el archivo **Node.cs**. Finalmente, **ProgressKeeper.cs** se encarga de la presistencia de los datos de los jugadores al navegar por el mapa.

