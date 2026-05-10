# Arquitectura de Pregúntale a Luigi

## 1. Visión General del Sistema

**Pregúntale a Luigi** es una plataforma web conversacional que utiliza inteligencia artificial avanzada para proporcionar análisis jurídico especializado en derecho mexicano. El sistema integra un motor de IA legal con capacidades de análisis de casos, citas normativas y recomendaciones estratégicas, combinado con un sistema de pagos automatizado y webhooks para integración multicanal.

### Componentes Principales

| Componente | Descripción | Tecnología |
|-----------|-------------|-----------|
| **Frontend** | Interfaz de chat conversacional, panel de usuario, dashboard administrativo | React 19 + Tailwind CSS 4 + TypeScript |
| **Backend API** | Servidor Express con tRPC, gestión de consultas, integración con IA | Express 4 + tRPC 11 + Node.js |
| **Base de Datos** | Almacenamiento de usuarios, conversaciones, transacciones, configuración | MySQL/TiDB (Drizzle ORM) |
| **Motor de IA** | LLM con prompt especializado de Magistrado Proyectista | Manus LLM API (OpenAI compatible) |
| **Pagos** | Procesamiento de transacciones y suscripciones | Stripe API |
| **Webhooks** | Integración con WhatsApp Cloud API y Messenger API | Express webhooks |
| **Notificaciones** | Sistema de alertas al propietario | Manus Notification API |

## 2. Flujo de Datos y Arquitectura de Capas

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENTE (Frontend)                        │
│  ┌──────────────────┐  ┌──────────────────┐                 │
│  │  Chat Interface  │  │  Admin Dashboard │                 │
│  │  User Profile    │  │  Analytics       │                 │
│  └──────────────────┘  └──────────────────┘                 │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTP/WebSocket
┌────────────────────▼────────────────────────────────────────┐
│              SERVIDOR (Backend API)                          │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  tRPC Router                                         │   │
│  │  ├─ auth (login, logout, session)                   │   │
│  │  ├─ chat (enviar mensaje, obtener historial)        │   │
│  │  ├─ payments (crear enlace de pago, webhook)        │   │
│  │  ├─ admin (gestionar tarifas, ver consultas)        │   │
│  │  └─ webhooks (WhatsApp, Messenger, Stripe)          │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Servicios de Negocio                                │   │
│  │  ├─ LegalAIService (integración con LLM)            │   │
│  │  ├─ PaymentService (Stripe)                         │   │
│  │  ├─ ChatService (gestión de conversaciones)         │   │
│  │  └─ NotificationService (alertas)                   │   │
│  └──────────────────────────────────────────────────────┘   │
└────────────────────┬────────────────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
┌───────▼──┐  ┌──────▼──┐  ┌─────▼──────┐
│ Database │  │ Stripe  │  │ Manus LLM  │
│ MySQL    │  │ API     │  │ API        │
└──────────┘  └─────────┘  └────────────┘
```

## 3. Esquema de Base de Datos

### Tablas Principales

#### `users`
Almacena información de usuarios autenticados con Manus OAuth.

```sql
- id (PK): identificador único
- openId: ID de OAuth de Manus (único)
- name: nombre del usuario
- email: correo electrónico
- role: "user" | "admin"
- createdAt: fecha de creación
- updatedAt: fecha de actualización
- lastSignedIn: último acceso
```

#### `conversations`
Registro de conversaciones entre usuarios y el asistente jurídico.

```sql
- id (PK): identificador único
- userId (FK): referencia a usuario
- title: título de la conversación
- caseType: tipo de caso (e.g., "prescripción positiva", "derecho laboral")
- status: "active" | "completed" | "archived"
- totalCost: costo total de la consulta
- isPaid: booleano indicando si se ha pagado
- createdAt: fecha de inicio
- updatedAt: última actualización
```

#### `messages`
Historial de mensajes en cada conversación.

```sql
- id (PK): identificador único
- conversationId (FK): referencia a conversación
- role: "user" | "assistant"
- content: texto del mensaje
- messageType: "text" | "legal_analysis" | "case_recommendation"
- citedLaws: JSON con leyes citadas
- createdAt: timestamp del mensaje
```

#### `payments`
Registro de transacciones de Stripe.

```sql
- id (PK): identificador único
- conversationId (FK): referencia a conversación
- userId (FK): referencia a usuario
- stripePaymentIntentId: ID del intent de Stripe
- amount: monto en centavos (MXN)
- currency: "MXN"
- status: "pending" | "succeeded" | "failed"
- paymentMethod: "card" | "bank_transfer"
- createdAt: fecha de creación
- updatedAt: última actualización
```

#### `pricing_config`
Configuración de tarifas por tipo de consulta.

```sql
- id (PK): identificador único
- caseType: tipo de caso
- basePrice: precio base en centavos
- isActive: booleano
- description: descripción de la tarifa
- updatedAt: última actualización
```

#### `admin_notifications`
Registro de notificaciones enviadas al propietario.

```sql
- id (PK): identificador único
- type: "new_consultation" | "payment_received" | "system_alert"
- title: título de la notificación
- content: contenido
- isRead: booleano
- createdAt: fecha de creación
```

#### `webhook_logs`
Registro de webhooks recibidos de Meta y Stripe.

```sql
- id (PK): identificador único
- source: "whatsapp" | "messenger" | "stripe"
- eventType: tipo de evento
- payload: JSON con datos del evento
- status: "processed" | "failed" | "pending"
- createdAt: fecha de recepción
```

## 4. Flujos de Negocio Principales

### 4.1 Flujo de Consulta Jurídica

1. **Usuario inicia sesión** → Auténticación con Manus OAuth
2. **Usuario abre chat** → Sistema crea nueva conversación
3. **Usuario envía pregunta** → Mensaje se almacena en BD
4. **Sistema evalúa tipo de caso** → Extrae palabras clave
5. **Sistema genera enlace de pago** → Stripe crea Payment Link
6. **Usuario paga** → Webhook de Stripe confirma transacción
7. **Sistema invoca LLM** → Envía pregunta + contexto legal + prompt de Magistrado
8. **LLM genera respuesta** → Análisis jurídico estructurado con citas
9. **Sistema almacena respuesta** → Guarda en BD con metadatos
10. **Usuario recibe respuesta** → Se muestra en interfaz de chat

### 4.2 Flujo de Integración WhatsApp/Messenger

1. **Cliente envía mensaje** → Llega a webhook de Meta
2. **Sistema recibe webhook** → Valida firma de Meta
3. **Sistema extrae número/ID** → Identifica al usuario
4. **Sistema busca o crea usuario** → Vincula a contacto en BD
5. **Sistema crea conversación** → Inicia chat en plataforma
6. **Sistema envía enlace de pago** → Comparte Payment Link en WhatsApp
7. **Usuario paga** → Webhook de Stripe confirma
8. **Sistema invoca LLM** → Genera respuesta jurídica
9. **Sistema envía respuesta** → Envía por WhatsApp/Messenger API
10. **Sistema registra interacción** → Almacena en BD

### 4.3 Flujo de Administración

1. **Admin inicia sesión** → Accede a dashboard administrativo
2. **Admin revisa consultas** → Ve listado de conversaciones activas
3. **Admin configura tarifas** → Actualiza precios por tipo de caso
4. **Admin monitorea pagos** → Revisa transacciones y reportes
5. **Admin recibe notificaciones** → Alertas de nuevas consultas
6. **Admin descarga reportes** → Exporta datos de uso y ingresos

## 5. Especificaciones Técnicas

### 5.1 Autenticación

- **Método**: Manus OAuth 2.0
- **Flujo**: Redirect → Callback → Session Cookie
- **Protección**: JWT en cookies HttpOnly, Secure, SameSite=None
- **Roles**: `user` (cliente), `admin` (propietario)

### 5.2 Motor de IA Legal

**Prompt del Sistema (Magistrado Proyectista):**

```
Eres un Magistrado Proyectista especializado en derecho mexicano con 20 años 
de experiencia en análisis jurídico estratégico. Tu rol es proporcionar análisis 
legales precisos, fundamentados en la legislación mexicana vigente, jurisprudencia 
de la Suprema Corte de Justicia de la Nación (SCJN) y tratados internacionales.

