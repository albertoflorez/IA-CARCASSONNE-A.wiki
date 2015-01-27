
    dameFicha: function(id_partida){
        return {tipo: int , numFicha: int , escudo: boolean};
    },

    
    ponerFicha: function(id_partida, giro, posFicha){
        return boolean;
    },
    

    ponerSeguidor: function(id_partida, posSeguidor, idJugador){
        return [boolean, [ objetoResumen,  objetoResumenIA1 , ... ] ];
    }

Los resumenes de IA solo si hay IA y tantos como IAs haya. Si uno de los objetos tiene el id del siguiente jugador como null se finaliza la partida.
    

    finalizarPartida: function(id_partida){ 
      	return [ {nombre, puntos}, ... ];
    }

*** WORK IN PROGRESS ***