# FRI_2026-2

## Celda de paletizado de azúcar

En [RobotStudio][station], el ABB IRB 460 recoge paquetes de 600 × 400 × 200 mm y los distribuye sobre estibas de 1200 × 1000 mm. El patrón alterna la orientación de las filas entre capas. La configuración de prueba utiliza **una capa de cinco paquetes** (`TotalLayers = 1`). Con `TotalLayers = 6`, el robot coloca 30 paquetes por estiba.

> **Insertar imagen 1.** Vista general de la celda con el sentido de avance de las bandas, el punto de recogida y la posición de paletizado.

## Smart Components

### Alimentación y evacuación (`Conveyors`)

- **Paquetes.** La compuerta OR `LogicGate_6` activa `Source` con `NewSugarPack` para generar el primer paquete y con `NewPack.SensorOut` para los siguientes. `PackIn` detecta el paquete al final de la banda.
- **Estibas.** `Pallet_source` genera una estiba y `Pallet_in` detecta su llegada. En la salida, `VolumeSensor_2` identifica los paquetes para `Sink` y `Pallet_Out` identifica la estiba para `Sink_2`. Al eliminarla, `Sink_2.Executed` activa de nuevo `Pallet_source`.
- **Parada y avance.** Cada banda usa dos memorias SR. La generación de un objeto activa la primera. Una compuerta AND combina esa señal con la detección en destino y activa la segunda, que mantiene la banda detenida. La orden de avance reinicia ambas memorias y restablece la velocidad de 200 mm/s.

| Banda | Memoria de recepción | Compuerta AND | Memoria de parada | Control de velocidad |
| --- | --- | --- | --- | --- |
| Estibas | `LogicSRLatch_3` | `LogicGate_4` | `LogicSRLatch_2` | `PhysicsControl` |
| Paquetes | `LogicSRLatch_4` | `LogicGate_5` | `LogicSRLatch_5` | `PhysicsControl_2` |

La salida `InvOutput` de cada memoria de parada controla `SurfaceVelocityEnabled` de su banda.

### Agarre y liberación (`Pick&Place`)

`GripperSensor`, montado en el eslabón fijo `L1`, identifica el paquete mediante `SensedPart`. Al activarse `SensorOut`, `JointMover` cierra las mordazas a 45° y `Attacher` une el paquete al gripper. La orden `Pack_Realease` activa `Detacher`, que suelta la carga en su posición actual. Cuando el sensor queda libre, `LogicGate_7` invierte la señal y `JointMover_2` abre las mordazas a 0°.

## Lógica de la estación y señales

**Station Logic** conecta la estación, los Smart Components (SC) y el controlador virtual `IRB460_110_240`. Las entradas (DI) y salidas (DO) digitales del controlador se definen en [EIO.cfg][eio].

| Origen | Destino | Función |
| --- | --- | --- |
| Estación · `MainStart` | SC `Conveyors.New_pallet` y `NewSugarPack` | Inicia la alimentación de ambas bandas. |
| Estación · `MainReset` | SC `Conveyors.Move_Conveyor` y `MovePackConveyor` | Reinicia las memorias de las dos bandas. |
| SC `Conveyors.PalletArrive` | DI `PalletIn` | Indica que la memoria de parada de la estiba está activa. |
| SC `Conveyors.PackArrive` | DI `LocalStart` | Mantiene la entrada en 1 mientras `PackIn.SensorOut` detecta el paquete. |
| SC `Pick&Place.DO_GripperSensor` | DI `DI_GripperSensor` | Detiene la búsqueda al detectar el paquete. |
| DO `PackPicked` | SC `Conveyors.MovePackConveyor` | Permite avanzar al siguiente paquete tras la recogida. |
| DO `Pack_Release` | SC `Pick&Place.Pack_Realease` | Desacopla el paquete del gripper. |
| DO `NextPallet` | SC `Conveyors.Move_Conveyor` | Libera la estiba completa. |
| DO `Next_Pack` | Sin conexión | Sigue declarada en `EIO.cfg`. La rutina actual no la utiliza. |

## Secuencia RAPID

En [Module1.mod][rapid], `main()` organiza tres ciclos anidados para estibas, capas y paquetes. [CalibData.mod][calib] define la herramienta `Gripper` y los sistemas de referencia `Conveyor_Bultos` y `Conveyor_Pallets`. En ambos, **Z positivo apunta hacia abajo**.

