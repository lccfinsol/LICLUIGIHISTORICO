# TODO - Pregúntale a Luigi

## Fase 1: Diseño y Arquitectura
- [x] Analizar antecedentes de Perplexity
- [x] Diseñar arquitectura técnica completa
- [x] Definir esquema de base de datos
- [x] Documentar flujos de negocio
- [ ] Crear diagrama de flujo de datos

## Fase 2: Base de Datos
- [x] Crear tabla `conversations`
- [x] Crear tabla `messages`
- [x] Crear tabla `payments`
- [x] Crear tabla `pricing_config`
- [x] Crear tabla `admin_notifications`
- [x] Crear tabla `webhook_logs`
- [x] Agregar índices de performance
- [x] Ejecutar migraciones SQL

## Fase 3: Interfaz de Chat
- [x] Crear componente `ChatBox` con historial
- [x] Implementar envío de mensajes
- [x] Agregar indicador de escritura (typing)
- [x] Implementar scroll automático
- [x] Agregar soporte para markdown en respuestas
- [x] Crear componente de citas legales
- [x] Implementar onboarding conversacional
- [x] Agregar validación de entrada

## Fase 4: Motor de IA Legal
- [x] Implementar servicio de LLM
- [x] Crear prompt de Magistrado Proyectista
- [x] Implementar extracción de tipo de caso
- [x] Agregar generación de citas legales
- [x] Implementar análisis de riesgos
- [x] Crear descargo de responsabilidad
- [ ] Agregar streaming de respuestas
- [x] Implementar manejo de errores de LLM

## Fase 5: Autenticación y Usuarios
- [x] Verificar integración de Manus OAuth
- [x] Crear página de login
- [ ] Crear página de perfil de usuario
- [x] Implementar gestión de sesiones
- [x] Crear panel de consultas previas
- [ ] Agregar descarga de historial
- [x] Implementar cierre de sesión
- [ ] Agregar recuperación de contraseña (si aplica)

## Fase 6: Sistema de Pagos
- [x] Integrar Stripe API
- [x] Crear servicio de Payment Links
- [x] Implementar webhook de Stripe
- [ ] Crear flujo de cobro conversacional
- [ ] Agregar validación de pagos
- [ ] Implementar reintentos de pago
- [ ] Crear recibos/facturas
- [ ] Agregar historial de transacciones

## Fase 7: Panel de Administración
- [x] Crear layout de dashboard admin
- [x] Implementar listado de consultas
- [ ] Crear gestión de tarifas
- [x] Agregar panel de pagos/ingresos
- [x] Implementar estadísticas de uso
- [ ] Crear gestión de usuarios
- [ ] Agregar configuración del sistema
- [ ] Implementar reportes exportables

## Fase 8: Webhooks
- [x] Implementar webhook de WhatsApp
- [x] Implementar webhook de Messenger
- [x] Crear validación de firmas de Meta
- [x] Agregar procesamiento de mensajes
- [ ] Implementar envío de respuestas por WhatsApp
- [ ] Implementar envío de respuestas por Messenger
- [x] Crear logging de webhooks
- [ ] Agregar reintentos de webhooks

## Fase 9: Notificaciones
- [x] Integrar Manus Notification API
- [x] Crear notificación de nueva consulta
- [x] Crear notificación de pago recibido
- [x] Agregar notificaciones de errores
- [x] Implementar panel de notificaciones
- [ ] Agregar configuración de preferencias
- [ ] Crear alertas de límites de uso
- [ ] Agregar resumen diario/semanal

## Fase 10: Pruebas y Optimización
- [x] Escribir tests unitarios (vitest)
- [ ] Crear tests de integración
- [ ] Pruebas de flujo de pago
- [ ] Pruebas de webhooks
- [ ] Optimizar performance de LLM
- [ ] Agregar rate limiting
- [ ] Implementar caché
- [ ] Realizar pruebas de carga

## Fase 11: Seguridad y Cumplimiento
- [ ] Auditoría de seguridad
- [ ] Validación de HTTPS/TLS
- [ ] Implementar CORS correcto
- [ ] Agregar rate limiting
- [ ] Validar cumplimiento de datos
- [ ] Crear política de privacidad
- [ ] Agregar términos de servicio
- [ ] Implementar logs de auditoría

