# Ficha

En esta variable está el numero de tipos diferentes de fichas.
var tipos=19;

En el array "entrada" se recogen los datos de cada ficha particular. (entrada[0]=tipo 1, entrada[18]=tipo 19)
Se agrupan en función del contenido de la ficha:  
- ciudad con caminos  
- ciudad con campo  
- ciudad  
- camino  
- monasterios  
- monasterio con caminos  

La estructura de datos de la ficha es:  
    
    {  
        dato: ['c','c','c','f','r','f','f','f','f','f','r','f','r'],  
        pdato: [1 , 1 , 1 , 1 , 1 , 2 , 2 , 2 , 2 , 2 , 1 , 1 , 1 ],    
        tipo: 1,  
        cantidad:[4,0]  
    }
      
Donde "dato" recoge el contenido de las divisiones de la ficha:  
- Las posiciones del array son, en orden: arriba-izquierda, arriba, arriba-derecha, derecha-arriba, derecha, derecha-abajo, abajo-derecha, abajo, abajo-izquierda, izquierda-abajo, izquerda, izquierda-arriba, centro.(de 0 a 12 en el array).  
- En cada posicion puede haber: c city(ciudad), r road(camino), f field(campo), m monastery(convento), x (cruce de caminos)

"pdato" nos sirve para diferenciar los campos, ciudades y caminos en caso de haber más de uno. Establece un id para el elemento en la misma posición en el array "dato"

El "tipo" especifica el numero del sprite.  

La variable "cantidad" dice cuantas hay sin escudo y con escudo, en total la suma de ambas posiciones del array.  
  
  
*************************** WORK IN PROGRESS *************************************************
	 tipo (n de sprite), giro (0,1,2,3), escudo (t o f) default f, elegible (t o f) default t (puede sacarse del mazo)
	//para aplicar un giro: pos=[posori+(3*giro)]mod 12	
		//	ul 	u 	ur 	ru 	r 	rd 	dr 	d 	dl ld  	l 	lu 	c	tipo giro escudo elegible
		//	0 	1 	2 	3	4 	5 	6 	7 	8	9	10	11	12

