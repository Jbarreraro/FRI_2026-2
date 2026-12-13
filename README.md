# Celda robotizada para el paletizado de paquetes de azúcar

**Universidad Nacional de Colombia**<br>
Fundamentos de Robótica Industrial – 2026-2S

**Autores**

- Juan Andres Barrera Rodriguez
- Juan Angelo Chaves Umbarila
- Gloria Elizabeth Hernandez Ortega

## Problema

Se requiere organizar paquetes de azúcar de **600 × 400 × 200 mm** sobre estibas de **1200 × 1000 mm**. Cada estiba debe recibir cinco paquetes por capa hasta completar seis capas. El reto consiste en alternar la distribución entre capas, evitar interferencias durante la descarga y coordinar la llegada del siguiente paquete con el movimiento del robot.

## Solución propuesta

La [celda simulada en RobotStudio][station] utiliza un ABB IRB 460 con una pinza de dos mordazas y dos transportadores de rodillos. Los Smart Components gestionan la alimentación, el agarre y la salida de la carga. El programa RAPID calcula las 30 posiciones de paletizado a partir de un único punto enseñado sobre la estiba.

### Selección del robot

### Alistamiento de la celda

1. Abrir la [estación de RobotStudio][station] y conectar el controlador virtual `IRB460_110_240`.
2. Verificar la herramienta `Gripper` y los sistemas de referencia `Conveyor_Bultos` y `Conveyor_Pallets` definidos en [CalibData.mod][calib]. En ambos, el eje Z positivo apunta hacia abajo.
3. Comprobar que `TotalLayers` tenga el valor deseado y que las zonas de recogida y paletizado estén libres. Al reiniciar la celda, un pulso de `MainReset` restablece las memorias de ambas bandas.
4. Iniciar la simulación con `Play` y dar un pulso de `MainStart` para generar la primera estiba y el primer paquete.

> El **controlador virtual** usa `TotalLayers = 6`, búsqueda a 100 mm/s y un pulso inicial de `LocalReset`. La copia exportada en [Module1.mod][rapid] conserva una capa de prueba y búsqueda a 300 mm/s. `LocalReset` aparece en el autoguardado de la estación. La estación guardada (`.rsstnx`) aún carece de ese enlace y [EIO.cfg][eio] omite la señal.

### Layout de la celda

La base del robot está a 800 mm del suelo, entre dos bandas perpendiculares. La banda `Pack` conduce los paquetes en dirección +X del mundo hasta el punto de recogida. La banda `Pallet_conveyor` desplaza las estibas en +Y hasta el punto de paletizado y luego hacia la salida. El cerramiento delimita el área de trabajo y deja libres los pasos de entrada y salida.

> *Insertar aquí la vista general de la celda con el sentido de avance de las bandas y ambos puntos de trabajo (`Imagenes/Celda_Isometrico.png`).*

### Diseño de la herramienta

La pinza se diseñó en SolidWorks 2026. Una placa de acople fija la herramienta a la brida del robot. Cada mordaza tiene seis dedos que giran en conjunto para sujetar el paquete por los costados. Se seleccionó acero inoxidable por su resistencia a la corrosión y facilidad de limpieza.

| Elemento | Dimensiones |
| --- | --- |
| Placa de acople | 560 × 450 mm, esquinas de radio 10 mm y espesor de 3 mm |
| Altura total del acople | 13 mm |
| Perfil de cada dedo | 265 × 180 mm, con 15 mm de espesor |
| Distribución de los dedos | Paso de 102 mm, 510 mm entre los centros extremos y desfase de 20 mm entre hileras |
| Conjunto en la postura exportada | ≈ 790 × 560 × 355 mm (ancho × largo × alto) |

El [ensamble](Gripper.SLDASM) incluye el [acople](Acople.SLDPRT) y los [dedos](Dedos.SLDPRT). En RobotStudio se utilizaron las geometrías [Gripper.SAT](Gripper.SAT) y [Acople.SAT](Acople.SAT) para definir un eslabón fijo y dos articulaciones de revolución con recorrido de 0° a 45°.

