# Predicción con Modelo Autorregresivo bajo técnicas IA CNN 1D/ RNN / TRANSFORMER


📱 ## Objetivo

- Predecir el siguiente valor de una secuencia usando CNN 1D, RNN y  Transformer.

- Desarrollar un modelo que logre capturar la estacionalidad anual y las variaciones a corto plazo presentes en la serie.

---

## Planteamiento de la solución

- 1.	Pre-procesar los datos: carga, limpieza y normalización.
- 2.	Construcción de ventanas de entrada (sliding windows) que permitan aplicar la auto regresión sobre secuencias históricas.
- 3.	Entrenar tres modelos de deep learning autorregresivos: CNN 1D, RNN (LSTM, GRU) y Transformer autorregresivo.
- 4.	Comparar los modelos mediante métricas de error (MAE, RMSE, MAPE).
- 5.	Analizar gráficamente los pronósticos frente a los valores reales.

---

## 📊 Resultados

- Los modelos autorregresivos basados en deep learning logran capturar patrones de variación en la serie temporal de temperaturas mínimas.
- CNN 1D es útil para patrones locales y predicciones rápidas.
- RNN (LSTM/GRU) presentan mejor desempeño en dependencias de mediano plazo.
- Transformers permiten capturar dependencias globales y estacionales con mayor robustez.
- La comparación de métricas evidenció las fortalezas y limitaciones de cada arquitectura en el forecasting de series temporales.
