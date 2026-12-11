# Páginas 4 y 5 · Propuesta de mejora y viabilidad (borrador)

> Fuente de todos los números: `notebooks/mejoras.ipynb` (tablas en `reports/mejoras_*.csv`, figuras en `reports/figures/mejora_*.png`).
> Técnica base = mediana 5×5 → máscara de hoja por croma → Otsu en a\* → apertura 5×5 → área ≥ 40 px, con los `PARAMS` que congeló el Ingeniero/a en el Bloque A.
> Los números de bloque/caso de la técnica base coinciden exactamente con `reports/ejecucion_metricas_por_imagen.csv` (diferencia de IoU = 0).

## 4.1 De cada fallo a una técnica de clase

La autopsia (páginas 2–3) deja cuatro tipos de error. Para cada uno, la técnica del temario que lo ataca y lo que cuesta:

| Fallo observado en nuestro dossier | Causa técnica | Técnica de clase propuesta | Compromiso velocidad / coste |
|---|---|---|---|
| **C2_01, C2_03 (IoU 0)** y el resto de C2 (IoU medio 0,11) | ×0,3 comprime el croma hoja–mesa de 28–39 a 10–15 unidades; la máscara de hoja (umbral fijo de 9) desaparece (C2_01: 0,2 % de la imagen como hoja) → todo es `fn_hoja`. El Otsu en a\* ni llega a actuar. | **Mediana + ajuste automático de contraste por canal** (U2 histogramas, U3 "sal y pimienta → mediana y después Otsu"). Activado solo cuando el **histograma** indica baja exposición (p99 de luminancia < 128). | +0,5 ms/imagen (3,8 → 4,4 ms). Sin hardware. **Comprobada** (§4.2). |
| **C1_05** (0,37), C1 en general (40 % con IoU ≥ 0,5) | El desenfoque (σ = 5) mezcla la mancha con el tejido sano: aparece una franja de a\* intermedio que Otsu (2 clases) asigna a mancha → `fp_hoja`, mancha más ancha que la referencia. | **K-means k = 3 en (a\*, b\*)** dentro de la hoja (U4): sano / transición / mancha; solo el grupo de a\* más alto es mancha. | ×4,9 de tiempo (18,7 ms/imagen) y sensible a la inicialización (semilla fija). **Probada** como exploratoria (§4.3). |
| **B03** (0,31): sombra propia y proyectada | La sombra proyectada a la izquierda entra en la máscara de hoja y su a\* supera el Otsu → `fp_hoja` en bloque. El halo clorótico añade más FP. | (a) **Umbral adaptativo** en a\* o en L\* (U3: "segmentación efectiva frente a sombras"); (b) **watershed con marcadores** (U4) para separar hoja y sombra usando como marcadores el centro de la hoja y el borde de la imagen. | (a) Barato, pero el resultado depende del tamaño de ventana y habría que recalibrarlo en A. (b) Más pasos y parámetros (marcadores), coste moderado. Propuesta teórica. |
| **B05** (0,39): mancha diminuta en el borde | La mancha ocupa 0,5 % de la imagen; cualquier FP de pocos píxeles hunde el IoU. La apertura 5×5 y el área ≥ 40 px se calibraron en A, con manchas mayores. | Parámetros morfológicos por tamaño de hoja (U3, elemento estructurante proporcional) o **crecimiento de regiones** desde semillas de a\* alto (U4). | Coste nulo en tiempo; riesgo de sobreajustar a una sola imagen. Teórica. |
| **B01/B02** (hojas enrolladas) | La curvatura cambia la iluminación en la propia hoja y oculta parte de la superficie: el área visible no es el área real (el uso de severidad pierde sentido). | **Profundidad** (U6): luz estructurada o estéreo para medir la superficie real y corregir el área. | Hardware adicional (cámara estéreo o proyector IR), calibración. Solo viable en una estación de captura fija. Teórica. |
| Límite del enfoque de umbrales | En A, `fp_hoja` domina siempre (la predicción es mayor que la referencia por halo y nervios). | **Clasificador de píxeles** (U7): SVM o KNN sobre (L\*, a\*, b\*, textura) entrenado con nuestras máscaras; a más largo plazo, CNN con transfer learning. | Necesita muchas más máscaras que nuestras 15 (sesgo y sobreajuste); entrenamiento y validación por separado. Teórica. |

## 4.2 Mejora comprobada: autocontraste condicional

**Paso 1 – autocontraste a ciegas.** Primero se aplicó mediana + autocontraste por canal (percentiles 1–99) a las 25 imágenes. Resultado en los 4 casos críticos (`reports/mejoras_casos_criticos.csv`, Figura A-x `mejora_casos_criticos.png`):

| Caso | IoU antes | IoU después | Precisión antes → después | Sensibilidad antes → después | % hoja detectada |
|---|---|---|---|---|---|
| B03 | 0,312 | 0,389 | 0,36 → 0,45 | 0,72 → 0,74 | 64,9 → 63,7 |
| C1_05 | 0,375 | 0,421 | 0,38 → 0,47 | 0,95 → 0,79 | 66,4 → 63,8 |
| C2_01 | 0,000 | **0,642** | 0 → 0,69 | 0 → 0,91 | 0,2 → 50,3 |
| C2_03 | 0,000 | **0,402** | 0 → 0,58 | 0 → 0,57 | 10,0 → 59,0 |
| **Media** | 0,172 | **0,463** | | | |

