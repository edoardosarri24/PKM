
È definita come $L_\delta(y, \hat{y}) = \begin{cases} \frac{1}{2}(y - \hat{y})^2 & \text{se } |y - \hat{y}| \leq \delta \\ \delta \cdot (|y - \hat{y}| - \frac{1}{2} \delta) & \text{altrimenti} \end{cases}$.
Combina la [MAE](mean%20absolute%20error.md) con la [MSE](sum%20of%20squere%20error.md).
# Proprietà
- È resistente agli outliers: applica la loss quadratica per gli esempi che sono pochi vicini dal valore corretto e quella lineare per quelli più lontani.
- È differenziabile in 0 e più semplice da ottimizzare.