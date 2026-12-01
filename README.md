# PROYECTO-BD_MINERA_FINAL
GLORE Perú S.A.C. — Solución de Inteligencia de Negocios y Big Data

Gestión de producción, extracción, ventas e importación mineral

Proyecto final del curso Base de Datos Avanzadas y Big Data (NRC 26043) — Carrera de Ingeniería de Sistemas Computacionales, Facultad de Ingeniería. Período 2026-2.

📌 Descripción

GLORE Perú S.A.C. gestiona de forma fragmentada sus registros de extracción, leyes de mineral y despachos de lotes. Esto retrasa la entrega de información confiable a sus compradores internacionales y genera riesgo de penalidades, sobreventas y pérdida de confianza comercial.

Este proyecto integra dos soluciones complementarias:

Solución BI: base transaccional (OLTP) en SQL Server, proceso ETL con reglas de calidad, Data Warehouse en esquema estrella y dashboard en Power BI Desktop.
Solución Big Data: pipeline en PySpark sobre Databricks Community Edition (ingesta, limpieza Silver, agregaciones Gold y persistencia en Delta Lake).

⚠️ Los datos son simulados con fines académicos. No contienen información confidencial ni datos personales reales.

🏗️ Arquitectura
CSV / Fuentes  ──►  Big Data (PySpark + Delta Lake)  ──►  JDBC  ──►  Data Mart
                                                                       │
OLTP (GLORE_PERU) ──► Staging (stg) ──► ETL (etl.sp_Cargar_DW) ──► DW (GLORE_PERU_DW, esquema estrella)
                                                                       │
                                                                       ▼
                                                              Power BI Desktop

Modelo dimensional (esquema estrella)

Tipo	Tablas
Hechos	FactProduccion, FactVentas, FactGastos
Dimensiones	DimTiempo, DimYacimiento, DimTipoMineral, DimCliente, DimTipoGasto

Se aplica SCD Tipo 2 en DimCliente y DimYacimiento.

Reglas de calidad del ETL (R1–R5): valores numéricos > 0, integridad referencial, ley del mineral entre 0 % y 100 %, detección de duplicados y existencia de clientes. Los registros rechazados se envían a etl.ErrorCarga.

🛠️ Tecnologías
Componente	Herramienta
OLTP y Data Warehouse	SQL Server 2022 Developer Edition
Visualización	Power BI Desktop (modo Importar)
Big Data	Apache Spark / PySpark en Databricks Community Edition
Almacenamiento	Unity Catalog Volumes y Delta Lake
Análisis y gráficos	Python (matplotlib / seaborn)
Control de versiones	Git / GitHub
📁 Estructura del repositorio
PROYECTO-BD_MINERA_FINAL/
├── BI/                Scripts SQL: OLTP, Data Warehouse, ETL (GLORE_PERU_DW.sql)
├── BIG DATA/          Notebook de Databricks (GLORE_SAC.ipynb) y dataset
├── EDA/               Análisis exploratorio de datos
├── EXPERIMENTOS/      Experimentos, scripts y resultados
├── GUIAS/             Manuales y guías de instalación
├── VISUALIZADORES/    Dashboards y gráficos
└── README.md
⚙️ Requisitos

Solución BI

SQL Server 2022 (Developer o Express) y SQL Server Management Studio
Power BI Desktop (64 bits)

Solución Big Data

Cuenta en Databricks Community Edition
🚀 Instalación y uso
1. Clonar el repositorio
bash
git clone https://github.com/JOEW07/PROYECTO-BD_MINERA_FINAL.git
cd PROYECTO-BD_MINERA_FINAL
2. Solución BI
Abre SQL Server Management Studio y conéctate a tu instancia (por ejemplo localhost\SQLEXPRESS).
Ejecuta el script de la base transaccional (GLORE_PERU_SAC.sql) para crear GLORE_PERU con 13 tablas, 4 procedimientos almacenados y los datos de prueba (12 extracciones y 7 ventas).
Ejecuta BI/GLORE_PERU_DW.sql para crear GLORE_PERU_DW (data mart, ETL, vista, trabajo y cargas).
Verifica la primera carga: 33 registros leídos, 27 cargados, 6 rechazados. En la segunda carga debe haber 0 nuevos y 0 rechazados (el ETL es idempotente).
Abre GLORE_Dashboard.pbix en Power BI Desktop, actualiza la conexión a tu servidor SQL y pulsa Actualizar.
3. Solución Big Data
Ingresa a tu workspace de Databricks Community Edition.
Sube produccion_glore_peru.csv a un Volume, por ejemplo: /Volumes/workspace/ef_glore-sac/datos/Archivo/.
Importa el notebook BIG DATA/GLORE_SAC.ipynb.
Ejecuta las celdas en orden:
Verificación del archivo (%fs head)
Ingesta: spark.read.csv(..., header=True, inferSchema=True)
Validación del esquema
Limpieza Silver (deduplicación, nulos, anomalías temporales, atípicos IQR)
Agregaciones Gold (toneladas, ley ponderada, metal contenido)
Persistencia en Delta Lake
📊 Resultados principales

Solución BI

El esquema estrella simplifica las consultas agregadas respecto al modelo transaccional.
Las validaciones con transacciones ACID evitaron inconsistencias de stock en el 100 % de las pruebas.

Solución Big Data (250 registros, 19 columnas, 5 yacimientos, 4 minerales: oro, plata, cobre y zinc)

27 duplicados eliminados → 223 registros limpios.
0 nulos en campos críticos.
8 anomalías temporales marcadas (dias_a_procesar < 0).
28 valores atípicos identificados por IQR y conservados para trazabilidad.
🧪 Experimentos

Los experimentos están en la carpeta EXPERIMENTOS/:

N.°	Experimento
1	Aumento de volumen
2	Cambio en la respuesta de un dashboard de Databricks
3	Comparación del rendimiento de consultas analíticas (BI vs Big Data)
Autores
Integrante
Vasquez Velasquez, Joe Jarel
Garcia Gonzales, Alessandro Gabriel
Lopez Perez, Gonzalo Juan
Brophy Montes, Jean Pierre Carlos
Azaña Silva, Valentin

Docente: Victor Isaac Chavez Bardales
