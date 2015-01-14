**REUNIÓN GRUPO IA (13-nov-2014)**

Especificación de los elementos del juego.

Hemos estado diseñando una posible interfaz que sirva para controlar las fichas. 
Necesitamos ponernos de acuerdo con IU a la hora de considerar las fichas.

Hemos definido los posibles tipos de piezas y se lo hemos enviado a IU.

Lo que les hemos enviado es un documento donde se definen todas las piezas además de decirles cuantas piezas hay de cada tipo.

Definición de una ficha del juego original:

Cada ficha consta de 6 propiedades Arriba 1, Izquierda 2, Abajo 3, Derecha 4, Cruce de caminos 5, Monasterio 6, Escudo 7.
 

Tipo 1 (3+1 ficha madre):
* 1 Ciudad
* 2 Camino
* 3 Campo
* 4 Camino
* 5 no
* 6 no
* 7 ninguna
 

Y así seguiríamos con cada una de las piezas (lo que está entre paréntesis es el número de piezas que hay de ese tipo)

Hemos estado pensando en la idea de un tablero. Aunque no sabemos cómo considerar las posiciones (IU suponemos que les interesa las posiciones en el canvas pero quizás nosotros podamos hacer una traslación a otro sistema de referencia más fácil). 
Hemos estado hablando sobre cómo hacer el recuento de puntos y vemos necesario el ir controlando la unión de piezas para conocer la formación de zonas en el mapa (caminos, ciudades, campos, monasterios). Coincidimos en que eso será más adelante. 
Hemos preparado una reunión con los demás grupos el día 19-NOV-2014.

-------------------------------------------------------------------------------------------------------

**REUNIÓN CON IU Y PL (19-NOV-2014)**

En esta primera reunión hemos establecidos los límites lógicos entre grupos.

Hemos llegado al acuerdo de que nosotros debemos proporcionar una interfaz que puedan usar ambos grupos.
Dicha interfaz se encargará de las labores lógicas del juego: 
* Herramienta para poder colocar fichas en el tablero del juego (no tablero visual).
* Herramienta para tener control sobre las fichas que están en juego y las que han sido jugadas. 
* Herramienta para controlar los seguidores.
* Herramienta para poder comenzar una partida a partir de datos iniciales (para PL).
* Herramienta para poder devolver los datos de una partida (para PL).

Hemos decidido al final que cada pieza se dividirá en 9 cuadrantes para poder diferenciarlas bien. Además ellos añadieron más atributos, aunque estos no nos servían a nosotros. Sólo son para poder definir el sprite.

Hemos llegado a un acuerdo de la interfaz de ficha para poder utilizar los mismos atributos. 
Nuestro esquema les sirvió.

IU al inicio de la partida cargará las posibles piezas y serán accesibles para nuestra interfaz, a las que les pondremos los métodos necesarios para que nuestra interfaz sea llamada por cada ficha. 

Hemos decidido que el trascurso del juego lo llevará el grupo de IU.
Tanto los jugadores reales como la máquina verán nuestro código como una interfaz.
La IA será un objeto jugador con sus propios métodos accesibles de la misma manera que cualquier objeto jugador.

Los turnos no es algo nuestro. El turno se define como una iteración del proceso de juego propio a cada jugador. 
IU implementará alguna manera de respetar el turno y de implementar un tiempo de turno (pasado éste se pasa el turno).

Nosotros deberemos implementar un objeto tablero o algo similar que se actualice en cada turno, pero que sea independiente de cada turno. 
Para el tablero hemos definido las posiciones con coordenadas y hemos decidido que el ancho de cada pieza será una unidad para que IU solo tenga que multiplicar por el ancho y alto a la escala deseada para pintarlo en el canvas. Es necesario que ellos al hablarnos de posiciones nos hablen con nuestro sistema de referencia para así nosotros no equivocarnos en la lógica (Indispensable para conocer las posibles posiciones de una pieza en el tablero).

