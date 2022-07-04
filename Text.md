## Warning about using SDL_TTF

In some computers, SDL_TTF may cause memory leaks on debug mode in Visual Studio. This problem doesn't occur using the .exe file. If you come across this problem, keep in mind the final product shouldn't be affected by this.

## How to use Text

To use the Text, you will need:
* TTF_Font
* String with text
* SDL_Color with your desired text color

The **TTF_Font** can be provided using ModuleFonts. This module manages TTF_Fonts, so you don't have to initialize and destroy them manually each time you use them. Look at the code in the Start() function of ModuleFonts to see how to implement your own fonts.

To create a Text include the "Text.h" header file and create a new instance. Fill the constructor with the position, Font, string and color.

![image](https://user-images.githubusercontent.com/54333492/177167944-f996c589-3ec1-4cf6-a43d-bf16e8d68751.png)

Fonts opened at Start() must follow the same order as the FontEnum enum.

![image](https://user-images.githubusercontent.com/54333492/177168179-a75db2d6-3546-4084-bfa1-93d29e7e9fe4.png)

Text inherits from GameObject, so you don't need to call any function inside this class. It updates and destroys itself inside the current scene.
On the other hand, if you want to change a text during runtime, you must keep a reference to this text (Text* reference) and use its method functions.