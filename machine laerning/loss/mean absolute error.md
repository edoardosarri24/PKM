
La $MAE$ è definita come $MAE=\tfrac{1}{N}\sum_{i=1}^N|y_i-\hat{y}_i|$.
Spesso per confrontare la MAE con la MSE si usa la $RMSE=\sqrt{MSE}$: in questo modo l'unità di misura non è più qudratica ma è la stessa.
# Analiticamente
- Assegna lo stesso peso a ogni errore. Questo implica che sia più resistente agli outliers.
- Rende il vettore dei pesi più sparso, cioè più valori vicini a 0; questo perché sposta tutti i pesi verso il minimo con la stessa intensità (pensa alla funzione $y=|x|$). È utile quando ci sono meno featues o variabili che sono realmente importanti per predirre l'output.
- Non è differenziabile in 0 e richiede tecniche speciali per l'ottimizzazione.
# Probabilisticamente
Se guardiamo alla [empirical risk minimization](empirical%20risk%20minimization.md) da un punto di vista statistico, equivale a scegliere come predittore come una [distribuzione di Laplace](distribuzione%20di%20Laplace.md).