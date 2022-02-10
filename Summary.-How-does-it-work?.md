# How does it work?

<p align=justify>
This template creates an application that works with different Modules at the same time. Once per frame, the Application calls the PreUpdate, Update and PostUpdate functions of each every Module. When the Application is made, it calls Start of each Module, and when it ends, it calls CleanUp of each Module. In summary, the Modules are what makes the Application alive, and consist on the very main functionalities that make the application work.
This means that only the most basic and important parts of the application should be a Module.
</p>

Inside of every Module there is a functionality to provide. Here's a Summary of what Every Module does:

### ModuleWindow

<p align=justify>
Creates and destroys the Window. It is the Module responsable for changing the screen size and toggling between windowed and FullScreen.
</p>

### ModuleAudio

Charges Audios and Music into the Application. It allows to reproduce them from any part of the Application.

### ModuleInput

To detect input from the user. We have not changed anything on this script.

### ModuleTextures

<p align=justify>
Charges every Texture into the Application. It also manages them to destroy them when the Application ends. This makes the process of charging textures easier, and prevents memory leaks from forgetting to destroy textures.
</p>

### ModuleRender

It renders all textures once per frame. It also orders them on layers and shows them on the correct order. 

### ModuleCollisions

<p align=justify>
A very simple Module to control Collisions between Colliders. It's a simplified version of a ModulePhysics, for it only containts intersection logic. There is no Physics in this template
</p>

### ModuleScenes

<p align=justify>
The main module to manage the current Scene displayed. The user can only be in one scene at the time. When you change the current scene, you do it using this Module. It ensures there is no memory allocations left behind and Starts the next Scene. It also contains a transition from scene to scene if wanted to.
</p>

