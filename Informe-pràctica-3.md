# Procediments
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
* Les cartes es mostraran en primera instancia de cara amunt, un cop finalitzi el temporitzador es giraran i es mostrarà el back d'aquestes. Per tant he modificat la manera en la que es mostren, canviar el _texture: back_ per a un _texture: this.items[i]_
* El watch es sobreposa al temporitzador, per tant he fet una variable start que canviarà a true quan acabi el temporitzador. Aquesta variable ajuda a no executar la comanda watch posant-lo com a condició del primer if:
> if (value.texture === back || !start) return;

Així ha quedat el codi modificat: 

     var opcions = localStorage.getItem("config") ;
     var start = false;

Dins de created s'ha afegit:

     this.num_cards = JSON.parse(opcions).cards

     setTimeout(() => { //amb function no es podra accedir al this
			for (var i = 0; i < this.items.length; i++){
				Vue.set(this.current_card, i, {done: false, texture: back});>
			}
			start = true;
		}, 1000);

## Modificar temps aparició depenent de la dificultat
Per a poder modificar el temps, he canviat el temps per una nova variable que varia depenent del valor que prengui la variable dificultat. Torno a cridar el local estorage i obtinc la dificultat de la configuració. Dins de la funció create poso tres if que comproven el valor de la variable obtinguda, depenent de quin sigui es canvia el valor del temps.

El codi ha quedat de la següent manera: 

    if (this.dificultat === "easy") time = 3000;
	if (this.dificultat === "hard") time = 1000;
	if (this.dificultat === "normal") time = 2000;
	setTimeout(() => { //amb function no es podra accedir al this
		for (var i = 0; i < this.items.length; i++){
			Vue.set(this.current_card, i, {done: false, texture: back});
		}
		start = true;
	}, time);
## Modificar puntuació depenent de la dificultat
Per a poder modificar la puntuació depenent de la dificultat he creat una nova variable, en la qual el seu valor dependrà de la dificultat escollida. Per a poder-ho fer, és tant fàcil com a aprofitar les línies anteriors de codi que miraven quina dificultat s'havia escollit per a tal de modificar el temps d'aparició de les cartes. Per tant he afegit dins de cada if valors diferents per a la variable _penalti_, el codi ha quedat de la següent manera:

    if (this.dificultat === "easy"){
		time = 3000;
		penalti = 10;
	} 
	if (this.dificultat === "hard"){
		time = 1000;
		penalti = 25;
	} 
	if (this.dificultat === "normal"){
		time = 2000;
		penalti = 20;
	} 

I l'últim computed s'he li ha modificat el valor 20 per a la nova variable:

    if (this.dificultat === "easy"){
		time = 3000;
		penalti = 10;
	} 
	if (this.dificultat === "hard"){
		time = 1000;
		penalti = 25;
	} 
	if (this.dificultat === "normal"){
		time = 2000;
		penalti = 20;
	}
# Conclusions
Finalment he pogut veure com el Vue facilita molt la feina a l'hora de fer el joc del memory. Tot i que la pràctica a sigut majorment modificar el JavaScript, amb aquesta miqueta de modificacions, m'ha permès entendre molt millor com funcionen les variables dins i fora de les funcions. Un altre punt a comentar és el localStorage, aquest m'ha permès accedir a les variables d'altres fitxers, fent molt més senzilla la comunicació entre fitxers. 