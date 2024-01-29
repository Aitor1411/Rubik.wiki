# El cubo de Rubik
El Cubo de Rubik es un rompecabezas tridimensional creado por Ernő Rubik en 1974. Consta de seis caras, cada una compuesta por nueve pequeños cuadrados de colores sólidos. El objetivo es mezclar los colores y luego restaurar el cubo a su estado original mediante giros de las caras. Este desafío ha capturado la imaginación de personas de todas las edades y se ha convertido en un ícono reconocido mundialmente, no solo como un juego, sino también como un símbolo de la creatividad y la resolución de problemas.

![image](https://github.com/Aitor1411/Rubik/assets/155981472/ac44d637-9c95-412b-b24a-ec2ad6fd42a0)

_`Figura 1: Ernő Rubik sujetando un cubo de Rubik`_

# Conceptos teóricos 
Vamos a incorporar los conceptos teóricos básicos sobre el cubo de Rubik para contextualizar la práctica realizada en la asignatura de Tecnologías Industriales del profesor Ivan Arakistain dentro del Master de Digital Manufacturing.

Dentro de estos conceptos hablaremos sobre la notación que utilizaremos (Singmaster) dado que la misma es la más ampliamente utilizada en entornos de cubo de Rubik.
El cubo consta de un total de 6 caras: Cara U (Up), cara F (Front), cara R (Right), cara D (Down), cara B (Back) y cara L (Left).

![Figura 1: Notación de las caras de un cubo de Rubik](https://github.com/Aitor1411/Rubik/assets/155981472/c1ee9c66-05de-4f36-a0ca-4d92d8926e34)

_`Figura 2: Notación de las caras de un cubo de Rubik`_

Para referirnos a cada una de las partes de un cubo vamos a hablar de caras, cuadrados y niveles.

![image](https://github.com/Aitor1411/Rubik/assets/155981472/c793d345-d267-4042-b410-dcb6107fdc87) 
![image](https://github.com/Aitor1411/Rubik/assets/155981472/e47b0e0c-9e36-4962-89a3-69d7bb756005)

_`Figura 3: Notación utilizada para las partes del cubo`_

El tamaño de un cubo estándar es de 57 mm de lado. Las piezas que componen el cubo serían las esquinas, que están compuestas de tres colores; las aristas, de dos colores; los centros, que tienen un único color; y el kernel o eje central. Cada pieza tiene una combinación única de colores, por lo que no hay dos piezas iguales. Los centros están fijados al eje central. Son las únicas piezas del cubo que no se pueden mover entre las diferentes caras y, por lo tanto, indican el color de cada cara. Un cubo consta de ocho esquinas, doce aristas, seis centros y el eje central. Es decir, un total de 27 piezas.

![image](https://github.com/Aitor1411/Rubik/assets/155981472/8f8e624d-8372-466d-a0fd-1d2d1144e306)

_`Figura 4: Kernel del cubo`_

![image](https://github.com/Aitor1411/Rubik/assets/155981472/ac300b7a-a00e-433f-aa89-4845054c3702)

_`Figura 5: Centro de un cubo`_

![image](https://github.com/Aitor1411/Rubik/assets/155981472/30db77db-bb35-41bb-8d29-3f3aa63acf71)

_`Figura 6: Aristas de un cubo de Rubik`_

![image](https://github.com/Aitor1411/Rubik/assets/155981472/24f4ee5e-08be-4f01-9711-e9635352a267)

_`Figura 7: Esquina de un cubo de Rubik`_

![image](https://github.com/Aitor1411/Rubik/assets/155981472/91fdbf05-a11f-477d-a803-9070950d6894)

_`Figura 8: Interior del cubo`_

Se considera que el rompecabezas está resuelto cuando en cada cara todas las piezas son del mismo color. El cubo también puede estar mezclado o resuelto con un patrón.

![image](https://github.com/Aitor1411/Rubik/assets/155981472/9ea2fe02-850c-44e3-8d79-c6a7b3432230)

_`Figura 9: Estados de un cubo`_

## Giros 
Para describir los diferentes giros del cubo se usan letras. De este modo el giro U indicaría un giro en el sentido de las agujas del reloj de la cara U (Up), el giro F un giro en el sentido de las agujas del reloj de la cara F (Front) y así sucesivamente. Si el giro va acompañado de un apóstrofo o comilla simple, significa que el giro ha de realizarse en el sentido opuesto a las agujas del reloj, de modo que el giro U’ indicaría un giro en el sentido opuesto de las agujas del reloj de la cara U (Up).
![image](https://github.com/Aitor1411/Rubik/assets/155981472/e57db513-2de0-4dff-af13-ffd01911a880)

_`Figura 10: Rotaciones de cara en un cubo de Rubik`_

También existe notación para giros que involucran al cubo completo. El giro X giraría el cubo en el sentido de las agujas del reloj sobre el eje X, y el giro X’ lo haría en el sentido opuesto de las agujas del reloj. De igual manera, el giro Y se haría sobre el eje Y y el giro Z sobre el eje Z.
![image](https://github.com/Aitor1411/Rubik/assets/155981472/7e590f23-81d3-4e80-8f5b-3ec833db4735)

_`Figura 11: Rotaciones de cubo entero`_

De igual modo, se asignan las letras M (Middle), E (Equator) y S (Standing) para referirse a giros sobre los niveles intermedios del cubo. Estos giros serían lo mismo que realizar un giro sobre dos caras opuestas, uno en sentido horario y el otro en sentido antihorario, y posteriormente realizar una rotación del cubo.

![image](https://github.com/Aitor1411/Rubik/assets/155981472/5566777c-b42f-4cbf-8a38-96b55be3f5ee)

_`Figura 12: Rotaciones de nivel intermedio`_

También se pueden realizar giros que involucren a dos niveles, que reciben la misma notación que las rotaciones de una cara, pero en minúscula. Estos giros serían lo mismo que girar una cara y posteriormente realizar una rotación del cubo.

![image](https://github.com/Aitor1411/Rubik/assets/155981472/c3c056bf-5bf0-4a12-a7d4-c9871f9ed611)

_`Figura 13: Rotaciones de 2 niveles`_

Por último, se puede indicar un giro de 180 grados. O lo que es lo mismo, dos giros de 90 grados seguidos, añadiendo el número dos después de la letra que indica el giro. Cabe destacar que un giro de 180 grados U2 sería lo mismo que realizar un giro U’2, puesto que el cubo acabaría en el mismo estado. No tiene sentido realizar giros de más de 180 grados, como por ejemplo el giro U3 de 270 grados, ya que esto sería lo mismo que realizar el giro U’, con la diferencia de tener que realizar tres giros de 90 grados frente a un único giro, por lo que solo se realizarán giros de 90 o 180 grados. Un giro de 360 grados dejaría el cubo en el mismo estado en el que se encontraba antes de realizar el giro.

![image](https://github.com/Aitor1411/Rubik/assets/155981472/ab557226-7d7e-44f5-af55-26544f205154)
_`Figura 14: Rotaciones de cara de 2 giros`_

## Notación de las piezas 
Anteriormente se nombraron las tres piezas que forman el cubo: centros, aristas y esquinas. Las únicas piezas que pertenecen solamente a una cara, y por lo tanto tiene un único color, serían los centros. Mientras tanto, las aristas pertenecen a dos caras, por lo que se componen de dos colores, y las esquinas, a tres caras y se componen de tres colores.

Para identificar cada pieza del cubo, se le asignan las letras que identifican a las caras a las que pertenece esa pieza. Por ello, los centros se nombrarían con una única letra, las aristas con dos letras y las esquinas con tres letras.

![image](https://github.com/Aitor1411/Rubik/assets/155981472/6e1ef73b-a518-40a5-8d04-48cd4a835a89)

_`Figura 15: Notación de las piezas`_

![image](https://github.com/Aitor1411/Rubik/assets/155981472/26a4797a-125a-4010-b6b7-e455d3baadf8)

_`Figura 16: Notación de las piezas 2`_

## Solución del Cubo 
Existe una gran variedad de métodos para resolver el cubo. Todos ellos presentan diferentes niveles de dificultad y cada uno tiene sus ventajas e inconvenientes. Hay métodos pensados para realizar speedcubing, métodos con un número muy bajo o alto de algoritmos, o incluso métodos para resolver el cubo a ciegas. El método más común para iniciarse en el proceso de resolver el cubo sería el método principiantes, que consta de siete pasos.

La decisión de qué método escoger para llevar a cabo el proyecto no es sencilla. Lo ideal sería recurrir a algoritmos de búsqueda como podría ser el algoritmo A estrella que nos devolvería siempre la solución óptima (aquella con menos cantidad de giros), la cual se ha demostrado que conlleva menos de 20 movimientos en cualquiera de los casos posibles.

Se conoce como número de Dios (God’s number) al número máximo de movimientos requeridos para resolver cualquiera de las 43.252.003.274.489.856.000 combinaciones del cubo de rubik [7]. Esta cifra ha ido variando a lo largo del tiempo. En 1981 se estimó que el número de movimientos necesarios eran 52, y se fue reduciendo hasta 22 en 2008. Sin embargo, el profesor matemático David Breyer Singmaster tenía la teoría de que esta cifra se podía reducir hasta 20 movimientos. Fue en 2010 cuando un grupo de investigadores utilizó una enorme cantidad de potencia de cómputo proporcionada por Google para demostrar que la teoría de Singmaster era cierta: el número de Dios es 20. Para ello se examinaron todas las posiciones posibles del cubo de rubik, las cuales pasaban de ser más de 43 trillones a solo 55.882.296, ya que la gran mayoría de posiciones eran matemáticamente equivalentes por cuestiones de simetría y cobertura de conjuntos. A partir de todas estas configuraciones, buscaron todas las soluciones posibles, descartando aquellas que excedían los 20 movimientos. En total necesitaron 35 años de CPU, siendo un año de CPU la cantidad de trabajo de cómputo realizado por una máquina de un GFLOP en un año de servicio dedicado (8.760 horas).
En el siguiente gráfico se puede ver cómo ha evolucionado este número de Dios:
![image](https://github.com/Aitor1411/Rubik/assets/155981472/432e0273-68aa-44a1-9091-575227a9218d)

_`Figura 17: Evolución del número de Dios`_

Aquel algoritmo que solucione el cubo en el menor número de giros posibles es conocido como el algoritmo de Dios. Este algoritmo siempre devolverá un número de giros menor o igual que el número de Dios.
Vamos a continuación a describir algunos algoritmos y seleccionar uno de ellos para el desarrollo de la lógico del robot.
