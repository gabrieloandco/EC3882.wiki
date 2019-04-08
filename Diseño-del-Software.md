Se usaran los siguientes entornose de programacion:
* Codewarrior: Entorno de desarrollo integrado (IDE) que proporciona un marco visual y automatizado para el desarrollo de aplicaciones. Se utilizará para programar la tarjeta de desarrollo mencionada.
* Processor Expert: Herramienta de integración para Codewarrior para facilitar la programación de bajo nivel y mejorar la experiencia de usuario. En el proyecto nos permitirá programar en lenguajes como C y C++ sin tener que utilizar Assembler.
* Python: lenguaje de programación interpretado con el cual se procesarán y visualizarán los datos en la computadora.

De Python se usaron las siguientes librerias instaladas con el administrador de paquetes pip:
* Pyserial: Para configurar la comunicacion serial entre la computadora y el microcontrolador.
* Numpy: Para el manejo de arreglos y vectores.
* Matplotlib: Para el plot de los datos.
* mTkinker: Para el desarrollo de la interfaz.
* Threading: Para poder graficar con matplotlib y tener la interfaz de Tkinker en linea al mismo tiempo. 

El software diseñado consistirá de los siguientes procesos:

En CodeWarrior:
1. Configuración de los pines ADC y serial: Previo al uso del conversor A/D y puerto serial sus pines deben ser configurados en el DEMOQE. Aquí también se debería setear la conversión del ADC para que la salida sea de 8 bits.
1. Leer los datos del ADC: Por medio de una rutina se leerán los datos del ADC y se colocaran en los registros del microcontrolador.
1. Transmitir vía Serial: Cada dato anteriormente leído por el ADC se transmitirá por el puerto serial por medio de una rutina.

En Python:
1. Configurar la comunicación serial: Usando la librería pyserial se configurara la comunicación entre la computadora y el DEMOQE.
1. Obtención de los datos en la PC: Con una rutina se leen los datos del puerto serial y se guardarán en una variable.
1. Vectorizacion de los datos: Usando la libreria numpy se guardaran los datos en un arreglo para luego ser dibujados.
1. Plot de los datos: Se dibujarán los datos en la pantalla usando la librería matplotli.
1. Creacion de la interfaz: Con la libreria mTkinker se crea la interfaz de usuario para que este pueda elegir entre diferentes valores de amplitud y frecuencia para la visualizacion y que pueda elegir que canal visualizar.
