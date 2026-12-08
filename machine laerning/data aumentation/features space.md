Solitamente la [data augmentation](data%20augmentation.md) viene pensata nell'input space, cioè si generano nuovi dati sintetici. Ci sono però dei lavori che manipolano il features space, cioè manipolano i vettori di informazioni semantiche dense.
# Auto encoder
Una delle cose più fatte in questo ambito è l'uso degli auto-encoder.
La rete è divisa in due parti: la prima apprende la rappresentazione semantica delle informazioni (il features space), il decoder invece ricostruisce l'immagine a partire dalle features.
# Conseguenze
Lo svantaggio di queste tecniche è che sono molto complesse da capire per noi umani.