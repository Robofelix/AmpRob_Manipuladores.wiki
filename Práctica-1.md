# 1. Objetivos
Esta práctica tiene como objetivo implementar una función en Matlab que realize una interpolación cartesiana utilizando el método de interpolación de cuaterniones de Taylor, que calcula un cuaternión intermedio entre un cuaternión inicial q1 y uno final q2, en función de un parámetro escalar λ (lambda). Además, en la segunda parte de la práctica se ampliará el código de Matlab anterior para incluir el suavizado de la trayectoria mediante el método de Taylor.
# 2. Fundamento teórico
En este apartado se describen los métodos y expresiones utilizados para la realización de la práctica.
## 2.1 Interpolación cartesiana
Para mover el efector final (EE) en una trayectoria recta desde p₀ hasta p₁, Taylor propuso una ley temporal dada por la [ecuación 1](ecuación-1).
<h5>Ecuación 1:

![lambda](https://latex.codecogs.com/png.image?\dpi{150}\lambda(t)%20=%20\frac{t%20-%20t_i}{t_f%20-%20t_i},\quad%20\lambda%20\in%20[0,1])

donde t es el tiempo actual y tf y ti son, respectivamente, los tiempos final e inicial de la trayectoria.
Por lo tanto, la traslación interpolada linealmente se definió como en la [ecuación 2](ecuación-2).
<h5>Ecuación 2:

![pt](https://latex.codecogs.com/png.image?\dpi{150}p(t)%20=%20p_0%20+%20\lambda(t)(p_1%20-%20p_0))

De acuerdo con esta ley temporal, cuando λ = 0, el EE está en p₀, y cuando λ = 1, el EE está en p₁.

## 2.2 Suavizado de trayectorias

# 3. Resultados
aa
# 4. Conclusión
aa
