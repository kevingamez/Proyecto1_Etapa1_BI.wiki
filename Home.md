# Introducción
## Descripción del proyecto
La Analítica de Textos es un campo interdisciplinario que busca extraer conocimiento a partir de grandes cantidades de texto de forma automatizada. Su aplicación puede ser muy útil en diversas áreas, como la categorización de documentos, análisis de sentimientos/opiniones, filtrado de documentos, entre otros. En este proyecto, se aborda la categorización de comentarios de películas en español en las categorías de positivo y negativo utilizando técnicas de Analítica de Textos.

## Objetivos del proyecto
El objetivo principal de este proyecto es fortalecer las competencias necesarias para aplicar efectivamente la metodología de Analítica de Textos en la construcción de soluciones analíticas alineadas con los objetivos del negocio. Además, se busca interactuar con un grupo interdisciplinario para validar y mejorar la calidad de la solución analítica planteada. Específicamente, se busca aplicar las técnicas de Analítica de Textos para la categorización de comentarios de películas en español en las categorías de positivo y negativo.
# Entendimiento del negocio y enfoque analítico
|  |  |
| ------------ | ------------ |
|  Oportunidad/problema Negocio  |  La comunicación y retroalimentación del cliente son importantes para cualquier empresa y la analítica de textos es una herramienta útil para procesar grandes cantidades de comentarios. En este caso, se utilizará el análisis de sentimientos para determinar si las reseñas de ciertas películas son positivas o negativas. La implementación de estas herramientas permite a la empresa tomar decisiones más fundamentadas y acertadas, como identificar y gestionar quejas rápidamente, mantener las películas más importantes y decidir qué productos o líneas de negocio pueden dejar de ofrecer sin afectar a los clientes. |
| Enfoque analítico  | Con este proyecto se pretende realizar predicciones categóricas (positivo/negativo) mediante el procesamiento del lenguaje natural (reseñas). Lo anterior mediante el modelamiento de algoritmos de machine learning de tipo supervisado.  |
| Organización y rol dentro de ella que se beneficia con la oportunidad definida  | La implementación de herramientas de análisis de sentimientos para procesar la retroalimentación de los clientes puede ser beneficiosa para empresas de cualquier industria, permitiendo entender tanto lo que se está haciendo bien como lo que se puede mejorar. Entre más grande sea la empresa o más datos se deseen analizar, mayores serían las ventajas de escalamiento que tendría el procesamiento automático. En el caso de reseñas de películas, las personas y entidades que trabajan en la industria del cine podrían beneficiarse al obtener información valiosa para tomar decisiones fundamentadas en cuanto a la producción, distribución y exhibición de películas. Además, los clientes también se beneficiarían al recibir un contenido más acorde a sus gustos.  |
|  Técnicas y algoritmos a utilizar |  Usaremos los algoritmos de Logistic Regression, Random Forest y Multinomial Naive Bayes. Esto se debe a que estos algoritmos nos permiten predecir la categoría a la que un elemento pertenecerá basándonos en una serie de entradas, las cuales en este caso son los textos de las reseñas  |



# Entendimiento y preparación de los datos

## Descripción de los datos
Se evaluaron diferentes características de una tabla de datos con reseñas de películas, incluyendo su tamaño, disposición y valores. Se identificó una columna que no aportaba información y se ajustó la carga de datos para ignorarla. Se utilizó la librería pandas_profiling para obtener estadísticas de los textos y se encontró que la longitud de los comentarios sigue una distribución normal, lo que indica que cada reseña tiene suficiente información para que el modelo a implementar pueda inferir si la reseña es positiva o negativa. También se identificó una alta frecuencia de palabras que no aportan información y la presencia de caracteres no alfanuméricos en las reseñas, lo que es importante para la limpieza de datos. Se concluyó que la calidad de los datos en términos generales es buena, pero se detectaron dos entradas duplicadas y algunas reseñas escritas en inglés que deberán ser tratadas en la siguiente sección.

## Preprocesamiento
El preprocesamiento de los datos se enfocó en transformar las reseñas de películas en datos estructurados para entrenar un modelo de aprendizaje automático. Se eliminaron entradas repetidas y en inglés, y se aplicó tokenización, normalización y lematización con la librería Stanza para agrupar las palabras con un significado similar. Se eliminaron palabras que no aportan información, se eliminaron signos de puntuación y símbolos no alfanuméricos, pero se mantuvieron las tildes en las palabras, ya que son importantes para determinar su significado en español. Se usó la librería num2words para reemplazar los números por su representación en texto y se utilizó vector-embedding con la librería sci-kit learn para codificar cada palabra como un vector en un espacio vectorial, considerando la frecuencia relativa con la que aparecen las palabras en las reseñas, y se construyó una matriz numérica para representar los textos.
# Modelado y evaluación
En esta fase se implementaron tres algoritmos diferentes para generar el modelo de clasificación. Estos tres algoritmos fueron medidos bajo las mismas métricas y se tomó el modelo con mejores resultados para presentar al cliente; las métricas utilizadas son las siguientes: accuracy, precision, recall y score f1. 

