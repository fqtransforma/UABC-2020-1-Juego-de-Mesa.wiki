A Dibujar
Creada mediante 2 clases.

  * SwingPaint:
    Esta clase se utiliza para la creacion de los botones y las acciones de los mismos.
    Se crea el "Frame" principal donde se pinta libremente en el recuadro.
    Se crea controles para aplicar colores y limpiar el recuadro para reutilizacion.
    Creacion de "eventos" para la utilizacion y plasmon de las cartas con las imagenes a pintar.
    Orden de dicho frame con su minimenu.
 
 * DGame:
   Adquiere las extensiones para la utilizacion de los graficos 2D.
   Se llama a la imagen(mosaico blanco) donde se va a dibujar.
   Mecanicas donde se acciona y escucha a los eventos del Mouse.
   Creacion,Analisis y limpia del area de dibujo.
   Aplicacion de los colores.

 * Carta: La clase carta es solo para generar la carta que contiene lo que se actuara, se crea una nueva interfaz y en esta aparaece la carta, 
   una vez que se haga click al icono de la carta. Dentro del metodo IniciarComponentes, por medio de if, se genera un numero random de 1 al 29
   y se crea el label que coniene la imagen. Ademas el metodo Carta inicia la interfaz y llama a el label con la carta. Dentro del metodo show en 
   la clase SwingPaint se creo el actionListener del boton "jugarBtn", llama al metodo "juego", en este metodo se crea un objeto de la clase Carta
   y se hace visible.


Se importaron las librerias
javax.swing
java.awt
MouseAdapter
MouseEvent
MouseMoitionAdapter