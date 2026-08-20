# Ecosistema de Automatización IA — Triage de Consultas

Entrega final del curso IA Automation (Coderhouse). Sistema que recibe
una consulta de cliente, la clasifica con la API de Claude, la enruta
según urgencia, pasa por aprobación humana si es crítica, y responde
al cliente por Gmail — con manejo de errores y trazabilidad en cada paso.

## Archivos de este repositorio

| Archivo | Contenido |
|---|---|
| `arquitectura-sistema.pdf` | Diagrama de arquitectura del sistema (triggers, IA, router, HITL, salidas) |
| `01-esquema-datos.pdf` | Manual operativo de datos: esquema de tablas + JSON de transferencia |
| `02-prompts-y-costos.pdf` | Prompts de clasificación de IA + matriz de optimización de costos |
| `03-seguridad-resiliencia.pdf` | Minimización de datos, rutas de error y puntos de Human-in-the-loop |
| `workflow-triage-ia.json` | Blueprint del flujo, importable directo en n8n |

## Enlaces obligatorios

- **Base de datos (modo lectura)**: https://airtable.com/invite/l?inviteId=invdOuBLVJLSGeB7U&inviteToken=c392bdff4de125b76b10117f287940f4a6a3d513e776c32198f1095efcae90db&utm_medium=email&utm_source=product_team&utm_content=transactional-alerts

- **Dashboard de control**: https://airtable.com/appiTfXp4UMGeNoNo/shrLNmMyZSzXkK40N

- **Video demo (3 min)**: https://drive.google.com/file/d/10jHZpBTA34K1kSfa9U6TMMIAugsctAdq/view?usp=sharing

## Evidencia de funcionamiento

Ver las capturas de pantalla incluidas en este repositorio, que muestran:
el lienzo completo del workflow, una ejecución exitosa en n8n, la tabla
de Airtable con datos reales procesados, y el mensaje de Slack con los
botones de aprobación humana (HITL).

## Stack utilizado

- **Orquestador**: n8n
- **Base de datos**: Airtable
- **Procesamiento IA**: Anthropic Claude API
- **Canal de salida**: Gmail + Slack
