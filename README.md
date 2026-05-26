# 🚦 AACTIC — Agente de IA para la Atención Ciudadana de Tránsito en Colombia

[![n8n](https://img.shields.io/badge/n8n-workflow-orange)](https://n8n.io)
[![Gemini](https://img.shields.io/badge/Google-Gemini%20AI-blue)](https://ai.google.dev)
[![Supabase](https://img.shields.io/badge/Supabase-Vector%20Store-green)](https://supabase.com)
[![Telegram](https://img.shields.io/badge/Telegram-Bot-blue)](https://telegram.org)

**AACTIC** es un agente conversacional de inteligencia artificial desplegado en Telegram que responde preguntas ciudadanas sobre movilidad, tránsito y el Código Nacional de Tránsito de Colombia (Ley 769 de 2002). Utiliza una arquitectura RAG (*Retrieval-Augmented Generation*) para fundamentar sus respuestas en documentos oficiales.

---

## 📐 Arquitectura del sistema

```
┌─────────────────────────────────────────────────────────┐
│                   PIPELINE DE INGESTA                   │
│                                                         │
│  Google Drive ──► Edit Fields ──► Download ──► Extract  │
│                                                   │      │
│                                    Supabase ◄─────┘      │
│                                  Vector Store            │
│                              (pgvector + Gemini)         │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                  PIPELINE DE CONSULTA                   │
│                                                         │
│  Telegram ──► AI Agent (Gemma 4 31B) ──► Telegram       │
│                   │         │                           │
│          Postgres DB    Supabase RAG                    │
│          (memoria)      (documentos)                    │
└─────────────────────────────────────────────────────────┘
```

Para una descripción detallada consulta [`docs/arquitectura.md`](docs/arquitectura.md).

---

## 🤖 Modelo de IA utilizado

| Componente | Modelo | Rol |
|---|---|---|
| Generación de respuestas | `google/gemma-4-31b-it` | LLM principal del agente |
| Embeddings (ingesta) | `Google Gemini Embeddings` | Vectorización de documentos |
| Embeddings (consulta RAG) | `Google Gemini Embeddings` | Vectorización de preguntas |

### Validación del modelo

- **Apropiado para el dominio**: Gemma 4 es un modelo multilingüe con buen desempeño en español y comprensión de textos jurídicos y normativos.
- **RAG como estrategia de validación**: Al anclar las respuestas en documentos oficiales, se reduce la alucinación y se puede auditar cada respuesta contra su fuente.
- **Memoria persistente**: El historial en PostgreSQL permite evaluar la coherencia conversacional en sesiones largas.

---

## 📁 Estructura del repositorio

```
AACTIC/
├── workflows/
│   ├── Base_de_Conocimiento.json   # WF1: Ingesta de documentos a vector store
│   └── AACTIC_chatbot.json         # WF2: Agente conversacional en Telegram
├── docs/
│   ├── arquitectura.md             # Diagrama y descripción técnica detallada
│   ├── configuracion_supabase.md   # SQL para crear tablas y función de búsqueda
│   └── ejemplos_uso.md             # Capturas y ejemplos de conversaciones
├── assets/
│   └── diagrama_arquitectura.png   # Imagen del diagrama (opcional)
├── .env.example                    # Variables de entorno requeridas
├── .gitignore                      # Excluye archivos sensibles
└── README.md                       # Este archivo
```

---

## 🚀 Instalación y reproducibilidad

### Prerrequisitos

- Cuenta en [n8n.io](https://n8n.io) (plan gratuito funciona)
- Cuenta en [Supabase](https://supabase.com) (plan gratuito)
- Bot de Telegram (creado con [@BotFather](https://t.me/BotFather))
- API Key de [Google AI Studio](https://aistudio.google.com) (Gemini)
- Cuenta de Google con Google Drive

### Paso 1 — Configurar Supabase

En el editor SQL de tu proyecto Supabase ejecuta el script de [`docs/configuracion_supabase.md`](docs/configuracion_supabase.md). Esto crea:
- Extensión `pgvector`
- Tabla `documents` para el vector store
- Función `match_documents` para búsqueda semántica
- Tabla `n8n_chat_histories` para la memoria del agente

### Paso 2 — Importar los workflows en n8n

1. Inicia sesión en [app.n8n.cloud](https://app.n8n.cloud)
2. Ve a **Workflows → Import from file**
3. Importa primero `Base_de_Conocimiento.json`
4. Importa luego `AACTIC_chatbot.json`

### Paso 3 — Configurar credenciales

En n8n ve a **Settings → Credentials** y crea las siguientes:

| Credencial | Tipo | Dónde obtenerla |
|---|---|---|
| Google Drive OAuth2 | `googleDriveOAuth2Api` | [Google Cloud Console](https://console.cloud.google.com) |
| Google Gemini API | `googlePalmApi` | [Google AI Studio](https://aistudio.google.com/apikey) |
| Supabase | `supabaseApi` | Dashboard de tu proyecto → Settings → API |
| Telegram | `telegramApi` | [@BotFather](https://t.me/BotFather) en Telegram |
| PostgreSQL | `postgres` | Dashboard de tu proyecto Supabase → Settings → Database |

### Paso 4 — Activar los workflows

1. Abre **Base de Conocimiento** → activa el toggle **Active**
2. Sube un documento PDF al folder de Google Drive configurado
3. Verifica que el workflow corra y los vectores aparezcan en Supabase
4. Abre **AACTIC chatbot** → activa el toggle **Active**
5. Escribe un mensaje a tu bot de Telegram

---

## 💬 Ejemplos de uso

```
Usuario: ¿Cuál es la multa por no usar cinturón de seguridad en Colombia?

AACTIC: Según el Código Nacional de Tránsito (Ley 769 de 2002), 
no usar el cinturón de seguridad constituye una infracción tipo C, 
con una multa equivalente a 15 salarios mínimos diarios vigentes...
```

Para más ejemplos ve a [`docs/ejemplos_uso.md`](docs/ejemplos_uso.md).

---

## 📊 Métricas y evaluación

| Métrica | Descripción |
|---|---|
| **Relevancia RAG** | Las respuestas se anclan en documentos vectorizados; se puede auditar consultando la tabla `documents` en Supabase |
| **Coherencia conversacional** | La memoria en PostgreSQL mantiene contexto entre mensajes de la misma sesión |
| **Cobertura del dominio** | Limitado intencionalmente a movilidad y tránsito en Colombia (system prompt restrictivo) |
| **Latencia** | Depende del tier de n8n Cloud y la API de Gemini (~2-5 segundos por respuesta) |

---

## ⚠️ Limitaciones conocidas

- El agente responde **únicamente sobre tránsito en Colombia**; preguntas fuera del dominio son rechazadas por diseño.
- La calidad de las respuestas depende directamente de los documentos subidos al vector store.
- La `sessionKey` de memoria usa el `chat.id` del usuario para mantener sesiones correctas.

---

## 📄 Licencia

Proyecto académico — Uso educativo.
