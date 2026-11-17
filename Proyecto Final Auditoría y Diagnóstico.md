# Proyecto Final: Auditoría Visual y Diagnóstico Crítico de Sistemas de Visión Artificial

## Resumen de la asignatura

| Aspecto | Detalle |
|---|---|
| Modalidad | Grupos de 3 estudiantes (simulación de equipo de consultoría) |
| Peso en la evaluación | 2,0 puntos sobre la nota final de la asignatura |
| Entrega | 9 de diciembre de 2026, antes de la clase: memoria en PDF + enlace al código (Colab o GitHub) en la plataforma |
| Defensa oral | 9 de diciembre de 2026, en clase: 5 minutos de exposición + preguntas por grupo |

<!-- Página 1 -->

## 1. Contexto y objetivo

Vuestro equipo ha sido contratado como consultora tecnológica para auditar la viabilidad de automatizar una tarea de inspección o detección visual. El objetivo no es entrenar modelos complejos desde cero, sino demostrar pensamiento crítico y dominio de las técnicas vistas en la asignatura: preprocesamiento, espacios de color, histogramas, filtros, segmentación, reconocimiento, profundidad y clasificadores.

Construiréis un dossier de 25 imágenes, ejecutaréis una única técnica base sobre ellas, diagnosticaréis sus fallos reales y propondréis cómo otras herramientas vistas en clase resolverían esos problemas. Al menos una de esas mejoras se comprobará experimentalmente.

## 2. Organización del equipo

Cada miembro lidera una función, pero todos deben conocer el proyecto completo para la defensa oral. La propuesta de mejora (apartado de páginas 4 y 5) es responsabilidad de todo el grupo.

1. **Auditor/a de Datos y Escena.** Selecciona el dataset, construye el dossier de 25 imágenes y analiza el impacto físico de la iluminación, la perspectiva o la profundidad.
2. **Ingeniero/a de Ejecución.** Aplica el preprocesamiento, ejecuta la técnica principal (modelo preentrenado o flujo clásico), calcula las métricas y captura los peores errores.
3. **Arquitecto/a de Mejoras.** Analiza los fallos, coordina la propuesta de mejora con el resto del grupo y prepara la comprobación experimental de una de ellas.

## 3. Protocolo de datos: el dossier de 25 imágenes

Cada grupo extrae exactamente 25 imágenes de prueba de un dataset público (Anexo 1 para la Ruta B, Anexo 2 para la Ruta A), con un máximo de 3 grupos por dataset. Todas las imágenes deben tener etiqueta o anotación de referencia (clase, caja o máscara), o se anotarán a mano antes de ejecutar la técnica.

| Bloque | N.º | Origen | Descripción |
|---|---|---|---|
| A – Ideales | 10 | Selección manual del dataset | Objeto nítido, centrado, bien iluminado y sin obstáculos |
| B – Difíciles reales | 5 | Selección manual del dataset | Problemas naturales: sombras fuertes, objetos pequeños o lejanos, reflejos, solapamientos o fondos complejos |
| C1 – Desenfoque | 5 | Imágenes 1–5 del Bloque A | `cv2.GaussianBlur(img, (15, 15), sigmaX=5)` |
| C2 – Subexposición con ruido | 5 | Imágenes 6–10 del Bloque A | Multiplicar los píxeles por 0,3 (con `np.clip` a 0–255) y añadir un 5 % de ruido sal y pimienta |

Los parámetros del Bloque C son obligatorios y no se pueden cambiar, para que los resultados sean comparables entre grupos. El código que genera el Bloque C debe estar en el notebook o repositorio entregado.

## 4. Requisitos de implementación

No es necesario entrenar redes neuronales. Cada grupo elige una sola ruta para evaluar su dossier y calcula, para cada bloque (A, B, C1 y C2), las métricas obligatorias de esa ruta.

| Ruta | Qué se hace | Datasets | Métricas obligatorias por bloque |
|---|---|---|---|
| **A – Deep learning preentrenado** | Detector preentrenado en COCO (YOLOv8 o YOLO11) o clasificador preentrenado en ImageNet (ResNet o MobileNet). Se evalúa cómo cambian las predicciones entre bloques y si un filtrado previo las mejora | Solo los del Anexo 2, u otro cuyas clases existan en COCO o ImageNet, justificándolo en la página 1 | **Detección:** verdaderos positivos, falsos positivos y falsos negativos con IoU ≥ 0,5; precisión y sensibilidad; confianza media. **Clasificación:** acierto top-1 y top-5; confianza media de la clase correcta |
| **B – Visión clásica** | Flujo con OpenCV: suavizado + umbralización o clustering + detección de contornos o regiones, para aislar los objetos de interés y medir dónde se rompe la segmentación | Los del Anexo 1 u otro justificado | IoU de la segmentación frente a la referencia (caja o máscara del dataset, o máscara anotada a mano); porcentaje de imágenes con IoU ≥ 0,5 |

