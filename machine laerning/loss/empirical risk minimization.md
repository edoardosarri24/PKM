Nella empirical risk minimization vogliamo minimizzare il valore atteso del [rischio empirico](loss%20function.md), cioè della distanza tra la predizione del modello e la verità.
La MLE è in pratica una versione semplificata della [regala di Bayes](bayes.md#Machine%20Learning), dove prendiamo solamente la likelihood. In questo modo ignoriamo la prior $P(W)$ e la costante normalizzazione.
# Maximum Likelihood Estimator
Per capire l'empirical risk minimization possiamo vedere il modello come una predittore di distribuzione di probabilità $Pr[y|x]$.
Dobbiamo definire in questo momento decide la famiglia della distribuzione su cui è definito questo predittore.
Questa ha senso che sia nello stesso dominio del target $Y$: se $y\in\mathbb{R}$ allora ha senso scegliere una normale; se $y\in\mathbb{0,1}$ allora ha senso scegliere una Bernulli. In questo modo il nostro modello diventa definito dai parametri della distribuzione, cioè diventa la distribuzione $f[y|\theta]$.
Supponendo i campioni iid, possiamo allora trovare i parametri ottimi come $\displaystyle\hat{\theta}=\arg\max_{\theta}\left[ \prod_{i\in I}Pr[y_{i}|f[x_{i},\theta]] \right]=\arg\max_{\theta}\left[ \sum_{i\in I}\log[Pr[y_{i}|f[x_{i},\theta]]] \right]$. Questo è detto Maximum Likelihood Estimator (MLE).
Siccome vogliamo minimizzare l'errore invertiamo e abbiamo la mimizzazione della negative log-likelihod: $\displaystyle\hat{\theta}=\arg\min_{\theta}\left[ \sum_{i\in I}-\log[Pr[y_{i}|f[x_{i},\theta]]] \right]=\displaystyle\arg\min_{\theta}[L[\theta]]$.
# Ricetta
Per risolvere quindi un problema di risk empirical minimization da un punto di vista geometrico dobbiamo:
- Scegliere una [distribuzione](distribuzione%20nella%20risk%20empirical%20minimizzation.png) sullo stesso dominio dell'output dei dati. Stiamo scegliendo in questo modo una famiglia per la likelihook, cioè statimao decidendo la forma del rumore attorno alla predizione del modello. 
- Selezionare i parametri della distribuzione che il modello deve predirre (e.g., media e/o deviazione standard).
- Risolvere la minimization della negative log-likelihood.
- Fare operazioni sulla distribuzione per estrarre un valore. Ad esempio possiamo estrarre l'$\displaystyle\arg\max_{y}$ o usare una [temperature](generazione.md#Temperature) come negli LLM.
# Multivariata
Spesso la rete deve predirre più di un valore (e.g., regressione seq2seq) e allora $y$ diventa un vettore. Con l'approccio della minimizzazione della negative log-likelihood stiamo supponendo che le previsioni, cioè ogni valore di uscita, siano indipendenti.