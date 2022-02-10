# ¿Cómo funciona?

<p align=justify>
Esta plantilla crea una aplicación que trabaja con diferentes Módulos al mismo tiempo. Una vez por frame, la Aplicación llama a las funciones PreUpdate, Update y PostUpdate de cada uno de los Módulos. Cuando la Aplicación se hace, llama a Start de cada Módulo, y cuando termina, llama a CleanUp de cada Módulo. En resumen, los Módulos son los que dan vida a la Aplicación, y consisten en las principales funcionalidades que hacen que la aplicación funcione.
Esto significa que sólo las partes más básicas e importantes de la aplicación deben ser un Módulo.
</p>

Dentro de cada Módulo hay una funcionalidad que proporcionar. Aquí hay un resumen de lo que hace cada Módulo:

### ModuleWindow

<p align=justify>
Crea y destruye la Ventana. Es el Módulo responsable de cambiar el tamaño de la pantalla y alternar entre ventana y FullScreen.
</p>

### ModuleAudio

Carga audios y música en la aplicación. Permite reproducirlos desde cualquier parte de la Aplicación.

### ModuleInput

Para detectar el input del usuario. No hemos cambiado nada en este script.

### ModuleTextures

<p align=justify>
Carga cada Textura en la Aplicación. También las gestiona para destruirlas cuando la Aplicación termina. Esto facilita el proceso de carga de texturas, y evita las fugas de memoria por olvidar destruir las texturas.
</p>

### ModuleRender

Renderiza todas las texturas una vez por fotograma. También las ordena en capas y las muestra en el orden correcto. 

### ModuleCollisions

<p align=justify>
Un módulo muy simple para controlar las colisiones entre los Colliders. Es una versión simplificada de un ModulePhysics, ya que sólo contiene la lógica de intersección. No hay Física en esta plantilla
</p>

### ModuleScenes

<p align=justify>
El módulo principal para gestionar la Escena actual mostrada. El usuario sólo puede estar en una escena a la vez. Cuando se cambia la escena actual, se hace usando este Módulo. Se asegura de que no quede ninguna asignación de memoria y se inicie la siguiente Escena. También contiene una transición de escena a escena si se quiere.
</p>
