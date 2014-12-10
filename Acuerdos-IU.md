### Ficha
Tenemos que comunicarnos para que funcione la aplicación:
-Tipo de la ficha
-Si está o no girada (y cuanto)
-Si tiene escudo

### Tablero
Acordamos trabajar de forma que la comunicación se realice definiendo la posición que ocupa una ficha de acuerdo a un X y una Y, correspondientes al id de la celda que ocupa la ficha en cuestión (NO es la posición relativa del canvas).
        Nota: Para cuando se haga la integración: asegurarnos que el 0,0 está en el mismo sitio

### Seguidor
Acordado que nos pasarán la posición de la subcasilla en la que se pretende colocar el seguidor correspondiente a la ficha ya girada (en caso de que la ficha se haya girado).

### Turno
Acordamos que nos darán una Api para que, al acabar el turno, les llamemos y gestionen el cambio del jugador activo en lugar de toquetear en su colección