## Fase 12: Despliegue y Documentación
- [ ] Crear guía de operación
- [ ] Documentar configuración de Meta
- [ ] Documentar configuración de Stripe
- [ ] Crear guía de administrador
- [ ] Crear guía de usuario
- [ ] Preparar ambiente de producción
- [ ] Realizar despliegue
- [ ] Crear plan de monitoreo

## Bugs Reportados
(Ninguno por el momento)

## Cambios Solicitados
(Ninguno por el momento)

## Fase 11: Configuración de Meta y Settings
- [x] Crear página de Settings
- [x] Implementar guía de webhooks
- [x] Agregar instrucciones de WhatsApp Cloud API
- [x] Agregar instrucciones de Messenger API
- [x] Crear visualización de estado de integraciones
- [x] Implementar copiar URL y token
- [x] Agregar gestión de tarifas
- [x] Crear router de settings

## Fase 12: Descarga de Historial en PDF
- [x] Crear servicio de exportación PDF
- [x] Implementar descarga de conversaciones
- [x] Agregar formato profesional
- [x] Incluir citas legales en PDF
- [x] Crear opción de descarga JSON
- [x] Agregar descargo de responsabilidad
- [ ] Implementar historial de descargas
- [ ] Agregar compresión de archivos

## Fase 13: Búsqueda Avanzada
- [x] Crear página de búsqueda
- [x] Implementar filtros por tipo de caso
- [x] Agregar filtro por estado
- [x] Crear búsqueda por contenido
- [x] Implementar sugerencias de búsqueda
- [x] Agregar paginación
- [x] Crear router de search
- [x] Integrar descarga de PDF en búsqueda

## Corrección de Defectos Críticos (Auditoría)
- [x] Defecto 1: Registrar webhook routes en server/_core/index.ts
- [x] Defecto 2: Implementar handler completo de Stripe webhook (descomentar y conectar)
- [x] Defecto 3: Activar respuestas salientes WhatsApp/Messenger y corregir URLs de API
- [x] Defecto 4: Implementar mapeo real de usuarios WhatsApp/Messenger usando tabla whatsappContacts
- [x] Defecto 5: Configurar STRIPE_SECRET_KEY como variable de entorno (built-in secret)
- [x] Defecto 6: Conectar getPricingForCaseType() a la tabla pricingConfig de la BD

## Modelo de Cobro $99.90 MXN por Consulta
- [x] Actualizar pricingConfig en BD a $99.90 MXN fijo para todas las consultas
- [x] Modificar backend para cobro fijo de $99.90 MXN (no variable por tipo de caso)
- [x] Implementar paywall: bloquear chat hasta que se pague la consulta
- [x] Crear Stripe Checkout Session para cobro de $99.90 MXN
- [x] Webhook de Stripe marca consulta como pagada al confirmar pago
- [x] UI muestra pantalla de pago antes de permitir chatear
- [x] Cada nueva conversación requiere nuevo pago de $99.90 MXN
- [x] Tests unitarios para el nuevo flujo de cobro

## Rebranding: Pregúntale a Luigi + Precio $99.90 MXN
- [x] Actualizar nombre del producto a "Pregúntale a Luigi" en todo el proyecto
- [x] Cambiar precio de $99.00 a $99.90 MXN (9990 centavos) en payment service
- [x] Actualizar landing page (Home.tsx) con nuevo nombre y precio
- [x] Actualizar ChatPage.tsx con nuevo nombre y precio
- [x] Actualizar PaymentGate.tsx con nuevo precio
- [ ] Actualizar VITE_APP_TITLE a "Pregúntale a Luigi" (el usuario debe cambiarlo en Settings > General)
- [x] Actualizar tests con nuevo precio
- [x] Actualizar pricingConfig en BD a 9990 centavos

