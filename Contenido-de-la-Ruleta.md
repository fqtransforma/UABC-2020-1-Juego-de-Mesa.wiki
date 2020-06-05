# Ruleta  

## Objetivo 
La ruleta puede ser girada por el guía/tallerista o por el niño. Cada que la ruleta gire la flecha apuntará hacia alguna eco-actividad que debe realizar el niño en equipos o el grupo en general; dependiendo de cada actividad y la decisión del tallerista.  
Cada acción de la ruleta contiene un set de tarjetas con la indicación a realizar, dependiendo hacia donde apunte la flecha.

## Interfaz
El juego de la ruleta consta solo de 4 botones, la funcionalidad de cada uno de ellos es:  
  
-Girar la ruleta: Muestra una animacion de como gira la ruleta, y al azar la flecha indica una actividad a realizar.  
-Jugar: Inicia el juego que la flecha indica.  
-Ayuda:  Desplega un mensaje que asiste al usuario con dudas respecto a la jugabilidad.  
-Salir: Cierra la pantalla del juego y muestra la interfaz del menu principal.  

![101664508_275977973602435_1630110740767571968_n](https://user-images.githubusercontent.com/54569464/83718222-7bba6e80-a5e9-11ea-95b4-c2bd75010d8c.png)


## Funcionalidad del codigo
-RuletaGui:extendes Jframe y consta de distintos botones y un constructor con sus respectivos actionListener,cada submetodo(boton) contiene un Switch Case para su funcionalidad.  
-*sub-Menu de Botones:   
--*Salir:  sale del juego devolviendo al menú se selección.    
--*Girar Ruleta: da inicio al gif de ruleta para selecciona el juego.     
--*Jugar: inicia el juego seleccionado.     
--* Ayuda: despliega un mensaje para guiar al usuario.
    