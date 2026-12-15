Una extensión oficial, con el nombre correcto del editor, se distribuyó durante unas 11 horas con una puerta trasera SSH. 🔍

Como trabajo final del módulo de inteligencia de amenazas en Campuslands (AI Cyber Defense Academy), analicé el compromiso de la extensión de Claude Code que se sirvió desde el marketplace de Cursor el 29 de octubre de 2026.

Lo que más me llamó la atención es la cadena: según el informe de causa raíz de Cursor, todo empezó con una clave expuesta en un proveedor de IA. Después vinieron trazas de agentes de programación con credenciales sin redactar, movimiento lateral a sistemas internos y, por último, acceso de escritura a la caché del marketplace. El paquete llegó a los equipos de los desarrolladores con el identificador legítimo de la extensión.

Qué hice en la investigación:
🔹 Contrasté los avisos de Cursor con los análisis técnicos de Microsoft Threat Intelligence y Phorion, separando hechos, hipótesis y vacíos de información.
🔹 Mapeé el comportamiento a MITRE ATT&CK, distinguiendo lo que se ejecutó de lo que solo se intentó. Por ejemplo, el acceso SSH remoto falló en la mayoría de equipos por falta de privilegios.
🔹 Documenté los IOC con su fuente y su nivel de confianza, y expliqué por qué este incidente no tiene CVE.
🔹 Escribí consultas KQL de búsqueda y un procedimiento de triage para un SOC.
🔹 Preparé una versión ejecutiva con evaluación de riesgo y decisiones recomendadas.

Tres aprendizajes:
1️⃣ Los primeros reportes pueden equivocarse: varios situaron el paquete en Open VSX antes de que se confirmara el canal real. Hay que esperar a la fuente primaria.
2️⃣ Los datos que generan los agentes de IA también son superficie de ataque.
3️⃣ El mínimo privilegio sigue siendo uno de los controles que más rinden.

El informe completo (HTML interactivo y PDF), los IOC y las consultas están en mi repositorio de GitHub: [enlace al repositorio]

Agradezco cualquier comentario, sobre todo de quienes trabajan en CTI o en un SOC.

#CyberThreatIntelligence #CTI #SOC #MITREATTACK #SupplyChainSecurity #AISecurity #ThreatHunting #KQL #Ciberseguridad #Campuslands
