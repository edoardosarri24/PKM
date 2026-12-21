
## Capitolo 2: Differenziabilità e Calcolo Variazionale sulle Loss

Per addestrare modelli mediante metodi del primo ordine (basati sul gradiente), è fondamentale analizzare come $\ell(\hat{y}, y)$ varia rispetto alla predizione $\hat{y}$ e, per regola della catena, rispetto ai parametri $\theta$:
$$\nabla_\theta \ell(f_\theta(x), y) = \left( \frac{\partial f_\theta(x)}{\partial \theta} \right)^T \nabla_{\hat{y}} \ell(\hat{y}, y)$$

### 2.2 Sottogradienti e Sottodifferenziali (Caso Convesso e Non Convesso)
Quando una funzione convessa $g : \mathbb{R}^d \to \mathbb{R}$ non è differenziabile in un punto $z_0$, si generalizza il concetto di gradiente tramite il **sottodifferenziale** $\partial g(z_0)$:
$$\partial g(z_0) = \{ v \in \mathbb{R}^d \mid g(z) \ge g(z_0) + \langle v, z - z_0 \rangle, \; \forall z \in \mathbb{R}^d \}$$
Ogni vettore $v \in \partial g(z_0)$ è detto **sottogradiente**.
* *Esempio ($L_1$):* Per $g(z) = |z|$, $\partial g(0) = [-1, 1]$.
* *Problema pratico dei sottogradienti:* Anche se il sottogradiente esiste, non è necessariamente una direzione di discesa e il passaggio attraverso i punti di non differenziabilità provoca **oscillazioni (chattering)** del gradiente, perché il vettore $\nabla g(z)$ salta bruscamente da un valore all'altro (ad esempio da $+1$ a $-1$ attraversando lo zero, oppure dal cammino $A_1^*$ al cammino $A_2^*$ nel DTW).

Per funzioni **non convesse** ma localmente Lipschitziane (caso tipico delle reti neurali e di molte loss complesse), si utilizza il **sottodifferenziale di Clarke** $\partial_C g(z_0)$, definito come l'inviluppo convesso dei limiti dei gradienti calcolati nei punti differenziabili vicini a $z_0$.

### 2.3 Comportamento del Gradiente Vicino all'Ottimo
Analizzare $\nabla_{\hat{y}} \ell(\hat{y}, y)$ per $\hat{y} \to y$ rivela la dinamica di convergenza fine:
* **Loss Quadratiche ($L_2$):** $\|\nabla_{\hat{y}} \ell\| = \|\hat{y} - y\|_2 \to 0$ linearmente con l'errore. I passi si riducono naturalmente vicino alla soluzione, ma grandi errori (outlier) producono gradienti enormi.
* **Loss Lineari ($L_1$):** $\|\nabla_{\hat{y}} \ell\| = 1$ (costante) fino a $\hat{y} = y$. Il gradiente non si attenua vicino al minimo, causando micro-oscillazioni attorno al target se il passo di apprendimento non viene ridotto.
* **Loss Ibride (Huber / Smooth $L_1$):**
  $$\ell_\delta(r) = \begin{cases} \frac{1}{2} r^2 & \text{se } |r| \le \delta \\ \delta \left(|r| - \frac{1}{2}\delta\right) & \text{se } |r| > \delta \end{cases}$$
  Combina gradiente limitato per grandi errori ($|r| > \delta$) e gradiente continuo che tende a zero vicino all'ottimo ($|r| \le \delta$).

---

## Capitolo 3: Continuità di Lipschitz e Smoothness

Il concetto di "Lipschitz" viene spesso usato in modo ambiguo. In teoria dell'ottimizzazione e del Machine Learning esistono **due proprietà distinte e fondamentali** che riguardano rispettivamente la funzione stessa e il suo gradiente.

### 3.1 Continuità di Lipschitz della Loss ($G$-Lipschitz)
Una funzione $g : \mathbb{R}^d \to \mathbb{R}$ è **$G$-Lipschitz continua** (rispetto a una norma $\|\cdot\|$) se esiste una costante $G > 0$ tale che:
$$|g(z_1) - g(z_2)| \le G \|z_1 - z_2\| \quad \forall z_1, z_2 \in \mathbb{R}^d$$
* **Significato geometrico:** La pendenza della funzione è limitata ovunque. Se $g$ è differenziabile, ciò equivale a:
  $$\|\nabla g(z)\|_* \le G \quad \forall z \in \mathbb{R}^d$$
  dove $\|\cdot\|_*$ è la norma duale.