## Localización: Español de México
- [x] Traducir Home.tsx (landing page) a español de México
- [x] Traducir ChatPage.tsx a español de México
- [x] Traducir ChatBox.tsx a español de México
- [x] Traducir PaymentGate.tsx a español de México
- [x] Traducir AdminDashboard.tsx a español de México
- [x] Traducir SearchPage.tsx a español de México
- [x] Traducir SettingsPage.tsx a español de México
- [x] Traducir NotificationCenter.tsx a español de México
- [x] Traducir mensajes de error del backend (routers) a español
- [x] Traducir NotFound.tsx a español de México
- [x] Verificar que no queden textos en inglés visibles al usuario
- [x] Traducir logs del servidor (db.ts, payment.ts, meta.ts) a español
- [x] Traducir webhooks (stripeHandler.ts, routes.ts) a español
- [x] Traducir servicios (notifications.ts) a español

## SEO: Correcciones de Metadatos
- [x] Agregar meta description (50-160 caracteres) en index.html
- [x] Agregar meta keywords relevantes en index.html
- [x] Agregar Open Graph y Twitter Card meta tags
- [x] Cambiar lang="en" a lang="es-MX"
- [x] Agregar URL canónica
- [x] Activar Google Fonts (Inter)
- [x] Verificar que los meta tags se rendericen correctamente

## Favicon Personalizado
- [x] Generar imagen de favicon con identidad de marca "Pregúntale a Luigi"
- [x] Procesar imagen a formato favicon (ICO/PNG 32x32, 192x192)
- [x] Subir favicon al CDN y configurar en index.html
- [x] Agregar og:image y twitter:image con el favicon

## Términos y Condiciones + Aviso Legal + Política de Privacidad
- [x] Investigar requisitos legales mexicanos (LFPDPPP, LFPC, Código de Comercio)
- [x] Crear página /terminos con Términos y Condiciones del servicio
- [x] Incluir Aviso Legal (descargo de responsabilidad sobre IA)
- [x] Incluir Política de Privacidad conforme a LFPDPPP (Aviso de Privacidad Integral)
- [x] Registrar ruta en App.tsx
- [x] Agregar enlaces al footer de la landing page
- [x] Verificar que la página sea accesible y navegable

## Renombrar: Asistente Jurídico Proyectista → Pregúntale a Luigi
- [x] Buscar todas las referencias a "Asistente Jurídico Proyectista" en el proyecto
- [x] Reemplazar por "Pregúntale a Luigi" en todos los archivos (ARCHITECTURE.md, AUDIT_FINDINGS.md, todo.md)

## SEO: Sitemap y Robots.txt
- [x] Crear sitemap.xml con rutas públicas (/, /terminos)
- [x] Crear robots.txt con referencia al sitemap y reglas de crawl
- [x] Agregar link rel="sitemap" en index.html

## Formulario de Contacto
- [x] Crear tabla contactMessages en BD
- [x] Crear procedimiento tRPC para guardar mensajes de contacto
- [x] Notificar al propietario cuando llegue un mensaje nuevo
- [x] Crear componente ContactForm en la página principal
- [x] Agregar validación de campos (nombre, email, mensaje)
- [x] Ejecutar tests unitarios (13 tests nuevos, 42 total)

## Imagen de Identificación del Bot "Pregúntale a Luigi"
- [x] Generar imagen profesional del bot basada en la fotografía del usuario
- [x] Integrar imagen como avatar/logo del chatbot en el proyecto
- [x] Actualizar favicon y og:image si corresponde
- [x] Generar favicon (ICO/PNG) a partir de la imagen aprobada de Luigi
- [x] Generar avatar circular para el chat
- [x] Integrar imagen en landing page (hero section)
- [x] Integrar avatar en ChatBox como icono del bot
- [x] Actualizar favicon en index.html
- [x] Actualizar og:image y twitter:image con la nueva imagen
- [x] Actualizar VITE_APP_LOGO (no editable como built-in secret, imagen integrada directamente en código)

## Panel de Administración de Mensajes de Contacto
- [x] Revisar router de contacto existente (list, markAsRead, unreadCount)
- [x] Crear página AdminContactMessages con tabla de mensajes
- [x] Implementar filtros por estado (leído/no leído) y búsqueda por texto
- [x] Implementar marcar como leído/no leído desde el panel
- [x] Agregar vista de detalle de cada mensaje con botón de responder por email
- [x] Integrar badge de mensajes no leídos en AdminDashboard
- [x] Agregar endpoints markAsUnread y delete al router de contacto
- [x] Registrar ruta /admin/mensajes en App.tsx
- [x] Agregar confirmación de eliminación de mensajes
- [x] Ejecutar tests (47/47 pasando, 5 nuevos tests)

