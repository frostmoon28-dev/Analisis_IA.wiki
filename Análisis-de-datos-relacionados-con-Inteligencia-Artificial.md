# 1. Introducción

El presente proyecto tiene como finalidad aplicar técnicas de recolección, procesamiento, análisis y visualización de datos relacionados con la Inteligencia Artificial. Para ello, se utilizaron herramientas de análisis de datos como Python, JupyterLab, Pandas, SQLite y Matplotlib.

El proyecto utiliza dos fuentes de datos: un archivo CSV y una base de datos SQLite. Los datos fueron procesados mediante Pandas y posteriormente utilizados para generar diferentes visualizaciones que permiten identificar tendencias relacionadas con la adopción de tecnologías de Inteligencia Artificial y con la inversión y disponibilidad de personal especializado en proyectos de IA.

El análisis permite demostrar cómo las herramientas de procesamiento y visualización de datos pueden apoyar la identificación de oportunidades para desarrollar y dirigir proyectos tecnológicos relacionados con Inteligencia Artificial.

# 2. Marco teórico

## Python

Python es un lenguaje de programación ampliamente utilizado en ciencia de datos, Inteligencia Artificial y automatización. Su disponibilidad de múltiples bibliotecas facilita el procesamiento, análisis y visualización de información.

## JupyterLab

JupyterLab es un entorno interactivo que permite desarrollar notebooks que combinan código, resultados, visualizaciones y documentación. En este proyecto se utilizó para ejecutar las diferentes etapas del análisis.

## Pandas

Pandas es una biblioteca de Python orientada a la manipulación y análisis de datos. Permite trabajar con estructuras como DataFrame, realizar agrupaciones, cálculos estadísticos, filtrado y transformación de datos.

En este proyecto se utilizó Pandas para cargar el archivo CSV, consultar los datos almacenados en SQLite y generar el dataset final.

## SQLite

SQLite es un sistema de gestión de bases de datos relacional que permite almacenar información en un archivo local. Se utilizó para crear una segunda fuente de datos independiente del archivo CSV.

## SQL

SQL permite definir estructuras de bases de datos y realizar operaciones sobre los datos almacenados. En este proyecto se utilizó para crear la tabla `proyectos_ia` y registrar los datos correspondientes a diferentes empresas y proyectos de Inteligencia Artificial.

## Matplotlib

Matplotlib es una biblioteca de Python utilizada para generar gráficos y representaciones visuales de datos. En este proyecto permitió crear gráficos de barras, líneas y dispersión para facilitar la interpretación de los resultados.

# 3. Descripción de los datasets

El proyecto utiliza dos conjuntos de datos preparados específicamente para fines académicos.

## Dataset CSV

El archivo `dataset_ia.csv` contiene información relacionada con tecnologías de Inteligencia Artificial entre los años 2020 y 2025.

Entre sus variables se encuentran:

- `id`: identificador del registro.
- `anio`: año del registro.
- `tecnologia`: tecnología de Inteligencia Artificial analizada.
- `sector`: sector de aplicación.
- `adopcion`: porcentaje de adopción.
- `precision`: porcentaje de precisión.
- `casos_uso`: cantidad de casos de uso considerados.

El dataset contiene información simulada con fines académicos, por lo que sus valores no representan estadísticas oficiales de una organización o mercado específico.

## Dataset SQLite

El segundo conjunto de datos se encuentra almacenado en la base de datos `ia.db`, específicamente en la tabla `proyectos_ia`.

Sus principales variables son:

- `id`: identificador del proyecto.
- `empresa`: empresa analizada.
- `sector`: sector empresarial.
- `presupuesto_miles`: presupuesto destinado al proyecto de IA, expresado en miles.
- `empleados_ia`: cantidad de empleados especializados en IA.
- `nivel_adopcion`: nivel de adopción de Inteligencia Artificial.

Los datos de este conjunto también fueron preparados con fines académicos.

# 4. Descripción de los pasos realizados

## Paso 1. Preparación del entorno

Se utilizó Python mediante un entorno virtual y JupyterLab como plataforma de desarrollo y análisis.

Se incorporaron las bibliotecas necesarias:

- Pandas
- Matplotlib
- SQLite

## Paso 2. Carga del dataset CSV

El archivo `dataset_ia.csv` fue cargado utilizando Pandas mediante la función `read_csv()`.

