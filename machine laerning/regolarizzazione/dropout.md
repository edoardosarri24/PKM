Si stratta di una tecnica di [normalizzazione](machine%20laerning/normalizzazione.md) che impedisce a una sequenza di parametri della rete di cooperare troppo (e.g., aumentare e diminuire il valore della stessa quantità) o di apprendere informazioni simili.
# Training
Durante il training si spengono (i.e., pongono a zero) una certa percentuale $p$ di neuroni (solitamente il 50%).
# Inference
Durante l'inferenza tutti i neuroni sono operativi.
Il problema è che durante il training la rete ha lavorato con $p$ neuroni e non tutti e quindi per arrivare al risultato ongi neurone ha dato un contributo maggiore di quello che avrebbe dato se tutti fossero stati presenti. Ci sono due modi per risolvere questo:
- Moltiplicazione
	Si moltiplica ogni uscita per $\frac{1}{1-p}$: mediamente ogni neurone è stato acceso $1-p$ volte.
- Monte carlo dropout
	Si eseguono più inferenze con maschere random diverse di dropout e poi si compongono i risultati (e.g., con la media).