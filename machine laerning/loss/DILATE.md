Si tratta di una loss definita su time series: l'obiettivo è essere in grado di separare l'errore di forma dall'errore temporale in modo netto.
- [Paper](https://proceedings.neurips.cc/paper_files/paper/2019/hash/466accbac9a66b805ba50e42ad715740-Abstract.html)
- [GitHub](https://github.com/vincent-leguen/DILATE)
# Loss
La loss è una loss composita: $\mathcal{L}_{DILATE}(\hat{y}, y^*) = \alpha \mathcal{L}_{shape}(\hat{y}, y^*) + (1-\alpha)\mathcal{L}_{temporal}(\hat{y}, y^*)$, dove:
##### $\mathcal{L}_{shape}$
È l'implementazione di [soft DTW](soft%20DTW.md). Viene usato il valore trovare da DTW come metrica. La matrice di costi è definita in modo quadratico.
Questo termine ci dice quanto sono vicine le forme due curve. Dovendo deformare il tempo però perde l'informazione su quando è avvenuto l'evento.
##### $\mathcal{L}_{temporal}$
È la loss che permette di penalizzare sforzi eccessivi di DTW per allineare i segnali, cioè di cogliere differenze temporali. È importante perché se la rete deve predirre la serie temporale non si deve solo prendere la forma, ma anche l'istante temporale in cui avviene l'evento.
È ottenuta dopo aver calcolato l'allineamento ottimo: si trasformano i pesi dell'allineamento in $\{0,1\}$, dove 1 è dove passa tale percorso; si moltiplica tale nuova matrice per $\Omega(h,j) = \frac{1}{k^2}(h-j)^2$, una matrice di costo che penalizza maggiormente i percorsi che si allontano dalla diagonale principale.
# Conseguenze
- Magnitude di ISO18571
	In pratica quello che facciamo è molto simile a come viene calcolata la [magnitude](ISO%20TS%2018571.md#Magnitude) di [ISO TS 18571](ISO%20TS%2018571.md). Usare infatti il punteggio DTW o allineare con DTW e poi calcolare una distanza L1 sulle curve allineate è molto simile. Ci sono però delle differenze:
	- Matrice di costo $\Delta$
		Definire la matrice di costo in modo quadratico. Questo permette di dare più importanza ai picchi (in realtà ai punti dove l'errore assoluto è più grande, che però corrispondono quasi sempre con i picchi). Questo perché nel caso si usi una matrice di costo lineare (come nella magnitude) di ISO18571 la derivata vale sempre $\{\pm1\}$, mentre se è quadratica vale $2(y-\hat{y})$.
		In pratica stiamo usando una sorta di PeakAwere, dando più importanza ai picchi rispetto al rumore vicino a 0.
		Potrebbe avere senso definire una matrice di costo come una [huber](huber%20loss.md).
	- Banda di Sakoe-Chiba
		È la banda massima che DTW può applicare. Questa non esiste in DILATE, ma è simulata dal contributo di $\mathcal{L}_{temporal}$: in pratica diciamo che vogliamo predirre una curva che minimizza dalla truth la distanza ma che non deve essere mossa troppo per ottenere questo.
- Allineamento ai picchi
	In alcune applicazioni (e.g., impatti) potrebbe essere necessario allineare bene i picchi e dare meno importanza a come si allineano valori vicini a 0. Per fare questo potremmo modificare la matrice $\Omega$ e definirla come $\Omega_{\text{impact}}(h, j) = w(y^*_j) \cdot \frac{(h - j)^2}{k^2}$, dove $w(y_{j}^*)$ è una qualche informazione sul valore $j$-eismo della serie temporale (e.g., la sua ampiezza).