En la Ruta A, la página 1 debe incluir una tabla que relacione cada etiqueta del dataset con la clase equivalente del modelo (por ejemplo, "pedestrian" del dataset con "person" de COCO).

**Comprobación de una mejora.** Además de la técnica base, el grupo aplicará al menos una de las mejoras propuestas a los 4 casos críticos del apartado 5 y comparará las métricas antes y después. El resto de mejoras pueden quedarse en propuesta teórica.

## 5. Estructura de la memoria escrita

La memoria tiene un máximo de 5 páginas de texto, más un anexo de figuras de hasta 3 páginas que no cuenta en el límite. Queda prohibido incluir definiciones teóricas de manual (no expliquéis qué es un filtro Gaussiano ni cómo funciona YOLO): todo el texto debe referirse a vuestras 25 imágenes y vuestros resultados.

1. **Página 1 – Ficha del proyecto y auditoría del dato.** Caso de uso, dataset (fuente, número de imágenes y clases), reparto de roles, tabla de correspondencia de clases (Ruta A) y análisis crítico de los problemas reales detectados en el dataset.
2. **Páginas 2 y 3 – Evidencia visual y autopsia de fallos.**
   - Tabla comparativa con las métricas obligatorias para los bloques A, B, C1 y C2, con y sin filtrado previo.
   - Trazabilidad visual de 4 casos críticos paso a paso (imagen original → imagen degradada → resultado del preprocesamiento → detección o segmentación final), explicando el motivo técnico de cada fallo (falsos positivos y falsos negativos). Las figuras pueden ir en el anexo, citadas desde el texto.
3. **Páginas 4 y 5 – Propuesta de mejora y viabilidad.**
   - A partir de los fallos de las páginas 2 y 3, justificad qué otras técnicas vistas en clase resolverían esos errores concretos y qué compromisos de velocidad y coste implican.
   - Resultado de la mejora comprobada experimentalmente: métricas antes y después en los 4 casos críticos, y nuevos problemas que introduce.
   - Conclusión final: ¿se podría poner este sistema en producción hoy mismo? ¿Qué haría falta para hacerlo?

<!-- Página 4 -->

## 6. Rúbrica de evaluación (total: 2,0 puntos)

| Criterio | Puntos | Qué se evalúa |
|---|---|---|
| 1. Auditoría y dossier de 25 imágenes | 0,5 | Selección justificada de casos ideales y difíciles reales, aplicación exacta del sabotaje con los parámetros fijados y claridad de las comparativas visuales |
| 2. Rigor en la ejecución y la autopsia | 0,5 | Código funcional y reproducible (Colab o jupyter notebook), métricas obligatorias bien calculadas, evaluación del efecto del filtrado y diagnóstico preciso de los peores errores |
| 3. Pensamiento crítico y dominio del temario | 1,0 | Conexión de cada fallo real con técnicas vistas en clase, justificación de los compromisos de velocidad y coste, comprobación experimental de una mejora y conclusión de viabilidad razonada |

**Defensa oral (requisito para puntuar).** Cada grupo expone 5 minutos y después se hacen preguntas cruzadas: cualquier miembro puede tener que responder sobre la parte de otro. Quien no se presente a la defensa o no sepa explicar el proyecto tendrá una nota individual de 0 en el trabajo; el resto del grupo conserva la suya. Quien siga la asignatura por streaming defenderá por videoconferencia en el mismo horario.

## Anexo 1: datasets recomendados para la Ruta B (visión clásica)

Estos datasets tienen objetos de dominio específico que no aparecen en COCO ni en ImageNet, por lo que solo se pueden usar con la Ruta B.

| Dataset | Contenido | Bloque A (ideales) | Bloque B (difíciles reales) |
|---|---|---|---|
| NEU Surface Defect Database (Kaggle) | 1.800 imágenes en escala de grises de 6 tipos de defectos en láminas de acero | Grietas o arañazos muy marcados sobre fondo uniforme | Cambios bruscos de brillo metálico o defectos de muy bajo contraste |
| PlantVillage (Kaggle) | Miles de hojas de cultivos sanas y con plagas o manchas | Hojas centradas sobre fondo gris uniforme con manchas evidentes | Hojas enrolladas, con sombras propias o manchas diminutas en los bordes |
| Blood Cell Images (Kaggle) | Imágenes microscópicas de frotis sanguíneos | Células aisladas y bien teñidas | Varias células pegadas o solapadas |
| TrashNet (GitHub) | Más de 2.500 residuos (vidrio, papel, cartón, plástico, metal) sobre fondo blanco | Objetos opacos sin brillos (cartón, latas) | Vidrio o plástico transparente que se confunde con el fondo por refracción y reflejos |

