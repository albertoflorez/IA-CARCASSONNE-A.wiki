### Ficha
Tenemos que comunicarnos para que funcione la aplicación:
- Tipo de la ficha
- Si está o no girada (y cuanto)
- Si tiene escudo

### Tablero
Acordamos trabajar de forma que la comunicación se realice definiendo la posición que ocupa una ficha de acuerdo a un X y una Y, correspondientes al id de la celda que ocupa la ficha en cuestión (NO es la posición relativa del canvas).
        Nota: Para cuando se haga la integración: asegurarnos que el 0,0 está en el mismo sitio

### Seguidor
Acordado que nos pasarán la posición de la subcasilla en la que se pretende colocar el seguidor correspondiente a la ficha ya girada (en caso de que la ficha se haya girado).

### Turno
Acordamos que nos darán una Api para que, al acabar el turno, les llamemos y gestionen el cambio del jugador activo en lugar de acceder a su colección  
** actualizacion ** -->  Van a hacer una base de datos para controlar el turno.

### Dinámica del turno
Acordado que cuando se llama a ponerFicha, si la ficha se puede poner en la posición especificada se devuelve true y se guarda automáticamente la ficha (se queda colocada). Y en el caso de que no se pueda colocar se devuelve false, quedando se su parte el volver a llamarnos con otra posición para intentar insertar la ficha.
Cuando se llame a ponerSeguidor se devuelve true si se puede poner el seguidor de acuerdo a las limitaciones de las reglas del juego y se gestiona la suma de puntos, retirada de seguidores, etc. En caso de no poder se devuelve false y se espera a que vuelvan a llamar. En caso de no pasar argumentos se entiende que no se desea poner seguidor con lo que se pasa directamente a la gestión de fin de turno.