## Bug Fixes
- [x] Fix Select.Item con valor vacío que causa error al ver consultas (SearchPage.tsx: reemplazado value="" por value="__all__")

## Paginación en Panel de Mensajes de Contacto
- [x] Actualizar endpoint contact.list con parámetros de paginación (page, limit, status, search)
- [x] Retornar metadata de paginación (total, páginas, página actual)
- [x] Crear endpoint contact.stats para estadísticas reales (total, leídos, no leídos)
- [x] Implementar controles de paginación en AdminContactMessages (primera, anterior, números, siguiente, última)
- [x] Mantener filtros y búsqueda compatibles con paginación (server-side con debounce)
- [x] Actualizar estadísticas con datos reales del endpoint stats
- [x] Agregar tests para paginación y stats (53/53 pasando, 6 nuevos tests)

## Renombrar proyecto a "Pregúntale a Luigi"
- [ ] Actualizar VITE_APP_TITLE a "Pregúntale a Luigi" (el usuario debe cambiarlo en Settings > General)
- [x] Buscar y reemplazar todas las ocurrencias de "Asistente Jurídico Proyectista" en el código (ya no hay ninguna)
- [x] Verificar título en index.html, meta tags y og:title (ya dice "Pregúntale a Luigi")
- [x] Verificar en todas las páginas del frontend (correcto)

## Bug: No redirige a pasarela de pagos Stripe
- [x] Diagnosticar por qué no se redirige a Stripe Checkout al crear consulta
  - Causa raíz: setLocation() llamado durante render en Home.tsx y ChatPage.tsx causaba error React
  - Popup blocker podía impedir window.open()
  - Stripe API funciona correctamente (probado con price_data)
  - Producto prod_UA4EDEBooD66CE no existe en modo test (se usa price_data inline)
- [x] Corregir flujo de pago (frontend y/o backend)
  - Fix: Mover setLocation a useEffect en Home.tsx y ChatPage.tsx
  - Fix: Agregar fallback a window.location.href si popup es bloqueado
  - Fix: Agregar logging detallado en PaymentGate
- [x] Verificar que el botón de pago funcione correctamente (53/53 tests pasando)

## UI: Contraste botón Iniciar Sesión en móvil
- [x] Mejorar contraste del botón "Iniciar Sesión" en la nav móvil (texto blanco fuerte, borde azul, font-semibold)

## Bug: Post-login redirige a inicio en lugar de /chat
- [x] Diagnosticar flujo de redirección post-login: oauth.ts redirigía siempre a "/" en lugar de "/chat"
- [x] Corregir getLoginUrl() para codificar returnPath en el state (default: /chat)
- [x] Corregir oauth.ts para parsear returnPath del state y redirigir a /chat post-login
- [x] Mantener compatibilidad con formato legacy de state (53/53 tests pasando)

## Botón "Volver al inicio" en /chat
- [x] Agregar botón "Volver al Inicio" con icono Home en la navegación inferior del sidebar del chat

## Bug: Crear consulta no redirige automáticamente al pago
- [x] Diagnosticar flujo: el usuario debía hacer clic manual en "Pagar" después de crear consulta
- [x] Hacer que al crear consulta se inicie automáticamente el checkout de Stripe
  - createConversation.onSuccess ahora llama automáticamente a createCheckout.mutate()
  - Flujo: Crear consulta → Auto-redirect a Stripe → Pagar → Volver a /chat?paid=true
- [x] Verificar flujo completo (53/53 tests pasando)

## Fix definitivo: Crear consulta + Checkout en un solo paso
- [x] Combinar createConversation + createCheckoutSession en un solo endpoint del backend
- [x] Frontend usa window.location.href (sin popup) para redirigir a Stripe
- [x] Corregido error "Rendered more hooks than during the previous render"
- [x] Fix render-phase navigation en AdminDashboard.tsx (setLocation movido a useEffect)
- [x] Fix render-phase navigation en AdminContactMessages.tsx (setLocation movido a useEffect)
- [x] PaymentGate hardened: usa window.location.href, throw si session.url es null
- [x] Verificado: createCheckoutSession genera URLs válidas de Stripe
- [x] Tests actualizados (53/53 pasando)
- [ ] PENDIENTE: Usuario debe publicar (Publish) para que cambios lleguen a licluigi.com