* **Esempi:**
  * La loss $L_1$ è $1$-Lipschitz.
  * La loss $L_2$ ($\frac{1}{2}z^2$) **non** è globalmente Lipschitz su tutto $\mathbb{R}$, perché la sua derivata $z$ cresce illimitatamente per $|z| \to \infty$ (lo è solo su domini compatti/limitati).
* **Impatto:** Garantisce che perturbazioni limitate nell'output non causino esplosioni nel valore della loss o nella norma del gradiente.

### 3.2 Lipschitz Smoothness ($L$-Smoothness)
Una funzione differenziabile $g : \mathbb{R}^d \to \mathbb{R}$ è **$L$-smooth** (ha gradiente $L$-Lipschitz continuo) se esiste una costante $L > 0$ tale che:
$$\|\nabla g(z_1) - \nabla g(z_2)\|_* \le L \|z_1 - z_2\| \quad \forall z_1, z_2 \in \mathbb{R}^d$$
* **Significato geometrico:** Il gradiente non può cambiare direzione o ampiezza in modo brusco; la curvatura della loss è limitata superiormente. Se $g \in C^2$, la $L$-smoothness equivale a limitare la norma spettrale dell'Hessiana:
  $$\|\nabla^2 g(z)\|_2 \le L \quad \forall z \in \mathbb{R}^d$$
* **Lemma di Discesa (Conseguenza Fondamentale):**
  Se $g$ è $L$-smooth, allora per ogni $z_1, z_2$:
  $$g(z_2) \le g(z_1) + \langle \nabla g(z_1), z_2 - z_1 \rangle + \frac{L}{2} \|z_2 - z_1\|^2$$
  Questa disuguaglianza garantisce che la loss sia maggiorata localmente da una parabola di curvatura $L$, assicurando che un passo lungo l'antigradiente di ampiezza $\eta < \frac{2}{L}$ produca una **riduzione garantita** della loss.
* **Confronto diretto:**
  * La loss $L_1$ è $1$-Lipschitz, ma **non** è $L$-smooth (il gradiente salta da $-1$ a $+1$ in $0$, quindi $L = \infty$).
  * La loss $L_2$ ($\frac{1}{2}\|z\|_2^2$) è $1$-smooth ($\nabla^2 g = I$), ma **non** è globalmente Lipschitz.
  * La loss di Huber con parametro $\delta$ è **sia** $\delta$-Lipschitz **sia** $1$-smooth.

