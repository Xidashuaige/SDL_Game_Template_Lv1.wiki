## ¿Qué es una partícula?

Una partícula es un objeto que tiene una imagen, un tiempo de vida y una velocidad. La partícula desaparecerá cuando se agote su tiempo de vida. Mientras tanto, la imagen de la partícula se moverá en la pantalla con la velocidad dada. 

Ejemplos de partículas:
 * Animación de muerte del jugador:
   
   Cuando el jugador tiene que morir, normalmente se elimina esa instancia de jugador de la escena. Pero si haces esto, el sprite del jugador desaparecerá también. Una solución sencilla para que el sprite del jugador no desaparezca inmediatamente, es crear una partícula con la animación del muerte del jugador en la misma posición. De esta manera, puedes destruir el jugador de la escena y dejar una partícula donde estaba el jugador.

* Efectos especiales:

  A veces queremos crear pequeños efectos especiales que no se pueden hacer sólo con una animación. Puedes usar la clase Particle para crearlos si quieres que desaparezcan en un tiempo determinado. 

* Pop-ups de texto:

  Si necesitas mostrar un pequeño texto en pantalla que indique alguna información (como cuánto daño hizo tu jugador) y que luego desaparezca, la clase Particle es la solución perfecta. Sólo tienes que darle la imagen correcta para que se muestre.

## Cómo usarla

Para utilizar la clase Particle, necesitarás crear una clase que herede de ella. Luego, puedes agregar los parámetros que necesites para esa partícula. Una vez hecho esto, puedes simplemente crearla en la Escena, o en cualquier otro lugar, cuando sea necesario con un `New XXXParticle()`.