## Fix DEFINITIVO: insertId undefined causaba fallo de Stripe
- [x] CAUSA RAÍZ: createConversation en db.ts retornaba raw MySQL result, y (result as any).insertId era undefined
  - MySQL/Drizzle retorna [ResultSetHeader, FieldPacket[]], insertId está en result[0].insertId
  - conversationId pasado a Stripe era undefined → metadata incorrecta
- [x] Fix: createConversation ahora retorna { insertId: number } con extracción correcta
- [x] Fix: chat.ts usa result.insertId (tipado) en lugar de (result as any).insertId
- [x] Fix: payment.ts reescrito sin try/catch silencioso, errores se propagan al frontend
- [x] Fix: PaymentGate reescrito con error visible y botón funcional como fallback
- [x] Fix: render-phase navigation en AdminDashboard y AdminContactMessages
- [x] Tests: 54/54 pasando, incluye test de propagación de errores de Stripe

## Limpieza y Rediseño de Chat
- [x] Eliminar todas las consultas de prueba de la BD (79 conversations, 8 messages, 1 payment)
- [x] Rediseñar ChatPage: formulario de nueva consulta centrado debajo del precio
- [x] El cajón de consulta está centrado en pantalla con input, selector de área y botón
- [x] Agregar sidebar responsive con overlay en móvil (botón hamburguesa)
- [x] Eliminar diálogo popup de nueva consulta, reemplazado por formulario inline

## UI: Campo de consulta con fondo azul y letras blancas
- [x] Cambiar fondo del input de consulta a azul contrastado (bg-blue-700)
- [x] Cambiar color de texto del input a blanco al escribir (text-white)
- [x] Agregar logging extensivo al botón Crear Consulta para debugging
- [x] Confirmar que producción tiene versión anterior - USUARIO DEBE PUBLICAR
- [ ] PENDIENTE: Publicar para que cambios lleguen a licluigi.com

## UI: Contenido del chat dentro del recuadro blanco
- [x] Ampliar recuadro blanco para que todo el contenido del chat quede dentro
- [x] Verificar que formulario de consulta, mensajes y área de chat estén contenidos
- [x] Asegurar estética profesional y limpia en la presentación del chat

## UI: PaymentGate (pasarela de pago) dentro del recuadro blanco
- [x] Eliminar Card interna del PaymentGate para que el contenido fluya dentro del recuadro blanco del ChatPage
- [x] Hacer scrollable el contenido del PaymentGate si excede la altura disponible (overflow-y-auto)
- [x] Mantener estética profesional sin doble borde/sombra

## Confirmación de pago exitoso antes de activar el chat
- [x] Mostrar pantalla de confirmación de pago exitoso con animación/icono de éxito (CheckCircle con ping animation)
- [x] Incluir mensaje claro de que el pago fue procesado correctamente + avatar de Luigi con bienvenida
- [x] Transición automática al chat después de 5 segundos (countdown visible)
- [x] Botón manual "Iniciar Consulta con Luigi" para ir al chat inmediatamente

## Cambiar Stripe de modo prueba a modo producción (Live)
- [x] Crear variables personalizadas STRIPE_LIVE_SECRET_KEY, VITE_STRIPE_LIVE_PUBLISHABLE_KEY, STRIPE_LIVE_WEBHOOK_SECRET
- [x] Modificar payment.ts para priorizar claves Live sobre built-in Test
- [x] Modificar stripeHandler.ts para priorizar claves Live en webhook
- [x] Verificar effective_mode: LIVE en endpoint de diagnóstico
- [x] Publicar cambios a producción - pago procesado en Stripe Live exitosamente

## Bug: Pago exitoso en Stripe no actualiza estado de la consulta
- [x] Diagnosticar: stripePaymentIntentId era NULL, webhook no podía encontrar el pago; tabla webhook_logs no existía
- [x] Reescribir webhook para usar conversation_id del metadata en vez de payment_intent ID
- [x] Agregar confirmPayment mutation como fallback (verifica directamente con Stripe API)
- [x] Agregar getPaymentByConversationId y updatePaymentStripeIntentId en db.ts
- [x] Actualizar PaymentGate para llamar confirmPayment cuando justPaid=true y BD aún no muestra pagado
- [x] Actualizar manualmente pago ID 60002 y conversación 180005 como pagados en la BD
- [x] Eliminar dependencia de webhook_logs (tabla no existe, causaba errores silenciosos)