No hemos hablado todavía de lo de incluir una IA si el jugador se va. Lo consideraremos más adelante, cuando hayamos avanzado.

-------------------------------------------------------------------------------------------------------

**Resumen del proyecto a día 5 Diciembre**

Hemos decidido que el turno es nuestro. Vamos a modelar las partidas mediante objetos "partida" cuya especificación se encuentra en el apartado correspondiente. 

El tablero estará compuesto por:
 * un mazo de fichas no colocadas
 * las fichas colocadas 
 * la ficha que está en juego actualmente
Esta es la que se puede girar y colocar. A esta ficha también se le va a poder asignar un seguidor.

-------------------------------------------------------------------------------------------------------

**Clase - día 9-dic-2014**

Redefinicion de ficha: Como consecuencia de hablar con IU y con Pedro en clase hemos llegado a la conclusión de que es necesario definir las fichas con 13 descriptores en vez de con 9 como se dijo con anterioridad, de forma que las esquinas se dividen en dos subceldas.

Debatimos sobre las funciones de colocar, girar... seguidor.

Comenzamos a pensar las estructuras de los objetos campo, camino, ciudad y monasterio para poder controlar los propietarios de esas zonas, como van aumentando, como se mezclan, etc... Más adelante nos serviremos de esto para contar los puntos de los jugadores.

-------------------------------------------------------------------------------------------------------

**Clase - día 10-dic-2014**

Hablamos con Plataforma sobre cómo vamos a gestionar el inicio y el final de partida. Acordamos que se hará a través de APIs para no acceder a bases de datos ajenas.
Trabajamos sobre la colocación de la ficha y los seguidores en el tablero para conseguir un mínimo de jugabilidad.
Envolvemos con meteor los metodos para ir definiendo la interfaz de IU. Realizamos modificaciones diversas para corregir errores de planteamiento.
Completamos diversas áreas de la wiki.

-------------------------------------------------------------------------------------------------------

**Avances día 15-dic-2014**

En base a lo hablado con IU hemos tomado ciertas decisiones con respecto a algunas tareas que teniamos en pivotaltracker. Hemos decidido que al menos por el momento la reactividad que permita que todos los jugadores vean la ficha actual girandose no nos pertenece y por tanto no debemos encargarnos de ello.
Por otro lado hemos revisado las fichas y las fichas que tienen escudo sólo tienen una ciudad, por tanto no necesitamos añadir nada a nuestra estructura de datos para saber en que ciudad se encuentra el escudo.

-------------------------------------------------------------------------------------------------------

**Reunión 12 enero**

Nos hemos reunido con IU y PL para hablar de cómo va el desarrollo del juego y comenzar a solucionar problemas de integración.
Con PL hemos hablado de cómo devolver el estado final de la partida y puntuaciones y, debido a lo sencillo de su implementación, hemos acordado hablarlo más adelante.
Con IU hemos observado que aun les faltan cosas por hacer para poder integrarlo, por lo que aun no está definido del todo qué se necesita. Quieren que nosotros les llamemos para comenzar la partida y que notros mantengamos el control de puntos y seguidores. 

-------------------------------------------------------------------------------------------------------

**Reunión 12 enero**

Nos reunimos con Pedro para hablar de lo que nos falta. Hemos concluido que:  
* PL nos llama para iniciar partida
* Cuando iniciamos la partida llamamos a IU para que arranque
* Al finalizar la partida llamamos a PL para darles info de puntos, etc.
* También llamamos a IU para avisarles del fin de la partida.  
Necesitamos acordar con IU cómo avisarles cuando se quitan los seguidores, cuando darles los puntos a los jugadores, etc..., y sobre todo como hacer que el jugador IA les dé esa información.  
No es urgente, pero hay que modificar la forma de contar ciudades y caminos si los caminos son circulares puesto que no siguen las reglas del juego.  


    --- * * * WORK IN PROGRESS * * * ---