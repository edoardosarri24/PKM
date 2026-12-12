È una tecnica di [data augmentation](data%20augmentation.md) nata nei vision tasks ma che può essere usata anche nelle [time series](time%20series.md).
# Idea
L'idea è quella di rimuovere informazioni e lasciare che il modello le duduca. Nelle immagini questo vuol dire oscurare (in qualche modo) un patch di immagine; nelle serie temporali questo vuol dire che rimuovere una porzione di dati oppure tenerne solo una time slice.
# Parametri
La lunghezza della time slices o della finestra di cropping può essere fissa oppure proporzionale alla dimensione dell'input.