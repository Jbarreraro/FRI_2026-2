# Celda robotizada para el paletizado de bultos de azúcar

*Universidad Nacional de Colombia*<br>
*Fundamentos de Robótica Industrial* – 2026-2S

Autores

- *Juan Andres Barrera Rodriguez*
- *Juan Angelo Chaves Umbarila*
- *Gloria Elizabeth Hernandez Ortega*

## Problema

La celda debe organizar 30 bultos de azúcar de 600 × 400 × 200 mm sobre una estiba de 1200 × 1000 mm, en seis capas de cinco unidades. El reto consiste en alternar la distribución entre capas, evitar interferencias durante la descarga y coordinar la llegada de cada bulto de azúcar con el movimiento del robot.

## Solución propuesta

La [celda simulada en *RobotStudio*][station] utiliza un *ABB IRB 460* con una pinza de dos mordazas y dos transportadores de rodillos. Los *Smart Components* gestionan la alimentación, el agarre y la salida de la carga. El programa en *RAPID* calcula las 30 posiciones de paletizado a partir de un único punto enseñado sobre la estiba.

<p align="center">
  <img src="Imagenes/Celda_Isometrico.png" alt="Vista isométrica del robot entre las dos bandas con una sola capa sobre la estiba" width="900"><br>
  <em>Figura 1. Vista isométrica de la celda con la primera capa de cinco bultos de azúcar.</em>
</p>

### Selección del robot

### Alistamiento de la celda

1. Abrir la [estación de *RobotStudio*][station] y conectar el controlador virtual *IRB460_110_240*.
2. Verificar la herramienta *Gripper* y los sistemas de referencia *Conveyor_Bultos* y *Conveyor_Pallets* definidos en [*CalibData.mod*][calib]. En ambos sistemas, el eje Z positivo apunta hacia abajo.
3. Verificar en [*Module1.mod*][rapid] que *TotalLayers* esté configurado en 6 para el ciclo completo. Comprobar que las zonas de recogida y paletizado estén libres. Al reiniciar la celda, un pulso de *MainReset* habilita el avance de ambas bandas.
4. Iniciar la simulación con *Play* y dar un pulso de *MainStart* para generar la primera estiba y el primer bulto de azúcar.

### Layout de la celda

La base del robot está a 800 mm del suelo, entre dos bandas perpendiculares. En el sistema de referencia global, la banda de bultos de azúcar (*Pack*) avanza en +X hasta el punto de recogida. La banda de estibas (*Pallet_conveyor*) avanza en +Y hasta el punto de paletizado y luego hacia la salida. El cerramiento delimita el área de trabajo y deja libres los pasos de entrada y salida.

<p align="center">
  <img src="Imagenes/Planta_Superior.png" alt="Vista superior del robot, el cerramiento y las dos bandas perpendiculares" width="600"><br>
  <em>Figura 2. Distribución en planta de la celda. La banda de bultos de azúcar aparece en vertical y la de estibas en horizontal.</em>
</p>

### Diseño de la herramienta

La pinza se diseñó en *SolidWorks 2026*. Una placa de acople fija la herramienta a la brida del robot. Cada mordaza tiene seis dedos que giran en conjunto para sujetar el bulto de azúcar por los costados. Se seleccionó acero inoxidable por su resistencia a la corrosión y facilidad de limpieza.

| Elemento | Dimensiones |
| --- | --- |
| Placa de acople | 560 × 450 mm, esquinas de radio 10 mm y espesor de 3 mm |
| Altura total del acople | 13 mm |
| Perfil de cada dedo | 265 × 180 mm, con 15 mm de espesor |
| Distribución de los dedos | Paso de 102 mm, 510 mm entre los centros extremos y desfase de 20 mm entre hileras |
| Conjunto en la postura exportada | ≈ 790 × 560 × 355 mm (ancho × largo × alto) |

El [ensamble](Gripper.SLDASM) incluye el [acople](Acople.SLDPRT) y los [dedos](Dedos.SLDPRT). En *RobotStudio* se utilizaron las geometrías [*Gripper.SAT*](Gripper.SAT) y [*Acople.SAT*](Acople.SAT) para definir un eslabón fijo y dos articulaciones de revolución con recorrido de 0° a 45°.

