Le tecniche di regolarizzazione sono usate per limitare il gap tra il set di training e quello di validation/test, cioè per migliorare la generalizzazione del modello.
La mancanza di generalizzazione può essere dovuta principalmente a due motivi:
- Modello che impara caratteristiche del training set che non sono necessarie per generalizzare.
- Mancanza di dati nello spazio.
- Ci sono più soluzioni (i.e., più combinazioni di parametri) che portano a un gradiente nullo, ma solo alcune generalizzano bene mentre altre fanno overfitting.
# Esplicita
Lavora direttamente sulla [loss function](loss%20function.md) aggiunge il termine di regolarizzazione in modo da istradare i pesi verso una soluzione preferita.
I pesi saranno definiti da $\hat{\theta}=\displaystyle\arg\min_{\theta}\left[ \sum_{i\in I}l_{i}[x_{i},y_{i}+\lambda g[\theta]] \right]$, dove $g[\theta]$ è una funzione con codominio $\mathbb{R}$ e $\lambda$ è il peso che viene dato a questo termine.
Da un punto di vista probabilistico il termine di regolarizzazione è una prior che mettiamo all'interno del minimum likelihood criterion: $\hat{\theta}=\arg\max\left[ \prod Pr(y_{i}|x_{i},\theta)Pr(\theta) \right]$.
##### Ridge
Una delle regolarizzazioni più usate è la norma 2, definita sui pesi della rete (non sui bias, motivo per cui è detta weigh decay): $\hat{\theta}=\displaystyle\arg\min_{\theta}\left[ \sum_{i\in I}l_{i}[x_{i},y_{i}+\lambda \sum_{j}\theta^2 \right]$. Questo si ottiene facendo una [MAP](structural%20risk%20minimization.md#Maximum%20A%20Posteriori) scegliendo come prior una [distribuzione gaussiana](distribuzione%20gaussiana.md) centrata in 0.
Ha molti nomi: ridge regression, Tikhonov regularization.
L'obbiettivo è quindi cercare quelle soluzioni che hanno pesi piccoli. La conseguenza di avere pesi piccoli è che la funzione sarà più smooth e meno ripida: un peso piccolo implica un cambiamento dell'input minore da layer a layer. Questo implica un modello che impara l'andamento dei dati rispetto a overfittare sui singoli campioni (soprattutto per reti overparametrizzate).
##### Lasso
Un'altra regolarizzazione molto usata è la lasso, definita come $\hat{\theta}=\displaystyle\arg\min_{\theta}\left[ \sum_{i\in I}l_{i}[x_{i},y_{i}+\lambda \sum_{j}|\theta_{j}| \right]$. Questo si ottiene facendo una [MAP](structural%20risk%20minimization.md#Maximum%20A%20Posteriori) scegliendo come prior una di [distribuzione di Laplace](distribuzione%20di%20Laplace.md) centrata in 0.
L'obiettivo in questo caso è cercare soluzioni sparse, dove molti pesi sono nulli e quelli più importanti hanno un qualche valore. Una conseguenza di questo è che lasso diventa utile quando ci sono dati con features che non sono rilevanti per l'output; per questo si usa spesso in contesti di [explainability](Explainability.md).
Un altro obiettivo è quello di settare i pesi in modo che poi sia possibile fare pruning, cioè rimuovere i pesi che sono vicini a zero e rendere la rete più piccola.
# Implicita
È un regolarizzazione eseguita dall'algoritmo di ottimizzazione (e.g., [Gradient descent](Gradient%20descent.md)), che implicitamente favorisce certe soluzioni rispetto ad altre. Si è visto che se impostato bene l'algoritmo riesce a scegliere quelle combinazioni di parametri che generalizzano meglio. 
##### Gradient descent e SGD
Se la rete viene inizializzata con pesi nulli e si usa un learning rate non troppo basso, allora SGD porta i pesi della rete in uno spazio dove la loss è più piatta e non in posti dove abbiamo un minimo ripido; questi minimi ripidi sono solitamente associati a un punto dello spazio dove il modello è andato in overfitting, visto che un piccolo spostamento (solitamente provocato dal rumore di SGD) provoca una crescita della norma del gradiente elevata.
Un altro effetto è quello che si può equiparare a una regolarizzazione esplicita L2, visto che tende a raggiungere l'obiettivo con pesi piccoli.