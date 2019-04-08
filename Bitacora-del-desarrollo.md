Se comenzo usando la libreria drawnow para producir la grafica en tiempo real. Lamentablemente esta no es compatible con Tkinker y por lo tanto no funciono.

Para que la interfaz y el ploteo fuesen compatibles se tuvo que usar una combinacion de matplotlib, mTkinker y threading. En un proceso (thread) se plotea mientras que en el otro se mantiene viva la interfaz.

Tambien la rutina de extraccion de datos era una maquina de estados en el comienzo, pero esta rutina incluia un bucle for el cual ralentizaba mucho la operacion y era imposible obtener la grafica en tiempo real.

Por lo tanto la implementacion final fue realizada a partir de la vectorizacion de los datos. Se obtienen los datos del puerto serial, se insertan en diferentes arreglos de numpy dependiendo de su espacio definido en el protocolo y luego se grafican. 