## Eliminar referencias a "Manus" / "Desarrollado por Manus" del chatbot
- [x] Buscar todas las referencias a Manus en el frontend
- [x] Eliminar o reemplazar las referencias encontradas (Home.tsx, ManusDialog.tsx, TerminosPage.tsx, index.html, sitemap.xml, robots.txt)
- [x] Verificar que no quede ninguna mención visible al usuario

## Rediseño de paleta de colores: Rojo, Verde, Amarillo, Negro y Blanco
- [x] Actualizar variables CSS en index.css con nueva paleta (primary=rojo oscuro, accent=verde, sidebar=negro)
- [x] Actualizar Home.tsx (landing page: fondo oscuro, acentos rojo/verde/amarillo, cards grises)
- [x] Actualizar ChatPage.tsx (sidebar negro, header rojo, badges verde/amarillo, input rojo oscuro)
- [x] Actualizar PaymentGate.tsx (precio en amarillo/dorado, checks verdes, botón verde, iconos rojos)
- [x] Actualizar ChatBox.tsx (burbujas usuario=rojo, asistente=gris claro, botón enviar=rojo, typing=rojo)
- [x] DashboardLayout/Sidebar heredan automáticamente via tokens semánticos (sidebar=negro, sidebar-primary=rojo)
- [x] ContactForm hereda automáticamente via tokens semánticos (primary=rojo)
- [x] TypeScript sin errores, 54/54 tests pasando

## Tipografía responsiva en ChatBox (celular, tablet, escritorio)
- [x] Ajustar tamaño de fuente de mensajes según breakpoint (text-xs/sm/base para sm/md/lg)
- [x] Ajustar ancho máximo de burbujas según dispositivo (85%/75%/md/lg/xl)
- [x] Ajustar tamaño de fuente del input y disclaimer (h-9/10/11, text-xs/sm/base)
- [x] Ajustar tamaño de avatar según dispositivo (w-6/7/8 para sm/md/lg)
- [x] Ajustar ChatPage: sidebar, header, welcome, formulario responsivos
- [x] Ajustar PaymentGate: paywall, confirmación, precio, botones responsivos
- [x] TypeScript sin errores, 54/54 tests pasando

## Cambio de texto descriptivo debajo de "Pregúntale a Luigi"
- [x] Sustituir texto en Home.tsx (landing page) - azul fuerte (text-blue-400)
- [x] Sustituir texto en ChatPage.tsx (pantalla de bienvenida del chat) - azul fuerte (text-blue-700)
- [x] Aplicar letra azul fuerte al nuevo texto
- [x] Cambiar "¿Cuál es tu consulta jurídica?" a "¿CUÁL ES SU CONSULTA JURÍDICA?" en negritas (font-bold) y mayúsculas (uppercase)

## Logotipo de Luigi junto al título en la pantalla principal
- [x] Colocar avatar de Luigi a la izquierda de "Pregúntale a Luigi" en Home.tsx
- [x] Agregar fondo con gradiente rojo/amarillo/verde con efecto glow y pulse
- [x] Ring blanco semitransparente + sombra 2xl para contraste agradable

## Exportar historial de consulta en PDF
- [x] Endpoint tRPC export.generatePDF ya existía con verificación de permisos
- [x] PDF incluye título, tipo de caso, fecha, mensajes y leyes citadas
- [x] Botón de descarga PDF agregado en el header de la conversación (solo visible si está pagada)
- [x] Diseño profesional con roles CLIENTE/ASESOR JURÍDICO, aviso legal al final
- [x] Estados de carga (spinner), error (toast) y descarga automática del archivo

## Fix: Layout móvil - "Ver Consultas Anteriores" cubre logotipo y encabezado
- [x] Mover botón "Ver consultas anteriores" dentro del área scrollable (ya no es header fijo que cubre contenido)
- [x] Reducir tamaños en móvil: avatar w-12/h-12, título text-lg, descripción text-[11px], padding p-3 pt-4
- [x] Asegurar que todos los elementos sean perfectamente visibles y scrollables en pantallas pequeñas

