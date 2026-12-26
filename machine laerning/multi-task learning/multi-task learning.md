Il multi-task learning è un paradigma di apprendimento dove impariamo a fare più cose con una stessa rete.
L'idea è quella di apprendere una rappresentazione comune del task
# Loss
La loss in questi casi deve modellare tutti i $K$ task che il modello deve apprendere: $L_{\theta}(t) = \sum_{i=1}^{T} w_i(t) L_i(t)$.
Una formulazione di questo tipo è molto difficile da configurare: le performance del singolo modello sono molto sensibili alla variazione dei pesi e nella maggiore parte delle configurazioni avere un modello per ogni task è la scelta migliore; fare una grid serach manuale è fattibile ma molto costoso.
# Tragic triad
In generale possiamo dire che l'ottimizzazione diventa molto più complessa se si presentano i tre problemi che compongono la tragic triad:
##### Componenti
- Magnuìitudine
	È la situazione per cui $\|\nabla_\theta \mathcal{L}_1\|_2 \gg \|\nabla_\theta \mathcal{L}_2\|_2$.
	In tal caso il termine con gradiente più grande domina completamente l'aggiornamento dei parametri.
- Direzione
	Può succedere che i due gradienti abbiano direzioni molto diversi: se l'angolo tra loro è ottuso (i.e., la [similarità del coseno](Distanza.md#Coseno) è negativa) allora le varie componenti della loss $\mathcal{L}_{tot}$ stano tirando i pesi in direzioni diverse. Questo vuol dire che migliorare $\mathcal{L}_{1}$ implica peggiorare $\mathcal{L}_{2}$.
	Se usiamo [gradient descent](Gradient%20descent.md) la direzione è sempkice perché coincide con il gradiente totale, ma se usiamo Adam allora dobbiamo considerae che la direzione viene calcolata anche tenendo conto del termine del momento.
- Landscape
	Se il landscape ha un'alta curvatura positiva, cioè se le pareti della loss da ottimizzare sono molto ripide.
