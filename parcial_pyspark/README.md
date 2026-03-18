# Parcial 1 - ML con PySpark (Botswana Bank Churn)

---

## 1. CONFIGURACIÓN DE INFRAESTRUCTURA (DOCKER)
Esta sección describe la orquestación del entorno reproducible:

* **version**: Define la versión de la sintaxis de Docker Compose para asegurar la compatibilidad del motor.
* **services**: Sección donde se definen los contenedores (servicios) que se ejecutarán, como el entorno de Spark.
* **imagen jupyter/pyspark-notebook**: Imagen oficial que incluye Python, Spark, Hadoop y Java preinstalados.
* **Puertos 8888:8888**: Mapea el puerto interno del contenedor con el de la máquina local para acceder a Jupyter.
* **volumes**: Sincroniza carpetas locales con el contenedor; esencial para la persistencia de datos.
* **JUPYTER_ENABLE_LAB**: Variable de entorno que activa la interfaz moderna JupyterLab.

---

## 2. INSTRUCCIONES DE EJECUCIÓN
1.  **Iniciar el entorno**: Ejecutar `docker-compose up -d` en la terminal.
2.  **Acceso**: Abrir el link de Jupyter que aparece en los logs (`docker logs <id_contenedor>`).
3.  **Ubicación**: El análisis se encuentra en la carpeta `notebooks/parcial.ipynb`.

---

## 4.1 INTRODUCCIÓN Y CONTEXTO
Este dataset representa el comportamiento de clientes del sector bancario en **Botswana**. El objetivo es identificar patrones financieros que preceden al abandono de la entidad (**Churn**).

### Preguntas de Investigación:
1. ¿El segmento **SME** tiene una mayor tasa de abandono que el corporativo?
2. ¿Hay relación lineal entre el nivel de ingresos y la deuda pendiente?
3. ¿Cómo afectan las quejas al balance final del cliente?

### Hipótesis:
* **H1**: El segmento SME es el más inestable debido a riesgos operativos.
* **H2**: A mayor ingreso, existe una mayor capacidad de endeudamiento.
* **H3**: Los clientes con más de 5 quejas tienen un riesgo de abandono superior al 50%.

---

## 4.2 CARGA Y EXPLORACIÓN INICIAL
* **Registros**: 115,640 | **Columnas**: 25.
* **Nulos**: Tratados en `Churn Reason` y `Churn Date` mediante imputación constante (*"Still Active"* / *"N/A"*).

---

## 4.3 ESTADÍSTICA DESCRIPTIVA
| Variable | Media | Mediana | Asimetría | Curtosis | Outliers (IQR) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Income** | 52,641.36 | 52,658.11 | -0.0034 | -1.1983 | 0 |
| **Credit Score** | 574.30 | 574.00 | 0.0016 | -1.1966 | 0 |
| **Balance** | 124,639.21 | 124,505.89 | 0.0047 | -1.2003 | 0 |
| **Outstanding Loans** | 25,502.73 | 25,505.28 | -0.0019 | -1.1993 | 0 |

---

## 4.4 SPARK SQL
* **Línea 1**: `df.createOrReplaceTempView("clientes_botswana")` -> Registra el DataFrame como tabla temporal.
* **Línea 2**: `SELECT * FROM ... WHERE Balance > 100000` -> Filtra clientes de alto valor.
* **Línea 3**: `GROUP BY Customer Segment` -> Agrupa para comparar ingresos promedio por segmento.
* **Línea 4**: `SELECT MIN, MAX, AVG(Outstanding Loans)` -> Calcula métricas globales de riesgo.

---

## 4.5 CORRELACIONES Y RELACIONES
**Top 3 Correlaciones Fuertes:**
1.  `Outstanding Loans` vs `Balance`: **0.0064**
2.  `NumComplaints` vs `Income`: **0.0053**
3.  `NumOfProducts` vs `Outstanding Loans`: **0.0051**

> **IMPORTANTE**: **Correlación NO implica causalidad**. Que dos variables se muevan juntas no significa que una cause a la otra; factores externos como la economía nacional pueden influir en ambas por separado.

---

## 4.6 CONCLUSIONES (HALLAZGOS)
* **Segmentación**: El segmento **SME lidera el churn con un 12.3%**, confirmando la **H1**.
* **Quejas**: Se detectó una correlación casi nula entre quejas y saldo, refutando la **H3**; la insatisfacción es transversal al nivel económico.
* **Forma de los datos**: La curtosis negativa indica una distribución platicúrtica (aplanada), reflejando una base de clientes muy diversa.
* **Limitaciones**: La falta de datos cualitativos en el motivo de cierre de cuentas limita la profundidad del análisis.
