Nel PIML si lavora con le Phisic Informed Neural Network (PINN), reti che possono apprendere sia pattern nei dati sia operazioni matematiche (e.g., PDE o ODE). L'idea alla base che quando modelliamo eventi fisici, vogliamo che l'output della rete sia un qualcosa che rispecchia i dati, ma soprattutto che hanno senso da un punto di vista fisico.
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
# Law in the model
Ci sono diversi modi per far si che il modello impari le leggi.
##### Observational biases
È la tecnica che usiamo quando siamo in un regime di [big data](#Scenario): apprendere dai dati basta per imparare la fisica dietro il fenomeno.
La cosa negativa è che in questa situazione spesso sono necessari molti dati. Se questi non sono a disposizione, un approccio basato su pre-training su dati low-fidelity e un fine-tuning su dati high-fidelity.
##### Inductive biases
Le leggi fisiche sono hard coded nell'architettura del modello. Uno dei più grandi esempi sono le [CNN](Convolutional%20neural%20network.md) che rispettano la località dei pixel (i.e., pixel adiacenti sono più correlati).
Il problema con queste architetture è che più il task è complesso meno è chiaro come catturare le sue caratteristiche invarianti. Inoltre per ogni task dovremmo creare un'architettura custom.
##### Learning bias
Le leggi fisiche vengono inserite nella rete in modo soft tramite un termine all'interno di una [loss compisita](multi-task%20learning.md#Loss), come un termine di [multi-task learning](multi-task%20learning.md): la loss può essere vista come $L_{\theta}(t) = \sum_{i=1}^{T} w_i(t) L_i(t)+\lambda R(f_{\theta}(x))$, dove $R(f_{\theta}(x))$ è il residuo di una PDE.
Da un punto di vista [bayesiano](bayes.md#Machine%20Learning) stiamo includendo nel modello due likelihood e allora $p(\theta \mid D, F) \propto \underbrace{p(D \mid \theta)}_{\text{likelihood sui dati}} \cdot \underbrace{p(F \mid \theta)}_{\text{likelihood fisica}} \cdot \underbrace{p(\theta)}_{\text{prior}}$.
# Conseguenze
- Si migliora l'inferenza su dati [OOD](Out%20Of%20Distribution.md). Il modello in questo modo diventa molto bravo a fare estrapolaizone (i.e., lavorare OOD) oltre a fare interpolazione (i.e., fare predizione su dati simili a quelli di training).
- Sono tenciche molto valide quando si lavora in alta dimensionalità o su problemi mal posti, dove gestire tutti i gradi di libertà da un punto vista modellistico (e.g., FEM) non è praticabile.