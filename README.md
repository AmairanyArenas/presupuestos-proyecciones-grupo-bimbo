# presupuestos-y-proyecciones-grupo-bimbo

**Elaboración de un presupuesto maestro y proyección de flujos de efectivo de Grupo Bimbo, S.A.B. de C.V., para el periodo 2027–2029.**

## 1. Descripción del proyecto

El presente proyecto tiene como finalidad elaborar un presupuesto maestro y desarrollar proyecciones financieras para Grupo Bimbo, S.A.B. de C.V., correspondientes al periodo 2027–2029, utilizando información financiera histórica como referencia para establecer los supuestos y realizar las estimaciones.

El modelo integra la proyección de ventas, costos, gastos operativos, presupuesto de efectivo y flujos de efectivo. Asimismo, incorpora un análisis de escenarios optimista, normal y pesimista, con el propósito de evaluar cómo diferentes tasas de crecimiento pueden modificar los resultados financieros esperados.

El proyecto se desarrolla mediante herramientas de Excel y Python, utilizando un libro de cálculo para organizar los presupuestos y realizar las proyecciones, así como un cuaderno de Google Colab para procesar, analizar y presentar los resultados.

## 2. Objetivo general

Elaborar un presupuesto maestro y proyectar los flujos de efectivo de Grupo Bimbo para el periodo 2027–2029, mediante la utilización de información financiera histórica, supuestos de crecimiento y herramientas de análisis computacional, con la finalidad de evaluar los resultados financieros esperados y apoyar la planeación y toma de decisiones.

## 3. Objetivos específicos

- Organizar la información financiera histórica de Grupo Bimbo para utilizarla como base del modelo presupuestario.
- Establecer los supuestos y parámetros necesarios para desarrollar las proyecciones financieras.
- Elaborar el presupuesto de ventas, costos y gastos operativos.
- Integrar los presupuestos para estimar los resultados de operación.
- Desarrollar un presupuesto de efectivo que permita identificar los cobros, pagos y saldos proyectados.
- Estimar los flujos de efectivo de operación, inversión y financiamiento mediante un modelo simplificado.
- Construir escenarios optimista, normal y pesimista para evaluar diferentes posibilidades de crecimiento.
- Presentar los resultados mediante tablas y gráficas que faciliten su interpretación.

## 4. Alcance del proyecto

El análisis comprende el periodo proyectado de enero de 2027 a diciembre de 2029, equivalente a 36 meses.

Las proyecciones se elaboran a partir de información financiera histórica y supuestos académicos definidos para el modelo. Los resultados obtenidos representan estimaciones y no constituyen pronósticos oficiales de Grupo Bimbo.

El proyecto contempla los siguientes componentes:

1. Base de información financiera histórica.
2. Supuestos y parámetros de proyección.
3. Presupuesto de ventas.
4. Presupuesto de costos.
5. Presupuesto de gastos.
6. Presupuesto operativo.
7. Presupuesto de efectivo.
8. Proyección simplificada de flujos de efectivo.
9. Análisis de escenarios.
10. Dashboard de resultados.

## 5. Estructura del repositorio

El proyecto se organiza de la siguiente manera:

```text
Proyecto_2_Presupuestos_Proyecciones/
│
├── 01_Fuentes_Oficiales/
│   └── Documentos financieros utilizados como referencia.
│
├── 02_Datos_Procesados/
│   └── Información financiera organizada para el análisis.
│
├── 03_Excel/
│   └── Modelo_Presupuestario_Grupo_Bimbo_2027_2029.xlsx
│
├── 04_Python/
│   ├── Modelo_Presupuestario_Grupo_Bimbo_2027_2029.ipynb
│   └── Modelo_Presupuestario_Grupo_Bimbo_2027_2029.py
│
├── 05_Documentacion/
│   └── Documento teórico y metodológico del proyecto.
│
├── 06_Resultados_Graficos/
│   ├── Grafica_01_Proyeccion_Ventas.png
│   ├── Grafica_02_Proyeccion_Utilidades.png
│   ├── Grafica_03_Presupuesto_Efectivo.png
│   ├── Grafica_04_Saldo_Final_Efectivo.png
│   ├── Grafica_05_Escenarios_Ventas.png
│   └── Grafica_06_Escenarios_Utilidad_Neta.png
│
└── README.md
```

## 6. Requisitos del entorno

Para consultar, ejecutar y reproducir el proyecto se requieren las siguientes herramientas:

| Herramienta | Función |
|---|---|
| Microsoft Excel | Consulta y manejo del modelo presupuestario. |
| Google Colab | Ejecución del cuaderno de Python en la nube. |
| Python 3.x | Lenguaje utilizado para el procesamiento y análisis de datos. |
| Jupyter Notebook | Entorno de ejecución del archivo `.ipynb`. |
| Git y GitHub | Control de versiones y almacenamiento del proyecto. |

### 6.1 Librerías de Python

El análisis computacional utiliza las siguientes librerías:

| Librería | Función |
|---|---|
| pandas | Lectura, organización y manipulación de datos financieros. |
| numpy | Operaciones numéricas y cálculos auxiliares. |
| matplotlib | Elaboración de gráficas para la presentación de resultados. |
| openpyxl | Lectura y manejo de archivos de Excel. |

### 6.2 Instalación de dependencias

