È una [distanze](distanze%20di%20transient%20response.md) usata in curve temporali, solitamente per paragonare una simulazione a un'acquisizione.
# Definzione
La metrica separa l'errore di magnitudine $M$ da quello di fase $F$ e li combina in $C$.
Le metriche si basano su $\vartheta_{mm} = (t_2 - t_1)^{-1}\int_{t_1}^{t_2} m^2(t)\,dt$, $\vartheta_{cc} = (t_2 - t_1)^{-1}\int_{t_1}^{t_2} c^2(t)\,dt$ e $\vartheta_{mc} = (t_2 - t_1)^{-1}\int_{t_1}^{t_2} m(t)c(t)\,dt$: misurano l'andamento complessivo delle curve nel tempo: i due integrali quadrati misurano l'energia media nel tempo; l'integrale del prodotto misura quanto le due curve si muovono insieme e con lo stesso segno.
##### Magnitudine
È definita come $M_{SG} = \sqrt{\frac{\vartheta_{cc}}{\vartheta_{mm}}} - 1$.
Sicura l'errore relativo tra le due curve; se spostiamo una curva questo non cambia.
##### Fase
È definita come $P = \frac{1}{\pi}\cos^{-1}\!\left(\frac{\vartheta_{mc}}{\sqrt{\vartheta_{mm}\vartheta_{cc}}}\right)$.
Misura l'angolo tra le due curve; se molitplichiamo per una costante una delle due il valore non cambia.
##### Overall
L'errore combinato è dato da $C=\sqrt{ M^2+P^2 }$.
In questo modo:
- Se le due sotto metriche hanno segno opposto non si bilanciano.
- Si da più peso all'errore più grande.
# Conseguenze
Rispetto a [ISO TS 18571](ISO%20TS%2018571.md) in questo caso si usano quindi misure integrali rispetto a tecniche basate su [DTW](DTW.md): le prime danno una misura basata sulla fedeltà temporale sincrona (confronto $t_{1,1}$ con $t_{2,1}$); le seconde ripiegano il tempo (confronto $t_{1,i}$ con $t_{2,j}$, eventualmente con $i\ne j$) per capire se esiste una qualche trasformazione non lineare che allinea le due serie.