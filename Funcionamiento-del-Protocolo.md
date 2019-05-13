El protocolo funciona de la siguiente manera:

###  |0 0 ch1_upper| |1 0 ch1_lower| |1 d1 ch2_upper| |1 d2 ch2_lower|

** ch1_upper=ch1[11:6]   ch1_lower=ch1[5:0] ch2_upper=ch2[11:6] ch2_lower=ch2[5:0]**


Se mandan 4 mensajes de un byte cada uno.Se descompone la entrada de cada canal del ADC, la cual co0nsta de 12 bits, en dos. Primero se manda la parte superior y luego la inferior. El header del primer mensaje consiste en dos bits seteados en 0 al comienzo del mensaje. El del segundo, tercero y cuarto consiste de un bit en 1 al comienzo, de esta forma podremos saber cuando comienza la secuencia de mensajes. Los canales digitales se encuentran en el header de los ultimos dos mensajes.