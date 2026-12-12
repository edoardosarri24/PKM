Possiamo dire essere l'evoluzione più complessa degli [statistical generative models](statistical%20generative%20models.md): non richiedono la conoscenza di una prior, ma si basano sui dati per generare o mimare altri sample in fase di [data augmentation](data%20augmentation.md).
# Embedding space
L'idea è quella di fare data augmention nel features space invece nell'input space. Alla base c'è l'idea che nell'embedding space la geometria dei dati (il manifold) sia più regolare e che la loro combinazione produca dati più verosimile.
Una delle decisioni che dobbiamo prendere, oltre al tipo di augmentation da fare è quella di capire il representation model da usare; questo dipende dal tipo di task e dal tipo di dati.
##### Autoencoder con interpolazione/estrapolazione
La tecnica serve per generare nuovi punti in uno spazio multidimensionale diversi da quelli presenti nel dataset di training e quindi arricchiere il dataset.
Il processo è questo:
- Si addestra un auto-encoder per estrarre la rappresentazione di una serie temporale.
- Si trovano i sample più vicini (nella classificazione, all'interno della stessa classe).
- Si genera un nuovo campione per combinazione lineare. I pesi della combianzione definiscono l'interpolazione o l'estrapolazione: nella prima si sceglie un punto all'interno del segmento che unisce i due punti; nella seconda si sceglie un punto lungo la retta ma fuori dal segmento.
##### MODALS
Non serve per imparare una rappresentazione delle serie temporali, ma si usa per fare [data augmentation](data%20augmentation.md) direttamente durante il training.
Per trovare la miglior trasformazione nello spazio latente si usa una tecnica evolutiva basato su Population Based Augmentation (PBA).
# Deep Generative Models
I Deep generative models (DGMs) servono per generare sample che sono in alta dimensionalità molto vicini a quelli che già sono presenti nel training set.
Le reti più famose che fanno questo sono le Generative Adversarial Network (GAN).
# Automated Data Augmentation
L'idea è quella di implementare una ricerca su quale sia la miglior policy di data augmention tramite reiforcement learning o meta-learning.
Ha il vantaggio di ridurre la scelta manuale delle tenciche e dei loro parametri.
- TANDA
- AutoAugment
- MODAL