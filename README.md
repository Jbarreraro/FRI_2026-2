# Celda robotizada para el paletizado de paquetes de azúcar

*Universidad Nacional de Colombia*<br>
*Fundamentos de Robótica Industrial* – 2026-2S

Autores

- *Juan Andres Barrera Rodriguez*
- *Juan Angelo Chaves Umbarila*
- *Gloria Elizabeth Hernandez Ortega*

## Problema

Se requiere organizar paquetes de azúcar de 600 × 400 × 200 mm sobre estibas de 1200 × 1000 mm. Cada estiba debe recibir cinco paquetes por capa hasta completar seis capas. El reto consiste en alternar la distribución entre capas, evitar interferencias durante la descarga y coordinar la llegada del siguiente paquete con el movimiento del robot.

## Solución propuesta

La [celda simulada en *RobotStudio*][station] utiliza un *ABB IRB 460* con una pinza de dos mordazas y dos transportadores de rodillos. Los *Smart Components* gestionan la alimentación, el agarre y la salida de la carga. El programa en *RAPID* calcula las 30 posiciones de paletizado a partir de un único punto enseñado sobre la estiba.

### Selección del robot

### Alistamiento de la celda

1. Abrir la [estación de *RobotStudio*][station] y conectar el controlador virtual *IRB460_110_240*.
2. Verificar la herramienta *Gripper* y los sistemas de referencia *Conveyor_Bultos* y *Conveyor_Pallets* definidos en [*CalibData.mod*][calib]. En ambos sistemas, el eje Z positivo apunta hacia abajo.
3. Comprobar que *TotalLayers* tenga el valor deseado y que las zonas de recogida y paletizado estén libres. Al reiniciar la celda, un pulso de *MainReset* habilita el avance de ambas bandas.
4. Iniciar la simulación con *Play* y dar un pulso de *MainStart* para generar la primera estiba y el primer paquete.

> El controlador virtual trabaja con seis capas (*TotalLayers* = 6) y busca el paquete a 100 mm/s. La copia exportada en [*Module1.mod*][rapid] conserva una capa de prueba y una velocidad de búsqueda de 300 mm/s. Al arrancar, el controlador emite un pulso de *LocalReset*. Solo el autoguardado de la estación incluye esa conexión. La señal tampoco figura en [*EIO.cfg*][eio].

### Layout de la celda

La base del robot está a 800 mm del suelo, entre dos bandas perpendiculares. En el sistema de referencia global, la banda de paquetes (*Pack*) avanza en +X hasta el punto de recogida. La banda de estibas (*Pallet_conveyor*) avanza en +Y hasta el punto de paletizado y luego hacia la salida. El cerramiento delimita el área de trabajo y deja libres los pasos de entrada y salida.

> Insertar aquí la vista general de la celda con el sentido de avance de las bandas y ambos puntos de trabajo (*Imagenes/Celda_Isometrico.png*).

### Diseño de la herramienta

La pinza se diseñó en *SolidWorks 2026*. Una placa de acople fija la herramienta a la brida del robot. Cada mordaza tiene seis dedos que giran en conjunto para sujetar el paquete por los costados. Se seleccionó acero inoxidable por su resistencia a la corrosión y facilidad de limpieza.

| Elemento | Dimensiones |
| --- | --- |
| Placa de acople | 560 × 450 mm, esquinas de radio 10 mm y espesor de 3 mm |
| Altura total del acople | 13 mm |
| Perfil de cada dedo | 265 × 180 mm, con 15 mm de espesor |
| Distribución de los dedos | Paso de 102 mm, 510 mm entre los centros extremos y desfase de 20 mm entre hileras |
| Conjunto en la postura exportada | ≈ 790 × 560 × 355 mm (ancho × largo × alto) |

El [ensamble](Gripper.SLDASM) incluye el [acople](Acople.SLDPRT) y los [dedos](Dedos.SLDPRT). En *RobotStudio* se utilizaron las geometrías [*Gripper.SAT*](Gripper.SAT) y [*Acople.SAT*](Acople.SAT) para definir un eslabón fijo y dos articulaciones de revolución con recorrido de 0° a 45°.

> Insertar aquí las vistas de la pinza abierta y cerrada (*Imagenes/Gripper_Isometrico.png* e *Imagenes/Gripper_Cerrado.png*).

### *Smart Components*

#### Alimentación y salida de material (*Conveyors*)

Las dos bandas avanzan a 200 mm/s y se detienen de forma independiente. La lógica de control conserva el estado de cada banda hasta que el robot autoriza el avance. Así, la estiba permanece inmóvil mientras la otra banda entrega los paquetes uno a uno.

