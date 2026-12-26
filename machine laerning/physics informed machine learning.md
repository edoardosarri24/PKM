Nel PIML si lavora con le Phisic Informed Neural Network (PINN), reti che possono apprendere sia pattern nei dati sia operazioni matematiche (e.g., [PDE](equazione%20differenziale.md#PDE) o ODE). L'idea alla base che quando modelliamo eventi fisici, vogliamo che l'output della rete sia un qualcosa che rispecchia i dati, ma soprattutto che hanno senso da un punto di vista fisico.
- [Paper](https://www.nature.com/articles/s42254-021-00314-5)
# Scenario
![PIML scenario](PIML%20scenario.png)
A seconda della quantità di dati che abbiamo ci sono diversi scenari:
- Big data
	È la situazione dove abbiamo molti, eventualmente con high fidelity dati che rispettano le leggi fisiche. In questo caso anche solo apprendere dai dati potrebbe bastare, visto che il modello riuscirebbe a estrare tutte le informazioni necessarie da questi.
- Small data
	È la situazione in cui i dati sono pochi ed eventualmente rumorosi. In questo caso il modello devo imparare le leggi fisiche dietro il fenomeno.
- Some data
	È la situazione più frequente: un po' di dati, non troppo precisi (i.e., low fidelity) e la necessità di regolarizzare con leggi fisiche.
# Imparare una legge
Ci sono diversi modi per far si che il modello impari le leggi.
##### Observational biases
È la tecnica che usiamo quando siamo in un regime di [big data](#Scenario): apprendere dai dati basta per imparare la fisica dietro il fenomeno.
La cosa negativa è che in questa situazione spesso sono necessari molti dati. Se questi non sono a disposizione, un approccio basato su pre-training su dati low-fidelity e un fine-tuning su dati high-fidelity.
##### Inductive biases
Le leggi fisiche sono hard coded nell'architettura del modello. Uno dei più grandi esempi sono le [CNN](Convolutional%20neural%20network.md) che rispettano la località dei pixel (i.e., pixel adiacenti sono più correlati).
Il problema con queste architetture è che più il task è complesso meno è chiaro come catturare le sue caratteristiche invarianti. Inoltre per ogni task dovremmo creare un'architettura custom.
##### Learning bias
Le leggi fisiche vengono inserite nella rete in modo soft tramite un termine all'interno di una [loss compisita](multi-task%20learning.md#Loss), come un termine di [multi-task learning](multi-task%20learning.md).
Da un punto di vista [bayesiano](bayes.md#Machine%20Learning) stiamo includendo nel modello due likelihood e allora $p(\theta \mid D, F) \propto \underbrace{p(D \mid \theta)}_{\text{likelihood sui dati}} \cdot \underbrace{p(F \mid \theta)}_{\text{likelihood fisica}} \cdot \underbrace{p(\theta)}_{\text{prior}}$.
# Funzionamento
Una PINN cerca di imparare una [PDE](equazione%20differenziale.md#PDE) $u(\mathbf{x},t)$ che definita da $u_{t}+\mathcal{N}_{\mathbf{x}}[u]=0$ con le condizioni iniziali $u(\mathbf{x},0)=h(\mathbf{x})$ con $\mathbf{x}\in \Omega$ e ai bordi $u(\mathbf{x},t)=f(\mathbf{x},t)$ con $t\in[0,T]$ e $\mathbf{x}\in\partial \Omega$; questa equazione ci dice quanto varia nel tempo la funzione rispetto alle sue derivate spaziali, cioè rispetto al punto che consideriamo nello spazio.
##### Loss
Data una rete parametrizzata da $\theta$ deve approssimare quindi $u(\mathbf{x},t)$ in modo da minimizzare il residuo $t_{\theta}(\mathbf{x},t)=\tfrac{\partial}{\partial t}f_{\theta}(\mathbf{x},t)+\mathcal{N}_{\mathbf{x}}[f_{\theta}(\mathbf{x},t)]$.
La loss a questo punto diventa $\mathcal{L}(\theta) = \mathcal{L}_r(\theta) + \sum_{i=1}^M \lambda_i \mathcal{L}_i(\theta)$. I vari termini sono implementati come [MSE](sum%20of%20squere%20error.md) sui punti campionati; tali punti su cui calcolare questi errori sono campionati casualmente da $\Omega$ e da $\partial \Omega$.
* $\mathcal{L}_r$: il residuo della PDE. I punti su cui viene calcolato questo termine sono detti collocation points.
- $\mathcal{L}_{i}$ sono i termini sui dati, sulle condizioni iniziali ($\mathcal{L}_{u_{0}}$) e di bordo ($\mathcal{L}_{u_{b}}$).
# Problemi
Anche se la PDE è semplice è chiaro come l'errore sul residuo tenda a 0, mentre la loss sulle condizioni iniziali e di bordo resti molto alto: la rete imparare bene l'equazione ma non la caratterizza nel nostro contesto; questo si traduce come un addestramento guidato dal termine del residuo.
##### Vanishing gradient
Se guardiamo alla lunghezza delle chain rule dei vari termini vediamo che quella relativa al residuo è molto più lunga. Nonostante ci si possa aspettare un vanishing gradient su questo termine si vede come in realtà la dimensione dei gradienti degli altri termini sia praticamente insignificante.
# Conseguenze
- Si migliora l'inferenza su dati [OOD](Out%20Of%20Distribution.md). Il modello in questo modo diventa molto bravo a fare estrapolaizone (i.e., lavorare OOD) oltre a fare interpolazione (i.e., fare predizione su dati simili a quelli di training).
- Sono tenciche molto valide quando si lavora in alta dimensionalità o su problemi mal posti, dove gestire tutti i gradi di libertà da un punto vista modellistico (e.g., FEM) non è praticabile.





# Motivazione chain rule lunga (da sistemare)
Nel termine della loss che riguarda le condizioni di bordo si tratta di una classica backpropagation: si applica la chain rule una volta solo il numero di moltiplicazioni è $L$ (con $L$ profondità della rete).  
Nel termine della loss che invece descrive il residuo compaiono termini differenziali. Per calcolarsi si deve comporre un grafo computazione di Pythorch molto più complesso e grande: passare dalle derivate spaziali della PDE significa che queste dierivate diventano a loro volta dei nuovi layer del grafo computazionale che viene attraversato da backpropagation.  
  
In tutto questo quindi ogni volta che si calcolano le derivate parziali stiamo amplificando il rumore dato da un gradiente (primo ordine di differenziazione) alto; se la PDE ha un ordine 2 allora questo vuol dire arrivare a un peso ^4