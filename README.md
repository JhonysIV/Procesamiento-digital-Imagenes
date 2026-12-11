# Sistema de monitoreo vehicular y detección de placas

Proyecto final del curso **Procesamiento Digital de Imágenes** de la Universidad Nacional de Colombia, sede Manizales.

El sistema identifica matrículas vehiculares inclinadas mediante visión por computador y reconoce sus caracteres. Está orientado a puestos de control vial, donde puede ayudar a detectar un vehículo antes de que llegue al punto de revisión y facilitar una atención selectiva.

## Integrantes

- Juan Diego Restrepo Hernández
- Santiago Galeano Castaño
- Luis Fernando Gamba Bedoya
- Joel Americo Lopez Valdez

**Grupo 6**

## Objetivo

Reducir la dependencia de la inspección manual y anticipar la información sobre una matrícula mediante un flujo de cómputo en el borde:

```text
Cámara o imagen
    -> Detección YOLOv8n-OBB
    -> Extracción y normalización del recorte
    -> PDI y corrección de perspectiva
    -> Reconocimiento EasyOCR
    -> Matrícula reconocida
```

## Funcionalidades

- Detecta matrículas mediante cajas orientadas para manejar placas inclinadas.
- Corrige la perspectiva y prepara el recorte con técnicas de PDI.
- Reconoce caracteres con EasyOCR y valida el resultado según el formato colombiano.
- Permite ajustar el umbral de confianza de YOLO.
- Evalúa la precisión de la detección, el error por carácter (CER) y el rendimiento OCR.
- Incluye gráficas interactivas de entrenamiento, métricas y auditoría del conjunto de datos.
- Permite cargar otro modelo `.pt`, un `results.csv` o lotes de imágenes de prueba.

La interfaz del notebook contiene tres pestañas:

1. **Inferencia en vivo:** carga o pega una fotografía y presiona **Detectar y Reconocer**.
2. **Métricas y gráficas:** consulta los resultados de YOLO y ejecuta benchmarks OCR.
3. **Auditoría del dataset:** muestra la depuración de datos y la bitácora técnica.

## Arquitectura

- **Detector:** YOLOv8n-OBB.
- **Procesamiento de imagen:** OpenCV, CLAHE y umbralización Otsu.
- **OCR:** EasyOCR con búsqueda por beam y normalización posicional.
- **Interfaz:** Gradio.
- **Visualización:** Plotly.
- **Datos y métricas:** Pandas y NumPy.

El sistema se desarrolla con un modelo orientado a cómputo en el borde. El notebook contempla una exportación futura mediante ExecuTorch y XNNPACK, pero esta medición todavía no está cerrada.

## Dataset

Se utilizó **Placas Colombia v1**:

| Etapa | Imágenes | Matrículas |
|---|---:|---:|
| Inicial | 1.106 | - |
| Depuradas | 1.052 | 1.335 |
| Entrenamiento | 835 | - |
| Validación | 107 | - |
| Prueba | 110 | 112 |

La depuración incluyó la eliminación de duplicados, imágenes con datos inconsistentes y correcciones geométricas sobre anotaciones OBB.

## Resultados reportados

Configuración registrada:

- 50 épocas.
- Tamaño de entrada 640 × 640.
- Batch size 8.
- Optimizador AdamW.
- Hardware de entrenamiento reportado: NVIDIA Tesla T4.
- Latencia de inferencia YOLO reportada: 6,265 ms.

| Métrica | Validación | Prueba |
|---|---:|---:|
| Precision | 99,10 % | 99,93 % |
| Recall | 100 % | 100 % |
| F1-Score | 99,55 % | 99,97 % |
| mAP50 | 100 % | 100 % |
| mAP50-95 | 94,50 % | 93,22 % |

> Las curvas originales pueden cargarse mediante `results.csv`. Si no se proporciona, el notebook reconstruye una trayectoria coherente con los resultados documentados.

> La muestra OCR base incluida es limitada y no demuestra por sí sola la exactitud global del modelo. Debe ejecutarse un benchmark con un conjunto representativo y sus etiquetas reales para evaluar robustamente Accuracy y CER.

## Archivos del proyecto

```text
.
├── Deteccion_Matriculas.ipynb
├── Presentacion_Monitoreo_Vehicular_Grupo6_Actualizada.pptx
├── best.pt
└── README.md
```

## Ejecución

### Google Colab

1. Abra `Deteccion_Matriculas.ipynb` en Google Colab.
2. Ejecute las celdas en orden.
3. El notebook instala las dependencias faltantes automáticamente.
4. Si `best.pt` no está disponible, suba el archivo de pesos o utilice el peso incluido en el proyecto.
5. Al finalizar, abra el enlace público generado por Gradio.

El notebook admite un archivo de entrega comprimido o rutas locales a los artefactos.

### Ejecución local

Requisitos recomendados:

- Python 3.10 o superior.
- `best.pt` en la raíz del proyecto.
- Conexión a Internet para instalar paquetes y descargar los recursos de EasyOCR la primera vez.
- Opcional: GPU compatible con CUDA.

Instale las dependencias principales:

```bash
pip install ultralytics easyocr gradio plotly opencv-python-headless pandas pillow numpy torch
```

Ejecute el notebook con Jupyter o VS Code:

```bash
jupyter notebook Deteccion_Matriculas.ipynb
```

El notebook verificará que el modelo cargado sea una tarea **YOLOv8-OBB** antes de iniciar la interfaz.

## Uso

1. Cargue una fotografía o pegue una imagen en la pestaña de inferencia.
2. Ajuste el umbral de confianza si es necesario.
3. Presione **Detectar y Reconocer**.
4. Revise la matrícula, la confianza YOLO/OCR y el recorte generado.
5. Consulte la pestaña de auditoría OCR y métricas para repetir evaluaciones con datos de prueba.

## Limitaciones y trabajo pendiente

- Validar OCR sobre un conjunto amplio de matrículas con ground truth.
- Medir el tamaño, la memoria y la latencia de un `.pte` generado con ExecuTorch.
- Comparar el modelo exportado y el modelo `.pt` en el mismo dispositivo y bajo las mismas condiciones.
- Ampliar las pruebas a diferentes ángulos, iluminación, movimiento y condiciones climáticas.
- Incorporar una fuente de datos de novedades o alertas vehiculares si el sistema pasará a producción.