## Sección de Preguntas Frecuentes (FAQ) en la pantalla principal
- [x] Diseñar sección FAQ con acordeón interactivo (FAQItem con animación ChevronDown)
- [x] 9 preguntas sobre: tipos de consulta, costo, alcance legal, pagos, confidencialidad, mensajes ilimitados, legislación base, descarga PDF, soporte
- [x] Integrada en Home.tsx antes del Disclaimer y sección de contacto
- [x] Paleta rojo/amarillo/blanco/gris mantenida (bordes gray-700, texto white/gray-300, chevron red-400)

## Leyenda legal obligatoria en página inicial y respuestas del chat
- [x] Leyenda en mayúsculas, negritas y entre comillas en Home.tsx (sección Disclaimer, color amarillo-300)
- [x] Leyenda al calce de cada respuesta de Luigi en ChatBox.tsx (solo mensajes assistant, color rojo-700)
- [x] Texto: "ESTA ES UNA ORIENTACIÓN LEGAL EN LÍNEA, NO SUSTITUYE ASESORÍA PROFESIONAL PERSONALIZADA"

## Cambios en pantalla principal del chat
- [x] Mover "¿CUÁL ES SU CONSULTA JURÍDICA?" centrada (text-center) arriba de la paleta roja con text-sm/base/lg
- [x] Leyenda de redirección a Stripe en negrita (font-bold) y color verde fuerte (text-green-600) para visibilidad

## Cambio de placeholder en paleta roja
- [x] Cambiar placeholder del input rojo (ver corrección abajo)
- [x] CORRECCIÓN: Placeholder del input rojo cambiado a "Escriba aquí su consulta"
- [x] Categoría "Prescripción Positiva" cambiada a "Derecho Civil" en la paleta de áreas jurídicas

## Cambio de texto descriptivo en página de inicio
- [x] Sustituir "Derecho Nacional" por "Derecho Vigente en México, con fundamentos normativos en cada respuesta" (Home.tsx y ChatPage.tsx)
## Leyenda "Consúltame 24/7" en página principal
- [x] Agregar leyenda "Consúltame 24/7" en rojo fuerte debajo de "Pregúntale a Luigi" en Home.tsx
## Limpieza de BD y animación
- [x] Limpiar consultas de prueba de la base de datos (conversations, messages, payments de test)
- [x] Agregar animación de pulso sutil a la leyenda "Consúltame 24/7" en Home.tsx
## Bug: Animación "Consúltame 24/7" no visible
- [x] Diagnosticar y corregir la animación pulse-glow: reposicionada centrada debajo del título, animación intensificada con brillo rojo, escala 1.08x y text-shadow triple capa
## Leyenda "Consúltame 24/7" en ChatPage (pantalla post-login)
- [x] Agregar "Consúltame 24/7" centrada debajo de "Pregúntale a Luigi" en ChatPage.tsx con animación pulse-glow
## Bug: Chat no scrollable y PDF no funciona
- [x] Corregir scroll del contenido del chat: la respuesta se corta y no se puede navegar hacia abajo
- [x] Corregir generación de PDF de la consulta: el botón PDF no funciona correctamente
## Verificación y limpieza BD (sercontalegal@gmail.com)
- [x] Verificar consulta del cliente sercontalegal@gmail.com (scroll y PDF) — cliente aún no registrado, solo existe LUIS C CORDOVA como admin
- [x] Limpiar todas las conversaciones de prueba, conservar solo consultas reales (quedan 270001 y 180005)
## Mejora formato PDF
- [x] Mejorar generador de PDF: renderizar Markdown correctamente (negritas, encabezados, listas, formato profesional)

