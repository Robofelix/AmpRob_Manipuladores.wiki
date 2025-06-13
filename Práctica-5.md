# 1. Objetivos
Esta práctica tiene como objetivo implementar un control de fuerzas con un bucle interno de posición para el manipulador RR con el que se ha trabajado en prácticas anteriores.

# 2. Fundamento teórico
En este apartado se describen los métodos y expresiones utilizados para la realización de la práctica.
## 2.1 Control en el espacio articular
Para comenzar, al igual que en prácticas anteriores, la dinámica del manipulador se ha linealizado según la [expresión 1](#expresión-1).
<h5>Expresión 1:

$$
\tau = \mathbf{M}(\mathbf{q}) \ \ddot{\mathbf{q}}_d + \mathbf{C}(\mathbf{q}, \dot{\mathbf{q}}) \ \dot{\mathbf{q}} + \mathbf{F}_b \ \dot{\mathbf{q}} + \mathbf{g}(\mathbf{q}) + \mathbf{J}^\top(\mathbf{q}) \ \mathbf{f}_e
$$

Para realizar un control de fuerzas con un bucle interno de posición, primero se debe asumir que el espacio operacional está definido solo por variables de posición, por lo que la pose del efector final se especifica mediante el vector xe. Se considera un entorno elástico modelado como la [expresión 2](#expresión-2).
<h5>Expresión 2:

$$
\mathbf{f}_e = \mathbf{K}(\mathbf{x}_e - \mathbf{x}_r)
$$

donde xr es el punto de equilibrio y K es una variable que indica la rigidez del entorno.

En relación a la dinámica inversa del manipulador con una realimentación de las fuerzas, se obtiene la ley de control de la [expresión 3](#expresión-3).
<h5>Expresión 3:

$$
\ddot{\mathbf{q}} = \mathbf{J}^{-1}(\mathbf{q}) \ \mathbf{M}^{-1} \left(-\mathbf{K}_D \ \dot{\mathbf{x}}_e + \mathbf{K}_P (\mathbf{x}_F-\mathbf{x}_e)-\mathbf{M}_d \ \dot{\mathbf{J}}(\mathbf{q}, \dot{\mathbf{q}}) \ \dot{\mathbf{q}} 
\right)
$$

donde xF es una referencia que compensa el error de fuerza. Esto lleva a la dinámica del sistema mostrada en la [expresión 4](#expresión-4).
<h5>Expresión 4:

$$
\mathbf{M}_d \ \ddot{\mathbf{x}}_e + \mathbf{K}_D \ \dot{\mathbf{x}}_e + \mathbf{K}_P \ \mathbf{x}_e = \mathbf{K}_P \ \mathbf{x}_F
$$

Esa ley de control realiza un control de posición llevando 𝑥𝑒 hacia 𝑥𝐹, con una dinámica especificada por la elección de las matrices 𝑀𝑑, 𝐾𝐷 y 𝐾𝑃. Si se define 𝑓𝑑 como la referencia de fuerza constante deseada, la relación entre 𝑥𝐹 y el error de fuerza puede expresarse como en la [expresión 5](#expresión-5).
<h5>Expresión 5:

$$
\mathbf{x}_F = \mathbf{C}_F (\mathbf{f}_d - \mathbf{f}_e)
$$

donde 𝐶𝐹 es una matriz diagonal que representa la compliance (cumplimiento o flexibilidad), cuyos elementos determinan las acciones de control que se realizarán en las direcciones del espacio operacional de interés.

Sustituyendo en la ecuación de dinámica, se obtiene la [expresión 6](#expresión-6).
<h5>Expresión 6:

$$
\mathbf{M}_d \ \ddot{\mathbf{x}}_e + \mathbf{K}_D \ \dot{\mathbf{x}}_e + \mathbf{K}_P (\mathbf{I}_3 + \mathbf{C}_F \mathbf{K}) \ \mathbf{x}_e = \mathbf{K}_P \ \mathbf{C}_F (\mathbf{K} \ \mathbf{x}_r + \mathbf{f}_d)
$$

Con todo esto el control de fuerzas con bucle interno de posición queda como en la [figura 1](#figura-1):
<h5>Figura 1:
<br><br>
<img src="https://github.com/user-attachments/assets/41dc4761-8d28-4b9d-8908-22baedf82ad1" width="1000"/>


Al usar un control proporcional, puede que no se llegue a fd=fe en régimen permanente, es decir, el error en régimen estacionario no es nulo. Esto se debe a que xr introduce perturbaciones que mediante un control PI, como el de la [expresión 7](#expresión-7), se puede corregir.
<h5>Expresión 7:

$$
\mathbf{C}_F = \mathbf{K}_F + \mathbf{K}_I \int (\cdot) \ d\varsigma
$$




# 3. Resultados
Con el objetivo de comprobar la teoría del apartado anterior con la práctica, en este apartado se va a simular el control de fuerzas con bucle interno de posición con un control P y uno PI en la plataforma MATLAB Simulink.

## 3.1. Control P
El diagrama de bloques con el control P integrado es el de la [figura 2](#figura-2).
<h5>Figura 2:
<br><br>
<img src="https://github.com/user-attachments/assets/03d915f2-8b2c-4386-9023-0be812ff1213" width="1000"/>
<br><br>

Simulando para un tiempo de 5s, en la [figura 3](#figura-3), que muestra la evolución de la fuerza en el tiempo, se puede ver que la fuerza en x se estabiliza en -13,73N. Esto ocurre debido al bucle interno de posición que trata de alcanzar la consigna de posición introducida ([1.2 0.7]) y afecta a la fuerza. Como se trata de un simple control P, el error en régimen permanente es grande.
<h5>Figura 3:
<br><br>
<img src="https://github.com/user-attachments/assets/163da330-c68c-4b94-809b-9b999d7216f9" width="600"/>
<br><br>

En las figuras [4](#figura-4) y [5](#figura-5) se muestran la evolución de la posición y el error de posición en el tiempo. La curva amarilla representa la dirección x y la azul, la dirección y. Cabe destacar que mientras la posición en la dirección x tiende al valor de consigna (1.2), en la dirección y, no es así sino que en lugar de permanecer en un valor constante de 0.7, tiende a 0. Esto ocurre porque, aunque en el lazo externo de control de fuerzas no se ejerce ninguna fuerza en la dirección y, en el lazo interno de posición si que hay aceleración y velocidad en este eje. Por lo tanto, si aparece una aceleración en y que no se controla en el bucle externo de fuerzas, puede que no sea posible alcanzar la posición en y deseada.
<h5>Figura 4:
<br><br>
<img src="https://github.com/user-attachments/assets/8627bc5a-3b1a-45f0-9c20-7ef5d9294f11" width="600"/>
<br>

<h5>Figura 5:
<br><br>
<img src="https://github.com/user-attachments/assets/c27541bf-4fd1-43a1-a95b-f9ae89213b28" width="600"/>
<br>

<h5>Figura 6:
<br><br>
<img src="https://github.com/user-attachments/assets/a565c72a-6d29-439d-b3a3-ccce15f2df36" width="600"/>
<br><br>

En la figura 6, se ha modificado el diagrama de bloques para obtener la consigna en y deseada. Para ello, la matriz CF y la K deben ser simétricas puesto que si no fuese así, la actuación en una dirección sería distinta que en la otra.

## 3.2. Control PI
Para intentar mejorar la respuesta en régimen permanente se implementará un control con parte integral. Su esquema de bloques es el mostrado en la [figura 7](#figura-7).
<h5>Figura 7:
<br><br>
<img src="https://github.com/user-attachments/assets/7c154621-27c9-4acd-947d-3ebf2917de9e" width="1000"/>
<br><br>

Simulando para un tiempo de 5 segundos se obtiene una evolución de la fuerza como la de la [figura 8](#figura-8). En comparación con la simulación del control proporcional de la fuerza ([figura 3](#figura-3)) se observa que, gracias al control PI se obtiene un error nulo en régimen permanente (en 5 segundos la fuerza vale 9.695 y tiende a la consigna de 10N en el infinito).

<h5>Figura 8:
<br><br>
<img src="https://github.com/user-attachments/assets/12c5e1f1-2bda-4044-8068-959e1634e6be" width="600"/>
<br><br>

En las figuras [9](#figura-9) y [10](#figura-10) se muestran la evolución de la posición y el error de posición en el tiempo que presentan un comportamiento parecido al del control P. En la dirección y, lo posición sigue sin permanecer en 0.7 mientras que en x tiende a 1.2.

<h5>Figura 9:
<br><br>
<img src="https://github.com/user-attachments/assets/392f038f-1971-431f-978d-dfac6c871c4b" width="600"/>
<br><br>

<h5>Figura 10:
<br><br>
<img src="https://github.com/user-attachments/assets/66e033c2-f701-4e73-842c-bf851bb71e06" width="600"/>
<br><br>

En la [figura 11](#figura-11), haciendo simétricas las matrices de control y la de compliance, se obtiene el resultado en posición deseado, siendo el error estacionario nulo en este caso gracias al control PI.
<h5>Figura 11:
<br><br>
<img src="https://github.com/user-attachments/assets/3cd55dd3-4bb7-49d7-9956-7f0519a75e65" width="600"/>
<br><br>

# Conclusión
En esta práctica se ha implementado un controlador de fuerzas con bucle interno de posición para un manipulador RR, permitiendo estudiar el comportamiento del sistema bajo diferentes configuraciones de control. A partir de la teoría de control en el espacio operacional y el modelado del entorno como un sistema elástico, se ha desarrollado una ley de control basada en la dinámica inversa que permite regular la interacción del efector final con su entorno.

La simulación con control proporcional (P) mostró que, aunque es posible estabilizar la fuerza en una dirección para obtener la consigna de posición deseada, existe un error estacionario notable. Esto revela la limitación del control P para eliminar errores permanentes en presencia de perturbaciones.

La incorporación de una acción integral (control PI) en el lazo externo de fuerzas permitió eliminar dicho error en régimen permanente, logrando que la fuerza alcanzara su referencia deseada y reduciendo el impacto de 𝑥𝑟. Además, se observó que para obtener la respuesta deseada para la posición, se debe hacer un control de todas las direcciones aunque no actúen fuerzas en ellas.

En conjunto, esta práctica ha permitido comprender cómo la estructura del control de fuerzas con bucle interno de posición, junto con el diseño adecuado de los controladores externos e internos, impacta directamente en el comportamiento del manipulador tanto en posición como en fuerza.