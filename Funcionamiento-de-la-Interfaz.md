En el codigo se realizan los siguientes procesos:

* **Se definen los botones y elementos de la interfaz:** Usando la libreria mttkinker estos seran definidos para darle accesibilidad al usuario.

* **Se obtienen los elementos del buffer:** Estos se obtienen por medio de una funcion de pyserial y luego son cargados a un arreglo de enteros de numpy.

* **Se descompone el protocolo:** Usando un arreglo de mascaras se obtiene la parte superior e inferior de cada canal analogico y cada canal digital.

* **Se llevan una cantidad de muestras a la funcion de graficar:** Dependiendo de la cantidad de muestras que se deban mostrar al usuario, se llevaran los datos a la funcion de graficar

* **Se grafican los datos**: Usando las preferencias del usuario respecto al eje del tiempo y el eje de magnitud se graficaran los datos sobre la interfaz usando las funciones de la libreria matplotlib.


Cabe acotar la importancia de usar arreglos en vez de bucles for o while, estos permiten paralelizacion de las operaciones permnitiendo asi un funcionamiento en tiempo real del osciloscopio. 