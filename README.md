# FRI_2026-2

## Diseño de herramienta

Diseñamos el gripper para la toma y el traslado de bultos con el robot ABB IRB 460. La herramienta se monta en la brida del robot mediante una placa de acople y sujeta el bulto por ambos costados con dos mordazas laterales opuestas. Cada mordaza integra seis dedos paralelos, dispuestos en una hilera y solidarios entre sí durante el giro.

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

En [RobotStudio](Paletizado_FRI_2026_BARCHAHER/Station/Paletizado_FRI_2026_BARCHAHER.rsstnx) configuramos la base como eslabón fijo y asignamos a cada mordaza una articulación de revolución independiente, con límites de **0° y 45°**. El cierre coordinado acerca ambas hileras al bulto y distribuye el contacto a lo largo de sus costados. Durante el giro, las puntas de los dedos describen un arco, por lo que el movimiento cambia tanto la separación transversal entre las mordazas como la altura de las puntas respecto al transportador.

Para tomar un bulto, centramos la herramienta sobre la carga con las mordazas abiertas, descendemos hasta la altura de agarre y cerramos ambos lados. Luego elevamos y trasladamos el bulto. En el punto de descarga, apoyamos la carga antes de abrir las mordazas y retirar la herramienta.
