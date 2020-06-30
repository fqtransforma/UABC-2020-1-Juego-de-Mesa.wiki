# Funcionalidad del juego
El juego de actuacion es basicamente como un juego de mimica, el jugador debera de sacar unacarta, en este caso se genera un numero aleatorio, para seleccionar una carta, son 16 cartas en total, y el jugador debera de actuar lo que la carta diga.
## Como se selecciona cada carta
Para la creacion de las cartas, dentro del metodo "IniciarComponentes", segenera un numero random entre 1 y 16 (utilizamos la libreria util.Random), una vez generado el numero, por medio de if se selecciona la carta, el numero que se le asigno a cada carta fue totalmente random, asi si se cumple con la condicion (numero generado), se crea la etiqueta que contendra la carta, ahi mismo se le asigna a la carta su posicion, y su tamaño, asi como la agregamos al panel (todo esto a partir de la linea 37 hasta la 163).
### Metodo ColocarBotones
Una vez que se genera la carta, dentro del metodo de IniciarComponentes, se llama al metodo ColocarBotones, este meodo contiene los atributos de los botones de "correcto" e "incorrecto", ahi tambien le damos las caracteristicas a cada boton, asi como tambien la creacion de sus actionListener, esto para que cuando se presionene tengan sonido.
### Metodo Iniciar y Actuacion
En este metodo lo unico que hacemos es mandar llamar a nuestro metodo actuacion, ya que en este metodo se crea y se inicia el JFrame, se le da el titulo, donde lo colocaremos en pantalla, asi como cuando queremos que cierre, ademas se manda llamr al metodo "IniciarComponentes".
