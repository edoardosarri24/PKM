È un lavoro dato da [questo paper](https://openaccess.thecvf.com/content_cvpr_2018/html/Kendall_Multi-Task_Learning_Using_CVPR_2018_paper.html) che tenta di risolvere il problema della [loss](loss%20function.md) nel [multi-task learning](multi-task%20learning.md#Loss).
# Problemi
Il problema che il paper risolve è:
- Variare i pesi della loss composita a mano o con una grid search è troppo costoso.
- La loss non può contenere termini di classificazione e regressione insieme.
- Se mettiamo nella loss composita termini con unità di misure diverse allora la scala sarà diversa e l'addetsramento sarà governato dal fattore con la scala più alta.
# Soluzione
L'idea è trattare la rete in modo [omoschedastico](uncertanty.md#Schedasticità), dove ogni task ha un proprio rumore dell'errore di predizione, che può catturare le proprietà globali del task (e.g., unità di misura, scala numerica) ed essere appreso nella loss.
Questa diventa quindi $\mathcal{L}(W, \sigma_1, \sigma_2) = \frac{1}{2\sigma_1^2}\mathcal{L}_1(W) + \frac{1}{2\sigma_2^2}\mathcal{L}_2(W) + \log \sigma_1 \sigma_2$, dove:
- $\mathcal{L_{1}}$ e $\mathcal{L}_{2}$ sono le loss dei rispettivi task.
- La divisione di $\mathcal{L_{1}}$ e $\mathcal{L}_{2}$ per le rispettive varianze degli errori di previsione permette di riportare sulla stessa scala unità di misura diverse. In questo modo la loss diventa invariante rispetto all'unità di misura e inoltre la scala diventa la stessa.
- Il termine $\log \sigma_1 \sigma_2$ funge da [regolarizzazione](regolarizzazione.md): permette alla rete di generalizzare; impedisce al modello di porre $\sigma_{1}^2,\sigma_{2}^2\to\infty$ e di azzerare la loss.
##### Comportamento
Quello che succede durante l'addestramento è la cosa seguente:
- All'inizio dell'addestramento il termine che guida la variazione dei pesi è dato dal fattore relativo al task che si comporta meglio. Questo permette al backbone di imparare una rappresentazione comune ai due task nonostante il secondo sia ancora predetto molto male.
- Via via che la rappresentazione (e.g., la legge fisica su cui si basa il problema che il modello sta imparando) migliora, anche la varianza dell'errore nel secondo task diminuisce. Entrambi i fattori allora guida l'addestramento e anche i pesi della testa del modello che predice il secondo task si muovono nella direzione corretta.
##### Osservazioni
Il fattore 2 e il fatto di dividere per la varianza e non per la deviazione standard è dato dal fatto che la loss che loro considerano è quadratica (i.e., usano una gaussiana come likelihood nel MLE dell'[empirical risk minimization](empirical%20risk%20minimization.md)).