
    dameFicha: function(id_partida){
        return {tipo: int , numFicha: int , escudo: boolean};
    },

    
    ponerFicha: function(id_partida, giro, posFicha){
        return boolean;
    },
    

    ponerSeguidor: function(id_partida, posSeguidor, idJugador){
        return [boolean, [ campos objeto resumen ] ];
    }
    

    finalizarPartida: function(id_partida){ 
      	return [ {nombre, puntos}, ... ];
    }

*** WORK IN PROGRESS ***