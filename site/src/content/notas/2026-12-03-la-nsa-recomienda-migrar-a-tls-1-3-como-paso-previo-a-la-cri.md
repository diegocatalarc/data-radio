---
title: La NSA recomienda migrar a TLS 1.3 como paso previo a la criptografía post-cuántica
dek: La agencia estadounidense publica una guía de seis pasos que prioriza el cambio de versión de TLS para reducir la exposición antes de adoptar algoritmos post-cuánticos.
region: au
date: '2026-12-03'
why: Para los equipos de datos y analítica en Australia, la guía anticipa requisitos de inventario y rotación de certificados que podrían afectar a infraestructuras TLS y cadenas de confianza. El documento cita además orientación del ACSC australiano sobre preguntas a proveedores.
source:
  name: iTnews
  url: https://www.itnews.com.au/news/nsa-says-get-off-tls-12-to-start-post-quantum-migration-630834?utm_source=feed&utm_medium=rss&utm_campaign=iTnews+
tags:
- seguridad
- criptografía
- tls
- post-cuántica
score: 8.0
demo: false
---
La NSA señala que actualizar los servidores a TLS 1.3 es una de las vías más rápidas para reducir la exposición mientras las organizaciones avanzan hacia la criptografía post-cuántica. Según la agencia, el cambio suele aportar una reducción de riesgo inmediata mediante ajustes de configuración, sin esperar rediseños mayores ni depender de forma significativa de proveedores. Los métodos híbridos de intercambio de claves que menciona, definidos en el RFC 10024 del IETF, solo están especificados para TLS 1.3, por lo que los servidores con versiones anteriores no pueden emplearlos.

El aviso "Immediate Actions to Push Toward Post-Quantum" establece seis pasos y apunta a sistemas de seguridad nacional y a la base industrial de defensa de Estados Unidos. Comienza con un inventario del uso de criptografía en TLS, IPsec, SSH, certificados, firma de código, wi-fi y credenciales de identidad. Luego exige autoridades de certificación y raíces de confianza post-cuánticas, y la reemisión de certificados y refirma de software y firmware. La NSA también advierte contra mantener activas las configuraciones antiguas tras aplicar las actualizaciones.
