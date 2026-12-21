Si tratta di una tecnica usata nel mondo del [multi-task learning](multi-task%20learning.md) che ha l'obiettivo di ridurre l'interferenza tra compiti diversi e semplificare l'addetramento in landscape che sono molto complessi.
- [Paper](https://proceedings.neurips.cc/paper_files/paper/2020/hash/3fe78a8acf5fda99de95303940a2420c-Abstract.html)
- [GitHub](https://github.com/tianheyu927/PCGrad)
# Problema
L'obiettivo è quello di eliminare il problema della direzione nella [tragic triad](multi-task%20learning.md#Tragic%20triad).
# Idea
Semplifichiamo a un problema a due task. L'idea è quella di proiettare un gradiente lungo il piano normale dell'altro, se la loro similarità del coseno è negativa.
##### Algoritmo
Si fanno due cicli:
- Esterno
	Si itera sui gradienti delle loss di ogni task.
- Interno
	Si itera sui gradienti originali (i.e., non proiettati) di ogni task in un ordine random.
	Per ogni coppia si calcola la similarità del coseno: se è positiva si continua; se è negativa si proietta il gradiente del task sotto esame nell'iperpiano normale a task del ciclo più interno.
# Conseguenze
- Randomicità
	All'interno del ciclo interno confrontare il task del ciclo esterno con tutti gli altri in ordine random è fondamentale perché durante un'interazione del ciclo esterno il gradiente del task può essere proiettato più volte lungo direzioni diverse.
- Model agnostic
	È una tecnica model agnostic che può essere usata anche con altre tecniche di ottimizzazione per il MTL. Si cambia leggermente solo il comportamento dell'ottimizzatore.
- Magnitudine
	Proiettando il gradiente in un'altra direzione la magnitudine (i.e., una qualche [norma](Distanza.md#Norma)) del gradiente diminuisce.