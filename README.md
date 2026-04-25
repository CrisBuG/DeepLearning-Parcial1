# DeepLearning-Parcial1
Red neuronal MLP para clasificación – Evaluación Parcial 1 DLY0100

# DeepLearning-Parcial1

Red neuronal MLP para clasificación – Evaluación Parcial 1 DLY0100  
**Dataset utilizado:** Wine (reconocimiento de variedades de vino)

---

##  Descripción

Este repositorio contiene la implementación de una red neuronal artificial multicapa (MLP) para un problema de clasificación, desarrollada como parte de la primera evaluación parcial de la asignatura **Fundamentos de Deep Learning**.
Se utiliza el conjunto de datos **Wine** de `sklearn.datasets`, aplicando técnicas de preprocesamiento, ajuste de hiperparámetros y evaluación con métricas como accuracy, precision, recall y F1-score.

---

## Cómo ejecutar el proyecto

1. **Abrir en Google Colab**  
   Sube el archivo `parcial1.ipynb` a Google Colab, o simplemente arrastra el archivo al entorno de Colab.

2. **Ejecutar las celdas en orden**  
   El cuaderno está diseñado para ejecutarse secuencialmente:
   - Carga de datos y preprocesamiento
   - Definición del modelo MLP
   - Entrenamiento con experimentos controlados
   - Evaluación y métricas
   - ocupando el data de Wine y adam
   No se requiere configuración adicional; las dependencias se instalan automáticamente desde el cuaderno si es necesario.

3. **Dependencias principales**  
   El proyecto utiliza las siguientes bibliotecas de Python (ya disponibles en Colab):
   - `tensorflow` / `keras`
   - `scikit-learn`
   - `matplotlib` y `seaborn`
   - `numpy`, `pandas`

   Si decides ejecutarlo localmente, instala los requisitos con:
   ```bash
   pip install tensorflow scikit-learn matplotlib seaborn numpy pandas
   ```

---

##  Estructura del repositorio

- `parcial1.ipynb` → Cuaderno Jupyter con todo el desarrollo, análisis y conclusiones.
- `README.md` → Instrucciones y descripción del proyecto.

---

##  Resultados y presentación

Los resultados completos, incluyendo gráficos comparativos, tablas de métricas y justificación de decisiones, se encuentran dentro del cuaderno.  
La presentación oral se basará en los mismos hallazgos.

---

*Desarrollado por Cristobal Bueno Gomez
