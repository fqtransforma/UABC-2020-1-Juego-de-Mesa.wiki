# Basta 
## Objetivo del juego.
Se juega como el juego normal de “Basta” ,donde una de las tarjetas indicara el tema del cual los niños tienen que escribir la mayor cantidad de palabras posibles y otra tarjeta indicara la letra del abecedario de las cuales iniciaran el listado.


## Interfaz del juego 
El juego consta de 7 botones los cuales son:

-Sacar Carta: Indica el tema a escribir.  
-Sacar Letra: Indica la letra con la que inicien las palabras del tema sacado anteriormente.
-Iniciar: Inicia el juego con un temporizador sin limite alguno solo indica lo que tarda en llenar la lista.    
-Reiniciar: Reinicia el juego.      
-Ayuda: Despliega un mensaje donde contiene la funcionalidad de cada apartado de la interfaz.    
-Salir: Cierra el programa.     
-Regresar: Regresa al usuario al menu de la ruleta.    
![102329373_210608829921030_587871850743231638_n](https://user-images.githubusercontent.com/54755124/83976262-c5d37680-a8ad-11ea-963f-5d72ab7b1943.png)
   



## Funcionalidad del código 
El juego consta de una sola clase:  
  
* Juego basta: En esta clase se desarrolla todas las funcionalidades del juego desde la interfaz gráfica, hasta las reglas que contiene la misma clase, contamos con 10 JPANEL que contienen los botones que en su nombre indica la ubicación de cada uno de ellos, el tiempo, y otros objetos que se observan en la interfaz.  
Las acciones son mediante ActionPerformed donde se invocan distintos metodos principales:   
-Regresar: Solo se utiliza un dispose que limpia la venta y manda a llamar el runner de la ruleta para que el usuario siga jugando.  
-Salir: Finaliza la ejecución de la máquina virtual Java con System.exit.    
-Ayuda: Muestra un solamente un cuadro de dialogo.    
-Iniciar: Comprueba con if si el usuario ha dado clic anteriormente a las tarjetas de letras y tema con una bandera para comprobar y ejecutar el juego, si la bandera aun no se ha encendido mostrara un cuadro dialogo, en caso contrario se habilita la caja de texto para que el usuario comience a escribir.    
-Reiniciar: Llama método reiniciar donde solo cambia valores de bandera y repaint en labels.  
-Sacar: Muestra con la imagen mediante una cadena de string donde la posición es llamada de manera random con un numero la ruta de donde se encuentra la imagen.   
-Letra: Muestra con la imagen mediante una cadena de string donde la posición es llamada de manera random con un numero la ruta de donde se encuentra la imagen.  

