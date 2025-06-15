# 1. Objetivos
El objetivo de esta practica es partiendo de la parte de cancelación de la dinámica realizada en la practica anterior, realizar un "Cartesian Impedance Controller" para poder tener el esquema de la figura [1](#Figura-1).
<h5>Figura 1:
<br><br>
<img src="https://github.com/user-attachments/assets/3b21424d-e898-4275-8792-153c5a7404fa" width="800"/>

# 2. Fundamento teórico
Siguiendo el esquema se necesita implementar un modelo de cinemática directa para obtener la posición del efector final en función de las posiciones articulares mediante la siguiente ecuación:

![image](https://github.com/user-attachments/assets/50b7b9e1-f268-4172-b977-0425b9ddb156)

Además el controlador tiene que calcular los jacobianos en función de los nuevos datos:

![image](https://github.com/user-attachments/assets/7738eea7-be8b-4482-a480-5c9acb256ca0)

Podemos calcular también las velocidades cartesianas a partir del jacobiano:

![image](https://github.com/user-attachments/assets/96a66ab0-5293-4b43-83d8-566aaeaa1a09)

Y las aceleraciones deseadas:

![image](https://github.com/user-attachments/assets/82b865c3-fc2d-47d5-b0d2-a7c44b913be4)

donde:

![image](https://github.com/user-attachments/assets/b283c937-a3c6-41c5-ab3e-deadc39d527b)

Y calculamos también las aceleraciones articulares que le tenemos que dar al brazo:

![image](https://github.com/user-attachments/assets/2766028a-79c8-477f-beef-d711815a7d38)

# 3. Resultados

Una vez tenemos las ecuaciones las aplicamos desarrollando el código con la misma metodología que en practicas anteriores obteniendo el siguiente resultado, realizando todas las funciones que realizan los cálculos:

![image](https://github.com/user-attachments/assets/5569cb7c-fc17-4fba-819b-2274f57ae48b)
![image](https://github.com/user-attachments/assets/c34583c0-0078-4527-ad8c-547a7ef96d32)

