In un'equazione normale l'incognita è un numero; in un'equazione differenziale si mette in relazione una funzione $u$ con dominio $\Omega\subseteq\mathbb{R}^d$ e le sue derivate (i.e., il modo in cui essa cambia).
# Tipi
Ci sono due tipi diversi di equazioni differenziali.
##### ODE
Le ODE (Ordinary Differetial Equation) sono equazioni dove la funzione incognita ha un solo parametro; solitamente questo parametro è il tempo $t$ o una coordinata spaziale $x$.
##### Esempio
Il classico esempio è la funzione di decadimento (o raffreddamento) $\frac{du}{dt}=-ku$: la velocità di varianza di $u$ nel tempo è porporzionale al valore di $u$ stesso con un fattore $k$.
# PDE
Le PDE (Partial Differential Equation) sono la stessa cosa delle ODE, ma la funzione ha due o più parametri indipendenti; solitamente questi sono il tempo $t$ e lo spazio $(x,y,z)$.
In questo scenario per descrivere come varia la funzione rispetto a una delle variabili si usa la derivata parzione $\frac{\partial u}{\partial [x|y|z|t]}$.
##### Esempio
Il classico esempio è la funzione della temperatura della stanza $u(x,y,z,t)$ che cambia valore se ti sposti sia in un punto dello spazio o se aspetti un certo intervallo di tempo.
# Proprietà
Le proprietà cardine di un'equazione differenziale sonodue.
##### Ordine
È l'ordine massimo con cui compare una derivata all'interno dell'equazione.
##### Linearità
Un operatore differenziale è un operatore $L : \mathcal{U} \to \mathcal{V}$ che mappa due spazi di funzioni (e.g., $L_{1}(u)=u'$, $L_{2}(u)=uu''+ku$).
Un'equazione è lineare se l'operatore differenziale $L$ è lineare rispetto a $u$, cioè se $L(a u + b v) = a L(u) + b L(v)$.