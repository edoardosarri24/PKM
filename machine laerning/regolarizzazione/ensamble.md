È una tecnica di [regolarizzazione](regolarizzazione.md) perché stiamo componendo (e.g., prendendo la media) il risultato di più modelli sullo stesso input.
# Supposizioni
Stiamo supponendo implicitamente che gli errori dei modelli siano indipendenti.
Per implementare questa supposizione ci sono due implementiazioni solitamente usate:
- Si parte da un'inizializzazione dei pesi diversa e random ogni volta.
- Si usa un [bootstrapping](bootstrapping.md) sui dati e si allena lo stesso modello (o modelli inizializzati in modi diversi) su dataset diversi creati a partire dallo stesso sataset base.
# Costo
Ci sono due costi principali:
- Si devono addestrare più modelli.
- In inferenza si devono eseguire più modelli.
# Explainability
Un ensamble perde di [interpretabilità](Interpretability.md) rispetto al singolo modello. Ci sono comunque tecniche permettono di capire quali sono le features più rilevanti per tutti i modelli che compongono l'ensamble.