<table>
  <tr>
    <td align="center" width="50%"><img src="Imagenes/Gripper_Isometrico.png" alt="Vista isométrica de la pinza con las mordazas abiertas" width="100%"></td>
    <td align="center" width="50%"><img src="Imagenes/Gripper_Cerrado.png" alt="Vista de las dos hileras de dedos cerradas hacia el centro" width="100%"></td>
  </tr>
  <tr>
    <td align="center" valign="top"><em>Figura 3. Pinza abierta a 0° para rodear el bulto de azúcar.</em></td>
    <td align="center" valign="top"><em>Figura 4. Pinza cerrada a 45° para sujetar la carga por ambos lados.</em></td>
  </tr>
</table>

### *Smart Components*

### Alimentación y salida de material (*Conveyors*)

La banda de bultos de azúcar avanza a 300 mm/s y la de estibas a 200 mm/s. La lógica de control mantiene cada banda detenida hasta que el robot autoriza su avance. Así, la estiba permanece en posición mientras la otra banda entrega los bultos de azúcar uno a uno.

##### Banda de bultos de azúcar

1. Al iniciar el ciclo, la fuente genera el primer bulto de azúcar. Cuando pasa por el sensor intermedio (*NewPack*), la fuente crea el siguiente en la entrada de la banda.
2. El sensor de recogida (*PackIn*) detiene la banda al detectar el bulto de azúcar en el punto de toma y avisa al robot de que puede recogerlo.
3. Cuando el robot eleva la carga hasta la altura de transporte, la banda vuelve a avanzar. El siguiente bulto de azúcar se acerca al punto de toma mientras el robot deposita el anterior.

##### Banda de estibas

1. Al arrancar, la fuente coloca una estiba vacía en la banda. El sensor de posición (*Pallet_in*) detiene la banda cuando la estiba llega a la zona de paletizado.
2. La estiba permanece en posición durante la formación de las seis capas. Tras colocar el último bulto de azúcar, el robot vuelve a su posición de inicio y autoriza la salida de la estiba completa.
3. En la salida, un sensor de volumen identifica los bultos de azúcar y otro sensor (*Pallet_Out*) detecta la estiba. Cada sensor activa su propio componente de eliminación (*Sink*) para retirar de la simulación los objetos detectados. Al retirar la estiba, la fuente genera la siguiente y el ciclo se repite.

<table>
  <tr>
    <td align="center" width="50%"><img src="Imagenes/BandaBultos.png" alt="Tres bultos de azúcar sobre la banda de alimentación y la pinza abierta sobre el primero" width="100%"></td>
    <td align="center" width="50%"><img src="Imagenes/BandaPallets.png" alt="Estiba parcialmente cargada frente al robot sobre el transportador de rodillos" width="100%"></td>
  </tr>
  <tr>
    <td align="center" valign="top"><em>Figura 5. Banda de bultos de azúcar con la primera unidad en el punto de recogida.</em></td>
    <td align="center" valign="top"><em>Figura 6. Banda de estibas detenida mientras el robot forma la primera capa.</em></td>
  </tr>
</table>

### Agarre y liberación del bulto de azúcar (*Pick&Place*)

Durante el descenso, el sensor de la pinza (*GripperSensor*) detecta el bulto de azúcar y envía al robot la señal para detener la búsqueda. La misma detección inicia el cierre de las mordazas a 45° y acopla la carga a la pinza (*Attacher*) para que acompañe al robot durante el traslado.

En el punto de descarga, el robot ordena desacoplar el bulto de azúcar (*Detacher*) para que caiga sobre la estiba o la capa anterior. Cuando el sensor queda libre, las mordazas vuelven a la posición abierta de 0° para la siguiente recogida.

<p align="center">
  <img src="Imagenes/BultoAttach.png" alt="El robot sostiene un bulto de azúcar con las mordazas cerradas" width="425"><br>
  <em>Figura 7. Sujeción del bulto de azúcar durante el traslado hacia la estiba.</em>
</p>

### Señales de la lógica de estación

En *Station Logic*, los *Smart Components* informan al controlador cuándo hay una estiba o un bulto de azúcar en posición. El controlador utiliza estas señales para coordinar los movimientos del robot con el avance de las bandas.

