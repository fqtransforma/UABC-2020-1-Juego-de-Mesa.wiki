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

![102380604_348017592849296_3029429916658733427_n](https://user-images.githubusercontent.com/54755124/83976230-9c1a4f80-a8ad-11ea-96be-9579990a2285.png)



## Funcionalidad del codigo
-RuletaGui:extendes Jframe y consta de distintos botones y un constructor con sus respectivos actionListener,cada submetodo(boton) contiene un Switch Case para su funcionalidad.  
-*sub-Menu de Botones:   
--*Salir:  sale del juego devolviendo al menú se selección.    
--*Girar Ruleta: da inicio al gif de ruleta para selecciona el juego.     
--*Jugar: inicia el juego seleccionado.     
--* Ayuda: despliega un mensaje para guiar al usuario.
    