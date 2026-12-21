La backpropagation è l'algoritmo cardine per addestrare una rete neurale: supponendo di utilizzare [gradient descent](Gradient%20descent.md) dobbiamo calcolare $\theta_{n+1}=\theta_{n}-\epsilon\nabla_{\theta}L(y,f_{\theta}(x))$; il problema che risolve è calcolare il gradiente su reti molto grandi.
# Significato
Se guardiamo al solo gradiente, questo può essere scomposto come  $\nabla_\theta L\bigl(f_\theta(x), y\bigr) = \left( \frac{\partial f_\theta(x)}{\partial \theta} \right)^T \nabla_{\hat{y}} L(\hat{y}, y)$. Vuol dire che possiamo scomporre come la loss varia rispetto ai parametri della rete in due fattori:
- Rete (sinstra)
	Come varia la predizione rispetto a come variano i pesi.
- Loss (destra)
	Come varia la loss rispetto a come varia la predizione.
# Derivabilità
Perché il gradiente possa essere calcolato entrambi i fattori devono poter essere derivabili.
##### Rete
La derivabilità del fattore di sinistra dipende dalle funzioni di attivazioni che scegliamo e dalla struttura delle operazioni che la rete esegue.
- $C^1$
	- Attivazioni lisce (e.g., GELE sigmoid).
	- Operazioni di prodotti matriciali, convoluzioni, residual connection, batch e/o layer normalization e softmax.
- Quasi ovunque
	- Attivazioni lineari a tratti (e.g., ReLu). In questo caso è il framework (e.g., PyTorch) che gestisce questi punti impostando il gradiente a un valore preciso: ad esempio per ReLU PyTorch definisce la derivata in $x=0$ come 1.
	- Operazioni che hanno spigoli come max-polling o clipping.
- Discontinuo a tratti
	- Attivazioni a gradino (e.g., soglia usata nel percettone classico), che rendono la rete non addestrabile con backpropagation.
	- Operazioni non differenziabili come $\arg\max$.
##### Loss
La derivabilità del fattore di destra dipende dalla funzione di loss.
- $C^1$
	Il gradiente esiste ed è continuo ovunque (e.g., [MSE](sum%20of%20squere%20error.md)).
- Quasi ovunque
	Funzioni differenziabili quasi ovunque (e.g., [MAE](mean%20absolute%20error.md), [DTW](DTW.md)). La backpropagation funziona, ma tende al chattering, cioè a rimbalzare quando ci avviciniamo in questi punti.
	Il numero di punti in cui la deriva non è continua devo essere un insieme con misura di Lebesgue nulla (i.e., l'insieme può essere ricoperto con una collezione di intervalli, rette o piani finiti).
- Discontinuo a tratti
	Sono loss a soglia o in $[0,1]$, dove la derivata è 0 quasi ovunque e quindi lo spazio dove il modello impara è molto piccolo.