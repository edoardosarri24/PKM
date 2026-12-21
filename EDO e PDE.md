## Capitolo 4: Il triangolo delle PDE

Quasi tutte le PDE del secondo ordine della fisica si dividono in tre grandi famiglie. Non serve conoscere la formula algebrica di classificazione: basta riconoscere il loro **comportamento qualitativo**.

### 1. PDE Ellittiche (Equilibrio / Stazionarie)
* **Caratteristica:** non contengono il tempo. Descrivono stati di equilibrio.
* **Comportamento:** ogni punto dipende simultaneamente da tutto il resto del dominio e dai bordi. Le soluzioni sono tipicamente molto lisce (*smooth*).
* **Esempi:** Equazione di Laplace ($\Delta u = 0$), Equazione di Poisson ($\Delta u = f$), Equazione di Helmholtz.

### 2. PDE Paraboliche (Diffusione)
* **Caratteristica:** derivata prima nel tempo ($u_t$) uguale a una derivata seconda nello spazio ($u_{xx}$ o $\Delta u$).
* **Comportamento:** i fenomeni si propagano e si **smussano** nel tempo. Spigoli o discontinuità iniziali spariscono istantaneamente. È un processo irreversibile (ha una freccia del tempo precisa).
* **Esempi:** Equazione del calore / diffusione, Equazione di Allen-Cahn.

### 3. PDE Iperboliche (Propagazione / Onde)
* **Caratteristica:** derivata seconda nel tempo ($u_{tt}$) uguale a derivata seconda nello spazio ($u_{xx}$), oppure equazioni del primo ordine tipo $u_t + c u_x = 0$.
* **Comportamento:** l'informazione viaggia a **velocità finita** senza smussarsi. Un impulso o uno spigolo si sposta mantenendo la sua forma (o, nei casi non lineari, si ripidisce fino a formare una discontinuità chiamata **shock**).
* **Esempi:** Equazione delle onde, Advection lineare, Equazione di Burgers (inviscida o a bassa viscosità).

---

## Capitolo 5: Le 5 PDE benchmark più usate nelle PINN

Quando leggi un paper sulle PINN, al 90% testeranno il metodo su una di queste equazioni. Ecco la scheda rapida per ciascuna.

### 1. Equazione di Poisson (Ellittica)
$$-\Delta u(x) = f(x) \quad \text{in } \Omega$$
* **Cosa descrive:** il potenziale elettrostatico generato da una carica $f(x)$, oppure la deformazione di una membrana sotto un carico $f(x)$.
* **Perché si usa nelle PINN:** è il test "Hello World" per problemi stazionari e geometrie 2D/3D complesse. Di solito è facile, tranne quando il termine sorgente $f(x)$ ha frequenze molto alte (*spectral bias*: le reti neurali imparano prima le basse frequenze e faticano con le oscillazioni rapide).

### 2. Equazione del Calore / Diffusione (Parabolica)
$$u_t - \alpha u_{xx} = 0$$
* **Cosa descrive:** come si distribuisce la temperatura in una barra conduttiva nel tempo ($\alpha > 0$ è la diffusività termica).
* **Perché si usa nelle PINN:** è lineare, ha soluzioni analitiche esatte (facili per calcolare l'errore) e serve a verificare che la PINN propaghi correttamente la condizione iniziale nel tempo.

### 3. Equazione delle Onde (Iperbolica)
$$u_{tt} - c^2 u_{xx} = 0$$
* **Cosa descrive:** la vibrazione di una corda tesa o la propagazione del suono a velocità $c$.
* **Perché si usa nelle PINN:** introduce derivate seconde nel tempo e fenomeni oscillatori. Se il dominio temporale è lungo, le PINN classiche spesso faticano a propagare la fase correttamente (problema della *causalità* nel training).

### 4. Equazione di Burgers 1D (Parabolica/Iperbolica non lineare)
$$u_t + u u_x - \nu u_{xx} = 0$$
* **Cosa descrive:** un modello giocattolo 1D della fluidodinamica. Contiene un termine di trasporto **non lineare** ($u u_x$, che tende a creare uno *shock* ripido) e un termine di **viscosità** ($\nu u_{xx}$, che tende a smussarlo).
* **Perché è il benchmark n.1 nelle PINN:** è semplice da scrivere, ma quando la viscosità $\nu$ è molto piccola (es. $\nu = 0.01/\pi$), la soluzione sviluppa un gradiente quasi verticale al centro del dominio. Le PINN standard tendono a "lisciare" troppo lo shock o a fallire la convergenza.

### 5. Equazione di Helmholtz (Ellittica oscillatoria)
$$\Delta u + k^2 u = q(x)$$
* **Cosa descrive:** onde stazionarie (acustica, elettromagnetismo) a frequenza fissa legata al numero d'onda $k$.
* **Perché si usa nelle PINN:** quando $k$ è grande, la soluzione oscilla molto velocemente nello spazio. È uno dei test più severi per evidenziare lo *spectral bias* delle reti MLP standard e il conflitto di gradienti tra $\mathcal{L}_r$ e $\mathcal{L}_{u_b}$.

---

## Checklist: come leggere una nuova PDE in un paper

Ogni volta che incontri un'equazione sconosciuta in un paper, non bloccarti. Applica questo schema mentale in 30 secondi:

1. **Quali sono le variabili indipendenti e cosa rappresenta $u$?** (Es. $u(x,t)$ è velocità, temperatura, densità, fase?)
2. **Che famiglia è?** Cerca $u_t$ (diffusione/trasporto), $u_{tt}$ (onde) o solo derivate spaziali (equilibrio).
3. **Ci sono termini non lineari?** Cerca prodotti tra $u$ e le sue derivate (es. $u u_x$) o potenze (es. $u^3$).
4. **Quali sono i parametri critici?** Guarda se ci sono coefficienti molto piccoli (es. $\nu \ll 1$, $\epsilon \ll 1$) o molto grandi (es. $k \gg 1$): quasi sempre sono la causa della difficoltà numerica che il paper sta cercando di risolvere.