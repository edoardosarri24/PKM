Un campo è una funzione definita su $\Omega\in\mathbb{R}^d$ il cui codominio è un oggetto geometrico/algebrico.
Si dice che $x\in \Omega$ è un punto dello spazio anche se, essendo uno spazio in più dimensioni, alla fine è un vettore.
# Tipi
Ci sono due tipi di campo
##### Scalare
Un campo $u$ è scalare se $u:\Omega\to\mathbb{R}$, cioè se $u$ è una funzione che associa a un punto dello spazio uno scalare.
##### Vettoriale
Un campo $v$ è scalare se $v:\Omega\to\mathbb{R}^d$, cioè se $v$ è una funzioni che associa a un punto dello spazio un vettore.
# Matrice Jacobiana
La matrice Jacobiana di un campo vettoriale $\mathbf{v}:\Omega\subseteq\mathbb{R}^d\to\mathbb{R}^d$ (possiamo vedere il campo come $\mathbf{v}=(v_{1},\cdots,v_{d})$ con $v_{i}$ campo scalare) in un punto $\mathbf{x}\in\mathbb{R}^d$ è una tabella $\mathbb{R}^{d\times d}$ definita come $J_{\mathbf{v}} = \begin{pmatrix} \frac{\partial v_1}{\partial x_1} & \frac{\partial v_1}{\partial x_2} & \cdots & \frac{\partial v_1}{\partial x_d} \\ \frac{\partial v_2}{\partial x_1} & \frac{\partial v_2}{\partial x_2} & \cdots & \frac{\partial v_2}{\partial x_d} \\ \vdots & \vdots & \ddots & \vdots \\ \frac{\partial v_d}{\partial x_1} & \frac{\partial v_d}{\partial x_2} & \cdots & \frac{\partial v_d}{\partial x_d} \end{pmatrix}$, dove:
- Ogni riga è il [gradiente](operatori%20vettoriali.md#Gradiente) di ogni campo scalare che compone il campo vettoriale.
- Ogni colonna è la derivata parziale del campo vettoriale $\mathbf{v}$ lungo una direzione.
##### Approssimazione lineare
Come la derivata prima in 1D rappresenta la variazione lineare (i.e., sviluppo di Taylor al primo ordine) della funzione, la matrice Jacobiana corrisponde alla variazione lineare di un campo vettoriale: $\underbrace{\mathbf{v}(\mathbf{x} + \delta\mathbf{x}) - \mathbf{v}(\mathbf{x})}_{\Delta \mathbf{v} = \text{variazione del vettore}} \approx J_{\mathbf{v}}(\mathbf{x})\,\delta\mathbf{x}$, cioè a causa di un piccolo spostamento $\delta \mathbf{x}$ si registra una variazione del campo di $\Delta \mathbf{v}$, espressa da $J_{\mathbf{v}}(\mathbf{x})$.
# Matrice hessiana
La matrice Jacobiana di un campo scalare $\mathbf{u}:\Omega\subseteq\mathbb{R}^d\to\mathbb{R}$ in un punto $\mathbf{x}\in\mathbb{R}^d$ è una tabella $\mathbb{R}^{d\times d}$ definita come $H_u(\mathbf{x}) = \begin{pmatrix} \frac{\partial^2 u}{\partial x_1^2} & \frac{\partial^2 u}{\partial x_1 \partial x_2} & \cdots & \frac{\partial^2 u}{\partial x_1 \partial x_d} \\ \frac{\partial^2 u}{\partial x_2 \partial x_1} & \frac{\partial^2 u}{\partial x_2^2} & \cdots & \frac{\partial^2 u}{\partial x_2 \partial x_d} \\ \vdots & \vdots & \ddots & \vdots \\ \frac{\partial^2 u}{\partial x_d \partial x_1} & \frac{\partial^2 u}{\partial x_d \partial x_2} & \cdots & \frac{\partial^2 u}{\partial x_d^2} \end{pmatrix}$, dove:
- Ogni riga è il [gradiente](operatori%20vettoriali.md#Gradiente) della derivata parziale $\nabla(\partial_{x_i} u)$, cioè le derivate miste e la derivata pura lungo $x_i$.
- La diagonale principale contiene le curvature lungo i singoli assi $\partial_{x_i x_i} u$.
##### Approssimazione quadratica
Come la derivata seconda in 1D rappresenta la variazione quadratica (i.e., sviluppo di Taylor al secondo ordine) della funzione, la matrice Hessiana corrisponde alla variazione quadratica di un campo scalare: $u(\mathbf{x} + \delta\mathbf{x}) \approx u(\mathbf{x}) + \nabla u(\mathbf{x})^T \delta\mathbf{x} + \frac{1}{2}\,\delta\mathbf{x}^T H_u(\mathbf{x})\,\delta\mathbf{x}$, cioè la curvatura locale della funzione in qualunque direzione $\delta \mathbf{x}$ (e non solo la variazione lineare).