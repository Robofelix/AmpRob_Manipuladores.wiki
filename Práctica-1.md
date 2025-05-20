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
La trayectoria se divide en 3 partes: La primera y la tercera consisten en una trayectoria linear que se calcula como en el apartado anterior ([2.1 Interpolación cartesiana](#21-Interpolación-cartesiana)) y en la segunda se implementa el suavizado en un tiempo −τ < t < τ.

### 2.2.1 Suavizado de la posición
Para el suavizado de la posición hay que tener en cuenta que la aceleración es constante en el segmento [−τ,τ] y está definida por las velocidades en el primer y tercer segmento ([expresión 12](#expresión-12)).
<h5>Expresión 12:

![p_ddot](https://latex.codecogs.com/png.image?\dpi{150}\ddot{p}%20=%20\frac{\Delta%20\dot{p}}{2\tau}%20=%20\frac{\dot{p}(\tau)%20-%20\dot{p}(-\tau)}{2\tau}%20=%20\frac{\Delta%20p_2}{2\tau%20T_2}%20-%20\frac{\Delta%20p_1}{2\tau%20T_1},%20\quad%20\ddot{p}%20\in%20\mathbb{R}^3)

Integrando la ([expresión 12](#expresión-12)) se obtiene la expresión de la velocidad, y de esta, aplicando la condición de contorno e integrando de nuevo con una segunda condición de contorno, se obtiene la ([expresión 13](#expresión-13)) que calcula la posición suavizada para cada instante de tiempo.
<h5>Expresión 13:

![p_t_formula](https://latex.codecogs.com/png.image?\dpi{150}p(t)%20=%20p_1%20-%20\frac{(\tau%20-%20t)^2}{4\tau%20T_1}%20\,%20\Delta%20p_1%20+%20\frac{(\tau%20+%20t)^2}{4\tau%20T_2}%20\,%20\Delta%20p_2)

### 2.2.2 Suavizado de la orientación
Ahora se tienen 3 poses. La orientación de cada pose está representada por un cuaternión q0, q1, q2.
Para ir de q0 a q1, se puede obtener el cuaternión de interpolación, que contiene información sobre un eje de rotación (n1) y un ángulo de rotación (θ1(λ)) que varía desde θ1(0)=0 hasta θ1(1)=θ1. Es decir, se usa λ para modificar el ángulo de rotación con el tiempo.
Por lo tanto, se puede cuantificar el cambio de rotación entre q0 y q1 mediante θ1, y el cambio de rotación entre q1 y q2 mediante θ2.
De forma similar a lo que se hizo con la posición, se puede suavizar la orientación usando un polinomio de segundo orden como en la [expresión 14](#expresión-14):
<h5>Expresión 14:

![q_t_formula](https://latex.codecogs.com/png.image?\dpi{150}q(t)%20=%20q_1%20\cdot%20q\left(-\frac{(\tau%20-%20t)^2}{4\tau%20T_1}%20\,%20\theta_1,%20n_1\right)%20\cdot%20q\left(\frac{(\tau%20+%20t)^2}{4\tau%20T_2}%20\,%20\theta_2,%20n_2\right),%20\quad%20t%20\in%20[-\tau,%20\tau])

Donde:

![qk_formula](https://latex.codecogs.com/png.image?\dpi{150}q_{k1}%20=%20q\left(-\frac{(\tau%20-%20t)^2}{4\tau%20T_1}%20\,%20\theta_1,%20n_1\right),%20\quad%20q_{k2}%20=%20q\left(\frac{(\tau%20+%20t)^2}{4\tau%20T_2}%20\,%20\theta_2,%20n_2\right))


qk1 y qk2 se obtienen mediante las [expresiones 15 y 16](#expresiones-15-y-16) respectivamente.
<h5>Expresiones 15 y 16:

![qk1_theta](https://latex.codecogs.com/png.image?\dpi{150}\theta_{k1}%20=%20-\frac{(\tau%20-%20t)^2}{4\tau%20T_1}%20\,%20\theta_{01}%20\quad%20\Rightarrow%20\quad%20q_{k1}%20=%20\left(%20\cos\left(%20\frac{\theta_{k1}}{2}%20\right),\;%20n_{01}%20\cdot%20\sin\left(%20\frac{\theta_{k1}}{2}%20\right)%20\right))

![qk2_theta](https://latex.codecogs.com/png.image?\dpi{150}\theta_{k2}%20=%20\frac{(\tau%20+%20t)^2}{4\tau%20T_2}%20\,%20\theta_{12}%20\quad%20\Rightarrow%20\quad%20q_{k2}%20=%20\left(%20\cos\left(%20\frac{\theta_{k2}}{2}%20\right),\;%20n_{12}%20\cdot%20\sin\left(%20\frac{\theta_{k2}}{2}%20\right)%20\right))

Los ángulos de rotación que se utilizan para obtener los ángulos de rotación respecto del tiempo se obtienen con los conjuntos de [expresiones 17 y 18](#expresiones-17-y-18). Estas expresiones son idénticas a las [5, 6](#expresiones-5-y-6) y [7](#expresión-7) ya que tienen el mismo fin, es decir, calcular el ángulo de rotación alrededor del eje.
<h5>Expresiones 17 y 18:

![q01_formula](https://latex.codecogs.com/png.image?\dpi{150}q_{01}%20=%20q_0^{-1}%20\cdot%20q_1%20\\%20\theta_{01}%20=%202\arccos(w_{01})%20\\%20n_{01}%20=%20\frac{v_{01}}{\sin\left(\frac{\theta_{01}}{2}\right)})

![q12_formula](https://latex.codecogs.com/png.image?\dpi{150}q_{12}%20=%20q_1^{-1}%20\cdot%20q_2%20\\%20\theta_{12}%20=%202\arccos(w_{12})%20\\%20n_{12}%20=%20\frac{v_{12}}{\sin\left(\frac{\theta_{12}}{2}\right)})



Una vez que se han proporcionado todas las fórmulas, se pasará a la implementación en Matlab y la obtención de resultados.

# 3. Resultados
## 3.1 Resultados para la interpolación cartesiana
Para implementar un algoritmo en Matlab que haga una interpolación cartesiana con cuaterniones se ha creado una función llamada qinter que recibe como parámetros de entrada las matrices que definen la posición y orientación de dos puntos A y B en el espacio y el parámetro lambda para saber el instante de tiempo en el que se encuentra el efector final entre los dos puntos. El código elaborado para esta primera parte de la práctica es el de la [figura 1](#Figura-1).
<h5>Figura 1:
<br><br>
<img src="https://github.com/user-attachments/assets/561f36ed-a072-4399-b051-8f3c95311f7c" width="400"/>

El código de la [figura 1](#Figura-1) se divide en dos partes, una para la posición y otra para la orientación. Dado que el parámetro lambda se obtiene como entrada, para el cálculo de la posición solo hace falta aplicar la [expresión 2](#Expresión-2) del apartado de [interpolación cartesiana de la posición](#211-Interpolación-de-la-posición).

Para la parte de la orientación se aplicarán las expresiones expuestas en el apartado de [interpolación cartesiana de la orientación](#212-Interpolación-de-la-orientación). Para pasar de matrices a cuaterniones, realizar multiplicaciones de estos y su inverso se han proporcionado unas funciones de Matlab llamadas tr2q(), qqmul() y qinv().

Para comprobar este código, realmente solo se puede ver si para lambda 0 y lambda 1 los cuaterniones obtenidos se corresponden a los de los puntos A y B o en este caso, se puede pasar mediante la función q2tr() a forma matricial y comparar matrices. En el caso de esta práctica, ejecutando para lambda 0 y lambda 1 se obtienen los resultados mostrados en las figuras [2](#Figura-2) y [3](#Figura-3) que se corresponden con las matrices que definen los puntos A y B.
<h5>Figura 2:
<br><br>

<img src="https://github.com/user-attachments/assets/dc7dd876-c09b-4fdc-b899-10f9a5aaa58a" width="300"/>

<img src="https://github.com/user-attachments/assets/0811ff79-e8b1-42b1-b762-879db1ea31f0" width="300"/>

<h5>Figura 3:
<br><br>

<img src="https://github.com/user-attachments/assets/b0759fda-2e5c-4278-9b1a-48ff3386811b" width="300"/>

<img src="https://github.com/user-attachments/assets/4406d3df-2524-4686-8e86-693227b496a2" width="300"/>

## 3.1 Resultados para el suavizado de la trayectoria
El código elaborado para esta segunda parte de la práctica es el de la [figura 4](#Figura-4). Consiste en una función que recibe como parámetros de entrada los 3 puntos que conforman la trayectoria, el tiempo actual t, la tau que define el intervalo de suavizado y la T que define el intervalo de tiempo que debe tardar el efector final en llegar del punto A al punto C.

La función consiste en un condicional que comprueba en cual de las 3 partes de la trayectoria se encuentra el manipulador en ese instante, es decir, si se encuentra en las partes lineales 1 y 3 o se encuentra en el rango temporal [−τ,τ] correspondiente al suavizado de la trayectoria. Para las partes lineales, el programa utiliza el código del apartado de [interpolación cartesiana](#31-Resultados-para-la-interpolación-cartesiana) y para la parte de suavizado se ha elaborado un código utilizando los fundamentos teóricos del apartado de [suavizado de trayectorias](#22-Suavizado-de-trayectorias).

Para la parte de la posición utiliza la [expresión 13](#expresión-13) del apartado [suavizado de la posición](#221-Suavizado-de-la-posición). Para la parte de la orientación sigue el procedimiento explicado en el apartado [suavizado de la orientación](#222-Suavizado-de-la-orientación). en este apartado se vuelven a utilizar las funciones predefinidas para pasar de matriz a cuaternión y para multiplicar e invertir cuaterniones.
<h5>Figura 4:
<br><br>

<img src="https://github.com/user-attachments/assets/43326db2-9560-4c1c-8874-25262db0b2aa" width="800"/>


Cuando se ejecuta la función implementada en Matlab se obtienen los siguientes resultados:

<h5>Figura 5:
<br><br>

<img src="https://github.com/user-attachments/assets/74b4edde-b2e8-4f14-8b65-f0d981388e54" width="500"/>

<h5>Figura 6:
<br><br>

<img src="https://github.com/user-attachments/assets/eeca428c-7552-484c-8a34-86abce9cf894" width="500"/>

<h5>Vídeo del funcionamiento del manipulador:
<br><br>

https://github.com/user-attachments/assets/c19f3a6e-2d56-41f4-99dc-ae14b1e9c46c



# 4. Conclusión
Los resultados obtenidos al aplicar el método de Taylor para la interpolación de cuaterniones mostraron una transición continua y suave entre las orientaciones inicial y final. Se verificó que la función qpinter cumple correctamente con las condiciones de contorno para λ = 0 y λ = 1, reproduciendo exactamente los cuaterniones de entrada.

En la segunda parte de la práctica, se observa que el programa realiza el suavizado correctamente evitando así cambios bruscos de velocidad. Cabe destacar que, al pasar por el punto intermedio del tramo suavizado, el efector final del manipulador presenta un pico en la gráfica del ángulo gamma. Este comportamiento indica una variación brusca en la orientación, que no se corresponde con un cambio real de postura, sino con la proximidad a una singularidad. Durante el suavizado, el efector se acerca considerablemente a dicha configuración singular, sin llegar a alcanzarla, lo que provoca una oscilación abrupta antes de retomar la trayectoria esperada.
