La data augmentation è un soluzione per mitigare il problema dei pochi dati e dell'overfitting.
- [Paper](https://link.springer.com/article/10.1186/s40537-019-0197-0)
	È la survey principale nel mondo di image processing.
# Idea e scopo
L'idea è quella di produrre altri dati sintetici a partire da quelli che abbiamo raccolto.
Lo scopo è duplice:
- Riempire lo spazio in altissima dimensionalità del training set con sample fittizi, in modo da mitigare il problema dell'[OOD](Out%20Of%20Distribution%20(OOD).md): quando si presenta un sample di test questo avrò più probabilità di avere un vicino.
- Si permette alla rete di generalizzare meglio, riducendo le invarianti nel training set e non permettendole di barare riconoscendo queste invarianti.
# Effetti indesiderati
Ci sono molte tecniche di dati augmentation: non dobbiamo farle tutte per forza e tutte insieme. Questo potrebbe portare infatti, soprattutto in contesti con pochi dati, ad aumentare l'overfitting.





--------
# Da fare
Per ridurre l'overfitting ci sono moltre altre tecniche: dropout, batch normalization, transfer learning,pre-training and one-shot/zero-shot leaning.