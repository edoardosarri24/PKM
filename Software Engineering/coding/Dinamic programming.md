La programmazione dinamica (DP) è una tecnica ricorsiva per costruire algoritmi efficienti basandosi sul divide et impera: si scompone un problema grande in un problema più semplice, riutilizzando i risultati dei problemi più semplici ogni volta che si presentano.
# Assunzioni
La DP si basa su due assunzioni principali:
- Ottimalità dei sotto problemi
	L'ottimo globale viene calcolando basandosi sul fatto che i sotto problemi siano ottimi locali.
- Overlapping dei problemi
	La soluzione del problema principale o si quelli semplificati deve essere esattamente la stessa.
# Tipologie
Ci sono due tipologie:
- Top-down
	- Si scrive una funzione ricorsiva.
    - Si salvano i risultati intermedi in una tabella (tipicamente un dizionario o un array).
    - Se si incontra di nuovo lo stesso sotto problema, si usa il risultato già calcolato.
- Bottom-up
    - Si risolvono prima i sotto problemi più piccoli.
    - Si costruisce una tabella (array/matrice) con i risultati, usandola per arrivare alla soluzione del problema originale.
# Esempi
##### Fibonacci
- Ricorsivamente
```
def fib(n):
	if n <= 1:
		return n
	return fib(n-1) + fib(n-2)
```
- Top-down
```
memo = {}
def fib(n):
    if n in memo:
        return memo[n]
    if n <= 1:
        memo[n] = n
    else:
        memo[n] = fib(n-1) + fib(n-2)
    return memo[n]
```
- Bottom-up
```
def fib(n):
    if n <= 1:
        return n
    dp = [0] * (n+1)
    dp[1] = 1
    for i in range(2, n+1):
        dp[i] = dp[i-1] + dp[i-2]
    return dp[n]
```
