# Páginas 2 y 3 · Evidencia visual y autopsia de fallos


Páginas 2 y 3 – Evidencia visual y autopsia de fallos.
Tabla comparativa con las métricas obligatorias para los bloques A, B, C1 y C2, con y sin filtrado previo.
Trazabilidad visual de 4 casos críticos paso a paso (imagen original → imagen degradada → resultado del preprocesamiento → detección o segmentación final), explicando el motivo técnico de cada fallo (falsos positivos y falsos negativos). Las figuras pueden ir en el anexo, citadas desde el texto.

**Técnica base (Ruta B):** filtrado previo → máscara de hoja por croma respecto al fondo → umbral de Otsu en a\* dentro de la hoja → apertura → contornos filtrados por área. Parámetros calibrados solo con el Bloque A y congelados: erosión de hoja = __, apertura = __, área mínima = __ px.

## 1. Métricas por bloque, con y sin filtrado previo

**Tabla 1.** IoU medio frente a las máscaras anotadas a mano y porcentaje de imágenes con IoU ≥ 0,5, por bloque y filtrado previo.

| Bloque | n | IoU medio · sin filtrado | % IoU ≥ 0,5 · sin filtrado | IoU medio · mediana | % IoU ≥ 0,5 · mediana | IoU medio · gaussiano | % IoU ≥ 0,5 · gaussiano |
|---|---|---|---|---|---|---|---|
| A – Ideales | 10 | 0,64 | 100 % | 0,64 | 100 % | 0,63 | 100 % |
| B – Difíciles reales | 5 | 0,51 | 60 % | 0,50 | 60 % | 0,50 | 60 % |
| C1 – Desenfoque | 5 | 0,50 | 60 % | 0,50 | 40 % | 0,49 | 40 % |
| C2 – Subexposición + ruido | 5 | 0,00 | 0 % | 0,11 | 0 % | 0,09 | 0 % |

**Lectura.** _(5–8 líneas con vuestros números: cuánto cae el IoU de A a B, C1 y C2; qué bloque mejora con el filtrado y cuál no; si los fallos son sobre todo FN o FP, según la Fig. A2.)_


## 2. Autopsia de los 4 casos críticos

**Tabla 3.** Casos críticos seleccionados (peor caso de B, C1, C2 y del resto), con filtro mediana.

| id | bloque | categoria | iou | error_principal | motivo_probable | iou_ninguno | iou_mediana | iou_gaussiano |
|---|---|---|---|---|---|---|---|---|
| B03 | B | sombra | 0.3122482470535581 | fp_hoja | Tejido no anotado clasificado como mancha (halo clorótico, nervios, borde de los polígonos) | 0.3333333333333333 | 0.3122482470535581 | 0.3009241181830014 |
| C1_05 | C1 | desenfoque | 0.3747522790328973 | fp_hoja | Tejido no anotado clasificado como mancha (halo clorótico, nervios, borde de los polígonos) | 0.3771650408122636 | 0.3747522790328973 | 0.3718740806119447 |
| C2_01 | C2 | subexposicion_ruido | 0.0 | fn_hoja | La máscara de hoja deja fuera tejido enfermo (croma parecido a la mesa o comprimido por la subexposición) | 0.0 | 0.0 | 0.0 |
| C2_03 | C2 | subexposicion_ruido | 0.0 | fn_hoja | La máscara de hoja deja fuera tejido enfermo (croma parecido a la mesa o comprimido por la subexposición) | 0.0 | 0.0 | 0.0 |

### Caso 1 · __ (Bloque B) — Fig. A3
_(Qué se ve, FP o FN, en qué etapa y por qué técnicamente, con datos de la imagen.)_

### Caso 2 · __ (Bloque C1) — Fig. A4
_(Ídem.)_

### Caso 3 · C2_01 (Bloque C2) — Fig. A5
IoU 0,00: todo el error es falso negativo. En el canal a\* las manchas siguen siendo visibles tras la subexposición (panel 4), pero la máscara de hoja ocupa el 0 % de la imagen. La máscara de hoja exige que el croma del píxel se separe más de 9 unidades del color de la mesa. Al multiplicar la imagen por 0,3, esa diferencia baja de forma proporcional y queda por debajo del umbral, así que ningún píxel entra en la hoja y el umbral de Otsu no llega a aplicarse sobre las manchas. La información de color no se ha perdido: falla un umbral absoluto calibrado para imágenes bien expuestas. Este caso motiva la mejora de normalización de exposición (pág. 4).

### Caso 4 · __ (Bloque __) — Fig. A6
_(Ídem.)_

---

# Anexo de figuras

**Fig. A1.** IoU por imagen según bloque y filtrado previo.
![Fig. A1](/reports/figures/ejec_iou_bloques.png)

**Fig. A2.** Descomposición del error por imagen (filtro mediana).
![Fig. A2](/reports/figures/ejec_descomposicion_error.png)

**Fig. A3.** Trazabilidad del caso B03.
![Fig. A3](/reports/figures/ejec_traza_B03.png)

**Fig. A4.** Trazabilidad del caso C1_05.
![Fig. A4](/reports/figures/ejec_traza_C1_05.png)

**Fig. A5.** Trazabilidad del caso C2_01.
![Fig. A5](/reports/figures/ejec_traza_C2_01.png)

**Fig. A6.** Trazabilidad del caso C2_03.
![Fig. A6](/reports/figures/ejec_traza_C2_03.png)

**Fig. A7.** Mapas de error de las 25 imágenes (verde acierto, rojo FP, azul FN).
![Fig. A7](/reports/figures/ejec_mapas_error.png)
