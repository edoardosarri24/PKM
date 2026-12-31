Nelle distanze per le curve che dipendono dal tempo può essere complesso trovare delle metriche quantitative, rispetto a quelle qualitative (e.g., male, normale e bene).
# Categorie
Ci sono solitamente due categorie
- Pointwise
	Confrontano punto a punto. L'obiettivo è fare in modo che le curve si seguano nel tempo.
- Global
	Sono tutti gli altri tipi di confronti. Solitamente l'obiettivo è rispettare dei vincoli fisici (e.g., AUC).
# Osservazioni
Gli esperti (sezione *Unsolicited SME comments* di [questo paper](https://link.springer.com/article/10.1007/s00366-007-0070-1)) dicono che loro valutano anche l'area sotto la curva quando valutano curve relative a fenomeni fisici differenziali.
Ad esempio se guardiamo alla velocità, l'AUC corrisponde allo spostamento e quindi ha senso (stessa cosa per l'accellerazione); se guardiamo curve che descriviono lo spostamento allora l'integrale ci dice poco.