##### Banda de paquetes

1. Al iniciar el ciclo, la fuente genera el primer paquete. Cada vez que un paquete pasa por el sensor intermedio (*NewPack*), la fuente crea el siguiente en la entrada de la banda.
2. El sensor de recogida (*PackIn*) detiene la banda cuando el paquete llega al punto de toma y avisa al robot de que está disponible.
3. Cuando el robot eleva la carga hasta la altura de transporte, la banda vuelve a avanzar. El siguiente paquete se acerca al punto de toma mientras el robot deposita el anterior.

##### Banda de estibas

1. Al arrancar, la fuente coloca una estiba vacía en la banda. El sensor de posición (*Pallet_in*) detiene la banda cuando la estiba llega a la zona de paletizado.
2. La estiba permanece en posición durante la formación de las seis capas. Tras colocar el último paquete, el robot vuelve a su posición de inicio y autoriza la salida de la estiba completa.
3. En la salida, un sensor de volumen identifica los paquetes y otro sensor (*Pallet_Out*) detecta la estiba. Cada sensor activa un componente de eliminación (*Sink*) que retira de la simulación los objetos detectados. Al retirar la estiba, la fuente genera la siguiente y el ciclo se repite.

> Insertar aquí una vista de las bandas con los sensores de alimentación, recogida, posicionamiento y salida.

#### Agarre y liberación del paquete (*Pick&Place*)

Durante el descenso, el sensor de la pinza (*GripperSensor*) detecta el paquete y envía al robot la señal para detener la búsqueda. La misma detección inicia el cierre de las mordazas a 45° y acopla el paquete a la pinza (*Attacher*) para que acompañe al robot durante el traslado.

En el punto de descarga, el robot ordena desacoplar el paquete (*Detacher*). El paquete cae sobre la estiba o la capa anterior. Cuando el sensor deja de detectarlo, las mordazas vuelven a la posición abierta de 0° para la siguiente recogida.

> Insertar aquí una vista de la pinza con el sensor y el paquete durante el agarre y la liberación.

#### Señales de la lógica de estación

En *Station Logic*, los *Smart Components* informan al controlador cuándo hay una estiba o un paquete en posición. El controlador utiliza estas señales para coordinar los movimientos del robot con el avance de las bandas.

| Origen | Destino | Función en el ciclo |
| --- | --- | --- |
| Estación · *MainStart* | *Conveyors* · *New_pallet* y *NewSugarPack* | Genera la primera estiba vacía y el primer paquete. A partir de ahí, la alimentación continúa automáticamente. |
| Estación · *MainReset* | *Conveyors* · *Move_Conveyor* y *MovePackConveyor* | Permite al operario liberar ambas bandas si quedaron detenidas al reiniciar la simulación. |
| Controlador · *LocalReset* | *Conveyors* · *Move_Conveyor* y *MovePackConveyor* | Al arrancar *RAPID*, habilita ambas bandas después del movimiento inicial del robot. Este enlace figura en el autoguardado. |
| *Conveyors* · *PalletArrive* | Controlador · *PalletIn* | Indica que la banda se detuvo con la estiba en posición. El robot puede iniciar la primera capa. La señal se desactiva al autorizar la salida. |
| *Conveyors* · *PackArrive* | Controlador · *LocalStart* | Permanece activa mientras hay un paquete en el punto de toma. Si el paquete sigue en tránsito, el robot espera antes de descender. |
| *Pick&Place* · *DO_GripperSensor* | Controlador · *DI_GripperSensor* | Detiene el descenso a la altura en que la pinza detecta el paquete para iniciar el agarre. |
| Controlador · *PackPicked* | *Conveyors* · *MovePackConveyor* | Una vez despejada la zona de recogida, permite acercar el siguiente paquete sin esperar a que termine la descarga. |
| Controlador · *Pack_Release* | *Pick&Place* · *Pack_Realease* | Suelta el paquete sobre la posición asignada en la capa para que el robot pueda retirar la pinza vacía. |
| Controlador · *NextPallet* | *Conveyors* · *Move_Conveyor* | Una vez completa la estiba y retirado el robot, pone en marcha la banda para despejar la zona de paletizado y recibir la siguiente estiba. |

### Descripción de la rutina

#### Flujo de trabajo general

