Il Dinamic Time Warping è un algoritmo che ha l'obiettivo di allineare due time series e calcolarne il residuo, cioè un costo dovuto all'allineamento che esprimen la fatica che si è dovuta fare.
Ci sono anche altre tecniche che non si basano sulla geometria della curve, come ad esempio tecniche basate su variabili latenti e/o assunzioni markoviane.
##### Non linearità
Un warping lineari è uno sfasamento temporale dove il rapporto di scala tra le due serie è mantenuto sempre costante: A procede di due campioni alla volta, mentre B di solo uno.
La velocità dei segnali in una serie temporale però può differire a seconda del tempo; in questo caso serve una trasformazione non lineare: in qualche punto dovremmo velocizzare A, in altri B e nei vari punti anche con magnitudini diverse.
##### Loss
La loss [DILATE](DILATE.md) si basa su [soft DTW](soft%20DTW.md) per definire uno scenario in cui si usa DTW come loss.
##### Risorse
- [Paper originale](https://ieeexplore.ieee.org/abstract/document/1163055?casa_token=4MqJ-C8RCeEAAAAA:NqUa6OI54refaaZ3q7zMjJLsmU2qhWDV5xSKG0pQ4v7QTM6QVk0TgHWNRMaA6d86rz33LuE)
# Algoritmo
Sono date due serie temporali $A = a_1, \dots, a_I$ e $B = b_1, \dots, b_J$. L'allineamento è definito dalla sequenza di punti $F = c(1), c(2), \dots, c(K), \text{ dove } c(k) = (i(k), j(k))$:
- $k$ è l'indice dei passi lungo il percorso allineato (da $1$ a $K$).
- **$c(k) = (i(k), j(k))$:** indica quale istante $i$ di $A$ è associato a quale istante $j$ di $B$ al passo $k$-esimo.
- Se le due serie hanno la stessa durata e nessun sfasamento temporale, la warping function coincide con la diagonale $j = i$ della matrice di costo (vedi [passi](#Passi)).
##### Funzione di costo
Si definisce una funzione di costo $E(F) = \sum_{k=1}^{K} d(c(k)) \cdot w(k)$ che misura la bontà del warping $F$: è nulla quando $F$ compensa le differenze temporali in modo ottimo; il residuo rappresenta la distanza tra $A$ e $B$ al netto dello sfasamento.
##### Passi
- Si deve costruire una matrice $I\times J$ e in posizione $(i,j)$ si pone la distanza locale $d(i, j) = \|a_i - b_j\|$ che misura la differenza tra i vettori agli istanti $i$ e $j$.
- Si deve trovare il percorso minimo da $(1,1)$ a $(I,J)$ attraversando la griglia.
- Per calcolare il costo cumulato nella casella $(i,j)$, basta guardare alle tre caselle precedenti ammissibili $(i-1, j-1)$, $(i-1, j)$ e $(i, j-1)$ (i.e., si usa la [dinamic programming](Software%20Engineering/coding/dinamic%20programming.md)) e scegliere il minimo costo cumulato e sommare il contributo locale pesato.
##### Risultato
Alla fine avrò un percorso da $(1,1)$ a $(I,J)$: ogni volta che non mi sono mosso in diagonale ho eseguito l'operazione di warping, comprimendo una delle due serie.
Il fatto che in istanti di tempo $k$ diversi (e.g., $k_{5}$ e $k_{12}$) mi possa muovere in direzioni diverse è il risultato della non linearità: applico una scala diversa in istanti di tempo diversi.
##### Vincoli
L'algoritmo DTW impone determinati vincoli:
- Monotonicità
	Il tempo non può tornare indietro. Questo vuol dire che nella tebella ci possiamo muovere solo a destra, in basso o in diagone in basso a destra.
- Continuità
	Non si possono fare passi più lunghi di una cella.
- Banda di Sakoe-Chiba
	È definita come $|i(k) - j(k)| \le r$: non ci possiamo allontanare più di $r$ dalla diagonale principale $j = i$.
	Si tratta di un vincolo globale che modella il concetto per cui uno stesso evento può avvenire un po' più lentamente o più velocemente, ma non in momenti completamente sfasati (e.g., evita di allineare parti inizio-fine che non hanno senso).
- Slope Constraint
	Limita la pendenza locale del percorso: non possiamo fare troppi passi consecutivi lungo un solo asse.
	Si tratta di un vincolo locale che modella il concetto per cui non possiamo "accelerare" o "fermare" troppo una serie rispetto all'altra, perché finiremmo per deformare eccessivamente un evento
# Conseguenze
Possiamo capire come le due serie sono allineate o hanno una forma simile osservando:
- $A^*$ sulla diagonale $\implies$ Non c'è sfasamento temporale, cioè il tempo è giusto ma non l'altezza dei valori.
- Il costo lungo $A^*$ uguale a zero $\implies$ Le due serie dopo l'allineamento hanno gli stessi valori punto punto, cioè la forma è esattamente la stessa.
- Entrambe le condizioni vere $\implies$ Le due serie sono identiche.