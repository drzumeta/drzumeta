# Agente personal para Teams con infraestructura 100% open source

Este documento adapta el plan anterior para que toda la infraestructura (excepto el cliente Teams) use componentes open source y autoservidos. Mantiene el canal de conversación en Microsoft Teams, pero el backend, almacenamiento y orquestación son libres.

## Objetivos
- **Tracking de tareas:** crear, editar y cerrar tareas con prioridades, etiquetas y recordatorios.
- **Reportes automáticos:** resúmenes diarios/semanales de avance, bloqueos y próximos vencimientos.
- **Eficiencia personal:** sugerencias de enfoque, plantillas de respuesta y “nudges” proactivos.

## Arquitectura abierta
- **Canal de chat:** Microsoft Teams + bot registrado con manifest estándar. El bot usa el **Bot Framework SDK (MIT)** o **Rasa** como adaptador HTTP.
- **Orquestador/NLU:**
  - **Rasa** para intents y entidades (open source, Python).
  - Resumen/redacción con **LLMs autoalojados** vía **Ollama** (Llama 3, Mistral) o **vLLM**/**text-generation-inference**.
  - **LangChain** o **LlamaIndex** para cadenas de prompts y recuperación opcional.
- **Backend API:** servicio FastAPI/Node que expone endpoints del bot, gestiona autenticación y llama a tareas/LLM.
- **Gestión de tareas:**
  - Base de datos **PostgreSQL** con modelo simple de tareas (estado, prioridad, etiquetas, due date, asignado).
  - Opcional: integrar con **Focalboard/Mattermost Boards** o **Kanboard** mediante sus APIs REST (también open source).
- **Jobs y recordatorios:** **Celery + Redis** o **Temporal.io (MIT)** para cron y recordatorios proactivos.
- **Almacenamiento de archivos:** **MinIO** (S3 compatible) para adjuntos y backups de conversación.
- **Observabilidad:** **Prometheus + Grafana** para métricas, **Loki** para logs centralizados.
- **Infraestructura y despliegue:** contenedores **Docker/Podman** orquestados con **Docker Compose** o **Kubernetes** (K3s/microk8s). CI/CD con **GitHub Actions** o **Woodpecker CI**.

## Flujo de alto nivel
1. Teams envía el mensaje al endpoint del bot (HTTPS).
2. El adaptador (Bot Framework HTTP o webhook de Rasa) normaliza el mensaje y lo envía al orquestador.
3. Rasa detecta intent/entidades; el backend consulta Postgres o Focalboard/Kanboard según configuración del usuario.
4. Para resúmenes/priorización, se llama al LLM autoalojado (Ollama/vLLM) usando un prompt estructurado.
5. El backend devuelve Adaptive Cards/JSON a Teams con listas de tareas, formularios o reportes.
6. Celery/Temporal programa recordatorios y envía mensajes proactivos usando el token/conversación almacenado.

## Comandos sugeridos
- `/tarea nueva "titulo" --due 2024-06-01 --pri alta --tag reporting`
- `/hoy` lista prioridades del día con due date <= hoy.
- `/reporte semanal` genera resumen de tareas completadas, pendientes y bloqueos.
- `/bloqueos` crea un quick form para reportar impedimentos.
- `/focus 90` inicia bloque de enfoque con recordatorio al cierre.

## MVP en pasos
1. **Bot + webhook**: endpoint HTTPS con Bot Framework SDK (C#/Node) o Rasa; responder `pong` y eco.
2. **Modelo de tareas mínimo en Postgres**: CRUD de tareas vía API; comandos `/tarea nueva`, `/listar`, `/cerrar`.
3. **Recordatorios**: Celery/Redis con jobs cada hora para due dates próximos; mensajes proactivos.
4. **Reportes**: job diario/semanal que consulta Postgres y resume con LLM local (Ollama `llama3:8b`).
5. **Eficiencia UX**: Adaptive Cards con botones para estado rápido, y plantillas de respuesta.

## Seguridad y datos
- HTTPS con **Caddy** o **Traefik** (MIT) con Let’s Encrypt.
- Tokens de Teams y credenciales en **Vault** o **Doppler open source**; rotación y mínimos privilegios.
- Sanitizar logs; anonimizar texto antes de enviarlo al LLM si hay datos sensibles.

## Cómo empezar (local con Docker Compose)
- Servicios: `bot` (FastAPI/Node), `rasa`, `ollama` (modelo descargado), `postgres`, `redis`, `celery-worker`, `celery-beat`, `caddy`, `prometheus`, `grafana`.
- Variables clave: `TEAMS_BOT_APP_ID/SECRET`, `POSTGRES_*`, `OLLAMA_HOST`, `REDIS_URL`.
- Scripts Makefile: `make up`, `make down`, `make ingest-model`, `make test`.

## Métricas de éxito
- Tareas creadas/actualizadas por semana desde Teams.
- Porcentaje de tareas con due date y prioridad asignada.
- Tiempo promedio de respuesta del bot (<1.5s sin LLM; <4s con LLM).
- Adopción de reportes automáticos (aperturas por usuario) y reducción de tareas vencidas.
