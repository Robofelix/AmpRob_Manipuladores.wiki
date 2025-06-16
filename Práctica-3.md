# 1. Objetivos
Esta práctica tiene como objetivo implementar en ros2 controles dinámicos inversos para compensar la no linealidad del manipulador. Se realizará un nodo mas sencillo donde se compensará solo la gravedad y otro para compensar todos los elementos no lineales del manipulador.

# 2. Fundamento teórico
## 2.1 Compensación de la gravedad
En esta primera parte de la practica para cancelar la gravedad debemos enviar a los motores un torque que sea igual a la gravedad que añadimos en la dinámica del manipulador. Por lo que el par seria la [expresión 1](#expresión-1) teniendo el vector g realizado en la practica anterior.
<h5>Expresión 1:

$$
\mathbf{\tau} = \mathbf{g}(\mathbf{q})
$$

Con esto podemos implementar un nodo que realice este control.

## 2.2 Control dinámico inverso completo

Para esta parte el torque compensará todos los elementos no lineales de la dinámica del manipulador y por lo tanto el par que se va a aplicar es el mostrado en la [expresión 2](#expresión-2) donde todos los elementos los tenemos calculados en la practica anterior.
<h5>Expresión 2:

$$
\mathbf{\tau} = \mathbf{M}(\mathbf{q}) \ddot{\mathbf{q}_d} + \mathbf{C}(\mathbf{q}, \dot{\mathbf{q}}) \dot{\mathbf{q}} + \mathbf{F}_b \dot{\mathbf{q}} + \mathbf{g}
$$

Se realizará otro nodo que aplique este par.

# 3. Resultados
## 3.1 Compensación de la gravedad
Para compensar la gravedad tenemos que aplicar un torque que compense este valor, para ello se ha creado un nodo para la compensación de la gravedad donde el torque se calcula en la función de la figura [1](#Figura-1)
<h5>Figura 1:
<br><br>
<img src="https://github.com/user-attachments/assets/521e1961-c607-4fc5-824f-6cdc57ad4ba0" width="800"/>

Con esto podemos crear el archivo launch y actualizar el CMakeList para luego poder compilar y ejecutar el nodo correctamente. Esto se puede ver en las figura [2](#Figura-2). El CMakeList se puede ver en la figura [5](#Figura-5).
<h5>Figura 2:
<br><br>
<img src="https://github.com/user-attachments/assets/2f14c862-3b49-4b7c-a115-b32ae5d1efd9" width="800"/>

Con esto podemos ejecutarlo y ver su comportamiento también cuando aplicamos fuerza mediante el siguiente vídeo:

<h5>Compensación de gravedad:
<br><br>

https://github.com/user-attachments/assets/b4875bab-5fda-42c3-97ed-0b9889dd0165

Podemos ver que el manipulador hace movimientos que no estamos aplicando por fuerzas externas dado que solo se compensa la gravedad.

## 3.2 Control dinámico inverso completo
Para esta parte se crea también un nodo que calcula el torque según la [expresión 2](#expresión-2) y nos queda el calculo de la figura [3](#Figura-3).
<h5>Figura 3:
<br><br>
<img src="https://github.com/user-attachments/assets/d17635a7-f759-4a59-a886-ba351b147b19" width="800"/>

Y creamos el launch que puede verse en la figura [4](#Figura-4).
<h5>Figura 4:
<br><br>
<img src="https://github.com/user-attachments/assets/c6ec13e6-fed5-498e-8135-41e622e25df7" width="800"/>

Ademas el archivo CMakeList para compilar y poder utilizar los dos nodos es el de la figura [5](#Figura-5).
<h5>Figura 5:
<br><br>
<img src="https://github.com/user-attachments/assets/140055b4-8923-4985-b6f0-5abafb38682c" width="800"/>

Con esto podemos ejecutar el código y aplicar fuerzas externas que realicen una trayectoria cubica y debería seguir la curva a la perfección ya que se compensan las demás fuerzas, se puede ver en el siguiente vídeo: 

<h5>Control dinámico inverso completo:
<br><br>

https://github.com/user-attachments/assets/6754746b-62f5-4f44-9333-637820a4a97f


Obteniendo el siguiente gráfico:
<h5>Figura 6:
<br><br>
<img src="https://github.com/user-attachments/assets/bc9ee556-025e-4e8d-ada2-4c4769374f97" width="800"/>

# 4. Conclusión

Podemos ver como con la compensación de la gravedad el manipulador ya no cae pero si le aplicamos fuerzas no hace solo el movimiento de la fuerza que aplicamos ya que nuestro controlador solo cancela la gravedad no compensa otros parámetros como por ejemplo la inercia o fuerzas viscosas, en cambio el nodo donde se compensa todo lo de nuestro modelo del manipulador vemos como es mucho más eficaz ya que se puede comandar el robot con el.

Para comprobarlo vamos a realizar un cambio de los parámetros aumentándolos para ver las carencias del control solo de compensación de gravedad.

<h5>Con compensación de gravedad:
<br><br>

https://github.com/user-attachments/assets/0276e02e-daa2-4438-9c7e-a7f5ef34342c

<h5>Con la dinámica completa:
<br><br>

https://github.com/user-attachments/assets/a24cbd4f-7205-492f-b99e-39bbe491e546

Se puede ver como con compensación de la gravedad no se consigue dejar quieto mientras que con el control dinámico completo si se consigue comandar el robot perfectamente aunque por los parámetros configurados no se mueve a mucha velocidad