> *Insertar aquí las vistas de la pinza abierta y cerrada (`Imagenes/Gripper_Isometrico.png` e `Imagenes/Gripper_Cerrado.png`).*

### Smart Components

#### Alimentación y evacuación con `Conveyors`

- Para alimentar los **paquetes**, la compuerta OR `LogicGate_6` activa `Source` con `NewSugarPack` para el primer paquete y con `NewPack.SensorOut` para los siguientes. Cada activación crea una copia dinámica de `Bulto_400x600x200`. El sensor `PackIn` detecta su llegada al punto de recogida.
- `Pallet_source` genera las **estibas** una a una y `Pallet_in` detecta su llegada. A la salida, `VolumeSensor_2` identifica los paquetes que elimina `Sink`. `Pallet_Out` identifica la estiba que elimina `Sink_2`. El pulso `Sink_2.Executed` activa nuevamente `Pallet_source`.

Cada banda usa dos memorias SR. La señal `Executed` de la fuente activa la primera. Una compuerta AND combina su salida con la detección en destino y activa la memoria de parada. La salida inversa `InvOutput` de esta última controla `SurfaceVelocityEnabled`. La orden de avance reinicia ambas memorias y habilita la velocidad de **200 mm/s**.

| Banda | Memoria de recepción | Compuerta AND | Memoria de parada | Control de velocidad |
| --- | --- | --- | --- | --- |
| Paquetes | `LogicSRLatch_4` | `LogicGate_5` | `LogicSRLatch_5` | `PhysicsControl_2` |
| Estibas | `LogicSRLatch_3` | `LogicGate_4` | `LogicSRLatch_2` | `PhysicsControl` |

> *Insertar aquí el diagrama de `Conveyors` con las dos ramas de control y los sensores de salida.*

#### Agarre y liberación con `Pick&Place`

El sensor `GripperSensor` está unido al eslabón fijo `L1`. Su propiedad `SensedPart` identifica el paquete para `Attacher` y `Detacher`. Cuando `SensorOut` se activa, `JointMover` cierra las mordazas a 45° y `Attacher` acopla el paquete a la pinza. La entrada `Pack_Realease` activa `Detacher` y libera la carga en su posición actual. Cuando el sensor queda libre, `LogicGate_7` invierte la señal y `JointMover_2` abre las mordazas a 0°.

> *Insertar aquí el diagrama de `Pick&Place` con las conexiones de `SensorOut` y `SensedPart`.*

#### Señales de la estación y de los Smart Components

**Station Logic** enlaza la estación y el controlador virtual con las entradas y salidas de cada Smart Component.

| Componente | Dirección | Señal | Conexión |
| --- | --- | --- | --- |
| `Conveyors` | Entrada | `New_pallet` y `NewSugarPack` | `MainStart` de la estación inicia la alimentación. |
| `Conveyors` | Entrada | `MovePackConveyor` | `PackPicked` reanuda la banda de paquetes. |
| `Conveyors` | Entrada | `Move_Conveyor` | `NextPallet` libera la estiba completa. |
| `Conveyors` | Entrada | `MovePackConveyor` y `Move_Conveyor` | Ambas reciben el reinicio desde `MainReset` de la estación o `LocalReset` del controlador. |
| `Conveyors` | Salida | `PackArrive` | Transmite el nivel de `PackIn.SensorOut` a `LocalStart`. |
| `Conveyors` | Salida | `PalletArrive` | Transmite la parada memorizada en `LogicSRLatch_2.Output` a `PalletIn`. |
| `Pick&Place` | Entrada | `Pack_Realease` | `Pack_Release` ordena soltar el paquete. |
| `Pick&Place` | Salida | `DO_GripperSensor` | Transmite `GripperSensor.SensorOut` a `DI_GripperSensor`. |

### Descripción de la rutina

#### Flujo de trabajo general

1. El robot va a la posición de inicio y espera la llegada de una estiba vacía.
2. Cuando hay un paquete en el punto de recogida, el robot desciende hasta detectarlo, lo sujeta y lo eleva.
3. La banda acerca el siguiente paquete mientras el robot traslada y deposita el actual.
4. Después de cada descarga, el robot vuelve por otro paquete si la estiba sigue incompleta. Cada cinco paquetes cambia de capa e invierte las filas.
5. Tras la sexta capa, el robot vuelve a la posición de inicio, libera la estiba y espera la siguiente.

