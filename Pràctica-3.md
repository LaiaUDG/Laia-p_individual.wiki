## Modificar botons
S'han afegit més botons al menú principal per a poder accedir al contingut de la pràctica tres. Altrament, els botons de sortir porten als html anterior.

## Modificar quantitat cartes
Per a poder canviar el nombre de cartes he modificat el fitxer game_controller.js. He accedit al localStorage i he recuperat el valor de la configuració, el qual he posat en el num_cards. 
var opcions = localStorage.getItem("config") ;
num_cards: JSON.parse(opcions).cards, 

## Mostrar i ocultar cartes
### Problemes
* Posar comptador
* Girar cartes
* Problemes amb el watch
### Resolució
* El comptador s'ha col·locat al final de la funció created, de manera que quan inici el joc s'executarà el comptador. 
* Les cartes es mostraran en primera instancia de cara amunt, un cop finalitzi el temporitzador es giraran i es mostrarà el back d'aquestes. 
* El watch es sobreposa al temporitzador, per tant he fet una variable start que canviarà a true quan acabi el temporitzador.

Així ha quedat el codi modificat: 
>    var opcions = localStorage.getItem("config") ;
>    var start = false;

Dins de created s'ha afegit:

>    this.num_cards = JSON.parse(opcions).cards

>     setTimeout(() => { //amb function no es podra accedir al this
>			for (var i = 0; i < this.items.length; i++){
>				Vue.set(this.current_card, i, {done: false, texture: back});>
>			}
>			start = true;
>		}, 1000);

## Modificar temps aparició depenent de la dificultat
Per a poder modificar el temps he canviat el temps per una variable que varia depenent del valor que prengui la variable dificultat abans creada. 
