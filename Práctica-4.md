# 1. Objetivos
El objetivo de esta practica es partiendo de la parte de cancelación de la dinámica realizada en la practica anterior, realizar un "Cartesian Impedance Controller" para poder tener el esquema de la figura [1](#Figura-1).
<h5>Figura 1:
<br><br>
<img src="https://github.com/user-attachments/assets/3b21424d-e898-4275-8792-153c5a7404fa" width="800"/>

# 2. Fundamento teórico
Siguiendo el esquema se necesita implementar un modelo de cinemática directa para obtener la posición del efector final en función de las posiciones articulares mediante la siguiente ecuación:

\[
x =
\begin{bmatrix}
l_1 \cdot \cos(q_1) + l_2 \cdot \cos(q_1 + q_2) \\
l_1 \cdot \sin(q_1) + l_2 \cdot \sin(q_1 + q_2)
\end{bmatrix}
\]

Además el controlador tiene que calcular los jacobianos en función de los nuevos datos:

![image](https://github.com/user-attachments/assets/7738eea7-be8b-4482-a480-5c9acb256ca0)