## Anexo 2: datasets recomendados para la Ruta A (preentrenado en COCO o ImageNet)

En todos estos datasets, las clases coinciden con las que el modelo ya conoce. Así, los fallos se deben a las condiciones de la imagen y no a que el modelo desconozca el objeto.

| Dataset | Contenido | Modelo y clases equivalentes | Anotación | Bloque A (ideales) | Bloque B (difíciles reales) |
|---|---|---|---|---|---|
| Penn-Fudan (icedata) | 170 imágenes de campus y calles con 345 peatones | YOLO (COCO): `person` | Cajas y máscaras por píxel | Un peatón grande, de pie y sin ocluir | Grupos de peatones solapados, ocluidos o a contraluz |
| Road Sign Detection (Kaggle) | 877 imágenes con 4 clases: speedlimit, crosswalk, trafficlight y stop | YOLO (COCO): `stop sign`, `traffic light`. Usad solo estas dos clases | Cajas | Señal de stop o semáforo grande, en primer plano y a plena luz | Señal muy lejana, tapada por ramas o a contraluz |
| ExDark | 7.363 imágenes con poca luz y 12 clases: bicicleta, barco, botella, autobús, coche, gato, silla, taza, perro, moto, personas y mesa | YOLO (COCO): las 12 clases tienen equivalente directo | Cajas | Las menos oscuras, con un objeto grande | Escenas nocturnas reales (permiten comparar la oscuridad real con el sabotaje C2) |
| Oxford-IIIT Pet | Unas 7.300 imágenes de 37 razas de gatos y perros, con gran variación de escala, pose e iluminación | YOLO (COCO): `cat`, `dog`. ResNet o MobileNet (ImageNet): muchas de las razas son clases de ImageNet | Raza, especie, caja de la cabeza y máscara (trimap) | Animal entero, centrado y bien iluminado | Animal parcialmente visible, en penumbra o sobre fondo de colores parecidos |
| Fruits-360 (Kaggle) | Más de 100.000 imágenes de frutas y verduras de 100 × 100 píxeles, una por imagen; incluye una carpeta con varias frutas por imagen | ResNet o MobileNet (ImageNet): banana, orange, lemon, Granny Smith, strawberry, pineapple, entre otras. YOLO (COCO): banana, apple, orange, broccoli, carrot | Clase por imagen | Una fruta de la carpeta principal sobre fondo blanco | Imágenes de la carpeta con varias frutas, parcialmente tapadas |
| Imagenette | 13.394 imágenes de 10 clases de ImageNet: tenca, springer spaniel inglés, radiocasete, motosierra, iglesia, trompa, camión de basura, surtidor de gasolina, pelota de golf y paracaídas | ResNet o MobileNet (ImageNet): las 10 clases son de ImageNet | Clase por imagen | Objeto único, grande y centrado | Objeto pequeño, parcial o en un fondo recargado |

### Recomendaciones de uso

- Para detección con YOLO son más adecuados Penn-Fudan, Road Sign Detection y ExDark, porque traen cajas para calcular la IoU.
- Para clasificación con ResNet o MobileNet son más adecuados Imagenette, Oxford-IIIT Pet y Fruits-360.
- Las imágenes de Fruits-360 miden 100 × 100 píxeles: con un desenfoque de 15 × 15 la fruta queda casi borrada, y eso debe comentarse en la autopsia.
- Los modelos preentrenados de ImageNet o COCO se han entrenado con muchas imágenes de Imagenette y de ExDark. Esta posible contaminación de los datos de prueba debe mencionarse en la página 1.

### Enlaces de referencia (texto del PDF)

- Penn-Fudan (icedata)
- Road Sign Detection (Dataset Ninja)
- ExDark (artículo en arXiv)
- Oxford-IIIT Pet (TensorFlow Datasets)
- Fruits-360 (Mendeley Data)
- Imagenette (Ultralytics)

> Nota de transcripción: el PDF enlaza estos nombres a sus fuentes, pero las URL no aparecen como texto en el archivo, así que solo se conserva el nombre de cada fuente.
