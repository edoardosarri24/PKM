Quando lavoriamo con l'[apprendimento supervisionato](Apprendimento%20supervisionato.md) si risolve solitamente un problema di empirical risk minimization: si vuole trovare il vettore dei pesi $w$ tale da minimizzare $J_{emp}(w)=\sum_{i=N}^KL(y_i,\phi(x_i,w))$, dove $L(y_i,\phi(x_i,w))$ è la funzione di loss, una funzione $f:\mathbb{R}^d\to\mathbb{R}$, dove $d$ sono il numero di pesi, che misura quanto la predizione del modello è distante dalla ground-truth.
Solitamente la loss complessiva è composta anche da un termine di [regolarizzazione](regolarizzazione.md).
# Empirical risk minimization
Nella empirical risk minimization vogliamo minimizzare il valore atteso del rischio empirico, cioè della distanza tra la predizione del modello e la verità. 
##### Negative log-likelihood
Per capire l'empirical risk minimization possiamo vedere il modello come una predittore di distribuzione di probabilità $Pr[y|x]$.
Dobbiamo definire in questo momento una prior, cioè la famiglia della distribuzione su cui è definito questo predittore. Questa ha senso che sia nello stesso dominio del target $Y$: se $y\in\mathbb{R}$ allora ha senso scegliere una normale; se $y\in\mathbb{0,1}$ allora ha senso scegliere una Bernulli. In questo modo il nostro modello diventa definito dai parametri della distribuzione, cioè diventa la distribuzione $f[y|\theta]$.
Supponendo i campioni iid posisamo allora trovare i parametri ottimi come $\displaystyle\hat{\theta}=\arg\max_{\theta}\left[ \prod_{i\in I}Pr[y_{i}|f[x_{i},\theta]] \right]=\arg\max_{\theta}\left[ \sum_{i\in I}\log[Pr[y_{i}|f[x_{i},\theta]]] \right]$. Questo è detto maximum likelihood criterion.
Siccome vogliamo minimizzare l'errore invertiamo e abbiamo la mimizzazione della negative log-likelihod: $\displaystyle\hat{\theta}=\arg\min_{\theta}\left[ \sum_{i\in I}-\log[Pr[y_{i}|f[x_{i},\theta]]] \right]=\displaystyle\arg\min_{\theta}[L[\theta]]$.
##### Ricetta
Per risolvere quindi un problema di risk empirical minimization da un punto di vista geometrico dobbiamo:
- Scegliere una [distribuzione](distribuzione%20nella%20risk%20empirical%20minimizzation.png) sullo stesso dominio dell'output dei dati.
- Selezionare i parametri della distribuzione che il modello deve predirre.
- Risolvere la minimization della negative log-likelihood.
- Fare operazioni sulla distribuzione per estrarre un valore. Ad esempio possiamo estrarre l'$\displaystyle\arg\max_{y}$ o usare una [temperature](generazione.md#Temperature) come negli LLM.
##### Eteroschedatiche
Una distribuzione omoschedastica suppone una deviazione standard fissa per ogni possibile valore in input: si assume che ogni $x$ di cui il modello deve predirre il relativo $y$ abbia la stessa varianza. In altre parole il modello impara solo a predirre la media senza osserva la varianza.
Si parla invece di rteroschedatica quando il modello incorpora nella sua loss anche la varianza: i parametri modificati con l'obiettivo di minimizzare l'errore non è più solo la media ma anche la varianza.
##### Multivariata
Spesso la rete deve predirre più di un valore (e.g., regressione seq2seq) e allora $y$ diventa un vettore. Con l'approccio della minimizzazione della negative log-likelihood stiamo supponendo che le previsioni, cioè ogni valore di uscita, siano indipendenti.
# Funzioni di loss
Sulla base di quanto detto sopra una loss può essere vista sia da un punto di vista analitico che probabilistico e questo ci da conseguenze diverse.
##### Sum of Squere Error (SSE)
La $SSE$ è definita come $SSE=\displaystyle\sum_{i=1}^N(y_i-\hat{y}_i)^2$; possiamo definire in modo simile anche la Mean Squared Erroe (MSE) come $MSE=\displaystyle\tfrac{1}{N}\sum_{i=1}^N(y_i-\hat{y}_i)^2$. La soluzione è detta soluzione ai minimi quadrati.
- Analiticamente
	- I campioni che commettono un errore maggiore danno un contributo maggiore alla loss. Questo implica che sia molto suscettibile agli outliers.
	- Rende il vettore dei pesi più omogeno, cioè dove i suoi elementi sono tutti uguali. Questo perché tende a spostare maggiormente pesi che sono più lontani dal minimo rispetto a quelli che sono più vicini (pensa alla funzione $y=x^2$).
	- La SSE dipende dalle dimensioni del dataset; la MSE no.
- Probabilisticamente
	Equivale a scegliere come predittore una [distribuzione gaussiana](distribuzione%20gaussiana.md).
	- Il valore predetto è la media della distribuzione.
	- Gli errori sono distribuiti in modo simmetrico con un'ampiezza definita dalla loro varianza.
##### Mean Absolute Error (MAE)
La $MAE$ è definita come $MAE=\tfrac{1}{N}\sum_{i=1}^N|y_i-\hat{y}_i|$.
Spesso per confrontare la MAE con la MSE si usa la $RMSE=\sqrt{MSE}$: in questo modo l'unità di misura non è più qudratica ma è la stessa.
- Analiticamente
	- Assegna lo stesso peso a ogni errore. Questo implica che sia più resistente agli outliers.
	- Rende il vettore dei pesi più sparso, cioè più valori vicini a 0; questo perché sposta tutti i pesi verso il minimo con la stessa intensità (pensa alla funzione $y=|x|$). È utile quando ci sono meno featues o variabili che sono realmente importanti per predirre l'output.
	- Non è differenziabile in 0 e richiede tecniche speciali per l'ottimizzazione.
- Probabilisticamente
	Con lo stesso ragionamento equivale a definire il predittore come una [distribuzione di Laplace](distribuzione%20di%20Laplace.md).
##### binary cross-entropy
È la loss della classificazione binaria ed è definita dalla formula $CE=-\sum_{i=1}^N y_i\log(\hat{y}_i)$. In generale quando si parla di cross-entropy stiamo valutando la distanza tra due distirbuzioni, quella vera e quella predetta.
- Analiticamente
- Probabilisticamente
	Equivale a scegliere come predittore una distribuzione Bernulli.
##### Huber loss
È definita come $L_\delta(y, \hat{y}) = \begin{cases} \frac{1}{2}(y - \hat{y})^2 & \text{se } |y - \hat{y}| \leq \delta \\ \delta \cdot (|y - \hat{y}| - \frac{1}{2} \delta) & \text{altrimenti} \end{cases}$.
Combina la $MSE$ e la $MAE$.
- È resistente agli outliers: applica la loss quadratica per gli esempi che sono pochi vicini dal valore corretto e quella lineare per quelli più lontani.
- È differenziabile in 0 e più semplice da ottimizzare.