| Origen | Destino | Función en el ciclo |
| --- | --- | --- |
| Estación · *MainStart* | *Conveyors* · *New_pallet* y *NewSugarPack* | Genera la primera estiba vacía y el primer bulto de azúcar. A partir de ahí, la alimentación continúa automáticamente. |
| Estación · *MainReset* | *Conveyors* · *Move_Conveyor* y *MovePackConveyor* | Permite al operario liberar ambas bandas si quedaron detenidas al reiniciar la simulación. |
| Controlador · *LocalReset* | *Conveyors* · *Move_Conveyor* y *MovePackConveyor* | Al arrancar *RAPID*, habilita ambas bandas después del movimiento inicial del robot. |
| *Conveyors* · *PalletArrive* | Controlador · *PalletIn* | Indica que la banda se detuvo con la estiba en posición. El robot puede iniciar la primera capa. La señal se desactiva al autorizar la salida. |
| *Conveyors* · *PackArrive* | Controlador · *LocalStart* | Permanece activa mientras el bulto de azúcar ocupa el punto de toma. El robot espera esta señal antes de descender. |
| *Pick&Place* · *DO_GripperSensor* | Controlador · *DI_GripperSensor* | Detiene el descenso a la altura en que la pinza detecta el bulto de azúcar para iniciar el agarre. |
| Controlador · *PackPicked* | *Conveyors* · *MovePackConveyor* | Una vez despejada la zona de recogida, permite acercar el siguiente bulto de azúcar sin esperar a que termine la descarga. |
| Controlador · *Pack_Release* | *Pick&Place* · *Pack_Realease* | Suelta el bulto de azúcar sobre la posición asignada en la capa para que el robot pueda retirar la pinza vacía. |
| Controlador · *NextPallet* | *Conveyors* · *Move_Conveyor* | Una vez completa la estiba y retirado el robot, pone en marcha la banda para despejar la zona de paletizado y recibir la siguiente estiba. |

### Descripción de la rutina

### Flujo de trabajo general

1. El robot va a la posición de inicio y espera la llegada de una estiba vacía.
2. Cuando llega un bulto de azúcar al punto de recogida, el robot desciende hasta detectarlo, lo sujeta y lo eleva.
3. La banda acerca el siguiente bulto de azúcar mientras el robot traslada y deposita el actual.
4. El robot repite la recogida y la descarga hasta colocar cinco bultos de azúcar. Para la capa siguiente, invierte la disposición de las filas.
5. Tras la sexta capa, el robot vuelve a la posición de inicio, libera la estiba y espera la siguiente.

<p align="center">
  <img src="Imagenes/Celda_6capas.png" alt="Vista isométrica de la estiba completa con seis capas antes de salir de la celda" width="890"><br>
  <em>Figura 8. Fin del ciclo de paletizado con 30 bultos de azúcar distribuidos en seis capas.</em>
</p>

### Descripción del código *RAPID* y funciones auxiliares

| Rutina | Función |
| --- | --- |
| *main()* | Organiza tres ciclos anidados para estibas, capas y bultos de azúcar. Incrementa *CurrentPack* tras cada descarga. Al llegar a cinco, lo reinicia e incrementa *CurrentLayer*. Al liberar la estiba, espera que *PalletIn* vuelva a 0 e incrementa *CompletedPallets*. |
| *Home()* | Ejecuta un movimiento articular *MoveJ* hasta *HomeOff* respecto a *wobj0*. |
| *CalculateHeights()* | Fija la altura de transporte 500 mm por encima de la referencia de la capa, con un mínimo de 1600 mm sobre el suelo. Calcula *PickupOffset* y *PalletOffset* para mantener el punto central de la herramienta (TCP) a esa altura entre bandas. |
| *Pack_Picking()* | Desde *Pack_Approach*, ejecuta *SearchL* a 100 mm/s con un recorrido máximo de 400 mm en +Z de *Conveyor_Bultos*. Al detectar el bulto de azúcar, registra *pDeteccion*, eleva la carga y pulsa *PackPicked*. |
| *Palletizing()* | Llama a *GetPackPosition()* para obtener el destino del siguiente bulto de azúcar en la capa actual. Con *MoveL* lleva el TCP a 300 mm sobre el destino y luego a 150 mm (*ReleaseOffset*). Pulsa *Pack_Release* durante 0,3 s, espera 0,5 s y se retira. |
| *GetPackPosition()* | Calcula la posición y la orientación de la pinza a partir del número de capa y del lugar que ocupa el bulto de azúcar en la fila. |

