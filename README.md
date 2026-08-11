# Implementación de K-Means Clustering desde Cero

Un algoritmo de agrupamiento (clustering) K-Means implementado puramente en Python utilizando `pandas` y `numpy`. Este proyecto construye el algoritmo desde sus bases matemáticas sin depender de implementaciones preconstruidas de Machine Learning, brindando total transparencia en el proceso de asignación, cálculo de distancias y actualización de centroides.

## 📌 Descripción del Proyecto

El código recibe un conjunto de datos (en formato CSV), solicita al usuario el número de clústeres ($k$) y el límite de iteraciones, para luego agrupar los datos de forma iterativa. De manera automática, el sistema identifica y excluye columnas de control como `ID` y `class`, reservando esta última para realizar comparaciones posteriores contra los grupos asignados por el modelo. 

Durante el proceso, el algoritmo calcula el error global y los errores específicos de cada clúster, mostrando la evolución de la convergencia del modelo.

## 🎯 ¿Por qué se hizo?

Este proyecto fue desarrollado con el objetivo de:
* **Comprender la arquitectura interna ("Caja Blanca"):** Al programar el cálculo de distancias y las iteraciones de forma manual, se obtiene una visión profunda de las bases algorítmicas del machine learning y la modelación computacional.
* **Flexibilidad en métricas de distancia:** Permite escalar la lógica para implementar funciones de disimilitud personalizadas que se adapten a datos numéricos, nominales y binarios simétricos/asimétricos en un mismo flujo de trabajo.
* **Control total del flujo de datos:** Facilita la extracción de métricas intermedias (como la sumatoria de errores en cada iteración) para análisis estadísticos detallados.

## ⚙️ Cómo Funciona

El flujo de ejecución consta de 5 etapas modulares principales:

1. **Lectura e Inicialización (`read_file_initial_values`, `initialize_centroids`):**
   Carga el archivo CSV, formatea las columnas y genera las coordenadas iniciales de los centroides de forma aleatoria dentro de los rangos (mínimo y máximo) de cada característica numérica.

2. **Cálculo de Disimilitud (`dissimilarity`):**
   Calcula la distancia entre los puntos y los centroides utilizando una métrica de disimilitud normalizada. En el caso de los datos numéricos, la diferencia absoluta se divide por el rango de la variable $(max - min)$, evitando que las características con mayor escala dominen la clasificación.

3. **Asignación a Grupos (`calculate_distance_and_assign`):**
   Itera sobre cada instancia, calcula la sumatoria de disimilitudes al cuadrado respecto a todos los centroides, y asigna el punto al clúster que presente la distancia mínima.

4. **Actualización de Centroides (`update_centroids`):**
   Recalcula la posición de cada centroide obteniendo la media (promedio) de todos los puntos de datos que acaban de ser asignados a ese grupo.

5. **Criterios de Parada (`K_means`):**
   El bucle principal evalúa en cada ciclo si se ha alcanzado el límite máximo de iteraciones ingresado por el usuario o si se logró la **convergencia lógica** (el algoritmo se detiene de forma anticipada si tras 10 comprobaciones las asignaciones de los puntos a los clústeres no han cambiado).

## ⚖️ Pros y Contras

### ✅ Pros
* **Modularidad:** El código está fuertemente dividido en funciones de propósito específico, lo que cumple con principios de arquitectura limpia y facilita la mantenibilidad o integración de nuevas características.
* **Transparencia Total:** Permite inspeccionar qué sucede exactamente en el espacio de características en cada paso de iteración, ideal para depuración y estudio.
* **Adaptabilidad a Tipos de Datos:** Prepara el terreno (mediante diccionarios de tipos) para soportar variables categóricas o binarias con métricas matemáticas correctas en lugar de forzarlas como continuas.

### ❌ Contras
* **Eficiencia Computacional:** Debido al uso intensivo de bucles anidados (`for`) nativos en Python para iterar sobre instancias, centroides y características, el tiempo de procesamiento puede ser alto en conjuntos de datos masivos. No está optimizado vectorialmente al 100%.
* **Inicialización Aleatoria Simple:** No implementa el método `K-Means++` para la inicialización, lo que en algunos escenarios puede hacer que el modelo converja en óptimos locales dependiendo de la semilla aleatoria inicial.

## 🚀 Uso y Ejecución

**Requisitos previos:**
* Python 3.x
* Librerías: `numpy`, `pandas`

**Pasos de ejecución:**
1. Clona el repositorio.
2. Asegúrate de tener tu dataset (ej. `iris_clasif_completo.csv`) en el mismo entorno o directorio referenciado (`/content/`).
3. Ejecuta el script principal.
4. Ingresa los parámetros interactivos cuando se soliciten por consola:
   * Nombre del archivo CSV.
   * Número de clústeres (ej. `3`).
   * Límite de iteraciones máximas (ej. `500`).

El programa imprimirá un resumen del error por clúster, el error global final y desplegará un DataFrame (tabla) comparando los grupos asignados matemáticamente contra las etiquetas reales (`class`) de tu dataset.
README.md
Mostrando README.md.