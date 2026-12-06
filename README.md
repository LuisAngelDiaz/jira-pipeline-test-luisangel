# Jira Pipeline Test

Este repositorio es mi tarea de automatización con GitHub Actions y Jira. La idea es simple: cuando subo un commit a una rama que lleva la clave de un ticket (por ejemplo `TS-2`), el ticket se actualiza solo, sin que yo tenga que abrir Jira.

## Qué hace el pipeline

Cada vez que hago `push`, se ejecuta el workflow `.github/workflows/jira-sync.yml` y hace lo siguiente:

1. Busca la clave del ticket en el nombre de la rama. Si no la encuentra ahí, la busca en el mensaje del commit.
2. Si encontró una clave, hace tres cosas en Jira:
   - Agrega un comentario con el autor, la rama, el mensaje y el enlace del commit.
   - Mueve el ticket al estado **Code Review**.
   - Asigna el campo **Code Reviewer** a una persona de mi proyecto.
3. Si no encontró ninguna clave, el pipeline termina sin errores y no toca ningún ticket.

## Secrets que necesita

Ningún dato sensible está escrito en el código. Todo se guarda como secret en GitHub (Settings > Secrets and variables > Actions). Estos son los nombres, sin valores:

| Nombre | Para qué sirve |
|---|---|
| `JIRA_BASE_URL` | La dirección de mi sitio de Jira |
| `JIRA_USER_EMAIL` | El correo de la cuenta de Atlassian dueña del token |
| `JIRA_API_TOKEN` | El API token de Atlassian |
| `JIRA_REVIEWER_ACCOUNT_ID` | El accountId de la persona que va a ser el revisor |
| `JIRA_REVIEWER_FIELD_ID` | El id del campo personalizado Code Reviewer |

## Cómo lo probé

- **Prueba 1 (con clave):** hice un commit en la rama `feature/TS-2-prueba-pipeline`. El ticket recibió el comentario, pasó a Code Review y quedó con revisor.
- **Prueba 2 (sin clave):** hice un commit en la rama `feature/sin-ticket`. El pipeline terminó en verde y no modificó ningún ticket.
