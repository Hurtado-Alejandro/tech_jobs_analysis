#  Análisis de Ofertas Laborales IT

## Análisis exploratorio del mercado laboral tecnológico utilizando Python y Power BI.

### Estructura del proyecto
```
tech_jobs_analysis/
│
├── README.md
├── .gitignore
├── requirements.txt
│
├── data/
│   └── processed/
│       ├── dataset_final.csv
│       └── skills_cantidad.csv
│
├── notebooks/
│   ├── data_cleaning.ipynb
│   ├── salary_by_seniority.csv
│   └── salary_by_skill.csv
│
└── power_bi/
    └── dashboard.pbix
```

El dataset original (posting.csv) no está incluido en el repositorio por su tamaño (500MB). Podés descargarlo desde Kaggle (https://www.kaggle.com/datasets/arshkon/linkedin-job-postings/data)


## Objetivo
Analizar tendencias del mercado laboral tecnológico explorando dimensiones clave como salarios, nivel de experiencia, ubicación geográfica, tecnologías requeridas y modalidad de contratación, para luego representar los principales hallazgos de forma visual e interactiva mediante un dashboard en Power BI.

## Fuente de datos
Dataset obtenido de Kaggle: LinkedIn Job Postings (https://www.kaggle.com/datasets/arshkon/linkedin-job-postings/data)
Contiene ofertas laborales del sector IT con información sobre:

- Salarios
- Experiencia requerida
- Modalidad laboral
- Tecnologías requeridas
- Empresas
- Ubicaciones
- Fechas de publicación

## Herramientas utilizadas
- Python:  Lenguaje principal
- Pandas:  Limpieza y transformación de datos
- Matplotlib:  Visualizaciones
- Seaborn:   Visualizaciones estadísticas
- Jupyter Notebook:   Entorno de desarrollo
- Power BI:   Dashboard interactivo

## Limpieza y preparación de datos
El proceso de limpieza incluyó:

- Eliminación de valores nulos
- Normalización de salarios
- Eliminación de columnas irrelevantes
- Conversión de campos de fecha para análisis temporal


## Principales hallazgos
### Salarios por nivel de experiencia: 
Los niveles Executive y Director concentran los salarios más altos, con promedios cercanos a $180.000 y $170.000 respectivamente. El nivel Mid-Senior ronda los $105.000, mientras que Entry Level e Internship presentan salarios significativamente menores y similares entre sí.

### Ubicaciones mejor remuneradas:
San Francisco lidera como la ciudad con el salario promedio más alto, superando los $120.000, destacándose por encima del resto de las ubicaciones relevadas.

### Tecnologías más demandadas vs. mejor pagas
Existe una diferencia notable entre demanda y remuneración:
- Más demandadas: Excel, SQL, Python
- Mejor pagas: Machine Learning, Kubernetes, Docker
Las habilidades especializadas en infraestructura y datos presentan una prima salarial importante.

### Evolución temporal de ofertas: 
El 18 de abril registró el pico máximo de publicaciones, mientras que entre el 5 y 9 de abril se observó la menor actividad, evidenciando variabilidad en la dinámica del mercado.

### Ofertas por nivel de experiencia: 
El mercado demanda principalmente perfiles Senior, seguidos por Junior y Associate. Los niveles de Director y Executive concentran una menor cantidad de ofertas, lo cual es esperable dado su carácter estratégico.

### Empresas con mayor volumen de ofertas: 
Las empresas con más publicaciones fueron Insight Global, Jobot y Robert Half, todas firmas de reclutamiento y staffing, lo que refleja una alta intermediación en el mercado laboral tecnológico.

### Modalidad de contratación: 
La modalidad Full-time es ampliamente predominante, seguida por contratos y Part-time, indicando que el mercado prioriza vínculos laborales estables y de dedicación completa.

## Dashboard Power BI

![Dashboard Power BI](powerbi/dashboard.png)

- El archivo `.pbix` está disponible en la carpeta `/powerbi` del repositorio.