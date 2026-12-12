Sono tecniche da usare nell'addestramento e sui dati per far funzionare le cose con le [Convolutional neural network](Convolutional%20neural%20network%20(CNN).md).
# Normaliation layer
Se tramite la normalizzazione si controlla la scala dell'input, la batch normalizzation mitiga i problemi in cui i dei layer interni sono su scale troppo diverse.
Quando un layer produce delle features si calcola la loro media e varianza, si normalizzano sottraendo tale media e dividendo per tale varianza e si passano al layer successivo: $\hat{x}=\tfrac{x-\mu}{\sigma}$, dove $\mu=\tfrac{1}{d_h}\sum_{i=1}^{d_h}x_i$ e $\sigma=\sqrt{\tfrac{1}{d_h}\sum_{i=1}^{d_h}(x_i-\mu)^2}$, dove $d_h$ è la dimensione del layer.
Se una rete ha più canali alloca questo viene fatto per ogni canale delle features.
Durante la back propagation il gradiente ci dice in quale direzione aggiornare i pesi di un layer con l'assunzione che l'input (cioè i pesi del layer precedente) non cambi; però questo non è quello che succede perché si cambiano prima i pesi del layer $i$ e poi del layer $i-1$. Usare la batch normalizzation permette all'aggiornamento dei pesi del layer $i$ di dipendere meno da quelli (che saranno modificati successivamente) del layer $i-1$.
##### Parametri
Durante l'inerenza i sample in input devono essere normalizzati secondo le statiche che la rete ha memorizzato durante l'addestramento.
Questo porta ad avere più parametri nella rete: se abbiamo $x$ canali allora averemo altri $2x$ (media e varianza) parametri in più.