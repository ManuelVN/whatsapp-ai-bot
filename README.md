# WhatsApp AI Assistant (Evolution API + n8n + Google Gemini)

Asistente de WhatsApp autohospedado en Linux con Docker, integrando **Evolution API**, **n8n** y **Google Gemini**.

## Arquitectura
- **Docker / Docker Compose**: ejecución y reinicio automático de contenedores.
- **Evolution API**: conexión de instancia WhatsApp y envío de eventos por webhook (`MESSAGES_UPSERT`).
- **n8n**: recepción por webhook, filtro de mensajes propios (`fromMe`), agente con **Google Gemini Chat Model** y envío de respuesta vía HTTP a Evolution API.
- **PostgreSQL**: base de datos para n8n.

## Puesta en marcha segura
1. Copia `.env.example` a `.env` y rellena tus propias credenciales (nunca subas `.env`).
2. Inicia los servicios con Docker Compose.
3. Importa el flujo de n8n (verificando que no contenga credenciales ni datos personales) y configura tus credenciales en el editor.
4. Publica el flujo en n8n y habilita el webhook en Evolution API cuando esté listo; despúblicalo o desactiva el webhook para pausarlo.
