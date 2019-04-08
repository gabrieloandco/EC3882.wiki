Los componentes usados fueron:

* Resistencias: 4 x 22kΩ, 4 x15kΩ, 4 x 200Ω, 1 x 330Ω.
* Capacitores: 3 x 10uF, 1 x 0.1uF.
* 6 x Diodos.
* 1 x Diodo LED.
* Regulador de Voltaje LM2940MT.
* Amplificadores Operacionales: 4 x LM234N.
* Cable de comunicación Serial.
* Protoboard.
* DEMOQE128 MC9S08QE128 de 8 bits.
* Adaptadores de los periféricos del DEMOQE necesarios a USB.




El circuito consiste de tres etapas:

1. Amplificador de Linea:  Para llevar el nivel de voltaje la señal a un punto en el que se pueda filtrar.

1. Filtro Antialising: Para evitar el efecto del aliasing en la conversión analógica digital.

1. Adecuación Rango A/D: Para llevar el nivel de voltaje de la señal a los rangos requeridos para su conversión por el DEMOQE.