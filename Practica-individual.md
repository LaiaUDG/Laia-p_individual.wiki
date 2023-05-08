## Mostrar les cartes a l'inici 
Per a mostrar les cartes a l'inici hem hagut de fer un settimeout a l'hora de crear el back de les cartes. Primer s'han creat les cares i un cop passat el temps desitjat hem creat els dorsals de les cartes. Per tal que funciones el codi i no generi problemes s'ha agut de desplaçar gran part del codi dins deñ settimeout.  
## Mostrar totes dues cartes en cas d'error
Per a mostrar les cartes durant un temps determinat després d'equivocar-se, he hagut de crear una nova variable per a poder mantenir constància de la carta anterior. Ja que aquesta es sobreescriu quan es fa el segon clic. 
## Triar mètode de joc
S'ha creat un div amb dos botons per a triar el mètode de joc, aquest div esta amagat per defecte i es mostra al prémer el primer boto.
 
**Millores**: 
* Al prémer el boto aquest desapareix i només es mostren els dos mètodes de joc.
* S'ha modificat el css, s'han posat els botons en un grid per a que quedin ven centrats. 

## Mode de joc 2
He crear un nou html i fitxer java per a controlar el nou mode de joc. El cos del codi es molt similar al primer, nomes que al passar de nivell es configuren els valors de les penalitzacions, temps i cartes. 
Es pot modificar la dificultat a la qual s'inicia el mode de joc, aquest modifica els valors de les penalitzacions i el temps en el qual es mostren les cartes. 
Quan es passa de nivell es modifiquen els valors de les penalitzacions i el temps, quan s'arriba a un cert nivell de temps augmenta el nombre de cartes i el valor de les penalitzacions i el temps es torna al de l'inici. 

    if (this.correct >= this.num_cartes){
	   if (this.num_cartes < 6){
		  if (this.time > 500){
			  this.time -= 500;
			  this.penalti += 5;
		  }
		  else{
			  this.Dificultat();
			  this.num_cartes += 1; 	
		  }								
            }
	   else{
  		  this.penalti += 5;
 		  if(! this.time < 0){
			  this.time -= 100;
		  }
	   }
	   this.correct = 0;
	   this.nivell += 1;
	   setTimeout(() => {
		  this.create();
	   },500);
	   this.add.displayList.removeAll();
     }
**Millores**
* He mogut les cartes per a que puguin cabre fins a deu
* Al passar de nivell hi ha una petita pausa que facilita veure quan es canvien les cartes

### Punts
Per a poder posar un sistema de punts he fet una formula per a poder-los calcular respecta d'altres valors, en aquest cas el nombre de cartes, el valor de les penalitzacions i el temps. 
> Truncar(Arrel(penalització*1000/temps)) * Nombre cartes/2

**Taula exemple dels punts:**
| nº Cartes| Penalització/Temps -->| 10/3000 | 15/2000 | 10/1000|
| :---: | :---: | :---: |:--:|:--:|
| 2 |   | 2 | 4 | 8 |
| 3 |   | 3 | 6 | 12 |
| 4 |   | 4 | 8 | 16 |

## Ranking
Per a fer el ranking he guardat les puntuacions del joc 2 en un array dins del localStorage. Cada cop que finalitza una partida miro el últim element de l'array prèviament ordenada. Si aquest és menor a la actual puntuació l'elimino afegeixo el nou, això es fa en el cas de tenir l'array ple, en aquest cas el màxim que vull mostrar son 10. 
En el html es mostrarà una taula ordenada per puntuació de forma descendent, també es mostraran els nombres de nivell superats, el nom de l'usuari, la puntuació i la dificultat en la qual començava. 

## Guardar partida
Per a guardar partida he creat un objecte partida per a cada mode de joc, dins d'aquest guarda la informació necessària per a poder carregar-la més endavant. 
També he fet una funció fora del create, d'aquesta manera la podré cridar quan vulgui. En aquest cas he creat un nou boto de guardat amb phaser que al ser premut executa aquesta funció de save. 

