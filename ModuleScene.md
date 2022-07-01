<p align=justify>
This is the Module that manages what scene is loaded right now. It also changes the current Scene and has a transition each time it changes Scene.
</p>

## What is a scene?

<p align=justify>
On the original template, every scene of the game was a Module. This was not an efficient system because we dont want to update several scenes at once. Instead, we need a single module that manages several scenes, and decides which one is updating. 
</p>

<p align=justify>
A Scene is a script made to determine a singular piece of the game that is separated from the rest. For example, the Main Menu and the Gameplay are different scenes. We have two father classes named SceneGame and SceneMenu, made to be used for Gameplay and Menu scenes. 
Examples of SceneGame scenes:
</p>

* Level 1
* Level 2
* Boss level

Examples of SceneMenu scenes:

* Intro
* Main Menu 
* Game Over

Using these two scene templates, we can create scenes more easily.

<p align=justify>
Both scene templates have a List of GameObjects. These are the GameObjects created on each scene. They are manged by the scene, so when a Scene ends every GameObject on it is deleted. Using this method, there's no need no manually destroy every GameObject created, you just have to make sure you create it on a Scene!
</p>

## What does the SceneManager do?

<p align=justify>
SceneManager calls the Start, PreUpdate, Update, PostUpdate and CleanUp functions of the _current scene_. There will be only one scene updating at once, and the other will simply not call their functions. 
</p>

The SceneManager has two main functions:

* ChangeScene
* Constructor

<p align=justify>
On Constructor you create the _scenes_ array. In here there will be all the scenes of the game. You must add every scene you create in this array.
On ChangeScene the ModuleScene calls CleanUp() on the current scene and changes the current scene to the one passed on the function. Then calls Start of the new current scene.
</p>

To change the current scene use ChangeSceneRequest(). This will need an enum that represents the scene you want to change to, and a float for the fade effect speed. 

## How to add a scene

Check the enum class SceneName and add an item for every scene you add. Then, in the ModuleScene constructor add an instance of the new scene inside the scenes array. 

### Using the Scene methods

After creating a Scene, you will need to override the virtual methods to use it. Remember to call the father methods at the end of your overwritten ones.
![image](https://user-images.githubusercontent.com/76749150/176868243-52303458-6942-4304-8012-365f839dcd40.png)

