### Partida
Cuando vayan a empezar una partida nos llaman y nos dan un objeto que contiene el id y los jugadores, tanto humanos como artificiales, de la partida.
Al acabar les comunicamos las puntuaciones de cada jugador y que se ha finalizado la partida. Aun no sabemos si de forma reactiva o a través de una mini-Api para no toquetear sus colecciones.

**Actualización a 10-dic**  
Cuando comience el juego, momento en el que nosotros necesitamos crear una "partida" (un objeto de los nuestros), nos llamaran a un método (de nuestros meteor methods) con el id de la partida, el array de jugadores físicos y el número de jugadores totales, para que nosotros generemos los jugadores IA, inicialicemos nuestros objetos (entre ellos asignar el turno a un jugador).

**Acuerdos 12-enero**  
Al acabar la partida les tenemos que avisar de alguna forma, aun no sabemos si a través de API o tocando su base de datos.