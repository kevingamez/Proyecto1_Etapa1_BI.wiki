# Introducción
## Descripción del proyecto
La Analítica de Textos es un campo interdisciplinario que busca extraer conocimiento a partir de grandes cantidades de texto de forma automatizada. Su aplicación puede ser muy útil en diversas áreas, como la categorización de documentos, análisis de sentimientos/opiniones, filtrado de documentos, entre otros. En este proyecto, se aborda la categorización de comentarios de películas en español en las categorías de positivo y negativo utilizando técnicas de Analítica de Textos.
## Objetivos del proyecto
El objetivo principal de este proyecto es fortalecer las competencias necesarias para aplicar efectivamente la metodología de Analítica de Textos en la construcción de soluciones analíticas alineadas con los objetivos del negocio. Además, se busca interactuar con un grupo interdisciplinario para validar y mejorar la calidad de la solución analítica planteada. Específicamente, se busca aplicar las técnicas de Analítica de Textos para la categorización de comentarios de películas en español en las categorías de positivo y negativo.
## Descripción de los datos
Se evaluaron diferentes características de una tabla de datos con reseñas de películas, incluyendo su tamaño, disposición y valores. Se identificó una columna que no aportaba información y se ajustó la carga de datos para ignorarla. Se utilizó la librería pandas_profiling para obtener estadísticas de los textos y se encontró que la longitud de los comentarios sigue una distribución normal, lo que indica que cada reseña tiene suficiente información para que el modelo a implementar pueda inferir si la reseña es positiva o negativa. También se identificó una alta frecuencia de palabras que no aportan información y la presencia de caracteres no alfanuméricos en las reseñas, lo que es importante para la limpieza de datos. Se concluyó que la calidad de los datos en términos generales es buena, pero se detectaron dos entradas duplicadas y algunas reseñas escritas en inglés que deberán ser tratadas en la siguiente sección.

#  Entendimiento del negocio y enfoque analítico

# Preparación de los datos

El preprocesamiento de los datos se enfocó en transformar las reseñas de películas en datos estructurados para entrenar un modelo de aprendizaje automático. Se eliminaron entradas repetidas y en inglés, y se aplicó tokenización, normalización y lematización con la librería Stanza para agrupar las palabras con un significado similar. Se eliminaron palabras que no aportan información, se eliminaron signos de puntuación y símbolos no alfanuméricos, pero se mantuvieron las tildes en las palabras, ya que son importantes para determinar su significado en español. Se usó la librería num2words para reemplazar los números por su representación en texto y se utilizó vector-embedding con la librería sci-kit learn para codificar cada palabra como un vector en un espacio vectorial, considerando la frecuencia relativa con la que aparecen las palabras en las reseñas, y se construyó una matriz numérica para representar los textos.
# Análisis de sentimientos

# Visualización de resultados

# Conclusiones
# Referencias