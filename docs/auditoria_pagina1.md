# Borrador · Página 1 · Auditoría del dato (rol: Auditor/a de Datos y Escena)

> Cifras de `notebooks/auditoria_datos_escena.ipynb`.

## Ficha del dataset

| Campo | Valor |
|---|---|
| Fuente | PlantVillage, versión de Kaggle `mohitsingh1804/plantvillage`, carpeta `PlantVillage/train/` |
| Subconjunto | Patata: `Early_blight` 800 · `Late_blight` 800 · `healthy` 121 (1.721 imágenes, 256 × 256 px, JPEG) |
| Ruta | B, visión clásica (dataset del Anexo 1) |
| Tarea auditada | Segmentar las **manchas/lesiones** de la hoja. Métricas: IoU frente a una máscara manual y % de imágenes con IoU ≥ 0,5 |
| Caso de uso | Estimar la severidad: qué porcentaje de cada hoja está dañado (área de mancha / área de hoja) |
| Referencia | Máscara binaria de mancha anotada a mano en makesense.ai (15 imágenes, 130 polígonos), porque PlantVillage solo trae la clase. Se excluyen el halo clorótico, las sombras y los nervios. C1/C2 heredan la máscara de su imagen A. La mancha ocupa entre el 7 % y el 19 % de la hoja en A, y entre el 1 % (B05) y el 42 % (B01) en B |
| Dossier | 10 A + 5 B, elegidas a mano, más 5 C1 + 5 C2 generadas con los parámetros fijos. `healthy` queda fuera porque su máscara estaría vacía |

![Anotación manual de A01 en makesense.ai: un polígono por mancha, etiqueta "Mancha"](../reports/figures/aud_anotacion_makesense.png)

*Figura (anexo): proceso de anotación de la referencia en makesense.ai (A01).*

## Problemas reales detectados en el dataset

1. **El fondo no es "gris uniforme".** Está teñido hacia magenta en el 100 % de las imágenes, y su luminosidad va de 134 a 184 (p5–p95, escala 0–255).
2. **Las condiciones de captura dependen de la clase.**
   - La luminosidad mediana del fondo es 170 en Early blight y 151 en Late blight.
   - El 70 % de las hojas de Early blight están cortadas por el borde de la imagen, frente al 17 % en Late blight.
   - Consecuencia: un umbral global ajustado con una clase falla en la otra, y un clasificador podría distinguir las clases por la escena en lugar de por la enfermedad.
3. **Hay series de la misma hoja.** La misma hoja aparece fotografiada varias veces y girada, con números de captura consecutivos (`RS_LB 4795/4796`, `4045/4046/4047`). El 94,7 % de las imágenes tiene otra captura a ±3 números. En el dossier se dejó una separación de más de 10 números entre imágenes de una misma clase.
4. **La luz es direccional.** El 77 % de las imágenes tiene más del 5 % del fondo en sombra proyectada. Esa sombra es oscura y poco saturada, como la necrosis, y está pegada al borde de la hoja.
5. **Clases desequilibradas y escala única.** Las hojas sanas son solo el 7 %, y todas las fotos están hechas a la misma distancia de cámara: no hay hojas lejanas ni pequeñas como en campo.

## Selección del dossier (manual)

Se recorrieron a mano las carpetas de Early blight y Late blight. La justificación de cada imagen está en `data/dossier/manifest.csv`.
- **A, ideales.** Hoja centrada, plana, entera y nítida, con luz homogénea y manchas evidentes. Se descartaron las hojas cloróticas. A01–A05 y A06–A10 alternan Early y Late, así que C1 y C2 contienen las dos enfermedades.
- **B, difíciles reales.** Recogen los tres problemas que la guía cita para PlantVillage:
  - hojas enrolladas o plegadas (B01, B02);
  - sombra propia (B03, B04);
  - mancha diminuta en el borde (B05).

## Impacto físico de la escena

| Medida (mediana) | A | B | C1 | C2 |
|---|---|---|---|---|
| L\* medio de la hoja | 50,0 | 47,0 | 53,7 | 15,5 |
| Dispersión de L\* en la hoja | 12,9 | 17,9 | 7,0 | 14,4 |
| Gradiente de luz ΔL\* (baja frecuencia) | 12,4 | 22,3 | 11,6 | 4,3 |
| Solidez de la hoja | 0,97 | 0,89 | 0,97 | 0,97 |

- **Iluminación.** En B la luz que recibe la hoja varía casi el doble que en A (ΔL\* 22 frente a 12), con extremos en B03 (34) y B04 (37).
  - En la vista por canales, la zona en sombra de B03 es tan oscura en L\* como una mancha, pero sigue verde en a\*; las manchas pardas sí destacan en a\*. Una umbralización en gris o en L\* confundirá sombra y necrosis.
  - En C2 la subexposición comprime L\* (mediana 15,5) y los impulsos negros imitan necrosis: hace falta una mediana antes de umbralizar.
- **Perspectiva.** Las hojas enrolladas o plegadas tienen la solidez más baja (B01 0,76; B02 0,85; B04 0,89). La lesión queda escorzada o parcialmente oculta, un falso negativo que no se recupera en 2D. Los pliegues en sombra pueden dar falsos positivos.
- **Profundidad.** Con escala y distancia fijas, la profundidad solo actúa por dos vías: la profundidad de campo en hojas no planas y las sombras propias por relieve. En el mapa de nitidez, el C1 entero queda por debajo de la nitidez de A. En A y B la nitidez varía sobre todo con la textura (manchas, nervios), sin zonas claramente fuera de foco: el desenfoque real del dataset es pequeño frente al de C1.
- **Contraste mancha–sano (máscaras manuales).** La separabilidad de Fisher en L\* no pasa de 0,51 en ninguna de las 25 imágenes (mediana 0,09 en A); en a\* va de 1,8 a 17,3 (mediana 4,5 en A). La mancha se distingue por el color, no por la luminosidad. El caso más difícil en a\* es B03 (1,8): las manchas en la zona de sombra quedan menos pardas. El contraste ΔE\*ab cae de 19,0 en A a 13,9 en C1 y a 7,9 en C2.
- **Precisión de la referencia.** Los polígonos tienen pocos vértices, así que el borde de referencia es aproximado en unos pocos píxeles. Eso penaliza el IoU de las manchas pequeñas (A09, B03, B05).
- **Necrosis seca y mesa gris.** Tienen un croma parecido, y en B01 y B04 la necrosis se confunde con el fondo. Es un límite físico para cualquier segmentación por color.
