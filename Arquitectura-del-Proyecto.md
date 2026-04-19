# Arquitectura: Resolución de Causas Raíz (Causa 2 y 3)

Este sistema utiliza un pipeline orquestado de 9 agentes basados en Claude (Haiku, Sonnet, Opus) para transformar peticiones ciudadanas en lenguaje natural en expedientes estructurados y accionables, resolviendo las ineficiencias críticas detectadas en el proceso actual.

---

## 1. Causa 2: Información Enterrada
**Problema:** La información clave para resolver PQRSDs (normativas, precedentes, decretos) suele estar dispersa en textos densos, lo que ralentiza la respuesta.

### Solución del Sistema:
* **Banco Unificado de Conocimiento:** `apps/conocimiento/` centraliza las competencias de las 26 dependencias (según Decreto 883/2015) y un banco de precedentes históricos.
* **Búsqueda Semántica:** El **KnowledgeAgent (M6)** emplea embeddings para realizar scoring semántico. Esto permite extraer insights relevantes aunque no coincidan con las palabras clave exactas del usuario.
* **Anonimización Preventiva:** El **PrivacyAgent (M9)** procesa la información bajo los lineamientos de la Ley 1581/2012 antes de cualquier consulta, protegiendo datos personales.
* **Ejemplo:** Ante una consulta sobre "multas predial", el sistema recupera un precedente jurídico similar de 2024, incluso si la consulta del ciudadano no utiliza terminología técnica exacta.

---

## 2. Causa 3: Ausencia de Precedentes
**Problema:** Se pierde tiempo valioso repitiendo procesos de verificación desde cero porque no existe un historial organizado y consultable de casos resueltos anteriormente.

### Solución del Sistema:
* **Banco de Precedentes Activo:** Cada PQRSD procesada se almacena anonimizada en `conocimiento.models.Precedente`.
* **Similitud Inteligente:** El **KnowledgeAgent** filtra los precedentes mediante similitud semántica (no sintáctica), evitando falsos negativos.
* **Anti-alucinación:** El **ResponseAgent (M5)** actúa bajo estricto control, citando precedentes reales con metadatos y trazabilidad, generando respuestas que indican: *"Basado en X casos similares..."*.
* **Ejemplo:** Una consulta novedosa sobre "IA en ventanilla única" logra un match del 85% con casos previos de "digitalización de trámites empresariales", permitiendo al funcionario actuar sobre una base sólida.

---

## 3. Pipeline de Agentes y Flujo Técnico

El sistema orquesta 9 agentes en una secuencia lógica diseñada para optimizar el ciclo de vida de la PQRSD:

1.  **Intake & Filter (M1, M3):** Normalización multi-canal y validación de admisibilidad.
2.  **Clasificación (M2, M4):** Enrutamiento inteligente a las 26 dependencias basándose en el Decreto 883/2015 y división de peticiones compuestas.
3.  **Síntesis y Respuesta (M5, M6, M9):** Generación de respuestas humanizadas con base en precedentes y anonimización de datos.

> **Nota de Cumplimiento:** Cualquier acción que genere un efecto legal requiere validación por parte de un funcionario autorizado; el sistema no reemplaza el criterio humano, solo reduce la carga operativa.

---

## Especificaciones de Implementación

* **Infraestructura:** Stack robusto con PostgreSQL (Embeddings), Django REST Framework y Frontend en React 19.
* **Escalabilidad:** Procesamiento asíncrono y comandos de sync mediante `management/commands/sync_medata.py`.
* **Validación:** Panel de gestión en `/funcionarios/` donde el staff revisa las propuestas de IA con badges de confianza.
* **Despliegue:** Sistema "Ready-to-run" mediante `make setup` con configuración vía `.env`.