> *Insertar aquí la vista de la estiba completa (`Imagenes/Celda_6capas.png`).*

#### Descripción del código RAPID y funciones auxiliares

| Rutina | Función |
| --- | --- |
| `main()` | Organiza tres ciclos anidados para estibas, capas y paquetes. Incrementa `CurrentPack` tras cada descarga. Al llegar a cinco, lo reinicia e incrementa `CurrentLayer`. Al liberar la estiba, espera `PalletIn = 0` e incrementa `CompletedPallets`. |
| `Home()` | Ejecuta un movimiento articular `MoveJ` hasta `HomeOff` respecto a `wobj0`. |
| `CalculateHeights()` | Fija la altura de transporte 500 mm por encima de la referencia de la capa, con un mínimo de 1600 mm sobre el suelo. Calcula `PickupOffset` y `PalletOffset` para mantener el punto central de la herramienta (TCP) a esa altura entre bandas. |
| `Pack_Picking()` | Desde `Pack_Approach`, ejecuta `SearchL` hasta 400 mm en +Z de `Conveyor_Bultos`. Al detectar el paquete, registra `pDeteccion`, eleva la carga y pulsa `PackPicked`. |
| `Palletizing()` | Llama a `GetPackPosition(CurrentLayer, CurrentPack + 1)`. Con `MoveL` lleva el TCP a 300 mm sobre el destino y luego a 150 mm (`ReleaseOffset`). Pulsa `Pack_Release` durante 0,3 s, espera 0,5 s y se retira. |
| `GetPackPosition()` | Devuelve un `robtarget` con el desplazamiento y la orientación correspondientes al paquete y la capa. |

##### Señales digitales del controlador

El programa lee las entradas digitales (DI) y genera pulsos en las salidas digitales (DO).

| Tipo | Señal | Uso en RAPID |
| --- | --- | --- |
| DI | `PalletIn` | `WaitDI` espera un 1 para iniciar la estiba y un 0 después de liberarla. |
| DI | `LocalStart` | `WaitDI` exige presencia de paquete antes de cada recogida. |
| DI | `DI_GripperSensor` | Detiene la búsqueda lineal al detectar el paquete. |
| DO | `LocalReset` | Pulso de 0,3 s al iniciar `main()` en el controlador virtual. |
| DO | `PackPicked` | Pulso tras elevar la carga hasta la altura de transporte. |
| DO | `Pack_Release` | Pulso de 0,3 s en la posición de descarga. |
| DO | `NextPallet` | Pulso de 0,3 s después de completar la última capa y volver a `HomeOff`. |
| DO | `Next_Pack` | Declarada en [EIO.cfg][eio], sin conexión ni uso en la rutina. |

#### Cálculo de los offsets a partir de una posición enseñada

Para el patrón de paletizado solo se enseñó **`Pack1_Approach`**, en `[−833, 300, −412]` mm respecto a `Conveyor_Pallets`. Desde la esquina de la estiba `[−633, 0, −162]` se recorren 200 mm en −X y 300 mm en +Y, la mitad de cada lado de P1. Se restan 250 mm en Z para situar el TCP sobre la superficie.

Los arreglos `PackOffsetX` y `PackOffsetY` contienen los desplazamientos desde ese punto, incluidos los ajustes de separación aplicados en la simulación.

- **En X**, P1 a P3 ocupan 400 mm de ancho cada uno. Con 20 mm de holgura, sus centros avanzan en −X a intervalos de 420 mm desde `ΔX = +20`. P4 y P5 giran 90°, ocupan 600 mm de ancho y dejan 40 mm de holgura. Por eso P5 queda en `ΔX = −120 − 640 = −760` mm.
- **En Y**, la distancia entre los centros de las filas es `600/2 + 400/2 = 500` mm. En las capas impares, la primera fila se desplaza −20 mm respecto al punto enseñado y la segunda queda en `ΔY = −20 + 500 = 480` mm.

