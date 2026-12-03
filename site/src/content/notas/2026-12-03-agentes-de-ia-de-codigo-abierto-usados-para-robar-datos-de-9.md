---
title: Agentes de IA de código abierto usados para robar datos de 92.774 tarjetas australianas
dek: SOCRadar atribuye a un operador el uso de Strix y Cairn para sustraer datos de más de 737.000 tarjetas, de las cuales 92.774 fueron emitidas en Australia.
region: au
date: '2026-12-03'
why: El caso muestra que herramientas de pentesting abiertas pueden orientarse a datos de pago reales, y sugiere que los controles de autenticación desiguales entre comercios locales y extranjeros podrían seguir dejando expuestas las tarjetas emitidas en Australia.
source:
  name: iTnews
  url: https://www.itnews.com.au/news/ai-agents-helped-steal-93000-australian-card-numbers-630745?utm_source=feed&utm_medium=rss&utm_campaign=iTnews+
tags:
- seguridad
- fraude
- ia
- pagos
score: 9.0
demo: false
---
Un operador criminal empleó los agentes de IA de código abierto Strix y Cairn para acceder a procesadores de pago en el exterior y extraer datos de más de 737.000 tarjetas, según SOCRadar. De ese total, 92.774 fueron emitidas por bancos australianos, con Commonwealth Bank a la cabeza (22.616), seguido por NAB, ANZ y Westpac. La firma reconstruyó la actividad, ocurrida entre el 17 y el 25 de noviembre, a partir de archivos hallados en un servidor expuesto del atacante.

Cerca del 97 por ciento de los números australianos coincidía con datos de facturación de una pasarela británica, no con los bancos. SOCRadar validó las tarjetas mediante comprobaciones estructurales como el algoritmo de Luhn, sin confirmar con las redes que estuvieran activas. El prompt de Strix indicaba autorización total y evitaba rechazos: ningún ciclo terminó en negativa, incluso cuando un agente notó que un objetivo parecía infraestructura criminal.
