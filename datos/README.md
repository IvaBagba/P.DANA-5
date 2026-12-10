# Datos

El ZIP compartido se guarda aquí como `RAIN_DATA_ligero.zip`. La primera celda del cuaderno lo extrae en `RAIN_DATA_ligero/`. Dentro están:

| Ruta | Contenido del ZIP adjunto |
| --- | --- |
| `train/` | 4.800 JPG |
| `train_sintetico/` | 2.100 JPG sintéticos |
| `test/` | 1.200 JPG |
| `metadatos.csv` | Clase, fecha, condición nocturna y campo `copia_de_train` |
| `metadatos_sinteticos.csv` | Tipo de generación y origen de las imágenes sintéticas |
| `generar_sinteticos.py` | Script suministrado con el ZIP |

El enunciado indica 6.600 imágenes de entrenamiento. Usa las cifras verificadas del ZIP en el informe y detalla qué subconjunto utilizas. En test hay 176 imágenes marcadas como copias de train. Documenta el solapamiento y evalúa también el subconjunto sin esas marcas al final.

Fuente indicada en el enunciado: Tsai, Cheng-Hsiung (2020), Harvard Dataverse, DOI [10.7910/DVN/8FDC7P](https://doi.org/10.7910/DVN/8FDC7P).
