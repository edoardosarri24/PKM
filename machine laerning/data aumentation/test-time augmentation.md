Con Test-Time Augmentation (TTA) intendiamo usare le stesse tenciche di [data augmentation](data%20augmentation.md) usate nel training per predurre più sample di test correlati a quello di test, e fare una media di qualche tipo su tutti i risultati.
Possiamo vederla come fare un ensable di modelli.
# Conseguenze
- Per task in real-time questo potrebbe essere un problema: i tempi di inferenza, a meno di parallelizzazione si allungano in modo proporzionale a quanti sample generiamo.
- Si dimiuiscono le possibilità di ottenere un risultato sbagliato su cui la rete però è molto confidente.
# Robustezza
Avere più sample di test permette anche di valutare la robustezza del modello. Infatti concettualmente se tutti i sample danno lo stesso risultato allora questo implica che il risultato probabilmente sarà corretto.