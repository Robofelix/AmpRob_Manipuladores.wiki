# 1. Objetivos
El objetivo de esta practica es partiendo de la parte de cancelación de la dinámica realizada en la practica anterior, realizar un "Cartesian Impedance Controller" para poder tener el esquema de la figura [1](#Figura-1).
<h5>Figura 1:
<br><br>
<img src="https://github.com/user-attachments/assets/3b21424d-e898-4275-8792-153c5a7404fa" width="800"/>

# 2. Fundamento teórico
Siguiendo el esquema se necesita implementar un modelo de cinemática directa para obtener la posición del efector final en función de las posiciones articulares mediante la siguiente ecuación:

<h5>Expresión 1:

![image](https://github.com/user-attachments/assets/50b7b9e1-f268-4172-b977-0425b9ddb156)

Además el controlador tiene que calcular los jacobianos en función de los nuevos datos:

<h5>Expresión 2:

![image](https://github.com/user-attachments/assets/7738eea7-be8b-4482-a480-5c9acb256ca0)

Podemos calcular también las velocidades cartesianas a partir del jacobiano:

<h5>Expresión 3:

![image](https://github.com/user-attachments/assets/96a66ab0-5293-4b43-83d8-566aaeaa1a09)

Y las aceleraciones deseadas:

<h5>Expresión 4:

![image](https://github.com/user-attachments/assets/82b865c3-fc2d-47d5-b0d2-a7c44b913be4)

donde:

<h5>Expresión 5:

![image](https://github.com/user-attachments/assets/b283c937-a3c6-41c5-ab3e-deadc39d527b)

Y calculamos también las aceleraciones articulares que le tenemos que dar al brazo:

<h5>Expresión 6:

![image](https://github.com/user-attachments/assets/2766028a-79c8-477f-beef-d711815a7d38)

# 3. Resultados

Una vez tenemos las ecuaciones las aplicamos desarrollando el código con la misma metodología que en practicas anteriores obteniendo el siguiente resultado, realizando todas las funciones que realizan los cálculos:
<h5>Figura 2:
<br><br>
<img src="https://github.com/user-attachments/assets/5569cb7c-fc17-4fba-819b-2274f57ae48b" width="800"/>

<h5>Figura 3:
<br><br>
<img src="https://github.com/user-attachments/assets/c34583c0-0078-4527-ad8c-547a7ef96d32" width="800"/>

# 3.1 Aplicando fuerzas

Para observar el comportamiento y como se comporta cuando aplicamos fuerzas se ha realizado el siguiente vídeo:

<h5>Aplicando fuerzas con pose equilibrio fija:
<br><br>

https://github.com/user-attachments/assets/da629e75-dc25-4273-a8e2-0b9ce3fea4bd

Y también se pueden observar como afectan las fuerzas aplicadas a la posición en la figura [4](#Figura-4).

<h5>Figura 4:
<br><br>
<img src="https://github.com/user-attachments/assets/0d9ef116-d88b-428a-8279-a23eb24b7c04" width="800"/>

Con los parámetros del control de impedancias podemos ajustar como se va a comportar, estableciendo valores diferentes para cada eje, por ejemplo si cambiamos los valores para hacer que el eje y este más libre y permita más movimiento quedando de la siguiente forma:

<h5>Variando parametros:
<br><br>

https://github.com/user-attachments/assets/cb1854df-fd51-4286-897c-51c0aa84548c

Se puede observar como en el eje y conseguimos un movimiento mayor y mas rápido que en el eje x. En la figura [4](#Figura-4) se puede observar como cuando se aplica una fuerza en el eje x se realiza un movimiento en el eje y, esto se debe a que los grados de libertad del maipulador no estan desacoplados y se podria corregir cambiando el programa de cancelación de la dinamica incluyendo una realimentacion de las fuerzas externas como se ve en la figura [5](#Figura-5).

<h5>Figura 5:
<br><br>
<img src="https://github.com/user-attachments/assets/154711f5-247c-45a6-8205-3c3d155b8755" width="800"/>

# 3.2 Cambiando la posición de equilibrio para mover el manipulador

Otro experimento será cambiar la posición de equilibrio para observar como el manipulador se va adaptando para alcanzarla. Se puede ver en el siguiente vídeo.

<h5>Variando posición de equilibrio:
<br><br>

https://github.com/user-attachments/assets/8f1ca3d1-3d1b-4d1f-9c66-a47963119037

Y en la figura [6](#Figura-6) se puede ver como la posición del manipulador varia cuando se produce un cambio en la posición de equilibrio.

<h5>Figura 6:
<br><br>
<img src="https://github.com/user-attachments/assets/3ed98042-c638-4762-879f-6b291a3a4034" width="800"/>

# 4. Conclusion

Se ha podido comprobar como se puede realizar este control para permitir que el brazo pueda tener un comportamiento de este tipo, aunque habría que tener un control de cancelación de la dinámica si queremos desacoplar completamente ambos ejes.
