## Advertencia sobre el uso de SDL_TTF

En algunos ordenadores, SDL_TTF puede causar espace de memoria en el modo de depuración en Visual Studio. Este problema no se produce en el archivo .exe. Si te encuentras con este problema, ten en cuenta que el producto final no debería verse afectado por esto.

## Cómo usar el Texto

Para usar el Texto, necesitarás:
* TTF_Font
* String con el texto
* SDL_Color con su color de texto deseado

El **TTF_Font** esta proporcionado por ModuleFonts. Este módulo gestiona las TTF_Fonts, por lo que no tienes que inicializarlas y destruirlas manualmente cada vez que las uses. Mira el código de la función Start() de ModuleFonts para ver cómo implementar tus propias fuentes. Acuerdate que hay que crear el enum correspondiente de cada fuente en ModuleFont.h.

![image](https://user-images.githubusercontent.com/54333492/177167944-f996c589-3ec1-4cf6-a43d-bf16e8d68751.png)

 Ademas las fuentes que carga desde Start() debe tener el mismo orden que el enum.

![image](https://user-images.githubusercontent.com/54333492/177168179-a75db2d6-3546-4084-bfa1-93d29e7e9fe4.png)


Para crear un Text incluya el archivo de cabecera "Text.h" y creas una nueva instancia. Rellenas el constructor con la posición, la fuente, el string y el color.

Text hereda de GameObject, así que no necesitas llamar a ninguna función dentro de esta clase. Se actualiza y destruye a sí mismo dentro de la escena actual.
Por otro lado, si quieres cambiar un texto durante el tiempo de ejecución, debes mantener una referencia a este texto (referencia Text*) y utilizar sus funciones de método.