# 🎬 The Funky Films – Filtrado de Reseñas Falsas con Procesamiento de Lenguaje Natural (NLP)

Proyecto de clasificación de texto para detectar **reseñas falsas o manipuladas** en la plataforma de películas *The Funky Films*, utilizando técnicas de **procesamiento de lenguaje natural (NLP)** y **aprendizaje automático**.

---

## 🎯 Objetivo
Desarrollar un modelo que clasifique reseñas como **auténticas o falsas**, ayudando a mejorar la confiabilidad del sistema de calificaciones y la experiencia de los usuarios.

---

## Descripción del proyecto
El análisis se centra en el contenido textual de las reseñas.  
Se realizó un preprocesamiento completo del texto (limpieza, tokenización, lematización y vectorización con TF-IDF), para así poder crear y optimizar el modelo.

---

## Tecnologías utilizadas
- **Python**
- **Pandas**, **NumPy**
- **Scikit-learn**
- **NLTK**
- **TF-IDF Vectorizer**
- **Logistic Regression**
- **Matplotlib**, **Seaborn**

---

## Proceso
1. **Limpieza de datos** – Eliminación de duplicados, stopwords y símbolos.  
2. **Preprocesamiento de texto** – Tokenización y lematización.  
3. **Vectorización** – Representación TF-IDF para transformar texto a formato numérico.  
4. **Entrenamiento del modelo** – Clasificador *Logistic Regression*.  
5. **Evaluación** – Medición de precisión, recall y F1-score.

---

## Resultados
- Modelo final: **Logistic Regression con TF-IDF**  
- Métrica principal: **F1-score = 0.91**  
- Alta precisión en la detección de reseñas fraudulentas o manipuladas.
