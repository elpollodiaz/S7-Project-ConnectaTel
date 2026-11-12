# ConnectaTel Customer Behavior Analysis | Python

**English summary.** Analysis of how telecom customers in Mexico and Colombia use calls and messages. I integrated and cleaned three datasets (plans, customers and usage), resolved sentinel values, invalid dates and missing records, built per-customer usage statistics for 2024, detected outliers and segmented customers by age group and usage level. A 7% high-usage segment stood out as the main upsell opportunity.

- **Tools:** Python, Pandas, NumPy, Seaborn, Matplotlib (Jupyter Notebook)
- **Full case study:** [Notion portfolio](https://valuable-holly-5b4.notion.site/3a56df793f6280cfa3b6e4b0518144c8)
- **Context:** project completed as part of the TripleTen Data Analytics Bootcamp.

---

## Resumen en español

Proyecto del programa de Analista de Datos de TripleTen. Este proyecto simula el trabajo de un analista de datos en ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia, cuyo equipo debe entender cómo los clientes usan realmente los servicios móviles (llamadas y mensajes).

## Descripción del proyecto

El análisis combina tres fuentes de datos: los planes de servicio, la información de los usuarios y el detalle real de uso (llamadas y mensajes). El trabajo busca responder qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes, qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales o errores de registro, cómo varía el uso según la edad y el tipo de plan contratado, y qué patrones pueden ayudar a diseñar mejores planes y mejorar la satisfacción del cliente.

## Contenido del repositorio

El archivo S7 Version-Estudiante-Project-ConnectaTel.ipynb es el notebook principal del proyecto. Contiene la carga y exploración inicial de los tres datasets, la identificación de problemas de calidad de datos, la limpieza básica, el cálculo de estadísticas descriptivas, la visualización de distribuciones y valores atípicos, la segmentación de clientes y las conclusiones con recomendaciones comerciales.

## Fuentes de datos

plans.csv contiene el catálogo de planes con precios, minutos y GB incluidos, y costos por consumo extra. users_latam.csv contiene la información de cada cliente: edad, ciudad, fecha de registro, plan contratado y estado de baja (churn). usage.csv contiene el detalle real de uso: duración de llamadas y longitud de mensajes.

## Cómo abrir el notebook en Google Colab

Entra al archivo .ipynb dentro de este repositorio y haz clic en el botón "Open in Colab".

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JuanDiaz-DataAnalyst/S7-Project-ConnectaTel/blob/main/S7%20Version-Estudiante-Project-ConnectaTel.ipynb)

## Cómo reproducir el análisis

Abre S7 Version-Estudiante-Project-ConnectaTel.ipynb y ejecuta las celdas en orden: carga de datos, exploración inicial, limpieza y estandarización, cálculo de estadísticas descriptivas, visualización de distribuciones y outliers, segmentación de clientes y conclusiones. Si el notebook no incluye los datasets de forma automática, descarga plans.csv, users_latam.csv y usage.csv y cárgalos en el mismo entorno antes de ejecutar.

## Objetivo del análisis

Integrar y limpiar tres bases de datos para construir una visión clara, confiable y accionable del comportamiento de uso de los clientes de ConnectaTel. Detectar patrones de uso, valores atípicos y segmentos de clientes con necesidades diferenciadas, con el fin de apoyar decisiones sobre la oferta comercial y la experiencia del usuario.

## Herramientas utilizadas

Python (pandas, numpy, seaborn, matplotlib) en Jupyter Notebook.
