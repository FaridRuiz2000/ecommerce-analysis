# Análisis de ventas y comportamiento de compra en Olist

## Descripción del proyecto

Este proyecto consiste en un análisis exploratorio de datos del comercio electrónico brasileño, utilizando información de pedidos, artículos, clientes, productos y reseñas de la plataforma Olist.

El objetivo es identificar patrones de compra y analizar cómo varía la actividad comercial según las categorías de productos, el comportamiento de los clientes y el período de compra.

El análisis se desarrolla desde la perspectiva de un analista de datos interno de un marketplace, con el propósito de presentar información relevante para la gerencia comercial y contribuir a la toma de decisiones.

## Objetivo y pregunta de análisis

**Pregunta principal:**

¿Qué patrones de compra se pueden identificar en un marketplace de comercio electrónico y cómo varían las ventas según los productos, los clientes y el período de compra?

Se busca analizar:

- Las categorías con mayor volumen de ventas e ingresos.
- La evolución mensual de los pedidos y los ingresos.
- La frecuencia de compra y el gasto de los clientes.
- La relación entre las demoras de entrega y las valoraciones de los compradores.

## Dataset

Se utilizó el **Brazilian E-Commerce Public Dataset by Olist**, disponible públicamente en Kaggle.

- **Fuente:** [Kaggle – Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Período:** 2016–2018.
- **Volumen:** aproximadamente 99.000 pedidos y más de 112.000 registros de artículos.
- **Archivos utilizados:** pedidos, artículos, clientes, productos, reseñas y traducción de categorías.

El conjunto de datos contiene información sobre las operaciones comerciales de un marketplace brasileño y permite estudiar diferentes aspectos del proceso de compra y entrega.

**Licencia:** CC BY-NC-SA 4.0. Se reconoce la autoría y la fuente original del conjunto de datos. Su utilización en este proyecto es de carácter académico y no comercial.

## Herramientas utilizadas

- **Python:** lenguaje de programación.
- **Pandas:** manipulación, limpieza y análisis de datos.
- **NumPy:** operaciones numéricas.
- **Matplotlib:** visualización de datos.
- **Seaborn:** elaboración de gráficos estadísticos.
- **Jupyter Notebook:** entorno de desarrollo y documentación del análisis.
- **Git y GitHub:** control de versiones y publicación del proyecto.

## Estructura del repositorio

```text
ecommerce-analysis/
├── README.md
├── notebook.ipynb
└── data/
    ├── olist_orders_dataset.csv
    ├── olist_order_items_dataset.csv
    ├── olist_customers_dataset.csv
    ├── olist_products_dataset.csv
    ├── olist_order_reviews_dataset.csv
    └── product_category_name_translation.csv
```

## Metodología

El análisis se desarrolló en las siguientes etapas:

1. **Inspección inicial:** revisión de las dimensiones, tipos de datos, valores nulos y registros duplicados de los archivos.
2. **Preparación de datos:** conversión de fechas, selección de pedidos entregados y tratamiento de valores faltantes relevantes para cada análisis.
3. **Integración de datasets:** combinación de las tablas utilizando sus identificadores correspondientes, respetando la granularidad de cada conjunto de datos.
4. **Análisis exploratorio:** estudio de categorías, ingresos, frecuencia de compra, evolución mensual y comportamiento logístico.
5. **Indicadores y visualizaciones:** construcción de KPI y gráficos para identificar patrones y facilitar la interpretación de los resultados.
6. **Conclusiones:** elaboración de hallazgos y recomendaciones orientadas a la gestión comercial.

## Indicadores principales

| Indicador                      |        Resultado |
| :----------------------------- | ---------------: |
| Ingresos totales por productos | R$ 13.221.498,11 |
| Ticket promedio de productos   |        R$ 137,04 |
| Artículos vendidos             |          110.197 |
| Tasa de recompra               |            3,00% |
| Tasa de entregas tardías       |            8,11% |

Los ingresos corresponden a la suma de los precios de los artículos vendidos y no incluyen el costo del flete.

## Principales hallazgos

- **Comportamiento de compra:** el 97% de los clientes realizó una única compra durante el período analizado, mientras que solamente el 3% volvió a comprar.
- **Desempeño de las categorías:** Health & Beauty lideró los ingresos, mientras que Bed, Bath & Table registró el mayor volumen de artículos vendidos.
- **Evolución de las ventas:** se observó un crecimiento importante de los ingresos durante 2017. Noviembre de ese año registró el mayor ingreso mensual.
- **Entregas y valoraciones:** los pedidos entregados con demora obtuvieron una valoración promedio de 2,57 sobre 5, frente a 4,29 para los entregados a tiempo.
- **Gasto de los clientes:** los clientes recurrentes presentaron un gasto acumulado promedio superior al de aquellos que realizaron una sola compra.

## Conclusiones

El análisis permitió identificar oportunidades de mejora en la fidelización de clientes y en los procesos logísticos, además de diferencias relevantes en el desempeño comercial de las categorías de productos.

Los resultados destacan la importancia de incentivar la recompra, monitorear conjuntamente el volumen de ventas y los ingresos, y mejorar el cumplimiento de los plazos de entrega para contribuir a una mejor experiencia del cliente.

## Limitaciones

Los resultados deben interpretarse considerando que los datos corresponden principalmente al período 2016–2018. Además, el conjunto de datos no contiene información demográfica completa de los clientes ni datos de costos que permitan calcular rentabilidad.

El análisis comercial se centró en pedidos entregados, mientras que los análisis logísticos y de valoraciones utilizaron únicamente registros con información disponible para las variables correspondientes.

## Cómo ejecutar el proyecto

1. Clonar el repositorio:

```bash
git clone https://github.com/FaridRuiz2000/ecommerce-analysis.git
```

2. Ingresar a la carpeta:

```bash
cd ecommerce-analysis
```

3. Instalar las dependencias:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Iniciar Jupyter Notebook:

```bash
jupyter notebook
```

5. Abrir `notebook.ipynb` y ejecutar las celdas en orden.

---

**Proyecto académico de análisis de datos desarrollado con Python.**