1. El robot va a la posición de inicio y espera la llegada de una estiba vacía.
2. Cuando hay un paquete en el punto de recogida, el robot desciende hasta detectarlo, lo sujeta y lo eleva.
3. La banda acerca el siguiente paquete mientras el robot traslada y deposita el actual.
4. Después de cada descarga, el robot vuelve por otro paquete si la estiba sigue incompleta. Cada cinco paquetes cambia de capa e invierte las filas.
5. Tras la sexta capa, el robot vuelve a la posición de inicio, libera la estiba y espera la siguiente.

> Insertar aquí la vista de la estiba completa (*Imagenes/Celda_6capas.png*).

#### Descripción del código *RAPID* y funciones auxiliares

| Rutina | Función |
| --- | --- |
| *main()* | Organiza tres ciclos anidados para estibas, capas y paquetes. Incrementa *CurrentPack* tras cada descarga. Al llegar a cinco, lo reinicia e incrementa *CurrentLayer*. Al liberar la estiba, espera que *PalletIn* vuelva a 0 e incrementa *CompletedPallets*. |
| *Home()* | Ejecuta un movimiento articular *MoveJ* hasta *HomeOff* respecto a *wobj0*. |
| *CalculateHeights()* | Fija la altura de transporte 500 mm por encima de la referencia de la capa, con un mínimo de 1600 mm sobre el suelo. Calcula *PickupOffset* y *PalletOffset* para mantener el punto central de la herramienta (TCP) a esa altura entre bandas. |
| *Pack_Picking()* | Desde *Pack_Approach*, ejecuta *SearchL* hasta 400 mm en +Z de *Conveyor_Bultos*. Al detectar el paquete, registra *pDeteccion*, eleva la carga y pulsa *PackPicked*. |
| *Palletizing()* | Llama a *GetPackPosition()* para obtener el destino del siguiente paquete en la capa actual. Con *MoveL* lleva el TCP a 300 mm sobre el destino y luego a 150 mm (*ReleaseOffset*). Pulsa *Pack_Release* durante 0,3 s, espera 0,5 s y se retira. |
| *GetPackPosition()* | Calcula la posición y la orientación de la pinza a partir del número de capa y del lugar que ocupa el paquete en la fila. |

##### Señales digitales del controlador

El controlador lee las entradas digitales (DI) y envía pulsos a través de las salidas digitales (DO).

| Tipo | Señal | Uso en *RAPID* |
| --- | --- | --- |
| DI | *PalletIn* | *WaitDI* espera un 1 para iniciar la estiba y un 0 después de liberarla. |
| DI | *LocalStart* | *WaitDI* exige presencia de paquete antes de cada recogida. |
| DI | *DI_GripperSensor* | Detiene la búsqueda lineal al detectar el paquete. |
| DO | *LocalReset* | Pulso de 0,3 s al iniciar *main()* en el controlador virtual. |
| DO | *PackPicked* | Pulso tras elevar la carga hasta la altura de transporte. |
| DO | *Pack_Release* | Pulso de 0,3 s en la posición de descarga. |
| DO | *NextPallet* | Pulso de 0,3 s después de completar la última capa y volver a *HomeOff*. |
| DO | *Next_Pack* | Declarada en [*EIO.cfg*][eio], sin conexión ni uso en la rutina. |

#### Cálculo de los offsets a partir de una posición enseñada

Para ubicar los 30 paquetes basta con enseñar un punto sobre la estiba. A partir de ese punto, el robot calcula cuánto debe desplazar la pinza en X e Y para centrarla sobre cada paquete. El número de capa determina la altura de descarga.

##### Punto de referencia y altura de descarga

Para definir el punto enseñado (*Pack1_Approach*), se toma como referencia el primer paquete alineado con la esquina inferior izquierda de la estiba. Como mide 400 × 600 mm en planta, su centro queda a 200 mm en −X y 300 mm en +Y desde esa esquina. El TCP se sitúa 250 mm por encima de la superficie.

En el sistema de referencia de la estiba (*Conveyor_Pallets*), la esquina está en [−633, 0, −162] mm y el punto enseñado queda en [−833, 300, −412] mm. Para dejar espacio entre paquetes, la posición de P1 en la primera capa se ajusta 20 mm en +X y 20 mm en −Y.

Cada capa eleva la referencia 200 mm, el espesor de un paquete. Como el eje Z positivo apunta hacia abajo, esa altura se resta de la coordenada Z. Para evitar que las mordazas rocen los paquetes ya colocados, el robot suelta la carga con el TCP 150 mm por encima de la referencia de la capa.

##### Capas impares (1, 3 y 5)

