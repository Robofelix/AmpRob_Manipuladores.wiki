# 1. Objetivos
Esta práctica tiene como objetivo implementar una función en Matlab que realize una interpolación cartesiana utilizando el método de interpolación de cuaterniones de Taylor, que calcula un cuaternión intermedio entre un cuaternión inicial q1 y uno final q2, en función de un parámetro escalar λ (lambda). Además, en la segunda parte de la práctica se ampliará el código de Matlab anterior para incluir el suavizado de la trayectoria mediante el método de Taylor.
# 2. Fundamento teórico
En este apartado se describen los métodos y expresiones utilizados para la realización de la práctica.
## 2.1 Interpolación cartesiana
### 2.1.1 Interpolación de la posición
Para mover el efector final (EE) en una trayectoria recta desde p₀ hasta p₁, Taylor propuso una ley temporal dada por la [expresión 1](#expresión-1).
<h5>Expresión 1:

![lambda](https://latex.codecogs.com/png.image?\dpi{150}\lambda(t)%20=%20\frac{t%20-%20t_i}{t_f%20-%20t_i},\quad%20\lambda%20\in%20[0,1])

donde t es el tiempo actual y tf y ti son, respectivamente, los tiempos final e inicial de la trayectoria.
Por lo tanto, la traslación interpolada linealmente se definió como en la [expresión 2](#expresión-2).
<h5>Expresión 2:

![pt](https://latex.codecogs.com/png.image?\dpi{150}p(t)%20=%20p_0%20+%20\lambda(t)(p_1%20-%20p_0))

De acuerdo con esta ley temporal, cuando λ = 0, el EE está en p₀, y cuando λ = 1, el EE está en p₁.

### 2.1.2 Interpolación de la orientación
La orientación no tiene una representación única. Por lo tanto, cuando se interpola la orientación, la trayectoria resultante varía dependiendo de qué representación se esté utilizando.
En este caso se interpolará utilizando cuaterniones ya que otras formas de representación como matrices de rotación, ángulos de euler o vectores de rotación presentan diferentes problemas que no se tienen cuando se trabaja con cuaterniones.
Un cuaternión se representa normalmente como en la [expresión 3](#expresión-3) aunque en esta práctica conviene más la representación como una rotación de un ángulo θ alrededor de un eje n (representación eje-ángulo) [expresión 4](#expresión-4).
<h5>Expresión 3:

![q_formula](https://latex.codecogs.com/png.image?\dpi{150}q%20=%20\underbrace{w}_{\text{real%20(escalar)}}%20+%20\underbrace{x%20i%20+%20y%20j%20+%20z%20k}_{\text{imaginario%20(vector)}}%20=%20[w,%20x,%20y,%20z]%20=%20[x,%20y,%20z,%20w])

<h5>Expresión 4:

![rot_formula](https://latex.codecogs.com/png.image?\dpi{150}\text{Rot}(\mathbf{n},%20\theta)%20=%20\underbrace{\left[\cos\left(\frac{\theta}{2}\right)\right]}_{\text{parte%20escalar%20}(w)}%20+%20\underbrace{\left[\sin\left(\frac{\theta}{2}\right)\cdot\mathbf{n}\right]}_{\text{parte%20vectorial%20}(v)},\quad%20\mathbf{n}%20\in%20\mathbb{R}^3)

Donde el ángulo θ y el eje de rotación n, se relacionan con la parte real e imaginaria del cuaternión de la forma en la que aparece en las [expresiones 5 y 6](#expresiones-5-y-6).
<h5>Expresiones 5 y 6:

![axis_angle_from_quaternion](https://latex.codecogs.com/png.image?\dpi{150}\theta%20=%202\arccos(w),%20\quad%20\mathbf{n}%20=%20\frac{\mathbf{v}}{\sin\left(\frac{\theta}{2}\right)})

Antes de calcular el ángulo y el eje de rotación, hay que calcular el cuaternión que define la rotación de un punto a otro.
Dado que se va a trabajar en cuaterniones, para calcular la rotación entre un punto A y otro B, que está dada por otro cuaternión qc se debe utilizar la [expresión 7](#expresión-7).
<h5>Expresión 7:

![q_rotation](https://latex.codecogs.com/png.image?\dpi{150}q_A%20\cdot%20q_C%20=%20q_B%20\quad%20\Rightarrow%20\quad%20q_C%20=%20q_A^{-1}%20\cdot%20q_B%20=%20[w_c,%20\mathbf{v}_c])

Una vez calculados el eje y el ángulo de rotación, hay que interpolar el ángulo de rotación en el tiempo tomando λ como un tiempo normalizado de acuerdo con la [expresión 1](#expresión-1). Este ángulo de rotación en el tiempo se obtiene mediante la [expresión 8](#expresión-8).
<h5>Expresión 8:

![theta_lambda](https://latex.codecogs.com/png.image?\dpi{150}\theta_\lambda(t)%20=%20\lambda(t)\cdot\theta)

Donde:

![rotacion_inicio_fin](https://latex.codecogs.com/png.image?\dpi{150}\text{Si%20}%20t%20=%20t_i%20\Rightarrow%20\theta_\lambda%20=%200%20\quad%20\text{(la%20rotacion%20no%20ha%20comenzado)})

![rotacion_fin](https://latex.codecogs.com/png.image?\dpi{150}\text{Si%20}%20t%20=%20t_f%20\Rightarrow%20\theta_\lambda%20=%20\theta%20\quad%20\text{(la%20rotacion%20ha%20finalizado)})

Con el ángulo de rotación respecto del tiempo ya se puede obtener el cuaternión que define la rotación en cada instante del tiempo entre A y B. Para calcular la parte real se utilizará la [expresión 9](#expresión-9) y para la parte imaginaria la [expresión 10](#expresión-10).
<h5>Expresión 9:

![wrot](https://latex.codecogs.com/png.image?\dpi{150}w_{\text{rot}}(\lambda)%20=%20\cos\left(%20\frac{\theta_\lambda(\lambda)}{2}%20\right))

<h5>Expresión 10:

![vrot](https://latex.codecogs.com/png.image?\dpi{150}\mathbf{v}_{\text{rot}}(\lambda)%20=%20\mathbf{n}%20\cdot%20\sin\left(%20\frac{\theta_\lambda(\lambda)}{2}%20\right))

Finalmente, podemos aplicar este cuaternión de rotación sobre qa para obtener el cuaternión interpolado qb ([expresión 11](#expresión-11)):
<h5>Expresión 11:

![q_lambda_main](https://latex.codecogs.com/png.image?\dpi{150}q_\lambda(\lambda)%20=%20q_A%20\cdot%20q_{\text{rot}}(\lambda))
​
![q_lambda_bounds](https://latex.codecogs.com/png.image?\dpi{150}q_\lambda(0)%20=%20q_A,%20\quad%20q_\lambda(1)%20=%20q_B)


## 2.2 Suavizado de trayectorias
La principal utilidad del suavizado de trayectorias es que evita la aparición de discontinuidades en la velocidad, es decir, aceleraciones que se pueden ir al infinito. Si se tiene una trayectoria cartesiana definida por varios puntos, es posible el movimiento a lo largo de ella generando una trayectoria cartesiana lineal entre puntos, suavizada en los puntos intermedios.
La trayectoria se divide en 3 partes: La primera y la tercera consisten en una trayectoria linear que se calcula como en el apartado anterior ([2.1 Interpolación cartesiana](#2.1-Interpolación-cartesiana))


# 3. Resultados
aa
# 4. Conclusión
aa
