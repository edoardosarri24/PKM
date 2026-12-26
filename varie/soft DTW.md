La soft-DTW permette di utilizzare il residuo della [DTW](DTW.md) come loss in un [apprendimento supervisionato](Apprendimento%20supervisionato.md).
- [Paper](https://proceedings.mlr.press/v70/cuturi17a.html)
# Il problema
DTW è una distanza (cosa necessaria per una loss), ma non è differenziabile a causa dell'operazione di minimo $\min$ che si esegue per scegliere l'allineamento ottimo: date due serie temporali $x,y$, $\displaystyle DTW(x,y)=\min_{A\in A_{n,m}}\langle A,\Delta(x,y)\rangle$, dove $\Delta(x,y)$ è la matrice di costo definita dal [primo passo di DTW](DTW.md#Passi) e $A_{n,m}$ è l'insieme di tutti i possibili allineamenti di $x$ e $y$.
La funzione $\min$ introduce dei punti angolosi e quindi il gradiente in quei punti non è continuo.
# La soluzione
Per rendere questa distanza differenziabile, si deve prima passare da una similarità differenziabile e poi trasformarla in una distanza.
##### Kernel
L'idea è passare alla similarità $\displaystyle k_{GA}^\gamma=\sum_{A\in A_{n,m}}e^{-\frac{{\langle A,\Delta(x,y)\rangle}}{\gamma}}$ che aggrega (i.e., somma) tutti i possibili allineamenti pesandoli inversamente proporzionale al loro costo grazie (i.e., costo maggiore implica peso minore) all'esponente negativo.
In questo caso $\gamma$ ha l'obiettivo di rendere lo score indipendente dalla scala (e.g., unità di misure o magnitudine) e di dare più ($\gamma$ alto) o meno ($\gamma$ basso) peso agli allineamenti non ottimi.
##### log-sum-exp
L'obiettivo in questa fase è tornare dta una distanza che però sia differenziabile a partire dal kernel. In questo modo definiamo soft-DTW come
$$DTW_{\gamma}(x,y) = \begin{cases} \min_{A \in \mathcal{A}_{n,m}} \langle A, \Delta(x,y) \rangle, & \gamma = 0 \\ -\gamma \log \sum_{A \in \mathcal{A}_{n,m}} e^{-\langle A, \Delta(x,y) \rangle / \gamma} = -\gamma \log k_{GA}^{\gamma}(x,y), & \gamma > 0 \end{cases},$$
dove:  
- $\gamma=0$ rendere trascurabili i contributi dei percorsi non ottimi (i.e., conta solo l'ottimo).  
- $\gamma>0$ pesa sempre di più (al suo aumentare) anche i percorsi non ottimi.  
- Il $\log$ inverte l'esponenziale rispetto al kernel: si riportano i valori alla scala lineare.  
- Il meno rende la curva una distanza e non una similarità.  
- La moltiplicazione per gamma compensa la divisione per gamma nell'esponenziale del kernel, riportando i valori alla stessa scala originale.
##### Bias
Possiamo vedere la formula anche come $\mathrm{SDTW}_\gamma(C) = \min_{p \in \triangle^{\vert{}\mathcal{A}(m,n)\vert{}}} \langle p, s(C) \rangle - \gamma H(p)$, dove: $s(C) = \langle A, C \rangle$ e $H(p) = -\langle p, \log p \rangle \ge 0$.
# Conseguenze
Questo conseguenze sono mitigate da [questo](https://proceedings.mlr.press/v130/blondel21a.html) paper.
- Non nullo in $X=Y$
	Nel classico DTW quando le due curve sono uguali la diagonale ha costo nullo e quindi la loss avrebbe minimo in 0. In soft-DTW invece, siccome tutti i cammini hanno una massa di probabilità, oltre al costo nullo del cammino ottimo si aggiungere anche i costi degli altri cammini esistenti.
	In questo modo il target esatto non sarebbe un minimo.
- Negativo
	La distanza tra due curve può essere negativa si perde la garanzia di non negatività di una [distanza](Distanza.md).
	Il motivo deriva dalla formulazione con il bias entropico: l'ottimo è il costo atteso meno l'entropia; questa differenza porta il valore a divergenre a $-\infty$ per $\gamma\to +\infty$.
# Generalizzazione
Questo approccio basato su kernel è in realtà generalizzabile per rendere una distanza non differenziabile in una loss ottimizzabile:
- Isolamento
	Capire quali sono le componenti non differenziabili.
- Kernel
	Permette di passare da una soluzione rigida (e.g., $\min$) a una somma pesata su tutte le possibili opzioni.
	La regola generale è usare la somma esponenziale di costi negativi pesata per il costo stesso.
- Distanza differenziabile
	Riportare la similarità del kernel a una distanza mantendo la differenzibilità.