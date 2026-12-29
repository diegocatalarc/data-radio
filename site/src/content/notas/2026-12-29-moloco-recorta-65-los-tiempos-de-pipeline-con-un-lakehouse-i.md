---
title: Moloco recorta 65% los tiempos de pipeline con un lakehouse Iceberg en Google Cloud
dek: La empresa de adtech migró su plataforma a Apache Iceberg sobre Cloud Storage y Managed Spark, con mejoras de hasta 80% en algunas cargas.
region: nz
date: '2026-12-29'
why: Muestra cómo separar cómputo y almacenamiento con formatos abiertos puede recortar costos operativos y tiempos de ejecución en cargas de petabytes, un patrón relevante para equipos de datos que evalúan arquitecturas lakehouse.
source:
  name: IT Brief NZ
  url: https://itbrief.co.nz/story/moloco-cuts-pipeline-runtimes-65-with-iceberg-lakehouse
tags:
- iceberg
- lakehouse
- spark
- google cloud
score: 7.0
demo: false
---
Moloco rediseñó su plataforma de datos como un lakehouse Apache Iceberg en Google Cloud, lo que redujo los tiempos promedio de pipeline en 65%. La compañía procesa más de un billón de solicitudes de puja programática y seis mil millones de eventos al día. El nuevo esquema también eliminó fallos por falta de memoria y dio a analistas e ingenieros acceso a conjuntos completos, sin muestreo, almacenados en Cloud Storage.

El procesamiento pesado corre en Managed Service for Apache Spark y escribe directamente en tablas Iceberg, consultables desde BigQuery, Spark y Colab Enterprise sin mover datos. La partición alineada con la ingesta horaria permite que una reejecución reemplace la partición en lugar de duplicar registros. Además, el bucketing por clave de unión y Storage Partitioned Join eliminan el shuffle de red en joins grandes.
