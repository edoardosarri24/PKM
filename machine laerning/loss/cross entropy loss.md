In generale quando si parla di cross-entropy stiamo valutando la distanza tra due distirbuzioni, quella vera e quella predetta.
# binary cross-entropy
È la loss della classificazione binaria ed è definita dalla formula $CE=-\sum_{i=1}^N y_i\log(\hat{y}_i)$.
##### Probabilisticamente
Se guardiamo alla [empirical risk minimization](empirical%20risk%20minimization.md) da un punto di vista statistico, equivale a scegliere come predittore una distribuzione Bernulli.