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
