Permette di invertire la condizione di una probabilità condizionata come $P(A \mid B) = \frac{P(B \mid A)  P(A)}{P(B)}$.
La regola di Bayes è un meccanismo statistico per inserire in una stima probabilistica delle convinzioni e supposizioni che vogliamo fare sui dati. Invece di trattare una distribuzione come una frequenza di eventi, l'approccio bayesiano si usa per misurare il livello di fiducia di un'ipotesia prima e dopo aver osservato dei dati.
# Formula
La formula deriva dalla [probabilità condizionata](probabilità%20condizionata.md): a seconda se l'evento noto sia $A$ o $B$ abbiamo $P(A \cap B) = P(A \mid B) \cdot P(B)$ e $P(A \cap B) = P(B \mid A) \cdot P(A)$; se uguagliamo abbiamo $P(A \mid B) \cdot P(B) = P(B \mid A) \cdot P(A)$; supponendo che $B$ sia l'evento noto, allora possiamo dividere tutto per $P(B)$ e ottenere la regola di Bayes come $P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}$. Spesso la probabilità di $B$ si espande con la total probability $P(B) = \sum_{i} P(B \mid A_i) P(A_i)$.
# Machine Learning
Spesso Bayes è usata nel ML come $P(W \mid \mathcal{D}) = \frac{P(\mathcal{D} \mid W) \cdot P(W)}{P(\mathcal{D})}$, dove:
- $p(W \mid \mathcal{D})$
	È la posterior, cioè l'obiettivo dell'approdimento bayesiano
- $p(\mathcal{D} \mid W)$
	È la likelihood, cioè ci dice la probabilità vedere quei dati dati i pesi del modello.
- $p(W)$
	È la prior sui pesi del modello, cioè la supposizione che vogliamo fare. Solitamente si sceglie una distirbuzione che favorisca pesi piccoli per evitare l'overfitting.
- $p(\mathcal{D}) = \int p(\mathcal{D} \mid W) p(W) \, dW$
	Costante di normalizzazione che assicura che la posterior abbia integrale 1. Richiede l'integrazione su milioni di parametri $W$ ed è il vero collo di bottiglia dell'approccio bayesiano nel ML.