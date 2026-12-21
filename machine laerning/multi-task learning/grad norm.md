Si tratta di una tecnica per mitigare il problema di magnitudine nella [loss composita](multi-task%20learning.md#Loss) dei problemi di multi-task learning.
- [Paper](https://proceedings.mlr.press/v80/chen18a)
# Problema
Quando lavoriamo con una loss composita, un apprendimento eseguito con [gradient descent](Gradient%20descent.md) è guidato dal termine che ha gradiente maggiore; spesso (e.g., [PIML](physics%20informed%20machine%20learning.md)) i termini possono avere peso molto diverso e i task quindi imparano in modo diverso a ogni step.
# Idea
L'idea è quella di normalizzare i gradienti tra task in modo che la scala sia la stessa per tutti e che i task imparino a velocità simili. I pesi $w_{i}$ vengono modificati nel tempo per evitare che l'addestramento sia guidato dai task che hanno la norma dei propri gradienti più alta.
##### Algoritmo
Prima di iniziare si deve scegliere il punto di osservazione all'interno del backbone (soltamente il suo ultimo layer) e un livello $\alpha$ che decide quanto correggere gli squilibri tra task semplici e complessi.
- I pesi $w_{i}$ vengono inizializzati tutti allo stesso valore.
- A ogni step (i.e., su ogni batch):
	- Si esegue un forward pass e si calcola la loss.
	- Forza obiettivo
		Sul punto di osservazione si calcola:
		- Forza di ogni task
			È definita come la norma $L_{2}$ del gradiente della loss pesata per il suo peso: $G_W^{(i)}(t) = \Vert{}\nabla_W w_i(t) L_i(t)\Vert{}_2$.
			Includere $w_{i}$ è essenziale per la derivazione di $L_{grad}$.
		- Velocità
			Quanto è calato l'errore rispetto all'inizio $r_i(t) = \frac{\tilde{L}_i(t)}{E_{\text{task}}[\tilde{L}_i(t)]}$, dove $\tilde{L}_i(t) = \frac{L_i(t)}{L_i(0)}$: se $r_{i}(t)>1$ allora la loss del task $i$ è più lenta della media.
		- Si calcola la forza media di tutti i task. Si calcola la forza obiettivo di ogni task in base alla velocità: ai task più lenti si assegna una forza obiettivo maggiore della media. L'iperparametro $\alpha$ decide quanto è forte questa variazione.
	- Gradienti
		- Si calcola $L_{grad}$ come la norma $L_{1}$ della differenza tra la forza obiettivo assegnata a ogni task e la sua forza attuale $L_{grad}(t; w_i(t)) = \sum_i \left\vert{} G_W^{(i)}(t) - \overline{G}_W(t) \times [r_i(t)]^{\alpha} \right\vert{}$: se è 0 allora i pesi dei task sono in media allineati al loro obiettivo; più è alta più i task sono sbilanciati.
		- Si calcolano le due derivate $\nabla_{w_i} L_{grad}$ e $\nabla_{\mathcal{W}} L(t)$. La prima mi dice in che dizione muovere i pesi per avvicinare la nroma del gradiente del task $i$ al suo valore obiettivo (che essendo la media implica che tutti i task si debbano aggiornare nello stesso modo).
	- norma del gradiente del task $i$ al suo valore obiettivo.
	- Aggiornamento
		Si aggiornano i pesi del modello e della loss usando [gradient descent](Gradient%20descent.md) nella direzione dei gradienti appena calcolati.
	- Rinormalizzazione
		Si normalizzano i pesi della loss con il vincolo $\sum_i w_i(t+1) = T$. Questo permette di:
		- Il learning rate è gestito solo dalla scheduler e non deve essere gestito dalla loss. I pesi della loss gestiscono solo l'importanza dei task.
		- Stabilizzare l'addestramento impedendo che i pesi salgano tutti insieme senza vincoli.
# Conseguenze
- Si guarda solo alla norma dei gradienti. Questo comporta che se due gradienti tirano l'addestramento in modo opposto e li normalizziamo, possono sommarsi fino ad annullarsi a vicenda.
- Regolarizzatore
	È stato visto come grad norm ottenga un errore più alto sulla loss di training ma più basso sulla loss di validation rispetto a equal weighting e [omoscehdastic weight](omoscehdastic%20weight.md).
	La motivazione è che si riduce il peso dei task che [tendono a fare overfitting](multi-task%20learning.md#Overfitting) una volta che questi sono stati risolti; il loro addestramento sarà infatti più veloce.