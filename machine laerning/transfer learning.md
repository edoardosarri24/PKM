Il transfer learning (chiamato anche knolwdge transfer) vuole mitigare il problema di dover riaddestrare il modello da zero quando la distribuzione dei dati di trainign o il task da svolgere cambia.
Quando source e target non hanno aspetti in comune allora non ha proprio senso e possiamo anche peggiorare l'apprendimento di $f_T(\cdot)$. 
- [A Survey on Transfer Learning](https://ieeexplore.ieee.org/abstract/document/5288526?casa_token=WwyGIEEuJoIAAAAA:IZEyaUBydGYSmnoAPaoBMwmK9IgjZDZbp2YcE7aNrF0l_KFamzUlj5fn04VAaqw8IQc9DMRp)
	Ci da la tassonomia, ma è un paper vecchio da prendere solo come conoscenza di base per le varie categorie.
# Definizioni
Dati un dominio sorgente $\mathcal{D}_S$ e un compito di apprendimento $\mathcal{T}_S$, un dominio target $\mathcal{D}_T$ e un compito di apprendimento $\mathcal{T}_T$, il transfer learning mira a migliorare l'apprendimento della funzione predittiva target $f_T(\cdot)$ in $\mathcal{D}_T$ utilizzando la conoscenza presente in $\mathcal{D}_S$ e $\mathcal{T}_S$, dove $\mathcal{D}_S \neq \mathcal{D}_T$ oppure $\mathcal{T}_S \neq \mathcal{T}_T$.
##### Dominio
Un dominio $\mathcal{D}=\{\mathcal{X},P(X)\}$ è definito dal tipo di dati e dalla loro distribuzione.
##### Task
Un task $\mathcal{T}(\mathcal{Y},f(\cdot))$ è l'insieme delle risposte possibili e di come apprendere.
# Famiglie
Ci sono tre famiglie di tecniche che differiscono rispetto alle informazioni che abbiamo su source e target.
##### Inductive
Siamo nel caso in cui $\mathcal{T}_S\ne \mathcal{T}_T$ e abbiamo delle target label; non è importante se il dominio è lo stesso oppure no; non importa se abbiamo (campo del [multi-task learning](multi-task%20learning.md)) o no (campo del self-taught learning) delle source label.
##### Transductive
Siamo nel caso in cui $\mathcal{T}_S = \mathcal{T}_T$ e $\mathcal{D}_S \ne \mathcal{D}_T$ e abbiamo delle source label.
##### Unsupervised
Siamo nel caso in cui $\mathcal{T}_S\ne \mathcal{T}_T$ e non abbiamo label.
# Cosa
Ci dobbiamo chiedere cosa trasferire.
##### Instance transfer
Stiamo usando gli stessi dati (o una parte) del source domain. In questo caso si dice che facciamo reweighting: si scrivono i pesi usando infomazioni di un altro dominio.
##### Representation transfer
Il source domain serve per apprendere una buona rappresentazione (in low dimensionality) per il target domain, cioè quella conoscenza comune ai due task.
##### Parameter transfer
Il source domain è usato come prior sui pesi del target. Stiamo supponendo che la distribuzione dei pesi sia vicina nei due scenari: le tecniche usate sono infatti solitamente dei framework di regolarizzazione.