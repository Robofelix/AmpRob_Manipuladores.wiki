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

