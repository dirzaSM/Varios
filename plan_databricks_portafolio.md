# Plan: acreditaciones Databricks + portafolio freelance

**Objetivo:** perfil creíble para trabajos cortos (2–10 h) de Databricks/PySpark, sin comprometer el trabajo full-time ni usar activos del banco.

**Regla base:** todo con correo personal. Nada de código, datos, diagramas, nombres de sistemas ni capturas de BancoSol. Portafolio 100% con datos sintéticos.

---

## Fase 1 — Acreditaciones gratuitas (semana 1)

Todas gratis, con badge verificable vía Accredible. Se reclaman en `customer-academy.databricks.com`.

| # | Acreditación | Duración | Por qué | Estado |
|---|---|---|---|---|
| 1 | **Databricks Fundamentals** | ~90 min, 20 preguntas | Disponible en español. Badge inmediato. Es la base. | ☐ |
| 2 | **Platform Architect – Azure** | 1–2 h | Calza directo con tu stack real. | ☐ |
| 3 | **Platform Administrator** | 1–2 h | Complementa la anterior. Unity Catalog, identidad, costos. | ☐ |
| 4 | **Generative AI Fundamentals** | 1–2 h | Sirve para Mercor/Handshake, no tanto para Workana. | ☐ |
| 5 | **AI Agent Fundamentals** | 1–2 h | Opcional. Tomala si sobra tiempo. | ☐ |

**Al terminar cada una:**
- ☐ Reclamar badge en Accredible (llega hasta 48 h después)
- ☐ Cargar en LinkedIn
- ☐ Cargar en Workana → sección *Certificaciones*

---

## Fase 2 — Portafolio en GitHub (semanas 2–4)

Esto vale el **+30%** del perfil de Workana y sirve igual en Mercor, Handshake y LinkedIn.

**Entorno:** Databricks Free Edition (gratis, permanente). Nunca la workspace del banco.

### Repo 1 — `pyspark-job-optimization`
Un job mal escrito, y el mismo job optimizado.

- ☐ Generar dataset sintético (~5M filas, con skew intencional)
- ☐ `notebooks/01_baseline.py` — versión ingenua: shuffles innecesarios, sin broadcast, particionado malo
- ☐ `notebooks/02_optimized.py` — versión corregida
- ☐ Capturas del Spark UI: antes y después
- ☐ Tabla de resultados: tiempo, shuffle read/write, stages
- ☐ README explicando **por qué** cada cambio, no solo qué se cambió

### Repo 2 — `delta-batch-validation`
Patrón de validación por lotes con manejo de rechazos.

- ☐ Ingesta con Auto Loader hacia tabla Delta
- ☐ Reglas de validación por capas (esquema, tipos, negocio)
- ☐ Tabla de rechazos con motivo del fallo
- ☐ Idempotencia: reprocesar el mismo lote no duplica
- ☐ README con el diagrama del flujo (Mermaid)

### Repo 3 — `correlation-id-traceability` *(opcional)*
- ☐ Correlation ID atravesando ingesta → transformación → salida
- ☐ Consulta de ejemplo que reconstruye el recorrido de un registro
- ☐ README con el caso de uso de auditoría

**Cada README debe tener:** qué problema resuelve, cómo correrlo, y qué decisión de diseño se tomó. En inglés — te sirve en las tres plataformas.

---

## Fase 3 — Certificación paga (opcional, 4–6 semanas)

**Databricks Certified Data Engineer Associate** — USD 200, 45 preguntas, 90 min, vence a los 2 años.

- ☐ **Primero:** preguntar a RRHH/capacitación si BancoSol lo cubre
- ☐ Descargar el *exam guide oficial* — el syllabus cambió en mayo 2026 (7 secciones; se agregó Lakeflow Jobs, CI/CD y Troubleshooting; se quitó Delta Sharing). Muchas guías online tienen el temario viejo.
- ☐ Curso gratuito "Data Engineering with Databricks" en Academy

**Brechas probables** (lo que no tocás a diario — ahí va el 70% del estudio):
- ☐ Unity Catalog en profundidad
- ☐ Databricks Asset Bundles
- ☐ Databricks CLI
- ☐ Auto Loader vs COPY INTO vs Lakeflow Connect
- ☐ Lakeflow Declarative Pipelines (= el ex Delta Live Tables)
- ☐ Troubleshooting en Spark UI

Lo que ya tenés: PySpark, Delta, MLflow, modelado de datos.

---

## Perfil Workana — pendientes

- ☐ Sacar "Tareas de Oficina" de habilidades
- ☐ Precio/hora: Bs 250 (no bajarlo)
- ☐ "Sobre mí" con el párrafo de límites explícitos (solo tareas de 2–10 h, asincrónicas)
- ☐ Empresa: "Entidad financiera regulada (Bolivia)", no el nombre del banco
- ☐ Idiomas: agregar inglés
- ☐ Límite de proyectos en curso: dejar en 1
- ☐ Foto de perfil
- ☐ Certificados de Udemy: cargarlos *después* de los badges de Databricks

**No usar** el único test gratuito de Workana: el catálogo no tiene nada de datos (SQL y Database devuelven cero resultados).

---

## Antes de aceptar el primer trabajo

- ☐ Revisar contrato con BancoSol: exclusividad, conflicto de interés, propiedad intelectual
- ☐ Si hay ambigüedad, consultar con RRHH/compliance **antes** de firmar nada externo
- ☐ Definir horario fijo de dedicación (ej. 21:00–23:00 días hábiles) y no invadir horario laboral
