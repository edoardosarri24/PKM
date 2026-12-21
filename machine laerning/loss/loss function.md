Quando lavoriamo con l'[apprendimento supervisionato](Apprendimento%20supervisionato.md) si risolve solitamente un problema di empirical risk minimization: si vuole trovare il vettore dei pesi $w$ tale da minimizzare $J_{emp}(w)=\sum_{i=N}^KL(y_i,\phi(x_i,w))$, dove $L(y_i,\phi(x_i,w))$ è la funzione di loss, una funzione $f:\mathbb{R}^d\to\mathbb{R}_{+}$, dove $d$ sono il numero di pesi, che misura quanto la predizione del modello è distante dalla ground-truth.
Solitamente la loss complessiva è composta anche da un termine di [regolarizzazione](regolarizzazione.md).
# Proprietà
La loss idealmente è una [distanza](Distanza.md) e quindi in teoria dovrebbe verificarne tutte le proprietà. Per ragioni di ottimizzazione e quantificazione degli errori, spesso ci interessa spostarci da uno spazio metrico e lavorare in una divergenza, dove possiamo deformare lo spazio in modo non lineare.
# Surrogate
Può succedere che la metrica di valutazione di test (chiamata $\mathcal{L}_{tar}$) sia molto complesso e non differenziabile (e.g., [ISO TS 18571](ISO%20TS%2018571.md)). In questi casi si definisce una loss proxy $\mathcal{L}_{surr}$ da utilizzare durante l'addestramento.
- Consistenza
	Dobbiamo prestare attenzione che la minimizzazione di $\mathcal{L}_{surr}$ implichi la minimizzazione di $\mathcal{L}_{tar}$.
- Disalineamento
	Se $\mathcal{L}_{surr}$ introduce invarianti o approssimazioni troppo forti (e.g., troppo smoothing) allora si può migliorare $\mathcal{L}_{surr}$ peggiorando però $\mathcal{L}_{tar}$.
	Si deve in questi casi verificare una monotonia empirica tra le due loss lungo le traiettorie di ottimizzazione (i.e., sequenza dei pesi del modello durante l'addestramento). Il modo di farlo è utilizzare una [correlazione](correlazione.md) di rango su vari checkpoint del modello.