### Multinomial Naive Bayes (Sara Plazas)
El Multinomial Naive Bayes es un método de aprendizaje supervisado que se utiliza para clasificar textos basados en la probabilidad de ocurrencia de palabras. Se implementa en Python con la librería SciKit-Learn y se divide el conjunto de datos en entrenamiento y validación. Se busca el mejor modelo a través de la búsqueda de hiper-parámetros con GridSearchCV y se obtiene el mejor modelo con un Alpha de 1 y un valor de falso para el parámetro fit_prior. Se corre el modelo final con estos parámetros y se utilizan las métricas de desempeño con el conjunto de validación para estimar la capacidad real del modelo.

### Logistic Regression (Kevin Gamez)

La regresión logística es un algoritmo de aprendizaje supervisado que clasifica datos en dos o más categorías utilizando una función logística. Se entrena con un conjunto de datos etiquetados y ajusta los pesos y sesgos para minimizar el error en las predicciones. La implementación se realizó en Python usando la clase LogisticRegression de SciKit-Learn. Se separaron los datos en subconjuntos de entrenamiento y prueba, se creó un objeto TfidfVectorizer para convertir los textos en vectores numéricos y se usó GridSearchCV para buscar los mejores hiperparámetros del modelo.

### Random Forest (Andrés Bravo)

Random Forest es un algoritmo de aprendizaje supervisado utilizado para clasificar datos. Este método construye múltiples árboles de decisión independientes, cada uno entrenado con un subconjunto aleatorio de datos. Durante la fase de entrenamiento, cada árbol genera una predicción de salida para cada conjunto de características de entrada. Finalmente, se promedian los árboles construidos para obtener un modelo más robusto que reduce el sesgo y el sobreajuste. La implementación de este método se realizó utilizando la clase RandomForestClassifier de la biblioteca SciKit-Learn en Python y se utilizó validación cruzada y búsqueda de hiperparámetros para ajustar la complejidad y precisión del modelo.

# Resultados

### Multinomial Naive Bayes (Sara Plazas)


### Logistic Regression (Kevin Gamez)


### Random Forest (Andrés Bravo)

# Conclusiones

Los tres algoritmos de Regresión Logística, Naive Bayes y Random Forest tienen resultados similares en términos de precisión, recall y F1-score. Sin embargo, la Regresión Logística tiene la mayor precisión global y la mayor precisión en la clasificación de sentimientos negativos, mientras que Naive Bayes tiene la mayor precisión en la clasificación de sentimientos positivos y Random Forest tiene el mayor recall en ambas clasificaciones. Todos los algoritmos tienen valores de F1-score similares, indicando que son igualmente eficaces en la combinación de precisión y recall. En general, la Regresión Logística tiene el mejor rendimiento en la clasificación global.

El objetivo del negocio es procesar grandes cantidades de texto para la extracción de conocimiento que apoye la toma de decisiones. De los tres algoritmos evaluados, la regresión logística tiene un mejor rendimiento en términos de precisión, recall y F1-score para ambas categorías, positiva y negativa, en comparación con Native Bayes y Random Forest. Además, la regresión logística es un modelo lineal que se puede interpretar fácilmente, lo que puede ser útil para la organización a la hora de extraer conocimiento. Por lo tanto, se recomienda usar la regresión logística como algoritmo de clasificación para el análisis de sentimientos de comentarios de películas.
# Trabajo en equipo
| Integrante  | Rol  |  Horas |  Tareas realizadas | Desafíos  |  Puntaje |
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
|  Andrés Bravo | Líder de proyecto  | 17  | <ul><li>Entendimiento del negocio</li><li>Entendimiento de los datos</li><li>Preparación de los datos</li><li>Algoritmo Random Forest</li><li>Informe</li></ul>  | Realizar la preparación de los datos con herramientas que soporten el español  |  33.33|
| Kevin Gámez  |  Líder de analítica |  17 | <ul><li>Entendimiento de los datos</li><li>Algoritmo Logistic Regression</li><li>Análisis del mejor modelo</li><li>Informe</li></ul>  |   | 33.33  |
|  Sara Plazas |  Líder del negocio |  17 |  <ul><li>Entendimiento del negocio</li><li>Entendimiento de los datos</li><li>Preparación de los datos</li><li>Algoritmo Naive Bayes</li><li>Informe</li></ul>  |   |  33.33 |

