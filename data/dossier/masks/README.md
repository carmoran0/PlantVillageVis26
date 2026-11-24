# Máscaras de referencia (anotación manual)

Aquí están las 15 máscaras anotadas a mano: `A01.png` … `A10.png`, `B01.png` … `B05.png`.

![Anotación de A01 en makesense.ai: un polígono por mancha con la etiqueta Mancha](../../../reports/figures/aud_anotacion_makesense.png)

- Fuente original: `labels_plantas_*.json`, la exportación **COCO JSON** de makesense.ai (polígonos, etiqueta `Mancha`). Debe haber un solo `.json` en esta carpeta.
- Los PNG se generan desde ese JSON en la sección 3.1 de `notebooks/auditoria_datos_escena.ipynb`. Para corregir una máscara: importa el JSON en makesense.ai (**Actions → Import Annotations**), edítala, vuelve a exportar en COCO, sustituye el JSON y ejecuta de nuevo el cuaderno.

- Formato: PNG binario de 256 × 256 px, con 255 = mancha y 0 = resto.
- Herramienta sugerida: [makesense.ai](https://www.makesense.ai) (polígonos), o GIMP/Krita pintando sobre una capa.
- Criterio: mancha = tejido necrótico pardo o negro (anillos concéntricos en Early blight, zona oscura irregular en Late blight). **Se excluyen** el halo clorótico amarillo, las sombras, los nervios y el fondo.
- Las imágenes C1 y C2 reutilizan la máscara de su imagen A (columna `ruta_mascara` de `../manifest.csv`).
