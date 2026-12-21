La $SSE$ è una [loss function](loss%20function.md) definita come $SSE=\displaystyle\sum_{i=1}^N(y_i-\hat{y}_i)^2$; possiamo definire in modo simile anche la Mean Squared Erroe (MSE) come $MSE=\displaystyle\tfrac{1}{N}\sum_{i=1}^N(y_i-\hat{y}_i)^2$; possiamo definire in modo simile anche la Root Mean Squared Erroe (RMSE) come $RMSE=\displaystyle\sqrt{\tfrac{1}{N}\sum_{i=1}^N(y_i-\hat{y}_i)^2}$.
La soluzione è detta soluzione ai minimi quadrati.
# Analiticamente
- I campioni che commettono un errore maggiore danno un contributo maggiore alla loss. Questo implica che sia molto suscettibile agli outliers.
- Rende il vettore dei pesi più omogeno, cioè dove i suoi elementi sono tutti uguali. Questo perché tende a spostare maggiormente pesi che sono più lontani dal minimo rispetto a quelli che sono più vicini (pensa alla funzione $y=x^2$).
- La SSE dipende dalle dimensioni del dataset; la MSE no.
# Probabilisticamente
Se guardiamo alla [empirical risk minimization](empirical%20risk%20minimization.md) da un punto di vista statistico, equivale a scegliere come predittore una [distribuzione gaussiana](distribuzione%20gaussiana.md).
- Il valore predetto è la media della distribuzione.
- Gli errori sono distribuiti in modo simmetrico con un'ampiezza definita dalla loro varianza.