<p align=justify>
Este módulo es el que gestiona los objetos de renderizado actuales, los ordena en capas y los imprime en pantalla en el orden correcto. Para ello, el módulo contiene una clase llamada RenderObject, donde se almacena la información de los objetos de renderizado, y una Lista de RenderObject, donde se ordena cada objeto antes de dibujarlo en pantalla.
</p>

## RenderObject

La clase RenderObject contiene la siguiente información:

### Variables Globales

* RenderType

  El tipo de RenderObject. Puede ser TEXTURE, o RECT.
 
* Name

  El nombre del RenderObject, para facilitar debugging.

* DestRect

  El Rectángulo de destino, como un SDL_Rect. Tambien contiene la posición donde se dibujará la textura.

* Layer, OrderInLayer

  El int que determina el orden de dibujo del objeto dentro de su capa.

* Escala

  La escala del renderObject

* speedRegardCamera

<p align=justify>
  La velocidad a la que se mueve el objeto respecto a la cámara. Si la cámara se mueve, el objeto se moverá en consecuencia. 1, el objeto se moverá a la misma velocidad que la cámara. 0, el objeto no se moverá, por lo tanto, siempre estará en la misma posición en la pantalla.
  1 = Objetos del juego 0 = HUD, UI, Menús...
</p>

* Dibujar

  Determina si el objeto actual será dibujado en la pantalla o no.

### Variables de Textura

* Textura

  La actual SDL_Texture cargada en el objeto de renderizado.

* Sección

  La sección que pillará de la imagen original.

* Flip

  Determina la orientación de la textura.

* Rotación

  Determina cuántos grados se rota la textura.

* TextureCenterX TextureCenterY

 Determina la posición del centro de la textura (tambien se puede interpretar como un offset)

### Variables del Rectángulo

* Color

  El color del rectángulo

* Relleno

  Determina si el rectángulo será rellenado de color.

## Clasificación de RenderObjects

Cada RenderObject se almacena en la lista de renderObjects en ModuleRender. cada objeto se ordena en base a sus variables "layer"  y "orderInLayer" cada frame. Una vez ordenados, los renderObjects se dibujan en pantalla en el orden correcto.

Cada capa es un RenderLayer, con dos variables:

* Sort

  Un booleano que determina si los objetos renderizados en esta capa deben ser ordenados. Útil para las capas dedicadas a los sprites de fondo, donde demasiadas texturas podrían reducir el rendimiento de la aplicación.

* RenderObjects

  La lista de objetos de renderizado almacenados en esta capa.

Por defecto, la ordenación está desactivada. Para habilitar la ordenación en una capa debe modificar dentro de la función Init() de ModuleRender. 
Utilice `renderLayers[layerIndex].sort = true;`.


Traducción realizada con la versión gratuita del traductor www.DeepL.com/Translator