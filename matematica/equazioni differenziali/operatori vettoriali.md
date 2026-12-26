In uno spazio a più dimensioni (e.g., $\mathbf{x}=(x,y,z)\in\mathbb{R}^3$ in tre dimensioni) ci sono tre operatori vettoriale che sono fondamentali nel calcolo differenziale.
Essendo definiti in uno spazio a più dimensioni questi operatori non si trovano nelle [ODE](equazione%20differenziale.md#ODE), ma diventano fondamentali nelle [PDE](equazione%20differenziale.md#PDE) per capire come campi scalari e vettoriali si combinano nello spazio $\mathbb{R}^d$.
# Gradiente
Il gradiente è l'operatore $\nabla : C^1(\Omega, \mathbb{R}) \to C^0(\Omega, \mathbb{R}^d)$: il dominio è un [campo scalare](campo.md#Scalare) con derivata continua; il codominio è un [campo vettoriale](campo.md#Vettoriale) continuo.
Dato un campo $u\in C^1(\Omega, \mathbb{R})$ è definito come $\nabla u = \left(\frac{\partial u}{\partial x}, \frac{\partial u}{\partial y}, \frac{\partial u}{\partial z}\right)\in\mathbb{R}^d$, cioè è il vettore delle derivate parziali della funzione.
##### Utilizzo
Data una funzione $u:\Omega\subseteq \mathbb{R}^d\to\mathbb{R}$ che prende un vettore e restituisce uno scalare (e.g., $u(x,y)=x^3+2y^2$), prima si calcola $\nabla u$ e poi si calcola questa funzione in un punto dello spazio e si ottiene un vettore.
##### Intuizione
Dopo l'utilizzo, il vettore che si ottiene è il vettore che punta nella direzione di massima salita della funzione $u$ a cui si applica il gradiente.
# Divergenza
La divergenza è l'operatore $\nabla \cdot : C^1(\Omega, \mathbb{R}^d) \to C^0(\Omega, \mathbb{R})$: il dominio è un [campo vettoriale](campo.md#Vettoriale) con derivata continua; il codominio è un [campo scalare](campo.md#Scalare) continuo.
Dato un oggetto $\mathbf{v} : \Omega \to \mathbb{R}^d$, la divergenza è definita come $\operatorname{div}(\mathbf{v}) =\nabla \cdot \mathbf{v} = \sum_{i=1}^{d} \frac{\partial v_i}{\partial x_i}$, cioè come la somma della diagonale della [matrice Jacobiana](campo.md#Matrice%20Jacobiana) (i.e., la sua traccia).
##### Intuizione
La divergenza ci dice di quanto è variato il volume di un solido infinitesimo posto in un punto $\mathbf{x}$ a seguito di uno spostamento $\delta \mathbf{x}$.
Intuitivamente prendiamo un campo vettoriale in $\mathbb{R}^2$ e mettiamo un quadratino infinitesimo di area $A_0 = \Delta x\,\Delta y$ con i quattro angoli in $(x,y)$, $(x+\Delta x,y)$, $(x,y+\Delta y)$, $(x+\Delta x,y+\Delta y)$; muoviamolo in con la regola $\mathbf{x}_{\text{nuovo}} = \mathbf{x} + \mathbf{v}(\mathbf{x})\,dt$, cioè spostiamolo di $\delta \mathbf{x}$; a questo punto la divergenza ci dice come l'aria è variata:
- $\nabla \cdot \mathbf{v} > 0$
	Da un punto di vista elastico (il quadratino si deforma) uno dei lati si muove più velocemente dell'altro; da un punto di vista di fluido (quadratino che non si dilata) allora dal bordo esce più fluido di quanto ne entra.
- $\nabla \cdot \mathbf{v} < 0$
	Opposto di sopra.
- $\nabla \cdot \mathbf{v} = 0$
	Il quadratino può cambiare forma (e.g. parallelogramma), ma l'area resta la stessa.
# Laplanciano
Il laplanciano è l'operatore $\Delta=\nabla^2 : C^2(\Omega, \mathbb{R}) \to C^0(\Omega, \mathbb{R})$: il dominio è un [campo scalare](campo.md#Scalare) con derivata seconda continua; il codominio è un [campo scalare](campo.md#Scalare) continuo.
Dato un oggetto $\mathbf{u} : \Omega \to \mathbb{R}$, il laplanciano è definito come $\Delta u = \nabla \cdot (\nabla u) = \sum_{i=1}^{d} \frac{\partial^2 u}{\partial x_i^2}$, cioè come la somma della diagonale della [matrice hessiana](campo.md#Matrice%20hessiana).
##### Intuizione
Si tratta quindi della divergenza del gradiente: si perdono le informazioni globali dell'hessiana (i.e., minimi, masismi e selle) ma si guadagnano informazioni invarianti alle rotazioni (i.e., se si ruota la funzione l'hessiana cambia, il laplanciano no), leggi di bilancio isotrope (i.e., non dobbiamo sapere tutto per tutti gli assi ma solo un bilancio) e semplicità di calcolo.
- Da un punto di vista geometrico indica la somma delle curvature lungo gli assi, cioè quanto è curva lungo ogni piano per ogni direzione. Per questo motivo rispetto all'[hessiana](campo.md#Matrice%20hessiana) si perdono le informaizoni rispetto agli assi: si vede il tutto da un singolo valore; più combinazioni dell'hessiana (e quindi della curva) possono dare lo stesso valore somma di curvatura.
- Da un punto di vista fisico indica invece quanto calore entra o esce rispetto alla media dei punti intorno. Il calore va contro il gradiente e quindi la divergenza del gradiente indica quanto calore entra o esce da quel punto.
	- $\Delta \cdot \mathbf{v} > 0$
		È un punto più caldo della media e quindi esce pià calore di quanto ne entra.
	- $\Delta \cdot \mathbf{v} < 0$
		È un punto più freddo della media e allora entra più calore di quanto ne esce.
	- $\Delta \cdot \mathbf{v} = 0$
		Non ci sono sbilanciamenti locali.