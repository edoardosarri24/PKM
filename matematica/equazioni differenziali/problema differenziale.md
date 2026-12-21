Un problema differenziale definisce dei vincoli in modo da trasformare una [PDE](equazione%20differenziale.md#PDE) in un problema ben posto: ha soluzione, questa è unica ed è stabile (i.e., se cambiamo i dati di poco anche la soluzione cambia di poco).
Questo è particolarmente rilevante perché creare un problema mal posto all'interno del [physics informed machine learning](physics%20informed%20machine%20learning.md) rende l'addestramento più rumoroso con una possibile non convergenza alla legge fisica.
# Problemi
Ci sono famiglie principali di vincoli e quindi di creare problemi.
##### Problema di Cauchy
Si pongono i vincoli su una fetta iniziale e si vuole studiare cosa succede da li in avanti. Solitamente si usano per problemi che dipendono dal tempo e si studia cosa succede al tempo $t=0$.
- Se la PDE ha ordine 1 allora si deve definire solo lo stato all'instante iniziale, cioè $u(x,0)=u_{0}(x)$.
- Se la PDE ha ordine 2 allora serve definire anche la velocità iniziale $u_{t}(x,0)=v_{0}(x)$.
##### Problema ai bordi
Si pongono i vincoli sul contorno spaziale del dominio $\partial \Omega$.
Le condizioni più usate sono:
- Dirichlet
	Si fissa un valore al bordo $u = g$.
	Un esempio è una parete tenuta fissa a 0°.
- Neumann
	Si fissa la derivata normale/flusso al bordo $\frac{\partial u}{\partial n} = g$.
	Un esempio è una parete termicamente isolata dove il flusso è 0°.
- Robin
	È la combinazione di valore e flusso $a u + b \frac{\partial u}{\partial n} = g$. 
	Un esempio è una parte che ha uno scambio termico con l'aria esterna.
- Periodiche
	È un dominio che si chiude ad analle $u(x_{\text{left}}, t) = u(x_{\text{right}}, t)$.
	Un esempio è l'aria che esce da destra rientra a sinistra.
# Neural Network (da mettere in PIML)
La rete neurale $u_{\theta}(\mathbf{x},t)$ approssima la soluzione  minimizzando la loss $\mathcal{L}(\theta) = \lambda_r \mathcal{L}_r + \lambda_0 \mathcal{L}_{u_0} + \lambda_b \mathcal{L}_{u_b}$, dove:
* $\mathcal{L}_r$: il residuo della PDE, calcolato su punti sparsi all'interno del dominio (*collocation points*) usando la differenziazione automatica.
* $\mathcal{L}_{u_0}$: l'errore sulle condizioni iniziali.
* $\mathcal{L}_{u_b}$: l'errore sulle condizioni al bordo.