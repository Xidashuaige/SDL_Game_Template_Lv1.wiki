## What is a Particle?

A particle is an object that has an image, a lifetime, and a velocity. The particle will disappear after its lifetime runs out. Meanwhile, the particle's image will move on screen with the given velocity. 

Examples of particles:
 * Player Dying animation:
   
   When the player has to die, you would normally eliminate that player instance from the scene. But if you do this, the player sprite will disappear as well. A simple solution to not immediately make the player sprite disappear, is to create a particle with the player animation playing. This way, you can destroy the player from the scene and leave a particle where the player was.

* Special effects:

  Sometimes you will want to create small special effects that can't be made with just an animation. You can use the Particle class to create them if you want them to disappear in a given time. 

* Text pop-ups:

  If you need to show a small text on screen that indicates some information (like how much damage your player made) and then disappears, the Particle class is the perfect solution. You just need to give it the correct image to display.

## How to use it

To use the Particle class, you will need to create a class that inherits from it. Then, you can add whatever parameters you need for that particular particle. Once this is done, you can simply create it on Scene, or anywhere else, whenever needed.
