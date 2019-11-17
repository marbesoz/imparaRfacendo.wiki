Inserimento manuale dei dati [1]
Inserire a mano i dati in R non accade di frequente, ma è utile quando i dati da inserire sono pochi, come quando si vuole effettuare un test chi-quadrato (χ2), impiegare il teorema di Bayes o realizzare dei grafici a torta. Per questo ho predisposto alcuni esempi che illustrano la sintassi da utilizzare per inserire direttamente da tastiera array (vettori) e combinarli in matrici o tabelle assegnando i nomi alle variabili e ai casi.

Il primo esempio genera un vettore (array), lo trasforma in una matrice, assegna un nuovo nome alla variabile/colonna e infine assegna un nuovo descrittore a ciascuno dei casi/righe.

Per eseguire lo script copiatelo quindi incollatelo nella Console di R e premete ↵ Invio.

# GENERA UN ARRAY E LO TRASFORMA IN UNA MATRICE
#
# genera l'array x
x <- c(4.2, 6.8, 2.5, 8.3, 5.4, 7.9, 5.3, 6.7, 2.2, 3.1)
# mostra l'array x
x
# trasforma l'array x nella matrice mymatrix
mymatrix <- data.frame(x)
# mostra mymatrix con i casi identificati automaticamente da R
mymatrix
# assegna un nuovo nome alla variabile/colonna
names(mymatrix) <- c("Variabile 1")
# mostra mymatrix con il nuovo nome della variabile/colonna
mymatrix
# sostituisce gli identificativi numerici di R con nuovi descrittori univoci dei casi
row.names(mymatrix) <- c("Riga uno","Riga due","Riga tre","Riga quattro","Riga cinque","Riga sei", "Riga sette","Riga otto","Riga nove","Riga dieci")
# mostra mymatrix con il nome della variabile/colonna e i descrittori dei casi/righe
mymatrix
#

Utilizzate i tasti Pag-su e Pag-giù per scorrere nella finestra della Console di R quanto è accaduto, che viene di fatto illustrato nei commenti inseriti riga per riga.

Da notare come quando l'array x viene trasformato nella matrice mymatrix mediante la funzione data.frame() [1] R numera automaticamente le righe/casi da 1 a 10. A questo punto viene impiegata la funzione names() [2] per assegnare un nuovo nome alla variabile. Successivamente gli identificativi numerici delle righe/casi assegnati da R sono sostituiti con dei nuovi descrittori univoci (“Riga uno”, “Riga due”, eccetera) impiegando la funzione row.names() [3].

Questo è quindi il contenuto dell'oggetto mymatrix definitivo riportato da R al termine dell'elaborazione dopo il comando mymatrix dell'ultima riga di codice:

> mymatrix 
             Variabile 1
Riga uno             4.2
Riga due             6.8
Riga tre             2.5
Riga quattro         8.3
Riga cinque          5.4
Riga sei             7.9
Riga sette           5.3
Riga otto            6.7
Riga nove            2.2
Riga dieci           3.1
> # 

In questo secondo esempio di inserimento manuale dei dati sono generati due array, che sono combinati in una matrice di 2 colonne per 10 righe. Quindi sono assegnati nuovi nomi alle variabili/colonne e infine viene assegnato un nuovo descrittore univoco a ciascuno dei casi/righe.

Copiate lo script quindi incollatelo nella Console di R e premete ↵ Invio

# GENERA DUE ARRAY E LI COMBINA IN UNA MATRICE
#
# genera l'array x con gli interi da 101 a 110
x <- 101:110
# mostra l'array x
x
# genera l'array y dividendo per due ciascuno dei valori precedenti
y <- x/2
# mostra l'array y
y
# combina gli array x e y nella matrice mymatrix
mymatrix <- data.frame(x,y)
# mostra mymatrix con i casi identificati automaticamente da R
mymatrix
# assegna nuovi nomi alle variabili/colonne
names(mymatrix) <- c("n", "n/2")
# mostra mymatrix con i nuovi nomi delle variabili/colonne
mymatrix
# sostituisce gli identificativi numerici di R con nuovi descrittori univoci dei casi
row.names(mymatrix) <- c("Caso uno","Caso due","Caso tre","Caso quattro","Caso cinque","Caso sei", "Caso sette","Caso otto","Caso nove","Caso dieci")
# mostra mymatrix con i nomi delle variabili/colonne e i descrittori dei casi/righe
mymatrix
#

Dopo avere eseguito lo script utilizzate i tasti Pag-su e Pag-giù per scorrere nella finestra della Console di R quanto è accaduto, che viene di nuovo illustrato nei commenti inseriti riga per riga.

Da notare nuovamente come una volta combinati i due array x e y nella matrice mymatrix mediante la funzione data.frame() R numera automaticamente le righe da 1 a 10. A questo punto viene impiegata la funzione names() per assegnare i nuovi nomi alle variabili delle due colonne. Infine gli identificativi numerici delle righe/casi assegnati da R sono sostituiti con dei nuovi descrittori univoci (“Riga uno”, “Riga due”, eccetera) impiegando la funzione row.names().

Questo è il contenuto definitivo dell'oggetto mymatrix al termine dell'elaborazione dopo l'ultimo comando mymatrix dell'ultima riga di codice:

> mymatrix
               n  n/2
Riga uno     101 50.5
Riga due     102 51.0
Riga tre     103 51.5
Riga quattro 104 52.0
Riga cinque  105 52.5
Riga sei     106 53.0
Riga sette   107 53.5
Riga otto    108 54.0
Riga nove    109 54.5
Riga dieci   110 55.0
> #   


----------

[1] Digitate help(data.frame) nella Console di R per la documentazione della funzione data.frame().

[2] Digitate help(names) nella Console di R per la documentazione della funzione names().

[3] Digitate help(row.names) nella Console di R per la documentazione della funzione row.names().