##### Diagnosi
Per sapere quale termina guida l'addestramento non ci dobbiamo concentrare sulla scala dei valori della loss, ma più come si comportano i gradienti $g_1 = w_{1}\nabla_\theta \mathcal{L}_1$ e $g_2 = w_2 \nabla_\theta \mathcal{L}_2$; notiamo come i pesi che diamo alla loss si rispecchiano esattamente sul gradiente.
Per fare una diagnosi possiamo agire a diversi livelli:
- Magnitudine
	È il test più semplice: ogni $N$ epoche si calcola il gradiente $g_i = \nabla_\theta (\lambda_i \mathcal{L}_i)$ per ogni termine della loss; si calcola [norma](Distanza.md#Norma) $L_{2}$ e $L_{\infty}$. Da questo otteniamo due informazioni:
	- Globalmente
		Ci dice quale termine domina.
	- Per Layer
		Separando $\theta^{(\ell)}$ di ogni layer $\ell = 1, \dots, L$ otteniamo un indicazione di quale termine guida l'addestramento a quale layer. Può succedere infatti che nei primi layer il termine che guida è quella del residuo della PDE, mentre vicino alla testa sono i dati o vincoli ai bordi.
- Direzione
	Se due termini hanno gradiente che vanno in conflitto, un motivo potrebbe essere l'espressività della rete: se due termini si contendono gli stessi parametri allora li tirano in direzioni opposte; aumentando il numero di parametri questo problema potrebbe ridursi.
	Un'altra motivazione potrebbe essere che il problema (i.e., la loss) è mal posta e potrebbe essere sistemata.
- Convergenza e condizionamento
	Centrano Jacobiana ed Hessiana.
# Phisics
Andando nello specifico di sistemi fisici, spesso in ambito fisico la loss viene definita sulla base di due termini (ognuno dei quali può anche essere espanso): $\mathcal{L}_{tot}=\mathcal{L}_{data}+\mathcal{L}_{phy}$: il primo termina è quello empirico e impara a emulare i dati; il secondo è il termine differenziale (i.e., che deve rispettare le equazioni differenziali), che impara a modellare la fisica che definisce il problema. Questa distinzione è importante per non andare [OOD](Out%20Of%20Distribution.md) quando si deve predirre un qualcosa di mai visto.
- Quando sommiamo le due loss, l'hessiana di $\mathcal{L}_{tot}$ eredita sia gli autovalori dei dati $\lambda_{min}$ che quelli della fisica $\lambda_{max}$, rendendo il numero di condizionamento $k=\frac{\lambda_{max}}{\lambda_{min}}$ molto alto (problema dello stiff). Geometricamente uno spazio di questo tipo è come un canyon con le pareti molto ripide e la gola molto piatta.
- In questo scenario il learning rate di [gradient descent](Gradient%20descent.md) è vincolata dall'autovalore più grande $\epsilon=\frac{2}{\lambda_{max}}$ e quindi è molto piccolo: sulle pareti (che rappresentano $\mathcal{L}_{phy}$) si scende stabilmente perché ci muoviamo molto lenti; sulla valle (che rappresentano $\mathcal{L}_{data}$) non arriviamo mai, o lo facciamo molto lentamente, al minimo. Se invece sulle pareti ci muovessi con un learning rate alto, potremmo rimbalzare in punti molto distanti della superficie da ottimizzare.
# Conseguenze
Nei vari paper si arriva sempre alla stessa conclusione: il multi-task learning è un problema di ottimizzazione mal condizionato se non si definisce un obiettivo di più alto livello. Se non formulato nel modo corretto più reti singole avranno performance maggiori.
##### Difficoltà
Non c'è una regola su dove finisce il backbone che impara la rappresentazione comune: se è troppo piccolo potrebbe non generalizzare abbastanza; se è troppo grande le due teste potrebbero non specificare abbastanza.
##### Overfitting
Ci saranno taks più semplici e task più complessi e la dimensione della rete deve essere abbastanza grande per imparare una rappresentazione dei task più complessi. Questo porta la rete a essere sovradimensionata per i task più semplici.
Per questo motivo i task più semplici sono risolti prima rispetto a quelli complessi. Quando un task è risolto la loss continua a cendere sul training set, ma a questo punto stiamo overfittiando sui dati a disposizione.
##### Vantaggi
- In contesti dove avere più reti porta a tempo di inferenza maggiori, usare una sola rete porta a dei vantaggi di efficienza.
- Avere più task che condividono una rappresentazione interna funziona come una [regolarizzazione](regolarizzazione.md) interna, migliorando teoricamente la generalizzazione rispetto a modello appresi singolarmente. Infatti il modello non può andare in overfitting su un singolo task perché gli altri sarebbe risolti male e la loss peggiorerebbe.
# Paragoni

| Dimensione                       | [omoscehdastic weight](omoscehdastic%20weight.md)                                                                            | [grad norm](grad%20norm.md)                                                                        | [PCGrad](PCGrad.md)                                                                                                                                        |
| :------------------------------- | :--------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Obiettivo principale**         | Evitare la grid search manuale dei pesi dei task \| Unificare task eterogenei \| Gestire unità di misura diverse.            | Bilanciare la magnitudine dei gradienti e la velocità di apprendimento tra task.                   | Ridurre l'interferenza distruttiva tra task in conflitto, spezzando la tragic triad.                                                                       |
| **Spazio di intervento**         | Parametri di incertezza $\sigma_i$ ottimizzati congiuntamente ai pesi della rete $W$.                                        | Pesi scalari dinamici $w_i(t)$ aggiornati tramite $\nabla_{w_i} L_{grad}$.                         | Direttamente i gradienti dei task $g_i$ sui parametri condivisi, prima dell'aggiornamento dell'ottimizzatore.                                              |
| **Iperparametri**                | None.                                                                                                                        | La forza di sfasamento $\alpha$.                                                                   | None.                                                                                                                                                      |
| **Dinamica durante il training** | All'inizio favorisce i task predetti meglio (rumore di errore minore), poi include gli altri man mano che $\sigma_i$ scende. | Riduce il peso dei task più veloci che tendono all'overfitting per dare spazio a quelli più lenti. | Se due gradienti non sono in conflitto ($\cos\phi \ge 0$) li lascia invariati; se lo sono ($\cos\phi < 0$) proietta ciascuno sul piano normale dell'altro. |
| **Effetto regolarizzatore**      | Più debole: tende a muovere errore di training e di test nella stessa direzione.                                             | Forte: può aumentare l'errore di training abbassando quello di test rispetto alle baseline.        | Non è pensato come regolarizzatore: punta a migliorare efficienza e efficacia di ottimizzazione.                                                           |
| **Costo computazionale**         | Trascurabile: aggiunge solo pochi parametri scalari $\sigma_i$ e un termine logaritmico.                                     | Overhead moderato (i.e., circa 5%) dovuto al calcolo dei gradienti su $W$.                         | Richiede di calcolare e salvare i gradienti per singolo task e tutte le cosine similarity a coppie.                                                        |
| **Limiti principali**            | Non vincola la somma dei pesi; assume rumore omoschedastico e forma specifica della likelihood.                              | - Ignora la direzione dei gradienti \| Sensibile a $L_{i}(0)$.                                     | Con $\ge 3$ task il risultato dipende dall'ordine casuale delle proiezioni.                                                                                |
| **Direzione vs. Magnitudine**    | Solo magnitudine (riscalando la loss).                                                                                       | Solo magnitudine (riscalando i pesi).                                                              | Sia direzione sia magnitudine.                                                                                                                             |
| **Combinabilità**                | Usabile come schema di pesatura delle loss (anche insieme ad architetture MTL).                                              | Metodo alternativo di bilanciamento dinamico delle loss.                                           | Model-agnostic: combinabile con architetture MTL e con schemi di pesatura come Uncertainty Weights.                                                        |
