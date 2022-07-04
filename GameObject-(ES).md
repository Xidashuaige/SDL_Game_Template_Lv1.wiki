# Qué es un GameObject

Los GameObjects son la clase responsable de que cada objeto del juego forme parte de un sistema único. Esta clase es el padre de todo objeto del juego que requiera alguno de los siguientes elementos

* Posición
* Colision
* Dibujado en cada frame

Si un objeto no requiere estos elementos, no hace falta que sea un GameObject. Un ejemplo podría ser cualquier sistema manager que gestiona puntos o tiempo, y no requiere una posición o tiene una instancia en el juego.

Cada GameObject será gestionado por la escena donde se crea. [Scene](https://github.com/Xidashuaige/SDL_Game_Template_Lv1/wiki/ModuleScene-(ES)) es responsable de iniciar, actualizar y borrar cada objeto de juego creado en la escena.

## Funciones de GameObject

La clase GameObject contiene las siguientes funciones:

## Start

  Función para inicializar los varaibles necesarios para el GameObject. Por ejemplo, la textura del gameObject, colision, animacion, etc.

* PreUpdate

  Función para la lógica que debe ocurrir antes de otras funcionalidades principales. suele ser utilizada para pillar la Inputs

* Update

  Función para actualizar el estado del objeto del juego. Si no quiere que su Collider siga la posición de su GameObject, puede omitir esta llamada.

* PostUpdate

  Último paso de la actualización del GameObject. Usualmente se usa para dibujar. Aquí es el lugar ideal para llamar a las funciones de renderizado para dibujar la textura.

* OnCollisionEnter

  Función que se dispara cuando el colision del GameObject detecta una colisión con otro Collider.

* OnCollisionExit

  Función que se dispara cuando el colision GameObject detecta que la colisión con otro Collider ha terminado.

* CleanUp

  Función donde se puede desasignar el uso de la memoria que habia alojado.

## Sobreescritura de funciones de GameObject

Cuando uses un GameObject necesitarás sobreescribir sus implementaciones de métodos para crear tu propio código, pero aún necesitas ejecutar los métodos padre del GameObject. Para esto, añades una llamada a los métodos de GameObject al final de cada método sobrescrito que hayas hecho.

![image](https://user-images.githubusercontent.com/76749150/176868819-29b0d9cd-31c8-4ad2-bd38-977b726ae4fb.png)

## Usando Colliders de GameObject

Para crear un collider usa la variable protegida "col", e inicialízala usando su constructor.

`col = new Collider({ pos.x,pos.y, 18,24 }, this, "Player", { 3, 0});`

Para detectar colisiones, sobreescribe los métodos OnCollisionEnter() y OnCollisionExit(). 
Dentro de estos métodos puedes comprobar qué ha colisionado con tu objeto del juego, y ejecutar código en función del objeto que colisiona.
Puedes utilizar las variables `tag` y `name` para comprobar con qué has colisionado.

Ejemplo:

![image](https://user-images.githubusercontent.com/76749150/176870763-98dc70a7-a16f-4da9-8d8b-6015b6e18659.png)

Además, si quieres acceder a los datos del GameObject con el que colisionaste, puedes forzar este objeto para que sea a la clase deseada (esta clase debe ser hijo de GameObject). Ten cuidado, si lo haces con una clase incorrecta no funcionará. Revisa la imagen de arriba.

Si quieres cambiar el color de las colisiones en el modo de depuración (Poner en F1) puedes cambiar la variable `debugColor` del collider.