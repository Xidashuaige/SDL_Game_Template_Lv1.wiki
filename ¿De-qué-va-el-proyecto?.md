## El proyecto

<p align=justify>
Este es un pequeño proyecto realizado por estudiantes. El SDL_Game_Template es una plantilla C++ hecha con Visual Studio para crear pequeños juegos. Se trata de una versión mejorada de una plantilla ya existente generada para la carrera de Diseño y Desarrollo de Videojuegos. En nuestra versión, hemos mejorado la plantilla para que sea más fácil de entender y utilizar para los estudiantes. Aunque este es un proyecto hecho para ayudar a los estudiantes de videojuegos, cualquiera puede usarlo. Nuestro objetivo es hacer que la experiencia de programación sea más adecuada para aquellos que no pueden dedicar mucho tiempo a entender la base del código, para que puedan centrarse en los temas principales.
</p>

## La Wiki

<p align=justify>
En este wiki, puedes encontrar la explicación de cada pieza de código en el repositorio. Como se ha dicho anteriormente, el objetivo de aquí es hacer la vida de los estudiantes de videojuegos más fácil, no obstante, deberías consultar la wiki para intentar entender el código con el que vas a trabajar. Proporcionaremos ejemplos y explicaciones, por lo que debería ser fácil de entender.
</p>

## Principales cambios respecto a la versión original

<p align=justify>
Hemos hecho muchos cambios con respecto a la plantilla original. Aquí hay un resumen:
</p>

Ahora no hay tantos módulos. Hemos reducido el número de módulos a solo los necesarios. Había muchos scripts que no necesitaban ser Módulos, no necesitaban ser habilitados durante todo el tiempo de ejecución de la aplicación. Los Módulos convertidos en scripts regulares son:

* ModuleFonts
* ModulePlayer
* ModuleEnemy
* ModuleParticles
* ModuleSceneX (ahora convertido en ModuleScene, que encapsula muchas escenas no modulares)

<p align=justify>
El ModuleRender ha sido mejorado para permitir diferentes capas de renderizado. Por lo tanto, el orden de renderizado no es importante ahora. Puedes especificar en qué capa está tu textura, y se renderizará en el orden especificado.  
</p>

<p align=justify>
El ModuleTextures ahora lleva la cuenta de las texturas cargadas. Así que si intenta cargar la misma textura dos veces, en su lugar la función Load() devolverá la textura ya cargada. Esto hace que el uso de la memoria sea más eficiente y menos probable que aumente en tiempo de ejecución.
</p>

<p align=justify>
Hemos añadido algunas características para facilitar el proceso de creación del juego. La principal adición es el sistema GameObject (o Entidad). Este sistema hace que cada objeto en el juego sea un GameObject, que se limpia de la escena automáticamente. Esto permite crear muchos objetos en una escena y no tener que borrarlos manualmente. Hace que el código de la escena sea más limpio y el proceso de programación más sencillo.
</p>

<p align=justify>
Hay un control de FPS en la aplicación que fija la velocidad de fotogramas de su juego en un FPS especificado. Esto permite que el juego se ejecute en diferentes ordenadores a la misma velocidad. Sin embargo, este no es un sistema perfecto.
</p>

<p align=justify>
Hemos añadido una función OnCollisionExit() para detectar cuando dos colliders dejan de colisionar. Esta es una herramienta extremadamente útil para muchas lógicas de juego.
</p>

<p align=justify>
Hemos quitado el parámetro enable en los módulos, ya que en esta plantilla está pensado que solo ejecute una escena en mismo tiempo, y no haremos uso del concepto enable en el proyecto(no obstante, enable tendrán un uso importante en proyectos más complejos).
</p>