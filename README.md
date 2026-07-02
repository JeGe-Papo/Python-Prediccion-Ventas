# 📈 Predicción de Ventas y Dashboard Analítico con Python

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Scikit--Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-red)

---

## 📌 Descripción

Este proyecto desarrolla un pipeline completo de analítica de datos utilizando Python para transformar información comercial en conocimiento estratégico.

A partir de un histórico de ventas previamente consolidado en PostgreSQL, se realiza un proceso automatizado de:

- Limpieza y preparación de datos.
- Análisis Exploratorio (EDA).
- Visualización de indicadores comerciales.
- Pronóstico de ventas mediante Machine Learning.

El objetivo es demostrar un flujo de trabajo real utilizado por analistas de datos para convertir información operativa en apoyo para la toma de decisiones.

---

# 🎯 Objetivos

- Automatizar la carga y preparación de datos.
- Analizar el comportamiento comercial.
- Identificar patrones de ventas.
- Construir indicadores visuales.
- Realizar una predicción de ventas futuras mediante Regresión Lineal.

---

# 🛠 Tecnologías Utilizadas

- Python 3.12
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook
- VS Code

---

# 📂 Estructura del Proyecto

```text
Python-Prediccion-Ventas
│
├── Data
│   ├── clientes.csv
│   ├── productos.csv
│   └── ventas.csv
│
├── Images
│   ├── 1_ventas_por_ciudad.png
│   ├── 2_ventas_por_categoria.png
│   ├── 3_top_productos.png
│   └── 4_prediccion_tendencia.png
│
├── Notebook
│   └── Analisis_Ventas.ipynb
│
├── requirements.txt
└── README.md
```

---

# 📊 Dashboard Analítico

Durante el proceso se generaron automáticamente diferentes visualizaciones para apoyar el análisis comercial.

## 1️⃣ Ingresos Totales por Ciudad

Permite identificar las regiones con mayor facturación.

**Hallazgos**

- Pasto lidera los ingresos.
- Medellín ocupa el segundo lugar.
- Bogotá mantiene un comportamiento estable.
- Tumaco supera a Barranquilla.

---

## 2️⃣ Participación por Categoría

Distribución del ingreso por línea de negocio.

Resultados:

- Tecnología → **65.6%**
- Oficina → **27.3%**
- Accesorios → **7.1%**

Esto demuestra una alta dependencia del portafolio tecnológico.

---

## 3️⃣ Productos con Mayor Facturación

Ranking de los cinco productos más rentables.

Producto líder:

**Portátil Asus**

seguido por:

- Monitor 24"
- Silla Ergonómica
- Escritorio Madera
- Archivador Metal

---

# 🤖 Machine Learning

Como etapa final del proyecto se implementó un modelo de **Regresión Lineal** utilizando Scikit-Learn para estimar las ventas del siguiente periodo.

El procedimiento fue:

1. Agrupar las ventas mensuales.
2. Crear una serie temporal.
3. Entrenar el modelo.
4. Estimar el siguiente mes.

## Resultado

Predicción aproximada del siguiente periodo:

**≈ $219.000.000 COP**

La tendencia obtenida muestra un comportamiento relativamente estable, lo que permite generar estimaciones iniciales para presupuestos y planeación comercial.

---

# 📈 Insights de Negocio

## Rendimiento Regional

- Pasto representa el mercado con mayor facturación.
- Medellín concentra un elevado volumen de ventas.
- Tumaco presenta un desempeño superior al esperado.

---

## Portafolio

La categoría Tecnología representa casi dos terceras partes del ingreso total.

Existe una oportunidad de crecimiento para las categorías Oficina y Accesorios.

---

## Productos

El Portátil Asus es el producto con mayor generación de ingresos.

---

## Tendencia

Las ventas mantienen un comportamiento estable durante el periodo analizado, sin caídas pronunciadas.

---

# 🚀 Conclusiones

Este proyecto demuestra un flujo completo de análisis de datos que integra:

- Limpieza de datos
- Transformación
- Estadística descriptiva
- Visualización
- Machine Learning

Además, evidencia cómo Python puede utilizarse para automatizar procesos analíticos y apoyar la toma de decisiones mediante modelos predictivos.

---

# 👨‍💻 Autor

**Jaider Enrique Guisamano España**

Ingeniero de Sistemas

Universidad de Nariño

Colombia

---

# ⭐ Si este proyecto fue de utilidad

No olvides darle una ⭐ al repositorio.