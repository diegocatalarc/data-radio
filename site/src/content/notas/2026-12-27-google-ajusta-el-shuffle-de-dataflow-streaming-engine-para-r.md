---
title: Google ajusta el shuffle de Dataflow Streaming Engine para reducir latencia
dek: Dos cambios en el shuffle, activados por defecto, recortan reintentos y bloqueos en las confirmaciones de estado.
region: nz
date: '2026-12-27'
why: Quienes operan pipelines de streaming en Apache Beam podrían ver menor latencia de cola y menos consumo de unidades de cómputo sin cambios de código, aunque la gestión de claves calientes sigue siendo necesaria.
source:
  name: IT Brief NZ
  url: https://itbrief.co.nz/story/google-cuts-latency-with-dataflow-streaming-engine-shuffle
tags:
- dataflow
- apache beam
- streaming
- google cloud
score: 7.0
demo: false
---
Google modificó dos componentes centrales del shuffle de Dataflow Streaming Engine y los dejó activados por defecto para quienes usan ese motor. El primero reemplaza las llamadas remotas por bundle por un número menor de flujos bidireccionales de larga duración entre workers conectados. Así, el control de flujo aplica contrapresión antes de que los receptores se saturen, se reducen las conexiones activas y baja el trabajo de reintentos.

El segundo cambio afecta las confirmaciones de estado. Cada rango de claves se divide ahora en sub-shards que confirman de forma independiente, de modo que una clave lenta ya no bloquea al resto del rango. Según Google, esto mejora la latencia de cola desde el percentil 90 en cargas sesgadas, aunque la latencia máxima de una clave caliente no cambia. Ambos ajustes no requieren modificar código ni configuración.
