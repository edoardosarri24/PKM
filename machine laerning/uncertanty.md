Nel Machine Learning quando una rete $f_{\theta}(x)$ fa una previsione $\hat{y}$ abbiamo solo il valore predetto, ma non sappiamo se quel valore è molto affidabilee perché l'input $x$ rientra totalmente nella distribuzione dei dati di training, oppure è molto incerto perché $x$ era totalmente [OOD](Out%20Of%20Distribution.md) e la rete ha tirato a indovinare.
# Epistemica
È l'incertezza legata al modello (model uncertanty) derivante alla limitatezza dei dati di training. E il classico caso di quando il modello si deve trovare a fare una predizione OOD.
È riducibile se produciamo nuovi dati nello spazio non ancora coperto.
##### Statisticamente
Se vediamo un modello come un predittore di probabilità derivata dalla regola di [bayes](bayes.md#Machine%20Learning) (i.e., come nel caso della [empirical risk minimization](empirical%20risk%20minimization.md) e [structural risk minimization](structural%20risk%20minimization.md)) allora l'incertezza si trova nella distribuzione a posteriori $p(W \mid \mathcal{D})$.
# Aleatoria
È l'incertezza legata ai dati (i.e., data uncertainty) derivante dalla stocastici dei dati stessi.
È irriducibile: anche con un dataset infinito due prove identiche produrranno misure leggermente diverse che il modello non può prevedere.
##### Schedasticità
Indica come la varianza del rumore si distribuisce rispetto all'input.
- Eteroschedastica (data-dependent)
	È una incertezza aleatoria che dipende dall'input ed è predetta dalla rete insieme all'output (i.e., abbiamo una doppia testa che predice la coppia $(\hat{y}_{i},\sigma_{i})$).
- Omoschedastica (task-dependent)
	È una incertezza aleatoria che è costante per tutti gli input, ma che può variare a seconda del task (vedi nel [multi-task learning](multi-task%20learning.md)).
	Il problema principale di modellare l'incertezza in questo modo è che se i nostri input sono composti da più segnali, stiamo supponendo che la varianza dell'errore sia uguale per tutti questi segnali all'interno dello stesso task.
##### Statisticamente
Se vediamo un modello come un predittore di probabilità derivata dalla regola di [bayes](bayes.md#Machine%20Learning) (i.e., come nel caso della [empirical risk minimization](empirical%20risk%20minimization.md) e [structural risk minimization](structural%20risk%20minimization.md)) allora l'incertezza si trova nella likelihood $p(W \mid D)$.
# Legge della varianza totale
È un legge che misura l'incertezza complessiva del modello separandola in due componenti: $\text{Incertezza Totale} = \underbrace{\frac{1}{K}\sum_{k=1}^{K} \sigma^2}_{\text{Aleatorica } = \, \sigma^2} + \underbrace{\text{Var}(\mu)}_{\text{Epistemica } = \, 0}$. Possiamo vederlo da un punto di vista di [ensamble](ensamble.md): cosa succede se chiediamo a molti modelli diversi di predirre lo stesso input?
- Epistemica
	Misura quanto cambia la media predetta al variare dei pesi $W$. Se questo termine è nullo allora tutti i modelli fanno la stessa previsione: non c'è quindi incertezza legata al modello.
- Aleatoria
	Misura la varianza $\sigma^2$ prevista dalla likelihood, mediata sui pesi: anche se tutti i modelli rispondono la stessa cosa l'incertezza sui dati resterà sempre.