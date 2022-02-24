## The project

<p align=justify>
This is a small project made by students. The SDL_Game_Template is a C++ template made with Visual Studio to create small games. This is an improved version of an already existing template created for the Video game Design and Development degree. In our version, we improved the template to be more easily understood and used for students. Although this is a project made to help video game students, everyone can use it. Our goal is to make the programming experience more suitable for those who can't spend much time understanding the base of the code, so they can focus on the main issues.
</p>

## The Wiki

<p align=justify>
In this wiki, you can find the explanation for every piece of code in the repository. As previously mentioned, the goal here is to make video game student's life easier, nonetheless, you should check the wiki out to try and understand the code you'll be working with. We will provide examples and explanations, so it should be easy to understand.
</p>

## Main changes from the original version

We made a lot of changes from the original template. Here is a summary:

There are not so many modules now. We have cut down the number of modules to only the necessary ones. There were many scripts that did not need to be Modules, they weren't made to be enabled during the whole runtime of the application. The Modules converted to regular scripts are:

* ModuleFonts
* ModulePlayer
* ModuleEnemy
* ModuleParticles
* ModuleSceneX (Now converted to ModuleScene, that encapsulates many non-module scenes)

<p align=justify>
The ModuleRender has been improved to allow different layers of rendering. Therefore, the order of rendering is not important now. You can specify in which layer your texture is, and it will render in the order specified.
</p>

<p align=justify>
The ModuleTextures is now keeping track of the loaded textures. So if you try to load the same texture twice the Load() function will return the already charged texture. This makes memory usage more efficient and less likely to increase in runtime.
</p>

<p align=justify>
We added some features to make the game making process easier. The main addition is the GameObject (or Entity) system. This system makes every in-game object a GameObject, that is cleaned from the scene automatically. This allows to create many objects on a scene and not having to delete them manually. This system makes the Scene code cleaner and the programming process simpler.
</p>

<p align=justify>
There is a system on the Application that fixes your game frame rate on a specified FPS, which allows your game to run on different computers at the same speed. Nonetheless, this is not a perfect system.
</p>

<p align=justify>
We added an OnCollisionExit() function to detect when two colliders cease to collide. This is an extremely useful tool for many game logics.
</p>

<p align=justify>
We have removed the <code>enable</code> parameter in the modules, because in this template it is intended to run only one scene at a time, and we will not make use of the enable concept in the project (however, enable will have an important use in more complex projects).
</p>
