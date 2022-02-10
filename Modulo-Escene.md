# ModuleScene

<p align=justify>
Este es el Módulo que gestiona qué escena está cargada en este momento. También cambia la Escena actual y tiene una transición cada vez que cambia de Escena.
</p>

## ¿Qué es una escena?

<p align=justify>
En la plantilla original, cada escena del juego era un Módulo. Esto no era un sistema eficiente porque no queremos actualizar varias escenas a la vez. En su lugar, necesitamos un único módulo que gestione varias escenas, y decida cuál se actualiza. 
</p>

<p align=justify>
Una escena es un script hecho para determinar una pieza singular del juego que está separada del resto. Por ejemplo, el Menú Principal y el Gameplay son escenas diferentes. Tenemos dos clases padre llamadas SceneGame y SceneMenu, hechas para ser usadas para las escenas del Gameplay y del Menú. 
Ejemplos de escenas SceneGame:
</p>

* Nivel 1
* Nivel 2
* Nivel de jefe

Ejemplos de escenas SceneMenu:

* Intro
* Menú principal 
* Game Over

Usando estas dos plantillas de escenas, podemos crear escenas más fácilmente.

<p align=justify>
Ambas plantillas de escena tienen una Lista de GameObjects. Estos son los GameObjects creados en cada escena. Son manejados por la escena, por lo que cuando una Escena termina cada GameObject en ella es eliminado. Usando este método, no hay necesidad de destruir manualmente cada GameObject creado, ¡sólo tienes que asegurarte de crearlo en una Escena!
</p>

## ¿Qué hace el SceneManager?

<p align=justify>
SceneManager llama a las funciones Start, PreUpdate, Update, PostUpdate y CleanUp de la _escena actual_. Sólo habrá una escena que se actualice a la vez, y las demás simplemente no llamarán a sus funciones. 
</p>

El SceneManager tiene dos funciones principales:

* ChangeScene
* Init

<p align=justify>
En Init se crea el array _scenes_. Aquí estarán todas las escenas del juego. Debes añadir cada escena que crees en este array.
En ChangeScene el ModuleScene llama a CleanUp() en la escena actual y cambia la escena actual por la pasada en la función. Luego llama a Start de la nueva escena actual.
</p>
