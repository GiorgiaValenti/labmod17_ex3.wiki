# Modellazione lavabo

Inizio la costruzione del lavabo realizzando un cilindro con 8 lati e convertendolo in un EDITABLE POLY ed eliminandone i vertici sottostanti, rendendolo un piano. 

Ruoto l'ottagono di 22,52 gradi con il comando ROTATE.

Seleziono con EDGE tutti i lati dell'ottagono e creo degli altri loop intorno con i comandi SHIFT+SCALE.

![](https://github.com/GiorgiaValenti/labmod17_ex3/blob/master/img/tutorial/1.PNG)

Allugo poi il piano selezionando i bordi esterni superiori della figura con il comando SHIFT+MOVE e successivamente con SCALE sull'asse corrispondente raddrizzo il bordo.
Ripeto l'operazione anche sotto.

![](https://github.com/GiorgiaValenti/labmod17_ex3/blob/master/img/tutorial/3.PNG)
 
Allo stesso modo allungo il ripiano anche ai lati selezionando con EDGE i bordi e allungandoli con il comando SHIFT+MOVE.

![](https://github.com/GiorgiaValenti/labmod17_ex3/blob/master/img/tutorial/2.PNG)

Ricreo lo stesso ottagono, che rappresenta il buco, copiandolo (SHIFT+MOVE) e utilizzando ATTACH per creare un unico elemento con il piano già creato. Infine ripeto le stesse operazioni.

![](https://github.com/GiorgiaValenti/labmod17_ex3/blob/master/img/tutorial/4.PNG)

Per unire i diversi piani e non avere vertici sovrapposti, dopo aver allungato i piani alla stessa maniera servendomi del comando SNAPS TOGGLE, seleziono con VERTEX i vertici sovrapposti e li unisco con il comando WELD.

![](https://github.com/GiorgiaValenti/labmod17_ex3/blob/master/img/tutorial/5.PNG)

Ripeto le stesse operazioni per ricreare il terzo piano con il buco.

![](https://github.com/GiorgiaValenti/labmod17_ex3/blob/master/img/tutorial/6.PNG)

Allungo i vari lati unendoli tra loro per creare la forma del lavabo selezionando EDGE e con il comando SHIFT+MOVE e SNAPS TOGGLE. Infine unisco i vertici sovrapposti selezionando VERTEX e usando il comando WELD.

![](https://github.com/GiorgiaValenti/labmod17_ex3/blob/master/img/tutorial/7.PNG)
![](https://github.com/GiorgiaValenti/labmod17_ex3/blob/master/img/tutorial/8.PNG)

Continuo la costruzione del lavabo copiando (SHIFT+MOVE) e ruotando (ROTATE) i piani. Unendo poi allo stesso modo i ripiani copiati con l'utilizzo di SNAPS TOGGLE e del comando WELD per i vertici.

![](https://github.com/GiorgiaValenti/labmod17_ex3/blob/master/img/tutorial/9.PNG)
![](https://github.com/GiorgiaValenti/labmod17_ex3/blob/master/img/tutorial/12.PNG)

Completo il lavabo unendo i bordi (anche per i buchi che ho creato, di cui ho eliminato le facce centrali) selezionando EDGE e usando il comando BRIDGE.

![](https://github.com/GiorgiaValenti/labmod17_ex3/blob/master/img/tutorial/13.PNG)

Utilizzo poi il comando TURBOSMOOTH creando dei loop (SHIFT+Q) per seguire meglio la forma del lavabo.

