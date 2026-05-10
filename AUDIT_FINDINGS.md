# Hallazgos de Auditoría Técnica - Pregúntale a Luigi

## RESUMEN DE HALLAZGOS CRÍTICOS

### 1. WEBHOOK ROUTES NO REGISTRADOS EN EL SERVIDOR
- El archivo `server/_core/index.ts` NO importa ni monta `server/webhooks/routes.ts`
- Los endpoints `/api/webhooks/meta` y `/api/webhooks/stripe` NO están expuestos
- Impacto: WhatsApp, Messenger y Stripe webhooks son INOPERABLES

### 2. STRIPE WEBHOOK COMPLETAMENTE STUB
- `server/webhooks/routes.ts` líneas 85-108: El handler de Stripe está comentado
- No hay verificación de firma ni procesamiento de eventos
- Los pagos se crean pero NUNCA se confirman automáticamente

### 3. META OUTBOUND RESPONSES NO CONECTADAS
- `server/webhooks/meta.ts`: Las llamadas a `sendWhatsAppMessage()` y `sendMessengerMessage()` están comentadas
- El bot recibe mensajes pero NO responde a WhatsApp/Messenger
- URL incorrecta: usa `graph.instagram.com` en vez de `graph.facebook.com`

### 4. USER MAPPING HARDCODEADO
- WhatsApp/Messenger handlers usan `userId: 1` hardcodeado
- No hay mapeo real de contactos externos a usuarios internos

### 5. STRIPE KEY DE DEMO
- `server/services/payment.ts` línea 6: usa `sk_test_demo_key` como fallback
- Sin clave real de Stripe, los pagos fallarán

### 6. PRICING HARDCODEADO
- `getPricingForCaseType()` usa un mapa estático en código
- No consulta la tabla `pricingConfig` de la base de datos

## COMPONENTES FUNCIONALES (VERIFICADOS)
- ✅ Landing page renderiza correctamente
- ✅ Autenticación OAuth funcional
- ✅ Chat conversacional con LLM integrado
- ✅ Prompt de Magistrado Proyectista implementado
- ✅ Extracción de citas legales funcional
- ✅ Base de datos con 8 tablas e índices
- ✅ Panel administrativo con estadísticas
- ✅ Centro de notificaciones
- ✅ Búsqueda avanzada con filtros
- ✅ Exportación PDF de conversaciones
- ✅ 13 tests unitarios pasando
- ✅ TypeScript sin errores
- ✅ Dev server corriendo estable
