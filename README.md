🏥 Healthcare Real-Time Data Pipeline (Medallion Architecture)

Pipeline de Ingeniería de Datos de extremo a extremo construido sobre Databricks utilizando Apache Spark Structured Streaming, Delta Lake y Unity Catalog. El proyecto simula la ingesta y monitoreo continuo de signos vitales de pacientes en Unidades de Cuidados Intensivos (UCI) a partir del dataset clínico abierto MIMIC-IV Demo.

🏗️ Arquitectura del Proyecto

El flujo sigue una Arquitectura Medallion (Bronze, Silver, Gold) diseñada para garantizar trazabilidad, calidad de datos y procesamiento stateful en tiempo real:
Mostrar el código
Descargar diagrama en formato SVG

Detalle de Capas

1. Capa Bronze (bronze_chartevents):
	• Ingesta incremental mediante Databricks Auto Loader (cloudFiles) simulando micro-lotes (maxFilesPerTrigger=1).
	• Aplicación de contratos de datos explícitos (StructType) para evitar costos de inferencia y errores de esquema.
	• Incorporación de metadatos de auditoría (ingestion_timestamp).
2. Capa Silver (silver_vitals_clean & silver_dim_items):
	• Lectura en streaming desde Bronze y filtrado de registros nulos o fisiológicamente inválidos (valuenum <= 0).
	• Deduplicación de eventos por clave natural (subject_id, stay_id, charttime, itemid).
	• Enriquecimiento mediante un Stream-Static Join contra la tabla dimensional silver_dim_items para traducir códigos médicos (itemid) a nombres clínicos legibles.
3. Capa Gold (gold_vitals_window_metrics):
	• Procesamiento stateful con Watermarking (30 minutes) para manejar eventos tardíos sin desbordar memoria.
	• Agregaciones por ventanas de tiempo de 15 minutos calculando promedio, mínimo, máximo y conteo de mediciones por paciente.
	• Motor de reglas de negocio clínicas para detección automática de anomalías (Taquicardia, Bradicardia, Fiebre e Hipoxia).

🛠️ Stack Tecnológico

• Plataforma & Gobernanza: Databricks (Serverless Compute), Unity Catalog Volumes.
• Procesamiento: Apache Spark (PySpark), Spark Structured Streaming, Auto Loader.
• Almacenamiento: Delta Lake (transacciones ACID, Time Travel).
• Consultas & Analítica: Spark SQL.

📂 Estructura del Repositorio

Se basa en un archivo Trabajo de Archivos Medicos.ipynb que contiene las siguientes instrucciones:
• Configuración de rutas, esquema explícito e ingesta streaming con Auto Loader.
• Carga de catálogo dimensional, reglas de calidad, deduplicación y Stream-Static Join.
• Agregaciones temporales con watermarking, lógica de alertas y consultas analíticas finales.

🚀 Cómo reproducir este proyecto

1. Descargar los archivos chartevents.csv.gz y d_items.csv.gz desde PhysioNet MIMIC-IV Clinical Database Demo.
2. Crear un Unity Catalog Volume en Databricks (/Volumes/workspace/default/landing_zona_medica/).
3. Subir d_items.csv a la raíz del volumen y los lotes de chartevents.csv dentro de la subcarpeta /stream_input/.
4. Ejecutar la notebook.

## Evidencia y Linaje de Datos

###Linaje de Datos (Unity Catalog)
![Linaje de datos](images/gold_vitals_window_metrics_lineage_graph.png)

###Monitoreo de Signos Vitalies y Alertas (Capa Gold)
![Resultados Capa Gold](images/Delta tables.png)
