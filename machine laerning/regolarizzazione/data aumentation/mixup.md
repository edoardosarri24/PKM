È una tecnica di [data augmentation](data%20augmentation.md) che supera l'assunzione per cui un campione per cui un campione è un dato a se stante.
È nato per imagini ma può essere applicato a tutto.
- [Paper](https://arxiv.org/abs/1710.09412)
# Incoerenza
A livello logico può sembrare inutile e contro intuitiva: fare la media dei pixel di due immagini non ha molto senso se le due immagini sono completamente diverse.
È stato però visto ([articolo1](https://arxiv.org/abs/1801.02929) e [articolo2](https://ieeexplore.ieee.org/abstract/document/8659168?casa_token=uddYw7g1VbEAAAAA:vYpq_v4oUIIFSDeT-CSEBzvJWWaC0Rxz5J9JFaq12LjKkTpjLK3e6EeZT1ymp-vnfvgblHi5nQ) non letti) che può avere numerosi vantaggi di generalizzazione. Una spiegazione, data nel mondo delle immagini è che avere più dati tende a fare imparare la rete dettagli che sono irrilevanti per il task di per se, ma che aumentanto l'informazione semantica della rete: il modello devo focalizzarsi sulle feature più tosto che sull'informazione visiva.
# Funzionamento
1. Si campiona $\lambda$ da una Beta simmetrica: $\lambda=Beta(\alpha,\alpha)$.
	Una parte fondamentale è la scelta di $\alpha$: per valori di $\lambda$ vicini a 1 e/o 0 il dato non venga praticamente perturbato.
2. Si fa una combinazione convessa tra il campione sotto esame e un altro estratto a caso: $x_{mix}=\lambda x_{1}+(1-\lambda)x_{2}$ e $y_{mix}=\lambda y_{1}+(1-\lambda)y_{2}$.