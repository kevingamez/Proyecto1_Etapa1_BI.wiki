# Introducción
## Descripción del proyecto
La Analítica de Textos es un campo interdisciplinario que busca extraer conocimiento a partir de grandes cantidades de texto de forma automatizada. Su aplicación puede ser muy útil en diversas áreas, como la categorización de documentos, análisis de sentimientos/opiniones, filtrado de documentos, entre otros. En este proyecto, se aborda la categorización de comentarios de películas en español en las categorías de positivo y negativo utilizando técnicas de Analítica de Textos.
## Objetivos del proyecto
El objetivo principal de este proyecto es fortalecer las competencias necesarias para aplicar efectivamente la metodología de Analítica de Textos en la construcción de soluciones analíticas alineadas con los objetivos del negocio. Además, se busca interactuar con un grupo interdisciplinario para validar y mejorar la calidad de la solución analítica planteada. Específicamente, se busca aplicar las técnicas de Analítica de Textos para la categorización de comentarios de películas en español en las categorías de positivo y negativo.
## Descripción de los datos
Se evaluaron diferentes características de una tabla de datos con reseñas de películas, incluyendo su tamaño, disposición y valores. Se identificó una columna que no aportaba información y se ajustó la carga de datos para ignorarla. Se utilizó la librería pandas_profiling para obtener estadísticas de los textos y se encontró que la longitud de los comentarios sigue una distribución normal, lo que indica que cada reseña tiene suficiente información para que el modelo a implementar pueda inferir si la reseña es positiva o negativa. También se identificó una alta frecuencia de palabras que no aportan información y la presencia de caracteres no alfanuméricos en las reseñas, lo que es importante para la limpieza de datos. Se concluyó que la calidad de los datos en términos generales es buena, pero se detectaron dos entradas duplicadas y algunas reseñas escritas en inglés que deberán ser tratadas en la siguiente sección.

# Preparación de los datos
Se prepararon los datos de las reseñas de películas para poder utilizarlos en un modelo de aprendizaje automático. Se solucionaron problemas de unicidad y entradas en otros idiomas. Se eliminaron palabras que no aportaban información y se tokenizaron y lematizaron los textos. Se eliminaron signos de puntuación y palabras que no eran valiosas para el análisis de sentimientos. Además, se utilizaron técnicas de vector-embedding para codificar cada palabra como un vector y construir una matriz numérica que representara las reseñas. Todo esto se hizo para poder entrenar un modelo de análisis de sentimientos.

# Análisis de sentimientos

# Visualización de resultados
# Conclusiones
# Referencias