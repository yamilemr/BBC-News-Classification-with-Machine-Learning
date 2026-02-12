# **Clasificación de Noticias de la BBC con Algoritmos de Aprendizaje Automático**

En este proyecto se analiza un dataset obtenido de [Kaggle](https://www.kaggle.com/datasets/hgultekin/bbcnewsarchive), el cual contiene noticias de la BBC. El conjunto de datos está compuesto por artículos de noticias en inglés, cada uno asociado a una de las categorías `business`, `entertainment`, `politics`, `sport` o `tech`.

El dataset se utiliza para entrenar y evaluar modelos de aprendizaje automático enfocados en tareas de clasificación, sirviendo como base para experimentos de procesamiento de lenguaje natural (NLP) y análisis de contenido.

Este proyecto se realizó en la materia *Minería de Texto* impartida en la Licenciatura en Inteligencia Artificial de la UAEM, durante el semestre Agosto-Diciembre 2024.

## Archivos Disponibles
- `classification_bbc_news.ipynb`: Jupyter Notebook con el desarrollo completo del proyecto.
- `bbc-news-data.csv`: Conjunto de datos en formato CSV.

## Estructura del Proyecto
1. Carga y exploración de los datos.
2. Separación de los datos en entrenamiento (80%) y prueba(20%) utilizando una división estratificada.
3. Vectorización del texto mediante TF-IDF.
4. Entrenamiento y evaluación de los modelos `MultinomialNB`, `SVC` y `LogisticRegression`.

## Resultados
|                        | Accuracy train | Accuracy test | 
|          :---          |      :---      |      :---     | 
| **MultinomialNB**      |     0.9888     |     0.9753    |
| **SVC**                |     1.0000     |     0.9865    | 
| **LogisticRegression** |     0.9972     |     0.9843    |

## Hallazgos Clave
- El uso de TF-IDF permitió que todos los modelos superaran el 97% de precisión, confirmando que las palabras más relevantes de cada noticia ayudan a identificar correctamente su categoría.
- La categoría `sport` fue la más fácil de clasificar para todos los modelos, seguida por `tech`. Esto indica que emplean un vocabulario muy específico que rara vez coincide con otras categorías.
- Los errores más frecuentes fueron entre `business` y `politics`, posiblemente porque abordan asuntos que suelen estar estrechamente relacionados.
- La **Regresión Logística** demostró ser el modelo con mejor balance entre las métricas de train y test, indicando una generalización óptima sin signos de sobreajuste.

## Contacto
LinkedIn: [@yamilemontecinos](https://www.linkedin.com/in/yamilemontecinos/)  
Correo electrónico: yamile.montecinos@uaem.edu.mx  