##### Señales digitales del controlador

Para la ejecución de la rutina se utilizaron las señales que se muestran a continuación.

| Tipo | Señal | Uso en *RAPID* |
| --- | --- | --- |
| DI | *PalletIn* | *WaitDI* espera un 1 para iniciar la estiba y un 0 después de liberarla. |
| DI | *LocalStart* | *WaitDI* espera la llegada de un bulto de azúcar antes de cada recogida. |
| DI | *DI_GripperSensor* | Detiene la búsqueda lineal al detectar el bulto de azúcar. |
| DO | *LocalReset* | Pulso de 0,3 s al iniciar *main()* en el controlador virtual. |
| DO | *PackPicked* | Pulso tras elevar la carga hasta la altura de transporte. |
| DO | *Pack_Release* | Pulso de 0,3 s en la posición de descarga. |
| DO | *NextPallet* | Pulso de 0,3 s después de completar la última capa y volver a *HomeOff*. |

### Cálculo de los offsets a partir de una posición enseñada

Para ubicar los 30 bultos de azúcar basta con enseñar un punto sobre la estiba. A partir de ese punto, el robot calcula los desplazamientos en X e Y necesarios para centrar la pinza en cada posición. El número de capa determina la altura de descarga.

##### Punto de referencia y altura de descarga

Para definir el punto enseñado (*Pack1_Approach*), se toma como referencia el primer bulto de azúcar alineado con la esquina inferior izquierda de la estiba. Como mide 400 × 600 mm en planta, su centro queda a 200 mm en −X y 300 mm en +Y desde esa esquina. El TCP se sitúa 250 mm por encima de la superficie.

En el sistema de referencia de la estiba (*Conveyor_Pallets*), la esquina está en [−633, 0, −162] mm y el punto enseñado queda en [−833, 300, −412] mm. Para dejar espacio entre bultos de azúcar, la posición de P1 en la primera capa se ajusta 20 mm en +X y 20 mm en −Y.

Cada capa eleva la referencia 200 mm, el espesor de un bulto de azúcar. Como el eje Z positivo apunta hacia abajo, esa altura se resta de la coordenada Z. Para evitar que las mordazas rocen los bultos de azúcar ya colocados, el robot suelta la carga con el TCP 150 mm por encima de la referencia de la capa.

<table>
  <tr>
    <td align="center" width="50%"><img src="Imagenes/Orientacion_CapasImpares.png" alt="Vista superior con tres bultos de azúcar en la fila inferior y dos en la superior" width="100%"></td>
    <td align="center" width="50%"><img src="Imagenes/Orientacion_CapasPares.png" alt="Vista superior con dos bultos de azúcar en la fila inferior y tres en la superior" width="100%"></td>
  </tr>
  <tr>
    <td align="center" valign="top"><em>Figura 9. Capas impares (1, 3 y 5). La fila de tres bultos de azúcar queda junto al borde inferior.</em></td>
    <td align="center" valign="top"><em>Figura 10. Capas pares (2, 4 y 6). La fila de tres bultos de azúcar pasa al borde superior.</em></td>
  </tr>
</table>

##### Capas impares (1, 3 y 5)

- En la fila más cercana al borde inferior, los bultos de azúcar P1, P2 y P3 ocupan 400 mm cada uno en X. Con 20 mm de holgura, sus centros quedan separados 420 mm.
- En la otra fila, el robot gira la pinza 90° para colocar P4 y P5. Cada uno ocupa 600 mm en X. Con 40 mm de holgura, sus centros quedan separados 640 mm.

En Y, la distancia entre los centros de las filas es de 500 mm, la suma de sus semianchos (300 + 200 mm). La primera fila queda a 280 mm del borde inferior y la segunda a 780 mm.

| Bulto de azúcar | ΔX (mm) | ΔY (mm) | Giro adicional |
| --- | ---: | ---: | ---: |
| P1 | +20 | −20 | 0° |
| P2 | −400 | −20 | 0° |
| P3 | −820 | −20 | 0° |
| P4 | −120 | +480 | 90° |
| P5 | −760 | +480 | 90° |

##### Capas pares (2, 4 y 6)

El robot intercambia las filas para que las juntas entre los bultos de azúcar queden desplazadas respecto a la capa anterior. Cada uno conserva su posición en X y su orientación. En Y, la distancia se mide desde el borde opuesto.

