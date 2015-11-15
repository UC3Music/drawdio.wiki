Como veis en las fotos de formas de onda, hemos conseguido duplicar el voltaje de salida. El 555 a solas produciría voltajes de entre 0 y 1.5V, entonces tendríamos un voltaje efectivo de 1,5Vp-p para mover el altavoz.
Con mi etapa de salida en modo puente se consiguen 3Vp-p a partir de una pila de 1.5V, lo cual lo hace sonar más alto. Y este circuito tiene esta pinta. A la izquierda,cuando el 555 nos da una salida baja (0V), y a la derecha cuando la salida es alta (1.5V). Nota: se ha retirado el condensador para poder mostrar de forma más fácil los voltajes con los colores.  

*Imagen*
   
En estas simulaciones, los cables de color verde son los que tienen un voltaje alto, al menos 1V. Y en gris los cables con voltaje 0V.
La configuración que he elegido se parece mucho a los Puente en H que se emplean para controlar el movimiento adelante/atrás de los motores de corriente continua. Este circuito tiene dos estados. Uno cuando la salida del 555 es alta y otra para cuando es baja. En el primer caso, el altavoz verá voltaje en su patilla inferior, y cero en la superior, produciendo la potencia correspondiente a este voltaje (P=V^2/R -> 1.5^2/8=0.3W). En el segundo caso, el altavoz verá voltaje en su patilla superior y cero en la inferior, produciendo otra vez la misma potencia (0.3W)
Esta es la etapa de salida de un Drawdio convencional, y produce esta forma de onda. La parte negativa que se ve en la forma de onda la produce el condensador descargándose.   

*Imagen*

El diseño tradicional sólo aporta potencia en la mitad del ciclo. Aunque con el condensador, que nos guarda el voltaje, también podemos exprimir un poquito por la parte de abajo. Sin el condensador, la salida sería así:  *Imagen*  Es decir, la misma que la de entrada pero invertida, debido a la configuración del transistor. Entonces sólo produciría potencia la mitad del tiempo.
La salida en puente empuja el altavoz y también tira de él, lo que hace un movimiento más amplio y al final consigue sonar más alto, con un voltaje de alimentación limitado.
