# MOVIE_ML

## Descripción
MOVIE_ML es un sistema de recomendación de películas construido sobre el dataset de TMDB. Implementa técnicas de Machine Learning para generar recomendaciones basadas en el contenido de las películas (metadata).

## Dataset
Fuente: https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata

Contiene:
- Título
- Géneros
- Reparto y equipo
- Keywords
- Sinopsis (overview)
- Popularidad y ratings

## Objetivos
- Limpiar y transformar datos estructurados (JSON-like)
- Construir features relevantes a partir de metadata
- Implementar recomendación basada en contenido
- Escalar hacia enfoques híbridos (futuro)

## Stack
- Python
- Pandas / NumPy
- Scikit-learn

## Enfoque
1. Preprocesamiento de datos (parsing de columnas JSON)
2. Ingeniería de features (genres, keywords, cast → tags)
3. Vectorización de texto (TF-IDF / CountVectorizer)
4. Cálculo de similitud (cosine similarity)
5. Generación de recomendaciones Top-N
