# 🚀 Actividad 2 - Procesamiento de Datos en una Infraestructura Cloud

---

# 📋 Descripción

Este proyecto desarrolla un proceso completo de análisis de datos utilizando **Databricks Community Edition** y **Apache Spark**.

Se empleó un conjunto de datos sobre **hurtos a personas en Bogotá (2023-2025)** para realizar tareas de almacenamiento, procesamiento, validación y análisis mediante **PySpark** y **SQL**.

---

# 🎯 Objetivo General

Diseñar e implementar un proceso de análisis de datos en una infraestructura cloud utilizando Databricks Community Edition y Apache Spark, mediante la carga, almacenamiento, procesamiento y validación de un conjunto de datos sobre hurtos a personas en Bogotá, aplicando consultas en PySpark y SQL para obtener información relevante y comparar las ventajas y desventajas de ambos enfoques de análisis.

---

# 🎯 Objetivos Específicos

* Diseñar el esquema de almacenamiento del conjunto de datos.
* Configurar y validar el entorno de procesamiento en Databricks Community Edition.
* Cargar y almacenar el dataset en un volumen administrado por Databricks.
* Crear una tabla utilizando Apache Spark.
* Realizar validaciones mediante consultas PySpark y SQL.
* Analizar patrones presentes en los datos.
* Comparar las ventajas y desventajas de SQL y Spark.

---

# 📊 Dataset Utilizado

**Nombre del archivo:**

```text
Hurtos_Personas_Bogota2023_2025.csv
```

**Descripción:**

Contiene registros de hurtos a personas ocurridos en Bogotá durante los años 2023 a 2025.

### Variables principales

* Fecha_Hecho
* Hora_Hecho
* Localidad
* Modalidad
* Arma_empleada
* Elemento_hurtado
* Franja_horaria
* Denuncia

---

# 🏗️ Tecnologías Utilizadas

* Databricks Community Edition
* Apache Spark 4.1.0
* PySpark
* SQL
* Python
* GitHub

---

# 📂 Estructura del Proyecto

```text
Actividad_2/
│
├── Ramirez_Duvan_Actividad_2.ipynb
├── README.md
└── Hurtos_Personas_Bogota2023_2025.csv
```

---

# ⚙️ Actividades Realizadas

## 1️⃣ Diseño del Esquema

* Identificación de entidades.
* Diccionario de datos.
* Diseño del esquema mediante StructType.
* Documentación del modelo de datos.

## 2️⃣ Configuración de Databricks

* Verificación de Spark Runtime.
* Validación de la sesión Spark.
* Configuración del almacenamiento mediante Volumes.

## 3️⃣ Ingesta de Datos

* Carga del archivo CSV.
* Lectura mediante Spark DataFrame.
* Aplicación de esquema.
* Creación de tabla administrada.

## 4️⃣ Validaciones con PySpark

* printSchema()
* describe()
* count()
* filtros
* groupBy()

## 5️⃣ Validaciones con SQL

* SELECT
* COUNT
* GROUP BY
* ORDER BY
* Filtros

## 6️⃣ Comparación SQL vs Spark

Se analizaron las ventajas y limitaciones de ambas tecnologías para escenarios de análisis de datos y Big Data.

---

# 📈 Principales Consultas Realizadas

### PySpark

```python
df.groupBy("Localidad").count()
```

```python
df.groupBy("Modalidad").count()
```

```python
df.filter(df.Localidad == "Kennedy")
```

### SQL

```sql
SELECT *
FROM hurtos_personas
LIMIT 10;
```

```sql
SELECT Localidad, COUNT(*)
FROM hurtos_personas
GROUP BY Localidad;
```

---

# ✅ Resultados

* Se cargó correctamente el dataset en Databricks.
* Se creó una tabla Spark para análisis.
* Se validó la calidad de los datos.
* Se realizaron consultas mediante PySpark y SQL.
* Se identificaron patrones de hurto según localidad, modalidad y arma empleada.
* Se compararon las capacidades de Spark y SQL para análisis de datos.

---

# 📚 Referencias

* Apache Spark Documentation
* Databricks Documentation
* Datos Abiertos Bogotá
* SQL Documentation

---

# 👨‍💻 Autor

**Duván Ramírez**

Institución Universitaria Digital de Antioquia