Como la estiba mide 1000 mm en Y, la fila de tres bultos de azúcar pasa de 280 a 720 mm del borde inferior (1000 − 280). La fila de dos pasa de 780 a 220 mm. Al restar los 300 mm de la referencia enseñada, se obtienen los desplazamientos de +420 y −80 mm.

| Bulto de azúcar | ΔX (mm) | ΔY (mm) | Giro adicional |
| --- | ---: | ---: | ---: |
| P1 | +20 | +420 | 0° |
| P2 | −400 | +420 | 0° |
| P3 | −820 | +420 | 0° |
| P4 | −120 | −80 | 90° |
| P5 | −760 | −80 | 90° |

Por ejemplo, P4 de la segunda capa queda 120 mm en −X, 80 mm en −Y y 200 mm por encima del punto enseñado. Su referencia es [−953, 220, −612] mm. El robot gira la pinza 90° y suelta el bulto de azúcar con el TCP 150 mm más arriba, en [−953, 220, −762] mm.

### Tiempo de ciclo y comparación con el paletizado manual

El ciclo robotizado duró 415 s (6 min 55 s) desde la entrada de la estiba vacía hasta su salida con 30 bultos de azúcar distribuidos en seis capas de cinco. Como se midió el ciclo completo, los tiempos acumulados de las capas intermedias se estimaron a partir del promedio de 69,17 s por capa (415 s ÷ 6).

##### Estimación del tiempo de paletizado manual

Se tomaron como referencia los tiempos observados en el [video de paletizado manual](https://www.youtube.com/watch?v=Rc_ex-SLkuM). Para la comparación se consideraron los mismos 30 bultos de azúcar y la misma disposición por capas que en la celda robotizada.

En el video se observó que colocar un bulto de azúcar toma aproximadamente 15 s. Por tanto, cada una de las tres primeras capas requiere unos 75 s (5 × 15 s). Después de completar la tercera capa, el operario debe accionar manualmente el elevador antes de iniciar la cuarta, la quinta y la sexta. Cada ajuste añade 25 s, por lo que el tiempo estimado para cada una de las tres últimas capas es de 100 s.

| Capa | Bultos de azúcar acumulados | Ajuste del elevador (s) | Tiempo manual por capa (s) | Manual acumulado (s) | Robotizado acumulado (s) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 5 | 0 | 75 | 75 | 69,17 |
| 2 | 10 | 0 | 75 | 150 | 138,33 |
| 3 | 15 | 0 | 75 | 225 | 207,50 |
| 4 | 20 | 25 | 100 | 325 | 276,67 |
| 5 | 25 | 25 | 100 | 425 | 345,83 |
| 6 | 30 | 25 | 100 | 525 | 415,00 |

El tiempo manual estimado es de 525 s (8 min 45 s). De ese total, 450 s corresponden a la colocación de los 30 bultos de azúcar (30 × 15 s) y 75 s a los tres ajustes del elevador (3 × 25 s).

##### Comparación de tiempos

| Indicador | Paletizado manual | Paletizado robotizado | Ahorro estimado |
| --- | ---: | ---: | ---: |
| Tiempo por estiba (s) | 525,00 | 415,00 | 110,00 |
| Tiempo promedio por capa (s) | 87,50 | 69,17 | 18,33 |
| Tiempo promedio por bulto de azúcar (s) | 17,50 | 13,83 | 3,67 |

El ahorro estimado es de 110 s (1 min 50 s) por estiba, equivalente a una reducción del 20,95 % respecto al proceso manual (110 ÷ 525 × 100).

Los promedios incluyen todas las operaciones consideradas en cada proceso. El ciclo robotizado incluye la entrada y la salida de la estiba. La estimación manual cubre la colocación de los bultos de azúcar y los ajustes del elevador.

[station]: Paletizado_FRI_2026_BARCHAHER/Station/Paletizado_FRI_2026_BARCHAHER.rsstnx
[rapid]: Paletizado_FRI_2026_BARCHAHER/Controller%20Data/IRB460_110_240/RAPID/TASK1/PROGMOD/Module1.mod
[calib]: Paletizado_FRI_2026_BARCHAHER/Controller%20Data/IRB460_110_240/RAPID/TASK1/PROGMOD/CalibData.mod