- En la fila más cercana al borde inferior, P1, P2 y P3 ocupan 400 mm cada uno en X. Con 20 mm entre paquetes, sus centros quedan separados 420 mm.
- En la otra fila, el robot gira la pinza 90° para colocar P4 y P5. Cada paquete ocupa 600 mm en X. Con 40 mm entre paquetes, sus centros quedan separados 640 mm.

En Y, la distancia entre los centros de las filas es de 500 mm, la suma de sus semianchos (300 + 200 mm). La primera fila queda a 280 mm del borde inferior y la segunda a 780 mm.

| Paquete | ΔX (mm) | ΔY (mm) | Giro adicional |
| --- | ---: | ---: | ---: |
| P1 | +20 | −20 | 0° |
| P2 | −400 | −20 | 0° |
| P3 | −820 | −20 | 0° |
| P4 | −120 | +480 | 90° |
| P5 | −760 | +480 | 90° |

##### Capas pares (2, 4 y 6)

El robot intercambia las filas para que las juntas entre paquetes queden desplazadas respecto a la capa anterior. Cada paquete conserva su posición en X y su orientación. En Y, la distancia se mide desde el borde opuesto.

Como la estiba mide 1000 mm en Y, la fila de tres paquetes pasa de 280 a 720 mm del borde inferior (1000 − 280). La fila de dos pasa de 780 a 220 mm. Al restar los 300 mm de la referencia enseñada, se obtienen los desplazamientos de +420 y −80 mm.

| Paquete | ΔX (mm) | ΔY (mm) | Giro adicional |
| --- | ---: | ---: | ---: |
| P1 | +20 | +420 | 0° |
| P2 | −400 | +420 | 0° |
| P3 | −820 | +420 | 0° |
| P4 | −120 | −80 | 90° |
| P5 | −760 | −80 | 90° |

Por ejemplo, P4 de la segunda capa queda 120 mm en −X, 80 mm en −Y y 200 mm por encima del punto enseñado. Su referencia es [−953, 220, −612] mm. El robot gira la pinza 90° y suelta el paquete con el TCP 150 mm más arriba, en [−953, 220, −762] mm.

> Insertar aquí las vistas superiores de una capa impar y una par con los paquetes P1 a P5, el punto enseñado y los ejes de *Conveyor_Pallets*.

#### Tiempo de ciclo y comparación con el paletizado manual

El ciclo completo duró 415 s (6 min 55 s) desde la entrada de la estiba vacía hasta su salida con 30 paquetes distribuidos en seis capas de cinco.

El tiempo promedio por capa es de 69,17 s (415 s ÷ 6) e incluye la entrada y la salida de la estiba. Como solo se registró el ciclo completo, los tiempos intermedios se estiman distribuyendo los 415 s por igual entre las seis capas.

| Capa | Paquetes acumulados | Cálculo del tiempo acumulado | Tiempo acumulado (s) |
| ---: | ---: | ---: | ---: |
| 1 | 5 | 415 × 1 ÷ 6 | 69,17 |
| 2 | 10 | 415 × 2 ÷ 6 | 138,33 |
| 3 | 15 | 415 × 3 ÷ 6 | 207,50 |
| 4 | 20 | 415 × 4 ÷ 6 | 276,67 |
| 5 | 25 | 415 × 5 ÷ 6 | 345,83 |
| 6 | 30 | 415 × 6 ÷ 6 | 415,00 |

##### Comparación con el proceso manual

Para comparar ambos procesos, se medirá el tiempo manual desde la entrada de la estiba vacía hasta su salida con los mismos 30 paquetes.

| Indicador | Paletizado robotizado | Paletizado manual |
| --- | ---: | ---: |
| Tiempo de ciclo por estiba (s) | 415,00 | Por medir |
| Tiempo promedio por capa (s) | 69,17 | Por calcular |

Para calcular la reducción porcentual, se restan los 415 s del ciclo robotizado al tiempo manual, se divide la diferencia entre el tiempo manual y se multiplica por 100.

[station]: Paletizado_FRI_2026_BARCHAHER/Station/Paletizado_FRI_2026_BARCHAHER.rsstnx
[rapid]: Paletizado_FRI_2026_BARCHAHER/Controller%20Data/IRB460_110_240/RAPID/TASK1/PROGMOD/Module1.mod
[calib]: Paletizado_FRI_2026_BARCHAHER/Controller%20Data/IRB460_110_240/RAPID/TASK1/PROGMOD/CalibData.mod
[eio]: Paletizado_FRI_2026_BARCHAHER/Controller%20Data/IRB460_110_240/SYSPAR/EIO.cfg
