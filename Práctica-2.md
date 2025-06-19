# 1. Objetivos
Esta práctica tiene como objetivo implementar un nodo en ros2 que represente la dinámica del manipulador. Para ello, se utilizará la herramienta rviz para visualizar el movimiento del manipulador cuando solo le afecte su propia dinámica.
# 2. Fundamento teórico
En este apartado se describen los métodos y expresiones utilizados para la realización de la práctica.
## 2.1 Control en el espacio articular
En ausencia de fuerzas externas y fricción estática, la dinámica de un manipulador robótico está gobernada por la [expresión 1](#expresión-1).
<h5>Expresión 1:

$$
\mathbf{M}(\mathbf{q}) \ddot{\mathbf{q}} + \mathbf{C}(\mathbf{q}, \dot{\mathbf{q}}) \dot{\mathbf{q}} + \mathbf{g}(\mathbf{q}) = \mathbf{\tau}
$$

Donde:

- q ∈ R^{n×1} es el vector de posiciones articulares (joint_positions_).
- q̇ ∈ R^{n×1} es el vector de velocidades articulares (joint_velocities_).
- q̈ ∈ R^{n×1} es el vector de aceleraciones articulares (joint_accelerations_).
- M(q) ∈ R^{n×n} es la matriz de inercia.
- C(q, q̇) ∈ R^{n×n} es la matriz de fuerzas de Coriolis y centrífugas.
- F_b ∈ R^{n×n} es la matriz de fricción viscosa.
- g ∈ R^{n×1} es el vector de gravedad.
- τ ∈ R^{n×1} es el vector de torques articulares impuestos (joint_torques_).
- τ_ext ∈ R^{n×1} es el vector de torques articulares debido a fuerzas externas.

En este caso, n=2 ya que el manipulador posee 2 grados de libertad.
Por lo tanto, la aceleración articular queda como en la [expresión 2](#expresión-2).
<h5>Expresión 2:

$$
\ddot{\mathbf{q}} = \mathbf{M}^{-1}(\mathbf{q}) \left[ \boldsymbol{\tau} + \boldsymbol{\tau}_{ext} - \mathbf{C}(\mathbf{q}, \dot{\mathbf{q}}) \dot{\mathbf{q}} - \mathbf{F}_b \dot{\mathbf{q}} - \mathbf{g}(\mathbf{q}) \right]
$$

Para calcular las aceleraciones articulares, primero hace falta calcular las matrices. Estas pueden obtenerse aplicando las formulaciones de Lagrange o de Newton-Euler. En este caso, las matrices quedan como en las expresiones [3](#expresión-3), [4](#expresión-4), [5](#expresión-5) y [6](#expresión-6).
<h5>Expresión 3:

$$
\mathbf{M}(\mathbf{q}) = 
\begin{bmatrix}
m_1 l_1^2 + m_2 \left( l_1^2 + 2 l_1 l_2 \cos(q_2) + l_2^2 \right) & m_2 \left( l_1 l_2 \cos(q_2) + l_2^2 \right) \\
m_2 \left( l_1 l_2 \cos(q_2) + l_2^2 \right) & m_2 l_2^2
\end{bmatrix}
$$

<h5>Expresión 4:

$$
\mathbf{C}(\mathbf{q}, \dot{\mathbf{q}}) \ \dot{\mathbf{q}} =
\begin{bmatrix}
-m_2 l_1 l_2 \sin(q_2) (2 \dot{q}_1 \dot{q}_2 + \dot{q}_2^2) \\
m_2 l_1 l_2 \dot{q}_1^2 \sin(q_2)
\end{bmatrix}
$$





<h5>Expresión 5:

$$
\mathbf{F}_b =
\begin{bmatrix}
b_1 & 0 \\
0 & b_2
\end{bmatrix}
$$

<h5>Expresión 6:

$$
\mathbf{g}(\mathbf{q}) =
\begin{bmatrix}
(m_1 + m_2) \, l_1 \, g \cos(q_1) + m_2 \, g \, l_2 \cos(q_1 + q_2) \\
m_2 \, g \, l_2 \cos(q_1 + q_2)
\end{bmatrix}
$$

Además, es necesario calcular el Jacobiano para incluir las fuerzas externas aplicadas en el efector final (EE) en el modelo ([expresión 7](#expresión-7)).
<h5>Expresión 7:

$$
J(q) =
\begin{bmatrix}
    -l_1 \sin(q_1) - l_2 \sin(q_1 + q_2) & -l_2 \sin(q_1 + q_2) \\
    l_1 \cos(q_1) + l_2 \cos(q_1 + q_2) & l_2 \cos(q_1 + q_2)
\end{bmatrix}
$$

Con el jacobiano ya se puede calcular la 𝜏𝑒𝑥𝑡 según la [expresión 8](#expresión-8).
<h5>Expresión 8:

$$
\tau_{\text{ext}} = J(q)^\top \cdot F_{\text{ext}}
$$

Una vez que se tiene la aceleración, se quieren obtener también la velocidad y la posición. Esto se hace integrando pero dado que se está trabajando con un sistema discreto, las expresiones para calcularlas son la [expresión 9](#expresión-9) y la [expresión 10](#expresión-10).
<h5>Expresión 9:

$$
q_{k+1}' = q_k' + q_{k+1}'' \Delta t
$$

<h5>Expresión 10:

$$
q = \int \dot{q} \, dt \quad \Rightarrow \quad q_{k+1} = q_k + \dot{q}_{k+1} \cdot \Delta t
$$

Una vez que se han proporcionado todas las fórmulas, se pasará a la implementación mediante VScode y la obtención de resultados.

# 3. Resultados
Con las expresiones expuestas en el apartado anterior, ya se puede completar el código de los métodos _calculate_acceleration_ y _Integrate_vel_pos_. De esta forma el código de las funciones anteriores queda como en las figuras [1](#Figura-1) y [2](#Figura-2).
<h5>Figura 1:
<br><br>
<img src="https://github.com/user-attachments/assets/f9cef1be-28af-4c8f-9afd-e7f69968b191" width="800"/>

<h5>Figura 2:
<br><br>
<img src="https://github.com/user-attachments/assets/c8132443-66f4-458e-9f44-3408b8054fba" width="600"/>

Una vez completado el código ya se puede probar el funcionamiento del brazo manipulador con la dinámica implementada. En el vídeo [vídeo funcionamiento](#Vídeo-funcionamiento) se pueden observar los resultados.

<h5>Vídeo funcionamiento:
<br><br>

https://github.com/user-attachments/assets/d1dd30d4-8ac8-47c9-954f-56b85b157acd


Además mediante el gráfico rqt ([Figura 3](#Figura-3)) se pueden comprobar las relaciones entre nodos y topics del sistema.
<h5>Figura 3:
<br><br>
<img src="https://github.com/user-attachments/assets/5e578374-dc79-4421-bef2-c440958cc5b6" width="600"/>


Por último, se quiere comprobar el resultado gráfico de la visualización. Para ello, la herramienta _plotjuggler_ es ideal. Utilizando esta herramienta se obtienen los resultados mostrados en las figura [4](#Figura-4).
<h5>Figura 4:
<br><br>
<img src="https://github.com/user-attachments/assets/2aa74191-b873-4c74-8964-d55444d07650" width="600"/>



# 4. Conclusión

Vemos que hemos conseguido que el brazo tenga su dinámica y como se puede ver como cae por la gravedad. Para ver otro ejemplo se van a configurar los parámetros que se ven en la figura [5](#Figura-5) y se grabara un vídeo de su funcionamiento.
<h5>Figura 5:
<br><br>
<img src="https://github.com/user-attachments/assets/1c216f8d-3691-45ff-908f-95fd9cc25042" width="600"/>

<h5>Vídeo funcionamiento con nuevos parámetros:
<br><br>

https://github.com/user-attachments/assets/fb73ee24-3be0-4df2-8567-c79587f8f308


Y pueden verse los resultados en la figura [6](#Figura-6). Puede verse que al aumentar las masas y disminuir la gravedad el brazo tiene mucha inercia y no se detiene tan fácilmente.
<h5>Figura 6:
<br><br>
<img src="https://github.com/user-attachments/assets/19fc14af-0e91-4f58-94bd-888d9fb56106" width="600"/>