En caso de ejecutar el proyecto en un entorno local de Python, las librerías pueden instalarse mediante el siguiente comando:

```bash
pip install pandas numpy matplotlib openpyxl
```

Google Colab ya incorpora varias de estas librerías; sin embargo, pueden instalarse o actualizarse cuando sea necesario.

**Versiones del entorno:** para garantizar la reproducibilidad, se deben registrar las versiones de Python y de las librerías utilizadas durante la ejecución. Estas pueden consultarse mediante el siguiente código:

```python
import sys
import pandas as pd
import numpy as np
import matplotlib
import openpyxl

print("Python:", sys.version)
print("Pandas:", pd.__version__)
print("NumPy:", np.__version__)
print("Matplotlib:", matplotlib.__version__)
print("Openpyxl:", openpyxl.__version__)
```

## 7. Instrucciones de ejecución

### 7.1 Consultar el modelo de Excel

1. Descargar el archivo `Modelo_Presupuestario_Grupo_Bimbo_2027_2029.xlsx` desde la carpeta `03_Excel`.
2. Abrirlo mediante Microsoft Excel o un programa compatible.
3. Consultar las diez hojas que integran el modelo.
4. Revisar los supuestos utilizados para las proyecciones.
5. Identificar los resultados de los presupuestos y los escenarios financieros.

### 7.2 Ejecutar el análisis en Google Colab

1. Ingresar a [Google Colab](https://colab.research.google.com/).
2. Seleccionar la opción para abrir un cuaderno existente.
3. Cargar el archivo `Modelo_Presupuestario_Grupo_Bimbo_2027_2029.ipynb`.
4. Abrir el cuaderno de Python.
5. Verificar que las librerías necesarias estén disponibles.
6. Ejecutar las celdas en orden, desde el inicio hasta el final.
7. Cuando el programa solicite el archivo de Excel, seleccionar y cargar `Modelo_Presupuestario_Grupo_Bimbo_2027_2029.xlsx`.
8. Esperar a que finalice el procesamiento de la información.
9. Revisar las tablas, cálculos y resultados generados.
10. Consultar las gráficas y las comparaciones de escenarios.

### 7.3 Ejecutar el código Python

El archivo `Modelo_Presupuestario_Grupo_Bimbo_2027_2029.py` contiene el código fuente correspondiente al procesamiento y análisis de los datos.

Puede consultarse y ejecutarse en un entorno compatible con Python, como Google Colab o un editor de código que tenga instaladas las librerías requeridas.

Para obtener resultados reproducibles, se debe proporcionar el archivo de Excel utilizado como entrada y mantener disponibles las dependencias indicadas en este documento.

## 8. Resultados obtenidos

El modelo genera proyecciones financieras para los ejercicios 2027, 2028 y 2029.

Entre los principales resultados del escenario normal se encuentran:

| Indicador | 2027 | 2028 | 2029 |
|---|---:|---:|---:|
| Ventas proyectadas (MDP) | 452,569.12 | 477,460.42 | 501,333.44 |
| Utilidad de operación (MDP) | 36,194.76 | 38,185.47 | 40,094.75 |
| Utilidad neta (MDP) | 13,408.70 | 14,146.17 | 14,853.48 |
| Flujo neto presupuestado antes del financiamiento (MDP) | -15,132.13 | -15,969.31 | -16,772.99 |
| Saldo final de efectivo antes del financiamiento (MDP) | -6,597.13 | -22,566.44 | -39,339.43 |

Los resultados muestran un crecimiento de las ventas y las utilidades proyectadas. No obstante, el presupuesto de efectivo presenta saldos negativos antes del financiamiento, lo que permite identificar una posible necesidad de recursos adicionales para cubrir los desembolsos estimados.

El análisis de escenarios permite comparar los resultados bajo diferentes tasas de crecimiento y evaluar su efecto sobre las ventas y la utilidad neta.

## 9. Consideraciones y limitaciones

- Las proyecciones dependen de los supuestos establecidos para el periodo 2027–2029.
- Las tasas de crecimiento y los porcentajes utilizados representan parámetros académicos del modelo.
- Los resultados no deben interpretarse como estimaciones oficiales emitidas por Grupo Bimbo.
- El flujo de efectivo se presenta de manera simplificada y no incorpora todos los movimientos que integraría un estado de flujos de efectivo completo.
- Los saldos negativos del presupuesto de efectivo se presentan antes de considerar posibles alternativas de financiamiento.
- Los resultados pueden modificarse si se actualizan los supuestos o la información financiera de referencia.

## 10. Fuentes de información

La información utilizada para desarrollar el proyecto procede de documentos financieros publicados por Grupo Bimbo, correspondientes a los ejercicios históricos considerados en la construcción de la base de datos.

También se utilizaron las siguientes herramientas y recursos tecnológicos:

- Documentación oficial de Python.
- Documentación oficial de pandas.
- Documentación oficial de NumPy.
- Documentación oficial de Matplotlib.
- Documentación oficial de openpyxl.
- Google Colab.

## 11. Autoría

**Proyecto académico:** Elaboración de un presupuesto maestro y proyección de flujos de efectivo.

**Empresa analizada:** Grupo Bimbo, S.A.B. de C.V.

**Periodo de proyección:** 2027–2029.

**Elaborado por:** Atziri Amairany Arenas Jiménez.
