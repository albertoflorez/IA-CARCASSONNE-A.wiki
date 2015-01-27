## Partida
    
    var Partida = function(idPartida,jugs,numJugs){
        this.idPartida = idPartida;
        addPartida(this);
        this.initialize(jugs,numJugs);
    }
    
Es un objeto que esta compuesto por:
 * un tablero
 * lista de jugadores y puntos
 * turno actual 

-------------------------------------------------------------------------------------------------------

## Tablero
    
    var Tablero = function (partida){
	//el array estará formado por celdas en el que se almacena (ficha : {es necesario el tipo de la ficha}, pos: {x,y}).
        this.partida = partida; 
        this.fichaActual;
        this.mazo = new Mazo();
        this.cellSet = [];    
        this.maxDim = 100;
        this.posCentral = {x: (this.maxDim /2),y: (this.maxDim /2)};
        this.generate();
        this.objetoResumen;
    };
    
Es un objeto que esta compuesto por:
 * mazo
 * array de fichas no puestas
 * array de celdas con:
    * las fichas puestas 
    * posición de estas fichas

-------------------------------------------------------------------------------------------------------

## Celda

Relaciona la ficha y la posición que ocupa en el tablero:
    
    var Cell = function(ficha,pos){
        this.ficha = ficha;
        this.pos = pos;
    };
    

-------------------------------------------------------------------------------------------------------

##  Ficha

Viene dada por:

    function Ficha (tipo, numFicha, escudo, pdato){
        this.dato=entrada[tipo-1].dato || [];
        this.pdato=pdato;
        this.tipo=tipo;
        this.escudo=escudo ||false; //default false
        this.numFicha=numFicha; //no default porque sino la ficha madre no toma valor
        this.giroUI = 0;
        this.seguidor = new Seguidor();
    };

Donde "pdato", "tipo", "dato"(entrada) viene explicado más adelante.

 * "escudo" establece si en esa ficha hay un escudo en la ciudad.    
 * "numFicha" es el id para saber que ficha es.    
 * "giroUI" guardamos cuánto ha girado la ficha IU, sirve para que si hay que devolvérsela en algún momento, podamos decirles con que giro pintan el sprite correspondiente.    
     * NOTA: nosotros ya la guardamos girada.   
 
 * "seguidor" guarda el seguidor de haber uno.    

 * **Fichas**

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

------------------------------------------------------------------------------------------------------

## Seguidor

Define los atributos del seguidor:

    var Seguidor = function(pos, idJug, numFicha){
        this.posSeguidor = pos;
        this.idJugador = idJug;
        this.numFicha = numFicha;
    }

Guardamos la posición que ocupa dentro de la ficha, el tipo que tiene y el id del jugador que lo ha colocado

------------------------------------------------------------------------------------------------------

## Areas

A continuación se detallan las estructuras de cada área. 
Cuando se añade una ficha perteneciente a un área existente, se inserta el pdato (identificador único de la zona de esta ficha) en el array content del área existente
Cuando se fusionan áreas se unen las propiedades content, propietarios, seguidores, etc... de cada una, además de las especificas de cada área particular, dejando una única área con toda la información.

### Campo

    var Campo = function(idCampo){
        this.id = idCampo;
        this.content = []; //contiene los componentes de pdata de las fichas que lo forman
        this.propietarios = [];
        this.ciudadesIncluidas = [];
        this.seguidores = [];
        this.propSeguidores = [];
        this.isClosed = false;
        this.jugsConPuntos = [];
    }

### Ciudad

    var Ciudad = function(idCiudad,tieneEscudo){
        this.id = idCiudad;
        this.content = []; //contiene los componentes de pdata de las fichas que lo forman
        this.idFichas = [];
        this.isClosed = false;
        this.seguidores = [];
        this.propSeguidores = [];
        this.numEscudos = 0;
        if (tieneEscudo) this.numEscudos++;
        this.ladosLibres = 0;
        this.camposAdyacentes = [];
    }

### Camino

    var Camino = function(idCamino){
        this.id = idCamino;
        this.content = []; //contiene los componentes de pdato de las fichas que lo forman
        this.idFichas = [];
        this.ladosLibres = 0;
        this.isClosed = false;
        this.seguidores = []; 
        this.propSeguidores = [];
    }


### Monasterio

    var Monasterio = function(idMonasterio,pos){
        this.id = idMonasterio;
        this.isClosed = false;
        this.setPosAdyacentes(pos);
        this.seguidores = [];
        this.propSeguidores = [];
        this.numFichas = 1;
    }

------------------------------------------------------------------------------------------------------

## Jugador

    var Jugador = function(idJugador, nombreJugador){
        this.idJugador = idJugador;
        this.campos = [];
        this.ciudades = [];
        this.caminos = [];
        this.monasterios = [];
        this.puntos = 0;
        this.numSeguidores = 7;
        this.nombre = nombreJugador;
        this.ciudadesIncluidas = [];
    }
  
En caso de que el jugador no sea humano, se crea un jugador máquina IAPlayer con la siguiente estructura:  

     var IAPlayer = function(idIA){
         this.super = Jugador;
         this.super (idIA);
         this.finish = false;
     }

------------------------------------------------------------------------------------------------------

## Objeto Resumen

Este objeto lo usamos para guardar la información que debemos enviar a IU:

    var ObjetoResumen = function(){
        this.arrayResumenJugs = [];
        this.idSiguienteJug;
        this.arraySeguidoresQuitar = [];
    }

* idSiguienteJug corresponde al id del jugador que tiene el turno próximo.
* arraySeguidoresQuitar tiene las posiciones de las fichas donde hay seguidores que quitar en este turno
* arrayResumenJugs tiene la información de los jugadores de la partida en este turno. Se compone de objetos:  {nombre: ---, puntos: ---, numSeguidores: ---}

------------------------------------------------------------------------------------------------------

## Objeto Resumen IA

Este objeto lo usamos para guardar la información de los jugadores máquina:

    var ObjetoResumenIA = function(){
        this.fichaPuesta = [];
    }

Este método hereda de objetoResumen, con lo que tiene sus mismos atributos, además de el de fichaPuesta. Este especifica la ficha que ha puesto la IA.
