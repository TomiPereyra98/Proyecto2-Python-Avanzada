# Proyecto 2: Procesamiento de Imágenes y Regresión con Python

## Integrantes
* [Tomás Pereyra]
* [Escobar Alan ]
* [Marin Emanuel Sebastián Horacio]

---

## Parte 1: FotoApp
Aplicación de consola para procesar imágenes utilizando **Pillow**, **OpenCV** y **Skimage**.
(Ver código en `fotoapp.py` y `fotoapp_testdev.ipynb`)

![Diagrama de Flujo - Locker](https://github.com/user-attachments/assets/f8937aef-718c-4faa-9687-1db2e8929410)

---

## Parte 2: Análisis de Regresión Lineal (Precios de Viviendas)

Se entrenó un modelo de Regresión Lineal Múltiple para predecir el precio de propiedades basándonos en características físicas como pies cuadrados, cantidad de baños, habitaciones, etc.

### 1. Desempeño del Modelo
El modelo demostró un desempeño sólido:
* **R² (Coeficiente de Determinación) en Test:** `0.707` (71%).
* **MAE (Error Absoluto Medio):** `28,389 USD`.

**Análisis:** El modelo logra explicar el **71% de la variación de los precios**, lo cual es un resultado muy bueno para el mercado inmobiliario. El error promedio de 28k es aceptable considerando que el valor promedio de las propiedades en el dataset ronda los 178k.

### 2. Variables más Influyentes
Al analizar los coeficientes del modelo con los datos estandarizados, identificamos qué factores pesan más:

1.  **`pies_cuadrados_casa` (+42,422):** Es la variable dominante. El tamaño de la propiedad es el mayor predictor del precio.
2.  **`num_coches_garaje` (+13,622) y `pies_cuadrados_garaje` (+11,121):** Las comodidades de estacionamiento son el segundo factor más fuerte.

**Nota sobre coeficientes negativos:**
Observamos que `num_habitaciones` y `num_cocinas` tienen coeficientes negativos. Esto se debe a la **multicolinealidad** con el tamaño total. Si dos casas tienen los mismos pies cuadrados totales, la que tiene *más* habitaciones implica que estas son más pequeñas, restando valor percibido a la propiedad.

### 3. Evaluación de Features
Las features seleccionadas fueron buenas predictoras (logrando un 71% de precisión). Sin embargo, para reducir el margen de error restante, sería ideal incorporar variables externas al edificio, como la **ubicación (barrio)** o la **antigüedad** de la construcción.

### 4. Estabilidad del Modelo (Train vs Test)
Comparando los resultados:
* **R² Entrenamiento:** 0.7129
* **R² Test:** 0.7073

La diferencia es menor a 0.01. Esto confirma que el modelo es **estable** y no sufre de **Overfitting** (sobreajuste), siendo capaz de generalizar correctamente con datos nuevos.
