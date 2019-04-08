Un convertidor analógico digital (ADC) es un dispositivo que convierte una cantidad física contínua (generalmente voltaje) a un número digital que representan la amplitud de dicha cantidad. La conversión implica un cuantización de la entrada por lo que se produce un pequeño error al realizar la conversión. La salida digital que produce un módulo ADC es generalmente un número binario en complemento a 2 el cual es proporcional a la entrada.
La resolución del convertidor ADC indica la cantidad de valores discretos que puede producir para representar el rango analógico de interés. Por ejemplo, una ADC de 8bits puede representar 256 niveles de una señal analógica. 
El conversor ADC necesita una referencia que le indique cuales son los valores máximos y mínimos de voltaje para realizar la conversión. El módulo ADC posee dos señales de referencia llamadas Voltage Reference High (V REFH) y Voltage Reference Low (V REFL) y podrá convertir muestras entre V SSAD (Tierra Analógica) y V DDAD (conectada a V REFH) que va entre 1.8 y 3.6 Volts.

El módulo ADC posee:
* Algoritmo de aproximación lineal de 12 bits de resolución.
* 24 canales.
* Formato de salida digital seleccionable (12, 10 u 8 bits).
* Modo de conversión simple o continua.
* Interrupción y bandera para conversiones completadas.
* Tiempo de muestreo configurable para el dato de salida.
* Reloj para la entrada seleccionable de entre 4 fuentes.
* Modos wait y stop3 para operaciones con menos ruido.
* Trigger de conversión por hardware seleccionable.
* Comparador automático (mayor que, menor que, igual a) con interrupción para un valor programable.