## Logo en PDF
- [x] Agregar logo de Luigi en encabezado del PDF para identidad de marca
- [x] Rediseñar Home.tsx: hero "Resuelve tu duda legal hoy", bloque de confianza, cómo funciona y CTAs WhatsApp por nicho
- [x] Nav: leyendas Cómo funciona, Temas y Contacto en verde fuerte, mayúsculas y contraste
- [x] Hero: cambiar 'duda legal' a 'DUDA LEGAL' en mayúsculas
- [x] Hero: actualizar subtítulo con nuevo texto 'Explícame tu caso...'
- [x] Hero: cambiar botón principal 'Enviar mi caso' a 'Explícame tu caso'
- [x] Nav móvil: menú hamburguesa con CÓMO FUNCIONA, TEMAS y CONTACTO
- [x] Hero: agregar GRATUITAMENTE en el subtítulo
- [x] WhatsApp: actualizar WA_MAIN a 'Hola, quiero explicarte mi caso legal'
- [x] BUG: credibc@gmail.com — pago cobrado en Stripe pero conversación aparece pendiente y no recibe respuesta
- [x] FEATURE: Respuesta automática de Luigi al activarse el pago (checkout.session.completed)
- [x] FIX: Generar respuesta pendiente para credibc@gmail.com (conv 420001 - Divorcio incausado)
- [ ] BUG: Error 403 al intentar iniciar sesión con credibc@gmail.com en licluigi.com
- [x] BUG: Badge 'Pago Pendiente' corregido: isPaid actualizado en BD + invalidación de caché en PaymentGate
- [ ] FEATURE: Panel de administración — procedimientos tRPC admin (listar consultas, ver detalle, estadísticas)
- [ ] FEATURE: Panel de administración — página AdminPanel.tsx con tabla, filtros y vista de conversación
- [ ] FEATURE: Panel de administración — ruta /admin protegida por rol admin en App.tsx
- [x] Limpiar conversaciones de prueba del sidebar (Test Consultation, Test with Stripe Error)
- [x] Integrar nuevo contenido HTML de landing page en Home.tsx (hero-premium, proposal, benefits, process, authority, faq, legal-note, final-cta)

## Bug: Error 403 al iniciar sesión con credibc@gmail.com
- [ ] Diagnosticar causa del error 403 en el flujo OAuth para credibc@gmail.com
- [ ] Revisar si el usuario existe en la BD y su estado/rol
- [ ] Revisar código del callback OAuth para identificar restricciones
- [ ] Aplicar corrección (BD y/o código)
- [ ] Verificar que el usuario puede iniciar sesión y ver su consulta pagada

## UI: Separar y centrar botones y leyendas del CTA final
- [x] Rediseñar sección CTA final en Home.tsx: separar "Explícame tu caso" y "Consulta completa con Luigi" en bloques independientes con su leyenda descriptiva centrada encima de cada botón, con espaciado generoso entre ellos

## UI: Mover CTA final debajo del bloque de confianza
- [x] Reubicar la sección CTA (¿Listo para resolver tu duda legal?) justo debajo del bloque "+500 personas orientadas este mes" en la primera sección visible del sitio

## UI: Mover disclaimer legal al final de la landing page
- [x] Reubicar el bloque "Descargo de Responsabilidad Legal" al final de la landing page, justo antes del footer

## UI: Badge GRATIS sobre botón WhatsApp
- [x] Agregar insignia "GRATIS" sobre el botón de WhatsApp en el CTA para diferenciarlo del botón de pago

## Legal: Actualizar datos del responsable en TerminosPage
- [x] Actualizar nombre, domicilio y correo ARCO con datos reales del Lic. Luis Carlos Córdova Quezada

## SEO: Optimizar palabras clave en página principal
- [x] Reducir keywords de 9 a máximo 8 palabras clave enfocadas en index.html

## UI: Cambio de tema oscuro a claro
- [x] Cambiar fondo de toda la aplicación de negro/oscuro a paleta clara con buen contraste

## UI: Aplicar estilo de lexdespacho.com
- [x] Extraer tipografía y paleta de colores de lexdespacho.com y aplicarlas en licluigi.com

## UI: Ajustar sidebar del dashboard a nueva paleta
- [x] Cambiar colores del sidebar del dashboard a gris azulado frío para coincidir con la nueva paleta de colores

## UI: Cambiar colores de nav y secciones de temas a azul oscuro
- [x] Cambiar color del panel de navegación del encabezado a azul oscuro
- [x] Cambiar fondo de secciones de selección de temas a azul oscuro con leyendas internas en azul oscuro
