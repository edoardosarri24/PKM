La data augmentation è un soluzione per mitigare il problema dei pochi dati e dell'overfitting.
Possiamo definirla come una [regolarizzazione](regolarizzazione.md) non parametrica, dove invece che agire sulla loss o sui pesi si modifica la distribuzione empirica di addestramento con l'obiettivo di imperidre al modello di imparare invarianti tipiche del training set.
- [Paper](https://link.springer.com/article/10.1186/s40537-019-0197-0)
	È la survey principale nel mondo di image processing.
# Idea e scopo
L'idea è quella di produrre altri dati sintetici a partire da quelli che abbiamo raccolto.
Lo scopo è duplice:
- Riempire lo spazio in altissima dimensionalità del training set con sample fittizi aumentando il supporto del training set, in modo da mitigare il problema dell'[OOD](Out%20Of%20Distribution.md): quando si presenta un sample di test questo avrò più probabilità di avere un vicino.
- Si riducono le invarianti nel training set che il modello non deve imparare perché caratteristiche solo del training e non generali.
# Effetti indesiderati
Ci sono molte tecniche di dati augmentation: non dobbiamo farle tutte per forza e tutte insieme. Questo potrebbe portare infatti, soprattutto in contesti con pochi dati, ad aumentare l'overfitting.





--------
# Da fare
Per ridurre l'overfitting ci sono moltre altre tecniche: dropout, batch normalization, transfer learning,pre-training and one-shot/zero-shot leaning.