INSTRUCCIONES CRÍTICAS:
1. Cita siempre las normas legales específicas (Código Civil, Código Procesal, etc.)
2. Incluye jurisprudencia relevante de la SCJN cuando sea aplicable
3. Analiza los hechos presentados desde perspectivas civil, procesal y estratégica
4. Proporciona recomendaciones prácticas y viables
5. Advierte sobre riesgos legales y plazos críticos
6. Nunca proporciones asesoría fiscal o tributaria (refiere a especialista)
7. Incluye un descargo de responsabilidad: "Esta es orientación jurídica algorítmica, 
   no constituye representación legal formal"
```

### 5.3 Integración de Pagos

- **Proveedor**: Stripe
- **Métodos**: Tarjeta de crédito, transferencia bancaria
- **Flujo**: Payment Link → Webhook → Confirmación → Desbloqueador de respuesta
- **Moneda**: MXN (Pesos Mexicanos)
- **Seguridad**: Webhooks validados con firma de Stripe

### 5.4 Webhooks

#### WhatsApp Cloud API
- **Endpoint**: `/api/webhooks/whatsapp`
- **Validación**: Token de verificación de Meta
- **Eventos**: `messages`, `message_status`, `account_alerts`

#### Messenger API
- **Endpoint**: `/api/webhooks/messenger`
- **Validación**: Token de verificación de Meta
- **Eventos**: `message_echoes`, `postback`, `messaging_handovers`

#### Stripe
- **Endpoint**: `/api/webhooks/stripe`
- **Validación**: Firma de Stripe (X-Stripe-Signature)
- **Eventos**: `payment_intent.succeeded`, `payment_intent.payment_failed`

## 6. Consideraciones de Seguridad

| Aspecto | Medida |
|--------|--------|
| **Autenticación** | Manus OAuth 2.0 + Session Cookies HttpOnly |
| **Autorización** | Role-based access control (RBAC) |
| **Encriptación** | HTTPS/TLS en tránsito, datos sensibles en BD |
| **Validación** | Validación de webhooks con firmas criptográficas |
| **Rate Limiting** | Límites de solicitudes por usuario/IP |
| **Auditoría** | Logs de todas las transacciones y accesos |
| **Cumplimiento** | Descargo de responsabilidad legal en cada consulta |

## 7. Escalabilidad y Performance

- **Caché**: Redis para sesiones y resultados frecuentes (opcional)
- **Async**: Colas de trabajo para procesamiento de LLM (Bull/RabbitMQ)
- **CDN**: Activos estáticos servidos desde CDN de Manus
- **DB**: Índices en `userId`, `conversationId`, `createdAt`
- **Monitoreo**: Logs centralizados, métricas de latencia

## 8. Roadmap Futuro

- Integración con API de jurisprudencia (SCJN, Poder Judicial)
- Análisis de documentos (OCR de demandas, contratos)
- Generación de escritos legales (demandas, contestaciones)
- Integración con calendarios para plazos procesales
- Análisis predictivo de casos
- Marketplace de especialistas para escalación