1. **Inicio.** `Home()` mueve el robot a `HomeOff` con `MoveJ`. Al recibir `PalletIn = 1`, `main()` inicia `CurrentLayer` en 1 y `CurrentPack` en 0. Antes de cada recogida espera `LocalStart = 1`.
2. **Altura de transporte.** `CalculateHeights()` elige el mayor valor entre 1600 mm y la altura de referencia de la capa más 500 mm. Calcula `PickupOffset` y `PalletOffset` para mantener el centro de la herramienta (TCP) a la misma altura entre bandas.
3. **Recogida.** Desde `Pack_Approach`, `Pack_Picking()` ejecuta `SearchL` a 50 mm/s con un recorrido máximo de 400 mm. Cuando se activa `DI_GripperSensor`, registra la posición, eleva el paquete y pulsa `PackPicked`.
4. **Patrón.** `Palletizing()` llama a `GetPackPosition(CurrentLayer, CurrentPack + 1)`. La función aplica `Offs` a `Pack1_Approach` con los desplazamientos de `PackOffsetX` y `PackOffsetY`. Cada capa adicional sube 200 mm. En capas pares, `OffsetY := 400 - OffsetY` refleja el patrón. `RelTool` gira P4 y P5 90° alrededor del eje Z de la herramienta.
5. **Descarga.** El robot desciende con `MoveL` hasta 150 mm por encima del punto calculado (`ReleaseOffset`), pulsa `Pack_Release` durante 0,3 s, espera 0,5 s y se retira. `main()` incrementa `CurrentPack`. Al llegar a cinco, reinicia el contador y avanza una capa.
6. **Cambio de estiba.** Al completar `TotalLayers`, el robot vuelve a `HomeOff` y pulsa `NextPallet`. Cuando `PalletIn` baja a 0, incrementa `CompletedPallets` y espera la próxima estiba. El conteo registra la liberación de la banda antes de la eliminación en `Sink_2`.

> **Insertar imagen 2.** Vista superior de una capa impar y una par con P1 a P5 numerados y los ejes de `Conveyor_Pallets`.

## Diseño de herramienta

Diseñamos el gripper para la toma y el traslado de bultos con el robot ABB IRB 460. La herramienta se monta en la brida del robot mediante una placa de acople y sujeta el bulto por ambos costados con dos mordazas laterales opuestas. Cada mordaza integra seis dedos paralelos que forman una hilera y giran simultáneamente.

Seleccionamos **acero inoxidable** para la fabricación de la herramienta por su resistencia a la corrosión y la facilidad de limpieza, dado que durante la manipulación de los bultos puede haber contacto indirecto con alimentos.

### Geometría y dimensiones

| Elemento | Dimensión |
| --- | --- |
| Planta de la placa de acople | 560 × 450 mm |
| Radio de las esquinas de la placa | 10 mm |
| Espesor de la placa y altura total del acople | 3 mm y 13 mm, respectivamente |
| Dimensiones máximas del perfil lateral de cada dedo (largo × alto) | 265 × 180 mm |
| Espesor de cada dedo, medido en la dirección de la hilera | 15 mm |
| Paso entre centros de dedos consecutivos de una mordaza | 102 mm |
| Distancia entre centros del primer y último dedo de una mordaza | 510 mm |
| Desfase longitudinal entre las dos hileras de dedos | 20 mm |
| Dimensiones exteriores en la postura exportada (ancho transversal × largo × altura) | ≈ 790 × 560 × 355 mm |

Modelamos el ensamble en SolidWorks 2026. Las dimensiones se refieren a la geometría exportada en [Gripper.SAT](Gripper.SAT) y [Acople.SAT](Acople.SAT). El [ensamble nativo](Gripper.SLDASM) contiene los modelos del [acople](Acople.SLDPRT) y los [dedos](Dedos.SLDPRT).

### Apertura, cierre y agarre

En [RobotStudio][station] configuramos la base como eslabón fijo y asignamos a cada mordaza una articulación de revolución independiente, con límites de **0° y 45°**. El cierre coordinado acerca ambas hileras al bulto y distribuye el contacto a lo largo de sus costados. Durante el giro, las puntas de los dedos describen un arco, por lo que el movimiento cambia tanto la separación transversal entre las mordazas como la altura de las puntas respecto al transportador.

[station]: Paletizado_FRI_2026_BARCHAHER/Station/Paletizado_FRI_2026_BARCHAHER.rsstnx
[rapid]: Paletizado_FRI_2026_BARCHAHER/Controller%20Data/IRB460_110_240/RAPID/TASK1/PROGMOD/Module1.mod
[calib]: Paletizado_FRI_2026_BARCHAHER/Controller%20Data/IRB460_110_240/RAPID/TASK1/PROGMOD/CalibData.mod
[eio]: Paletizado_FRI_2026_BARCHAHER/Controller%20Data/IRB460_110_240/SYSPAR/EIO.cfg