Per a poder guardar a sobre d'una partida ja prèviament guardada, agafa el array de Local storage i cerco el id de la partida actual, si aquesta existeix sobreescric el array. Altrament es fa un push en el array i al finalitzar sobreescric el array de partides del local storage. 

### Mode 1
Guardo l'array de cartes final, score, username, encerts, configuració i un array amb el id de les cartes i si s'han completat o no. 
Per a poder fer auqest array he consultat les cartes 'back' d'un en un per a comprovar si estaven actives, aixi ha quedat el codi: 

    for (var i = 0; i<array.length; i++){
	   var carta = this.cards.children.entries[i];
	   existeix = partida.dors.findIndex( (element) => element.id == carta.card_id);
	   if (existeix == -1){
	  	  var actual = {"id": carta.card_id, "fet":!carta.active};
	 	  partida.dors.push(actual);
	   }
	   else{
		   if (! (!carta.active && partida.dors[existeix].fet)){
			  partida.dors[existeix].fet=false;
		   }
				
	   }
     }
Un cop ja tinc totes les dades necessàries obtinc del local storage el vector per a les partides 1, faig un push de la nova i actualitzo partides 1

### Mode 2
Les dades son gairebe les mateixes, l'única diferencia és que en guardo més dades: 

    var partida = {
	    "id": this.username,
	    "score": this.score,
        "punts":this.punts,
	    "penalti":this.penalti,
	    "temps":this.time,
	    "num_cartes":this.num_cartes,
	    "nivells":this.nivell,
	    "correct": this.correct,
	    "config": this.config,
	    "cartes" : array,
	    "dors": [] //array amb objectes, carta, bool mostrar
	}

### Mostrar en el menu de Load
Per a mostrar-ho en el menu de load he fet dos columnes, una per al mode de joc 1 i una altra per al 2. Dins del js hi ha dos array, una per les partides del mode 1 i l'altre per al mode 2. 
Quan un dels botons es prem es pasen dos parametres, l'index de la partida i un numero, aquest pot ser 1 (de mode de joc 1) o dos (de mode de joc2). 

## Carregar
Per a carregar tant en el mode 1 com en el mode 2 he agut d'inserir codi en el preload per a sapiguer quan carregar una partida guardada: 

    if (sessionStorage.idPartida && localStorage.partides){
	  let arraypartides = JSON.parse(localStorage.partides);
	  if (sessionStorage.idPartida < arraypartides.length){
		  this.l_partida = arraypartides[sessionStorage.idPartida];
		  sessionStorage.idPartida=null; 
	  }
    }

Torno a posar el idPartida a null perquè sinó, al crear una partida nova carrega una que ja estava guardada. 

### Mode 1
A l'inici del create comprovo si l_partida es null o no, si no ho és modifico els valors de la partida i comprovo més endavant quines cartes estaven completades i quines no: 

     card.card_id = arraycards[i];
     if (this.l_partida){
		let existeix = this.l_partida.dors.findIndex( (element) => element.id == arraycards[i]);
			if (existeix != -1){
				if (this.l_partida.dors[existeix].fet){
					card.disableBody(true,true);
				}
			}
		}

### Mode 2
La variable l_partida creada es canvia a null quan ja s'ha completat el nivell en el qual s'havia guardat. D'aquesta manera evito que tots els nivells carregin les mateixes cartes sempre. També carrego la informació de la dificultat, el temps i les penalitzacions, ja que els valors de les penalitzacions i el temps va canviant a mesura que passes nivells, també es controlen mirant si l_partida és null. 

## Pujar al Bas

Per a poder pujar al bas, he pujat els arxius a la carpeta de public_html, despres he accedit a traves de la seva URL: 
[Memory](https://bas.udg.edu/~u1979260/Memory/index.html)