<p align=justify>
This Module is the one that manages current rendering objects, sorts them on layers and prints them on screen in the correct order. In order to do this, the module contains a class named RenderObject, where the rendering object information is stored, and a RenderObject's List, where every object is sorted before drawing on screen.
</p>

## RenderObject

The RenderObject class contains the following information:

### Global Variables

* RenderType

  The RenderObject type. It can be TEXTURE, or RECT.
 
* Name

  The name of the RenderObject, for debugging purposes

* DestRect

  The destination Rectangle, as an SDL_Rect. This is the position where the texture will be drawn.

* Layer, OrderInLayer

  The int that determines the order of drawing of the object.

* Scale

  The scale of the renderObject

* speedRegardCamera

<p align=justify>
  The speed at which the object moves regarding the camera. If the camera moves, the object will move accordingly. At Speed 1, the object will move at the same speed as the camera. At speed 0 the object wont move, therefore, it is always on the same position on screen.
  1 = In-Game Objects 0 = HUD, UI, Menus...
</p>

* Draw

  Boolean that determines if the current object will be drawn

### Texture Variables

* Texture

  Current SDL_Texture charged on the render object.

* Section

  The section drawn form the original image.

* Flip

  SDL_RenderFlip varaible. Determines the orientation of the texture.

* Rotation

  Float that determines how many degrees the texture is rotated.

* TextureCenterX TextureCenterY

  Int that determines the position of the center of the texture

### Rectangle Variables

* Color

  The rectangle color

* Filled

  Boolean that determines if the rectangle is color-filled.

## Sorting RenderObjects

Every RenderObject is stored at the renderObjects list on ModuleRender. Once per frame, every object is sorted based on its _layer_ and _orderInLayer_ variables. Once they are sorted, the renderObjects are drawn on screen in the correct order.

Every Layer is stored as a RenderLayer, with two variables:

* Sort

  A boolean that determines if the objects rendered on this layer must be sorted. Useful for layers dedicated to Background sprites, where too many textures might reduce the application performance.

* RenderObjects

  The list of render objects stored on this layer.

By default, sorting is disabled. To enable sorting in a layer check the code inside the Init() function of ModuleRender. 
Use `renderLayers[layerIndex].sort = true;`