C2 pasa de IoU medio 0,11 (0 % con IoU ≥ 0,5) a 0,62 (80 %): la máscara de hoja reaparece porque el estiramiento por canal devuelve el croma.

**Nuevos problemas que introduce** (`mejora_problemas_nuevos.png`). En imágenes bien expuestas el autocontraste por canal actúa como un balance de blancos que nadie ha pedido:
- **C1_04: 0,42 → 0,17.** El fondo desenfocado gana croma magenta y la máscara de hoja invade la mesa (hoja 52 % → 69 %); ese fondo tiene a\* alto y se marca entero como mancha.
- **A08: 0,57 → 0,39.** El umbral de Otsu en a\* se desplaza (−13 → −20) y se pierden las manchas superiores (sensibilidad 0,93 → 0,58).
- **C1_02: 0,63 → 0,50** y **B05: 0,39 → 0,26**, por el mismo desplazamiento de umbral.
- Bloque A baja del 100 % al 90 % con IoU ≥ 0,5, y C1 de 0,50 a 0,42 de IoU medio.

**Paso 2 – hacerlo condicional.** El histograma separa sin ambigüedad las imágenes subexpuestas: p99 de luminancia tras la mediana = 50–59 en C2 y 165–210 en A, B y C1. Con el umbral en 128 (mitad del rango, no ajustado mirando el IoU) el autocontraste solo se activa en C2:

| Bloque | Base: IoU / % IoU≥0,5 | Autocontraste a ciegas | **Autocontraste condicional** |
|---|---|---|---|
| A | 0,638 / 100 % | 0,631 / 90 % | **0,638 / 100 %** |
| B | 0,496 / 60 % | 0,528 / 60 % | **0,496 / 60 %** |
| C1 | 0,496 / 40 % | 0,420 / 40 % | **0,496 / 40 %** |
| C2 | 0,110 / 0 % | 0,615 / 80 % | **0,615 / 80 %** |
| 25 imágenes | 0,476 / 60 % | 0,565 / 72 % | **0,577 / 76 %** |

Coste: 4,4 ms por imagen frente a 3,8 ms de la base (×1,13; ~230 imágenes/s en CPU). Los problemas nuevos desaparecen, pero también las pequeñas ganancias en B03 y C1_05 (vuelven a 0,31 y 0,37): media de los 4 casos críticos 0,172 → **0,433**. Es decir, el autocontraste arregla la exposición, no la sombra ni el desenfoque.

## 4.3 Mejora exploratoria: k-means en (a\*, b\*)

Sobre el autocontraste condicional se sustituyó el Otsu por k-means k = 3:
- **C1 pasa de 40 % a 100 % con IoU ≥ 0,5** (IoU medio 0,50 → 0,60; C1_05: 0,37 → 0,57). El grupo intermedio recoge la franja desenfocada.
- **Pero B baja de 60 % a 40 %** (B03: 0,31 → 0,23). La sombra proyectada de B03, ya dentro de la máscara de hoja, forma su propio grupo de a\* alto.
- Media de los 4 casos críticos 0,480 (la mejor), con 80 % de las 25 imágenes con IoU ≥ 0,5, pero a 18,7 ms por imagen (×4,9).

No lo adoptaríamos tal cual: cambia un fallo (C1) por otro (B) y la ganancia global frente al condicional es nula (IoU medio 0,576 frente a 0,577).

## 5. Conclusión: ¿producción hoy?

**No.** Con la mejora comprobada, 6 de las 25 imágenes siguen por debajo de IoU 0,5 y el IoU medio es 0,58; para estimar severidad (% de hoja dañada) eso supone errores de área del orden del doble o la mitad en hojas con sombra (B03: predicción 9,0 % de la imagen frente a 4,4 % de referencia) o con manchas diminutas (B05: 1,2 % frente a 0,5 %). El tiempo no es el problema (4 ms/imagen); la robustez sí.

Qué haría falta:
1. **Controlar la captura**, que es más barato que corregirla: iluminación difusa sin sombras proyectadas y exposición fija. Eso elimina los fallos tipo B03 y C2 en origen; el autocontraste condicional queda como red de seguridad.
2. **Máscara de hoja robusta a sombras** (watershed con marcadores o umbral adaptativo), porque es la etapa que más IoU pierde en B03 y C2.
3. **Más y mejores anotaciones.** 15 máscaras poligonales hechas a mano no bastan para calibrar ni para validar; los polígonos gruesos explican parte del `fp_hoja` sistemático en A.
4. **Validar fuera de PlantVillage.** Todas las imágenes son de laboratorio (hoja recortada sobre mesa uniforme, ver página 1). En campo, con suelo, otras hojas y luz solar, la máscara de hoja por croma frente al fondo no se sostiene; ahí la opción realista es un clasificador entrenado (SVM/CNN, U7) con datos de campo.
