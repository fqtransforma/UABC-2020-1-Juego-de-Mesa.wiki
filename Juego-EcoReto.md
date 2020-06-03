# Eco Reto
## Objetivo del juego
El niño o tallerista sacará una tarjeta que indicará el reto a realizar individual o grupalmente, dependiendo de la actividad que indique la tarjeta.

## Interfaz del juego
El submenú se desplegará cuando la flecha de la ruleta indique el icono de EcoReto y el usuario presione el botón jugar.
  
Este submenú consta de tres 4 botones:
  
-Botón de ayuda: Mostrara un mensaje donde te ayudara con cualquier duda que surja durante la navegación del juego. 
     
-Botón de spam: Mostrara las redes sociales de la campaña la cual va dirigido este juego.
       
-Botón de cerrar: Se cerrará el submenú de Eco Reto y mostrará nuevamente la ruleta.
      
-Botón de juego: Iniciara el juego con cambio de fondo y botones.
       

![](https://user-images.githubusercontent.com/54569464/83688568-7b4ab500-a5a2-11ea-8a9d-98b871e7bd80.png)


Cuando se inicia el juego obtendremos un nuevo entorno en la interfaz donde este solo constara de dos botones:

Botón de regresar: Se saldrá del juego y mostrará el submenú de Eco Reto.  
Botón de tarjeta: Cada clic que haga el usuario mostrara un reto diferente el cual tendrá que cumplir 


![](https://user-images.githubusercontent.com/54569464/83691058-9b7c7300-a5a6-11ea-961e-ad8dbc39d8be.png)

![](https://user-images.githubusercontent.com/54569464/83691988-ff536b80-a5a7-11ea-8b0f-b130c7e766a4.png)

## Funcionalidad de código  
Este submenú consta de 6 clases las cuales son:  
* GBUTTON: Esta clase es extendida de JBUTTON donde contiene en el constructor se manda llamar a VECTOR2 que definirá el tamaño del botón, y un String donde está la ruta de la imagen del botón en dado caso que el botón sea una imagen.
    
* HOME: Esta clase es extendida de JPANEL que es el submenú del juego Eco Reto junto con algunas bibliotecas de clases que es el Jframe (Windows app) y popup, esta clase contiene las imágenes de botones con acciones definidas mencionadas anteriormente y un JLABEL que es el icono central con un moserMoved para hacer cambios de dimensiones. 
   
* IMAGETOOL: Esta clase retornara el url de donde se encuentra la imagen y también creara iconos cada vez que sea llamado como objeto.   
     
* POPUP: Esta clase es extendida de JPANEL donde se usa repaint para trabajar en la misma área, esta clase contiene el juego donde contiene dos botones que solamente regresa (su visible se cambia), y la tarjeta muestra mensajes randoms de una cadena string con distintas rutas y un generador de números random.  
  
* VECTOR2: Esta clase extendida de serializacion que solo retornara las dimensiones X, Y. 
    
* WINDOWSAPP: Esta clase es extendida de JFRAME, que solo agrega a la clase HOME para ser visualizada e iniciada. 
