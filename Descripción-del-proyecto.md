### En este proyecto se programó el funcionamiento de una calculadora capaz de realizar las operaciones de suma, resta, multiplicación, porcentaje y división. Para ello, la expresión ingresada por el cliente en la interfaz se remitió al Servidor por medio de Sockets. Cabe destacar que el envío de la expresión se dio gracias a un módulo de software llamado "mensaje" en el cual también se especificaría el ID de la interfaz del cliente específico (pues el Servidor está pensado para atender varios clientes a la vez). Teniendo esa expresión en el Servidor, este la convirtió a la notación PostFix (para esto se utilizó una memoria dinámica de tipo Stack), en la cual los números irían colocados previo a las operaciones. Dicha expresión se almacenó en una lista enlazada simple. Luego, con la expresión PostFix, se creó un árbol binario de expresión (también con ayuda de un Stack) en donde el root sería la última operación por realizar. 

 ### Para calcular el resultado se utilizó el árbol binario de expresión creado anteriormente, de forma que se evaluaría recursivamente primero el subárbol izquierdo, posteriormente el subárbol derecho y, finalmente, se realizaría la última operación representada por el root del árbol.

### Una vez calculado el resultado, se envía al Cliente por medio del canal creado con Sockets y este se muestra en la interfaz.

 ### Además, se añadió la opción de ver el historial de expresiones ingresadas, su resultado, así como la fecha y hora en que se ingresó esa expresión en la calculadora. Esto se realizó por medio de archivos .csv 
***