### 3.3 Forte Convessità ($\mu$-Strong Convexity) e Condizionamento
Dualmente alla $L$-smoothness (che limita la curvatura dall'alto), una funzione è **$\mu$-fortemente convessa** ($\mu > 0$) se la sua curvatura è limitata dal basso:
$$g(z_2) \ge g(z_1) + \langle \nabla g(z_1), z_2 - z_1 \rangle + \frac{\mu}{2} \|z_2 - z_1\|^2$$
Il rapporto $\kappa = \frac{L}{\mu} \ge 1$ è il **numero di condizionamento** della loss rispetto a $\hat{y}$:
* Se $\kappa \approx 1$, le curve di livello sono ipersfere e il gradiente punta direttamente verso il minimo.
* Se $\kappa \gg 1$ (curvatura molto alta lungo certe direzioni e quasi piatta lungo altre), si creano "valli strette" in cui il gradiente oscilla trasversalmente avanzando lentissimamente lungo il fondo della valle.

---

## Capitolo 4: Teoria dello Smoothing (Regolarizzazione Analitica)

Quando una loss naturale per il problema (es. soglie, massimi/minimi, DTW, norme $L_1$, vincoli a corridoio) non è $L$-smooth o non è differenziabile, la si sostituisce con un'approssimazione liscia $\ell_\gamma$ parametrizzata da un **parametro di smoothing** $\gamma > 0$.

### 4.1 Log-Sum-Exp (Soft-Max e Soft-Min)
Operatori come $\max(a_1, \dots, a_k)$ e $\min(a_1, \dots, a_k)$ sono continui ma non differenziabili nei punti in cui due argomenti coincidono.

Lo smoothing entropico sostituisce il massimo con l'operatore **Log-Sum-Exp**:
$$\max_\gamma(a_1, \dots, a_k) := \gamma \log \sum_{j=1}^k e^{a_j / \gamma}$$
e il minimo con:
$$\min_\gamma(a_1, \dots, a_k) := -\gamma \log \sum_{j=1}^k e^{-a_j / \gamma}$$

**Proprietà matematiche fondamentali:**
1. **Approssimazione uniforme:**
   $$\min_j a_j - \gamma \log k \le \min_\gamma(a_1, \dots, a_k) \le \min_j a_j$$
   Al tendere di $\gamma \to 0^+$, $\min_\gamma$ converge uniformemente al minimo esatto.
2. **Gradiente Softmax (Distribuzione di Gibbs):**
   $$\frac{\partial \min_\gamma(a)}{\partial a_i} = \frac{e^{-a_i / \gamma}}{\sum_{j=1}^k e^{-a_j / \gamma}} = p_i(\gamma)$$
   Invece di assegnare peso $1$ al solo elemento minimo e $0$ agli altri (gradiente discontinuo), $\min_\gamma$ distribuisce il gradiente secondo una distribuzione di probabilità morbida pesata esponenzialmente.
3. **Costante di Smoothness:**
   L'operatore $\min_\gamma$ è **$1/\gamma$-smooth**. Più piccolo è $\gamma$, più fedele è l'approssimazione al minimo esatto, ma più grande diventa la costante di Lipschitz del gradiente ($L \propto 1/\gamma$), rendendo il paesaggio più spigoloso.

### 4.2 Moreau Envelope (Convoluzione Infimale)
Un metodo generale e variazionale per smussare qualsiasi funzione convessa (o debolmente convessa) non liscia $g : \mathbb{R}^d \to \mathbb{R}$ è la **Moreau Envelope** di parametro $\gamma > 0$:
$$M_{\gamma g}(z) := \inf_{u \in \mathbb{R}^d} \left\{ g(u) + \frac{1}{2\gamma} \|z - u\|_2^2 \right\}$$

**Proprietà straordinarie della Moreau Envelope:**
1. **Differenziabilità garantita:** Anche se $g$ ha spigoli ovunque, $M_{\gamma g}$ è **sempre $C^1$** e ha gradiente **$1/\gamma$-Lipschitz** ($1/\gamma$-smooth).
2. **Identità dei minimi:** $M_{\gamma g}$ ha esattamente **gli stessi minimi globali** di $g$, con lo stesso valore minimo:
   $$\inf_z M_{\gamma g}(z) = \inf_z g(z)$$
3. **Forma esplicita del gradiente:**
   $$\nabla M_{\gamma g}(z) = \frac{1}{\gamma} \left( z - \text{prox}_{\gamma g}(z) \right)$$
   dove $\text{prox}_{\gamma g}(z) = \arg\min_u \{ g(u) + \frac{1}{2\gamma}\|z - u\|_2^2 \}$ è l'operatore prossimale.
   *Nota:* Applicando la Moreau Envelope alla funzione $g(z) = |z|$, si ottiene esattamente la **loss di Huber**!

### 4.3 Sostituzione di Funzioni a Gradino e Indicatori
In molte metriche ingegneristiche (come i corridoi di tolleranza) compaiono funzioni indicatrici $\mathbb{I}(|r| > \tau)$ o funzioni a gradino di Heaviside $H(r - \tau)$, che hanno gradiente nullo ovunque tranne sulla soglia $\tau$.
Le tecniche canoniche di smoothing includono:
* **Sigmoide / Logistica:** $H_\gamma(z) = \frac{1}{1 + e^{-z/\gamma}}$, con derivata $\frac{1}{\gamma} H_\gamma(z)(1 - H_\gamma(z))$ (massima in $z=0$ pari a $\frac{1}{4\gamma}$).
* **Softplus (smoothing della ReLU / Hinge):** $\text{softplus}_\gamma(z) = \gamma \log(1 + e^{z/\gamma})$, che approssima $\max(0, z)$ ed è $\frac{1}{4\gamma}$-smooth.
* **Barriere polinomiali o esponenziali lisce** al posto di vincoli rigidi.

### 4.4 Il Compromesso Bias-Smoothness e l'Annealing
Lo smoothing introduce un **bias sistematico** nell'obiettivo: il minimo di $\ell_\gamma$ per $\gamma > 0$ non coincide necessariamente con il minimo di $\ell_0$ (ad esempio, in Soft-DTW per $\gamma$ grande, la somma su tutti i cammini favorisce sequenze più corte o più smussate rispetto al singolo cammino minimo).
Per questo motivo, in analisi e applicazione si studia spesso il **continuation method (annealing)**: si inizia con un $\gamma$ relativamente grande (paesaggio liscio, pochi minimi locali spuri, gradienti ben condizionati) e lo si riduce progressivamente verso valori piccoli per recuperare la fedeltà alla metrica originale.

---

## Capitolo 5: Loss in Alte Dimensionalità e Sequenze

Quando l'output non è uno scalare ma un vettore $\hat{y} \in \mathbb{R}^d$ o una serie temporale multivariata $\hat{Y} \in \mathbb{R}^{p \times n}$ con $d = p \cdot n \gg 1$, emergono fenomeni tipici dell'alta dimensionalità.

### 5.1 Concentrazione della Norma e Vanishing/Exploding per Dimensione
In $\mathbb{R}^d$ con $d$ grande:
* **Dipendenza dalla dimensione $d$:** Se $\ell(\hat{y}, y) = \sum_{j=1}^d (\hat{y}_j - y_j)^2$, il valore della loss cresce linearmente con $d$, mentre per la norma euclidea $\|\hat{y} - y\|_2 = \sqrt{\sum_{j=1}^d (\hat{y}_j - y_j)^2}$, il gradiente rispetto a ciascuna componente $j$ è:
  $$\frac{\partial \|\hat{y} - y\|_2}{\partial \hat{y}_j} = \frac{\hat{y}_j - y_j}{\|\hat{y} - y\|_2}$$
  Poiché il denominatore cresce come $\mathcal{O}(\sqrt{d})$ per errori omogenei, il gradiente per singola coordinata si attenua come $\mathcal{O}(1/\sqrt{d})$.
* **Concentrazione delle distanze:** In spazi ad alta dimensione, per distribuzioni isotrope le distanze tra punti tendono a concentrarsi attorno a un valore medio, riducendo il contrasto relativo tra predizioni "buone" e "mediocri" se la loss non sfrutta la struttura correlata dei dati.

### 5.2 Struttura Spettrale e Frequenziale dei Gradienti
Nelle serie temporali e nei campi fisici, un segnale $y \in \mathbb{R}^n$ può essere scomposto nella base di Fourier (o in modi propri).
* Una loss euclidea punto-a-punto $\frac{1}{n}\|\hat{y} - y\|_2^2$ pesa **uniformemente tutte le frequenze** (per il teorema di Parseval, la norma $L_2$ nel tempo è uguale alla norma $L_2$ in frequenza).
* Tuttavia, i modelli parametrici (come le reti neurali) soffrono di **Spectral Bias** (o *F-principle*): apprendono molto più rapidamente le componenti a bassa frequenza rispetto ai transienti rapidi e ai picchi ad alta frequenza.
* **Implicazione sulla progettazione della loss:** Se l'applicazione richiede di catturare picchi impulsivi o pendenze ripide (come negli impatti cinematici), una pura loss $L_2$ nel dominio del tempo lascia un gradiente dominato dall'energia delle basse frequenze. Introdurre termini sulle derivate (norme di Sobolev $H^1, H^2$: $\|\partial_t \hat{y} - \partial_t y\|_2^2$) moltiplica il peso delle componenti frequenziali $\omega$ per $\omega^2$ o $\omega^4$, riequilibrando il gradiente sulle alte frequenze (a patto che il segnale target non sia eccessivamente rumoroso).

### 5.3 Invarianza di Scala e Normalizzazione Strutturale
In alta dimensionalità o su segnali multicanale ($p$ canali con unità di misura diverse, es. accelerazione in $\text{m/s}^2$, velocità in $\text{m/s}$, spostamento in $\text{m}$):
* Una loss non normalizzata è dominata dal canale con varianza o ordine di grandezza maggiore.
* In serie di lunghezza $n$ variabile, la non-normalizzazione rispetto a $n$ (o $n \times m$ per allineamenti matriciali) altera la scala dei gradienti tra campioni diversi del dataset.

---

---

## Appendice: Riferimenti Bibliografici Ragionati (Paper e Testi)

Di seguito una selezione mirata di articoli scientifici e capitoli di riferimento, organizzati per tematica, per approfondire rigorosamente quanto esposto in questo documento.

### A. Ottimizzazione Non-Liscia, Smoothing e Moreau Envelope
1. **Nesterov, Y. (2005).** *"Smooth minimization of non-smooth functions."* Mathematical Programming, 103(1), 127–152.
   * *Perché leggerlo:* È il paper fondativo sullo smoothing sistematico di funzioni non differenziabili tramite regolarizzazione duale/entropica (incluso il Log-Sum-Exp) e sul legame preciso tra parametro di smoothing $\gamma$, costante di Lipschitz del gradiente $L \propto 1/\gamma$ e complessità di convergenza.
2. **Beck, A., & Teboulle, M. (2012).** *"Smoothing and first order methods: A unified framework."* SIAM Journal on Optimization, 22(2), 557–580.
   * *Perché leggerlo:* Fornisce una trattazione unificata e molto chiara della **Moreau envelope**, della convoluzione infimale e delle proprietà di $L$-smoothness ottenute smussando funzioni non lisce.
3. **Davis, D., & Drusvyatskiy, D. (2019).** *"Stochastic model-based minimization of weakly convex functions."* SIAM Journal on Optimization, 29(1), 207–239.
   * *Perché leggerlo:* Estende l'analisi della Moreau envelope e dei sottogradienti al caso **non convesso** (*weakly convex*), che è il regime reale delle reti neurali con loss non lisce.

### B. Surrogate Losses, Calibrazione e Proprietà Statistiche delle Loss
4. **Bartlett, P. L., Jordan, M. I., & McAuliffe, J. D. (2006).** *"Convexity, classification, and risk bounds."* Journal of the American Statistical Association (JASA), 101(473), 138–156.
   * *Perché leggerlo:* Il riferimento classico sulla teoria delle **surrogate losses**: spiega formalmente quando ottimizzare una loss surrogata differenziabile garantisce di minimizzare la metrica target originale.
5. **Steinwart, I. (2007).** *"How to compare different loss functions and their risks."* Constructive Approximation, 26(2), 225–287.
   * *Perché leggerlo:* Un'analisi matematica profonda sulle proprietà strutturali delle funzioni di perdita (convessità, continuità di Lipschitz, invarianza, calibrazione) e su come confrontarle rigorosamente.
6. **Barron, J. T. (2019).** *"A general and adaptive robust loss function."* Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 4331–4339.
   * *Perché leggerlo:* Mostra in modo estremamente pratico e elegante come una singola famiglia parametrica di loss differenziabili generalizzi $L_2$, Huber, Cauchy/Lorentziana e Welsch, analizzando il profilo del gradiente rispetto all'errore.

### C. Loss in Alte Dimensionalità, Bias Frequenziale e Spazi di Sobolev
7. **Rahaman, N., Baratin, A., Arpit, D., Draxler, F., Lin, M., Hamprecht, F., Bengio, Y., & Courville, A. (2019).** *"On the spectral bias of neural networks."* Proceedings of the 36th International Conference on Machine Learning (ICML), 5301–5310.
   * *Perché leggerlo:* Spiega perché i modelli neurali faticano ad apprendere le alte frequenze e i transienti rapidi sotto loss euclidee standard, motivando l'uso di loss che pesano derivate o componenti spettrali.
8. **Czarnecki, W. M., Osindero, S., Jaderberg, M., Swirszcz, G., & Pascanu, R. (2017).** *"Sobolev training for neural networks."* Advances in Neural Information Processing Systems (NeurIPS), 30.
   * *Perché leggerlo:* Analizza formalmente l'inclusione delle derivate del target nella funzione di perdita (norme di Sobolev), mostrando come ciò modifichi la geometria del problema e acceleri la convergenza su funzioni dinamiche.

### D. Loss Composite e Patologie dei Gradienti (Physics-Informed ML)
9. **Wang, S., Teng, Y., & Perdikaris, P. (2021).** *"Understanding and mitigating gradient pathologies in physics-informed neural networks."* SIAM Journal on Scientific Computing, 43(5), A3055–A3081.
   * *Perché leggerlo:* Articolo imprescindibile per chi lavora nel *Physics-Informed ML*: dimostra analiticamente e numericamente come la somma di più termini di loss generi squilibri severi nelle distribuzioni dei gradienti e stiff dynamics, proponendo metodi di ribilanciamento basati sulle statistiche dei gradienti stessi.
10. **Yu, T., Kumar, S., Gupta, A., Levine, S., Hausman, K., & Finn, C. (2020).** *"Gradient surgery for multi-task learning."* Advances in Neural Information Processing Systems (NeurIPS), 33, 5824–5836.
    * *Perché leggerlo:* Formalizza il problema dei **gradienti conflittuali** ($\cos \phi < 0$) e della differenza di curvatura/magnitudine quando si ottimizzano simultaneamente più obiettivi nella stessa loss.