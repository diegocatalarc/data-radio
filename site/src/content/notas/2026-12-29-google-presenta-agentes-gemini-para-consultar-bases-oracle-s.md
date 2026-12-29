---
title: Google presenta agentes Gemini para consultar bases Oracle sin mover datos
dek: Un orquestador Gemini coordina cuatro subagentes y cinco conectores MCP para consultar Oracle en su ubicación original, con controles de acceso y aprobación humana.
region: nz
date: '2026-12-29'
why: Para equipos de datos y plataforma, el enfoque sugiere que se podrían consultar bases Oracle con lenguaje natural sin replicar datos ni relajar los controles de acceso existentes.
source:
  name: IT Brief NZ
  url: https://itbrief.co.nz/story/google-unveils-gemini-agents-for-oracle-databases
tags:
- google cloud
- oracle
- agentes de ia
- mcp
score: 7.0
demo: false
---
Google describió un sistema multiagente que permite a Gemini consultar bases Oracle donde ya residen, en entornos mixtos. El diseño abarca servicios Oracle AI Database@Google Cloud y despliegues autogestionados de Oracle Database 19c en Compute Engine. Un único orquestador Gemini, construido con el Agent Development Kit de código abierto de Google, coordina cuatro subagentes y funciona sobre Autonomous AI Database, Exadata, Exascale, Base Database Service y Oracle 19c en máquinas virtuales de Compute Engine.

La arquitectura se divide en tres capas: interfaz, control de agentes y ejecución de datos. Las solicitudes pasan por Model Armour antes de que el coordinador reparta tareas entre subagentes y backends configurables de Model Context Protocol. El sistema admite cinco opciones de servidor MCP, seleccionadas mediante un router YAML según el esquema, para adaptarse a restricciones de red y seguridad. Las consultas usan roles de mínimo privilegio sin permisos DDL, y toda escritura requiere aprobación humana, con instantáneas JSON de antes y después y reversión en un clic.