Posteriormente se verificaron las dimensiones y estructura del DataFrame para comprobar que los datos fueran cargados correctamente.

## Paso 3. Creación de la base de datos

Se creó una base de datos SQLite denominada `ia.db`.

La estructura de la tabla fue definida mediante el archivo `ia_database.sql`, mientras que el archivo `crear_base_datos.py` permitió ejecutar el script SQL y generar la base de datos.

## Paso 4. Consulta de la base de datos

La base de datos SQLite fue conectada desde Python utilizando la biblioteca `sqlite3`.

Posteriormente, Pandas permitió ejecutar una consulta SQL y convertir los resultados en un DataFrame para su análisis.

## Paso 5. Procesamiento de los datos

Los datos fueron agrupados y procesados mediante Pandas para obtener indicadores como:

- promedio de adopción por año;
- promedio de precisión;
- cantidad total de casos de uso;
- presupuesto destinado a proyectos de IA;
- cantidad de empleados especializados.

## Paso 6. Generación del dataset final

A partir de los datos del CSV se generó un resumen agrupado por año.

El resultado fue almacenado en:

`dataset_final.csv`

Este archivo representa el conjunto de datos procesado y utilizado como resultado del análisis.

# 4.1. Descripción de las visualizaciones generadas

## Visualización 1: Nivel de adopción de tecnologías de IA

Se utilizó un gráfico de barras para comparar el nivel de adopción registrado para las diferentes tecnologías de Inteligencia Artificial.

Esta visualización permite identificar diferencias entre tecnologías y observar cuáles presentan mayores niveles de adopción dentro de los datos analizados.

## Visualización 2: Evolución promedio de la adopción de IA

Se utilizó un gráfico de líneas para representar la evolución del promedio de adopción de Inteligencia Artificial entre los años 2020 y 2025.

La representación permite observar la tendencia temporal de la adopción y facilita la identificación de un crecimiento progresivo en los valores analizados.

## Visualización 3: Presupuesto destinado a proyectos de IA

Se utilizó un gráfico de barras para comparar el presupuesto destinado a proyectos de Inteligencia Artificial entre las empresas incluidas en el dataset.

Esta visualización permite identificar qué organizaciones presentan mayores niveles de inversión dentro de los datos utilizados.

## Visualización 4: Presupuesto vs. empleados especializados en IA

Se utilizó un gráfico de dispersión para analizar la relación entre el presupuesto destinado a proyectos de IA y la cantidad de empleados especializados.

La visualización permite observar si existe una tendencia entre un mayor presupuesto y una mayor cantidad de personal especializado.

# 5. Conclusiones

El desarrollo del proyecto permitió aplicar un proceso completo de análisis de datos utilizando herramientas relacionadas con Python y la Inteligencia Artificial.

La utilización de dos fuentes de datos, una basada en CSV y otra en una base de datos SQLite, permitió demostrar diferentes mecanismos de acceso y procesamiento de información mediante Pandas.

Las visualizaciones facilitaron la interpretación de los datos y permitieron identificar tendencias relacionadas con la adopción de tecnologías de Inteligencia Artificial, la evolución temporal, el presupuesto destinado a proyectos y la disponibilidad de personal especializado.

El análisis también demuestra que la utilización de herramientas de datos puede contribuir a la identificación de oportunidades para proyectos tecnológicos. Por ejemplo, un incremento en la adopción de determinadas tecnologías puede representar oportunidades para desarrollar soluciones de automatización, análisis predictivo, procesamiento de lenguaje natural o Inteligencia Artificial generativa.

Finalmente, el proyecto permitió integrar conocimientos de programación, bases de datos, análisis de datos y visualización en un flujo de trabajo reproducible mediante JupyterLab.

# 6. Bibliografía

- Python Software Foundation. (2026). *Python Documentation*. https://docs.python.org/3/

- Project Jupyter. (2026). *Jupyter Documentation*. https://docs.jupyter.org/

- McKinney, W. (2010). Data structures for statistical computing in Python. *Proceedings of the 9th Python in Science Conference*, 51–56.

- Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

- SQLite. (2026). *SQLite Documentation*. https://www.sqlite.org/docs.html

- The pandas development team. (2026). *pandas documentation*. https://pandas.pydata.org/docs/
