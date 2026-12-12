È una tecnica di [regolarizzazione](regolarizzazione.md) perché impedisce al modello di andare in overfitting.
# Idea
L'idea è quella di arrestare l'addetsramento quando la loss sul validation set non si migliorare per più di $n$ epoche; tale valore di $n$ è detto patience.
# Implementazione
Ci sono due modi per implementarlo:
- Si arresta effettivamente l'addestramento quando si attiva il flag della patience. Questo è necessario quando gli addestramenti sono molto lunghi e non vogliamo arrivare fino in fondo.
- Si arriva a termine dell'addetsramento e si sceglie il modello relativo all'epoca dove la loss sul validation è più piccola. Questo è fattbile se un'addetsramento ha un costo limitato e possiamo arrivare in fondo per vedere cosa succede (magari si scende dopo la patience).