- **En Z**, la altura aumenta 200 mm por capa. Como +Z apunta hacia abajo, `ΔZ = −200 × (capa − 1)`.

`Offs` suma los tres desplazamientos al punto enseñado. Para P4 y P5, `RelTool` gira la herramienta 90° alrededor de su eje Z local.

##### Capas impares (1, 3 y 5)

| Paquete | ΔX (mm) | ΔY (mm) | Giro adicional |
| --- | ---: | ---: | ---: |
| P1 | +20 | −20 | 0° |
| P2 | −400 | −20 | 0° |
| P3 | −820 | −20 | 0° |
| P4 | −120 | +480 | 90° |
| P5 | −760 | +480 | 90° |

##### Capas pares (2, 4 y 6)

El centro de cada paquete se refleja respecto a la línea media de la estiba, `Y = 500` mm. Como el punto enseñado está en `Y = 300` mm, el desplazamiento reflejado es `ΔY_par = 1000 − (300 + ΔY_impar) − 300 = 400 − ΔY_impar`.

| Paquete | ΔX (mm) | ΔY (mm) | Giro adicional |
| --- | ---: | ---: | ---: |
| P1 | +20 | +420 | 0° |
| P2 | −400 | +420 | 0° |
| P3 | −820 | +420 | 0° |
| P4 | −120 | −80 | 90° |
| P5 | −760 | −80 | 90° |

Para **P4 de la segunda capa**, el desplazamiento `[−120, −80, −200]` da como resultado `[−953, 220, −612]` mm. La rutina aplica el giro de 90° y libera el paquete con el TCP en `[−953, 220, −762]` mm, 150 mm por encima de la referencia calculada.

> *Insertar aquí las vistas superiores de una capa impar y una par con P1 a P5, el punto enseñado y los ejes de `Conveyor_Pallets`.*

#### Tiempo de ciclo y comparación con el paletizado manual

El tiempo de ciclo de la celda robotizada fue de **415 s (6 min 55 s)** desde que la estiba entró vacía hasta que salió con **30 bultos distribuidos en 6 capas de 5 bultos**.

El tiempo promedio por capa es **415 s ÷ 6 ≈ 69,17 s**. Este promedio incluye la entrada y la salida de la estiba. Como solo se registró el ciclo completo, los tiempos intermedios se estiman repartiendo los 415 s por igual entre las seis capas.

| Capa | Bultos acumulados | Cálculo del tiempo acumulado | Tiempo acumulado (s) |
| ---: | ---: | ---: | ---: |
| 1 | 5 | 415 × 1 ÷ 6 | 69,17 |
| 2 | 10 | 415 × 2 ÷ 6 | 138,33 |
| 3 | 15 | 415 × 3 ÷ 6 | 207,50 |
| 4 | 20 | 415 × 4 ÷ 6 | 276,67 |
| 5 | 25 | 415 × 5 ÷ 6 | 345,83 |
| 6 | 30 | 415 × 6 ÷ 6 | 415,00 |

##### Comparación con el proceso manual

Para comparar ambos procesos, se medirá el tiempo manual desde la entrada de la estiba vacía hasta su salida con los mismos 30 bultos.

| Indicador | Paletizado robotizado | Paletizado manual |
| --- | ---: | ---: |
| Tiempo de ciclo por estiba (s) | 415,00 | Por medir |
| Tiempo promedio por capa (s) | 69,17 | Por calcular |

Con el tiempo manual en segundos, la reducción porcentual del tiempo de ciclo se calculará mediante `(tiempo manual − 415) ÷ tiempo manual × 100`.

[station]: Paletizado_FRI_2026_BARCHAHER/Station/Paletizado_FRI_2026_BARCHAHER.rsstnx
[rapid]: Paletizado_FRI_2026_BARCHAHER/Controller%20Data/IRB460_110_240/RAPID/TASK1/PROGMOD/Module1.mod
[calib]: Paletizado_FRI_2026_BARCHAHER/Controller%20Data/IRB460_110_240/RAPID/TASK1/PROGMOD/CalibData.mod
[eio]: Paletizado_FRI_2026_BARCHAHER/Controller%20Data/IRB460_110_240/SYSPAR/EIO.cfg
