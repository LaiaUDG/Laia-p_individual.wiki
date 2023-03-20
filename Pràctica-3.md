## Modificar botons
S'han afegit més botons al menú principal per a poder accedir al contingut de la pràctica tres. Altrament, els botons de sortir porten als html anterior.

## Modificar quantitat cartes
Per a poder canviar el nombre de cartes he modificat el fitxer game_controller.js. He accedit al localStorage i he recuperat el valor de la configuració, el qual he posat en el num_cards. 
var opcions = localStorage.getItem("config") ;
num_cards: JSON.parse(opcions).cards, 
