# Máscaras de referencia (anotación manual)

Aquí van las 15 máscaras anotadas a mano: `A01.png` … `A10.png`, `B01.png` … `B05.png`.

- Formato: PNG binario de 256 × 256 px, con 255 = mancha y 0 = resto.
- Herramienta sugerida: [makesense.ai](https://www.makesense.ai) (polígonos), o GIMP/Krita pintando sobre una capa.
- Criterio: mancha = tejido necrótico pardo o negro (anillos concéntricos en Early blight, zona oscura irregular en Late blight). **Se excluyen** el halo clorótico amarillo, las sombras, los nervios y el fondo.
- Las imágenes C1 y C2 reutilizan la máscara de su imagen A (columna `ruta_mascara` de `../manifest.csv`).
