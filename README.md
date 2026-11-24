# PlantVillageVis26

Proyecto final de *Auditoría Visual y Diagnóstico Crítico de Sistemas de Visión Artificial*. La guía está en `Proyecto Final Auditoría y Diagnóstico.md`.

- **Dataset:** PlantVillage, solo patata (Early blight, Late blight y healthy).
- **Ruta B** (visión clásica): segmentación de manchas evaluada con IoU.

## Estructura

```
notebooks/
  auditoria_datos_escena.ipynb   descarga, exploración del dataset, dossier, Bloque C y análisis de escena
data/
  raw/            (no versionado) dataset descargado
  dossier/        A/ y B/ (15 imágenes elegidas a mano), C1/ y C2/ (generadas), masks/, manifest.csv
reports/          CSV y figuras que genera el cuaderno
docs/             borradores para la memoria
```

## Cómo ejecutarlo

```bash
python -m venv .venv
.venv/Scripts/pip install -r requirements.txt     # Linux/Mac: .venv/bin/pip
```

Ejecuta `notebooks/auditoria_datos_escena.ipynb`. La primera vez descarga el dataset con `kagglehub` (~818 MB, se guarda en la caché del usuario) y copia solo la patata a `data/raw/potato/`, que está en `.gitignore`.
Si Kaggle pide login, usa tu propio `kaggle.json`. Nunca lo subas al repo.

## Qué se versiona y qué no

- **No se versiona** el dataset completo.
- **Sí se versiona** el dossier de 25 imágenes, para que todo el equipo trabaje con los mismos píxeles:
  - A y B, copiadas byte a byte del original. La selección se hizo a mano y está justificada en `data/dossier/manifest.csv`.
  - C1 y C2, en PNG.
  - Las máscaras y el `manifest.csv`.

## Estado

- [x] Dossier de 25 imágenes y `manifest.csv`
- [x] Bloque C verificado píxel a píxel
- [x] Exploración del dataset y análisis de escena; borrador de la página 1 en `docs/auditoria_pagina1.md`
- [x] 15 máscaras de manchas anotadas a mano en makesense.ai (130 polígonos), convertidas a PNG en el cuaderno

Fuente de los datos: PlantVillage (Hughes & Salathé, 2015), vía Kaggle `mohitsingh1804/plantvillage`. Uso académico.
