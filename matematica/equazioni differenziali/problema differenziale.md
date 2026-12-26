Un problema differenziale definisce dei vincoli in modo da trasformare una [PDE](equazione%20differenziale.md#PDE) in un problema ben posto: ha soluzione, questa è unica ed è stabile (i.e., se cambiamo i dati di poco anche la soluzione cambia di poco).
Questo è particolarmente rilevante perché creare un problema mal posto all'interno del [physics informed machine learning](physics%20informed%20machine%20learning.md) rende l'addestramento più rumoroso con una possibile non convergenza alla legge fisica.
# Problemi
Ci sono famiglie principali di vincoli e quindi di creare problemi.
##### Problema di Cauchy
Si pongono i vincoli su una fetta iniziale e si vuole studiare cosa succede da li in avanti. Solitamente si usano per problemi che dipendono dal tempo e si studia cosa succede al tempo $t=0$.
- Se la PDE ha ordine 1 allora si deve definire solo lo stato all'instante iniziale, cioè $u(x,0)=u_{0}(x)$.
- Se la PDE ha ordine 2 allora serve definire anche la velocità iniziale $u_{t}(x,0)=v_{0}(x)$.
##### Problema ai bordi
Si pongono i vincoli sul contorno spaziale del dominio $\partial \Omega$ del [campo vettoriale](campo.md#Vettoriale).
Le condizioni più usate sono:
- Dirichlet
	Si fissa valore al bordo $u(\mathbf{x}) = g(\mathbf{x})$. Quello a cui dobbiamo stare attenti è se il bordo è discontinuo: in questo caso una rete fa fatica ad avvinarsi al bordo.
	Un esempio è una parete tenuta fissa a 0°.
- Neumann
	Si fissa la derivata normale/flusso al bordo $\frac{\partial u}{\partial n} = \nabla u \cdot \mathbf{n} = g(\mathbf{x})$. Non ci dice quanto vale $u$ ma quanto varia al bordo $\mathbf{n}$; infatti il prodotto del gradiente per il versore mi da la crescita della funzione lungo quel versore (i.e., è la proiezione del gradiente lungo il versore).
	Un esempio è una parete termicamente isolata dove il flusso è 0°.
- Robin
	È la combinazione di Dirichlet e Neumann $a(\mathbf{x})\,u + b(\mathbf{x})\,\frac{\partial u}{\partial n} = g(\mathbf{x})$.
	Un esempio è una parte che ha uno scambio termico con l'aria esterna.
- Periodiche
	Si definisce come $u(\mathbf{x} + \mathbf{L}) = u(\mathbf{x})$ e spesso $\nabla u(\mathbf{x} + \mathbf{L}) = \nabla u(\mathbf{x})$.
