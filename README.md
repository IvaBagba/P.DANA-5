# Práctica DANA · Equipo 5

Laboratorio de redes neuronales para detectar niveles de agua peligrosos en imágenes de una cámara fija.

## Preparación

1. Crea un entorno virtual con Python 3.11 e instala las dependencias con `python -m pip install -r requirements.txt`.
2. Desde la raíz del repositorio, abre Jupyter con `jupyter lab` y entra en `notebooks/practica_dana.ipynb`.
3. Ejecuta la primera celda de código. Extrae `datos/RAIN_DATA_ligero.zip` en `datos/RAIN_DATA_ligero/` y reutiliza la carpeta en ejecuciones posteriores.

## Archivos de trabajo

| Ruta | Contenido |
| --- | --- |
| `datos/README.md` | Estructura y particularidades de los datos adjuntos |
| `notebooks/practica_dana.ipynb` | Plantilla del cuaderno para los seis experimentos y la calibración |
| `resultados/tabla_resumen.csv` | Una fila por variante con errores y épocas |
| `informe/informe.md` | Propuesta para el centro de emergencias y respuestas |
| `informe/exposicion.md` | Guion para la exposición del grupo |

Separa validación y calibración desde `train`. Decide el modelo con validación y el umbral con calibración. Al final, evalúa en `test` las variantes ya fijadas y el modelo con el umbral calibrado. El cuaderno y el informe son plantillas pendientes de completar.
