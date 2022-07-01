# What is a GameObject

The GameObjects are the class responsable for making every object of the game part of a unique system. This class is the father of every in-game object that requires any of the following:

* Position
* Collider

If an object does not require a position or a collider, it is not a GameObject. An example could be any underlaying system that manages points or time, and does not require a position or has an instance in the gameplay.

Every GameObject will be managed by the scene where it is created. The [Scene](https://github.com/Xidashuaige/SDL_Game_Template_Lv1/wiki/ModuleScene) is responsable for starting, updating and deleting every game object created on scene.

## GameObject functions

The GameObject class containts the following functions:

* Start

  Function to initialize the required varaibles for the GameObject. For example, the gameObject texture, if it has one.

* PreUpdate

  Function for logic that must occur before other main functionalities. Usually for input.

* Update

  Function for updating the game object state. If you don't want your Collider to follow your GameObject position, you can omit this call.

* PostUpdate

  Last step of the GameObject update. Usually used for drawing. Here is the ideal place to call the render functions for drawing the texture.

* OnCollisionEnter

  Function that triggers when the GameObject collider detects a collision with another Collider.

* OnCollisionExit

  Function that trigger when the GameObject collider detects that the collision with another Collider has ended.

* CleanUp

  Function to deallocate the memory usage.

## Overriding GameObject functions

When using a GameObject you will need to override it's method implementations to create your own code, but you still want to execute the GameObject father methods. To do this, add a call to the GameObject methods at the end of every overwritten method you made.

![image](https://user-images.githubusercontent.com/76749150/176868819-29b0d9cd-31c8-4ad2-bd38-977b726ae4fb.png)

## Using GameObject Colliders

To create a collider use the protected variable "col", and initialize it using its constructor.

`col = new Collider({ pos.x,pos.y, 18,24 }, this, "Player", { 3, 0});`

To detect collisions, override the OnCollisionEnter() and OnCollisionExit() methods. 
Inside these methods you can check what collided with your game object, and execute code depending on the colliding object.
You can use the `tag` and `name` variables to check what you collided with.

Example:

![image](https://user-images.githubusercontent.com/76749150/176870763-98dc70a7-a16f-4da9-8d8b-6015b6e18659.png)

Also, if you want to access the data of the GameObject you collided, you can cast this object to the desired class. Be careful, if you cast it to an incorrect class it won't work. Check the image above.

If you want to change the collisions color on debug mode (Set to F1) you can change the ´debugColor´ variable inside Collider.

