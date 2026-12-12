Si tratta di un tecniche di [data augmentation](data%20augmentation.md) usata in ogni contesto, anche in [time series](time%20series.md).
# Idea
Si aggiunge un piccolo rumore con l'idea di perturbare il segnale. L'idea è aumentare la robustezza del modello su dati ottenuti da sensori non perfetti, rumori dell'ambiente o rumore ad alta frequenza.
# Varianti
Ci sono molte cose che possiamo fare.
##### White gaussian noise
Prendiamo come esempio una serie temporale $x\in\mathbb{R}^{T\times C}$, dove $T$ è la lunghezza della sequenza e $C$ è il numero di canali/features.
$$x_{\text{noisy}}[t, c] = x[t, c] + \epsilon[t, c] \cdot \sigma_c \cdot \eta$$
- $x[t,c]$ rappresenta l'input del canale $c$-esimo al tempo $t$-esimo.
* $\epsilon[t, c] \sim \mathcal{N}(0, 1)$ è un sample di una [normale standard](distribuzione%20gaussiana.md#Normale%20standard) iid: questo vuol dire che non c'è relazione del rumore estratto dalla distribuzione al variare dell'input considerato.
* $\sigma_c$ è la deviazione standard della feature $c$-esima, calcolata su tutti i campioni e istanti del dataset di training.
* $\eta$ è l'iperparametro scalare `noise_level`. Settandolo ad esempio $\eta=0.05$ stiamo dicendo si sommare un rumore che pesato per il 5% della deviazione standard del canale.
##### Peak
Invece che aggiungere rumore gaussiano aggiungiamo un uno skipe (il valore del picco o uno più piccolo) in uno e due punti della sequenza e poi si torna subito al valore normale.
Questo simula un glitch momentaneo, una piccola anomalia o un outlier puntuale.
##### Slope-like trend
Si tratta di sommare al vero segnale una retta (o volendo una qualche curva).