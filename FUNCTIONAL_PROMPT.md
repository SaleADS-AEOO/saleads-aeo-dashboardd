# MASTER PROMPT: Agregar funcionalidad operativa completa al dashboard

Agrega las siguientes funcionalidades al dashboard existente. MANTÉN todo el diseño visual actual (glassmorphism, animaciones, dark theme). Solo AGREGA nuevas páginas y funcionalidades.

## NUEVAS TABLAS EN SUPABASE (ya creadas, solo úsalas)

### execution_logs
Tabla para auditoría de todas las operaciones. Columnas: id (uuid), flow_name (text), flow_id (text), trigger_type ('manual'|'scheduled'|'webhook'), status ('running'|'completed'|'failed'|'cancelled'), steps (jsonb array), current_step (text), total_steps (integer), completed_steps (integer), error_message (text), metadata (jsonb), started_at (timestamptz), completed_at (timestamptz), created_by (uuid FK auth.users).

### custom_domains
Gestión de dominios. Columnas: id (uuid), website_id (uuid FK websites), domain_name (text UNIQUE), cloudflare_zone_id (text), ssl_status ('pending'|'active'|'error'), dns_configured (boolean), verification_status ('pending'|'verified'|'failed'), verification_txt_record (text), is_primary (boolean), created_at (timestamptz).

### api_keys
API keys del sistema. Columnas: id (uuid), service ('github'|'cloudflare'|'openai'|'youtube'|'n8n'|'reddit'), encrypted_key (text), label (text), is_active (boolean), last_used_at (timestamptz), created_at (timestamptz).

## NUEVAS RPC FUNCTIONS (ya creadas, solo llámalas)

- `create_execution_log(p_flow_name, p_flow_id, p_trigger_type, p_total_steps, p_metadata)` → retorna uuid del log
- `update_execution_step(p_log_id, p_step_name, p_step_status, p_step_detail)` → actualiza paso actual
- `complete_execution_log(p_log_id, p_status, p_error)` → marca como completado/fallido
- `get_system_status()` → retorna JSON completo del estado del sistema
- `get_website_for_generation(p_website_id)` → retorna website + niche + channels + previous articles

Realtime está habilitado en `execution_logs` — suscríbete para ver updates en vivo.

## PÁGINA NUEVA: Centro de Control (`/control`)

Panel de operaciones para ejecutar y monitorear flujos manualmente.

### Sección 1: Estado del Sistema
- Llamar `get_system_status()` al cargar
- Mostrar como grid de cards con glassmorphism:
  - **Motor de Contenido:** artículos hoy EN/ES, rechazados, sitios stale (con colores de status)
  - **Motor Reddit:** cuentas activas, posts hoy, removals, shadowbans
  - **Inteligencia:** recomendaciones pendientes, críticas
  - **Costo IA:** costo hoy, costo del mes, proyección mensual
  - **Ejecuciones:** corriendo ahora, total hoy, fallidas hoy
- Cada card tiene indicador de salud: verde (todo bien), amarillo (warning), rojo (problemas)
- Refresh automático cada 30 segundos

### Sección 2: Ejecutar Flujos Manualmente
Grid de botones grandes (uno por flujo), cada uno con:
- Nombre del flujo
- Descripción corta
- Última ejecución (timestamp)
- Botón "Ejecutar Ahora" con gradiente y animación

Los flujos ejecutables:
1. **Generar Artículo** — Abre modal para seleccionar un website específico → ejecuta el pipeline de generación
2. **Descubrir Canales YouTube** — Ejecuta búsqueda para todos los nichos activos
3. **Descubrir Subreddits** — Busca nuevos subreddits relevantes
4. **Generar Recomendaciones** — Ejecuta análisis y genera recomendaciones
5. **Reset Diario** — Resetea contadores de Reddit + crea fila de métricas
6. **Actualizar Conocimiento** — Regenera resumen de conocimiento por nicho
7. **Verificar Posts Reddit** — Verifica status de posts >24h

Cuando el usuario clickea "Ejecutar Ahora":
1. Mostrar modal de confirmación: "¿Ejecutar [nombre del flujo]?"
2. Al confirmar, llamar `create_execution_log()` con los datos del flujo
3. Cambiar el botón a estado "Ejecutando..." con spinner animado
4. Hacer POST al webhook de n8n para triggerar el flujo (la URL del webhook se obtiene de la tabla `api_keys` con service='n8n')
5. Suscribirse via Realtime a cambios en el execution_log creado
6. Mostrar progreso en tiempo real

### Sección 3: Generar Artículo Individual (Modal completo)
Cuando el usuario elige "Generar Artículo":
1. **Paso 1 — Selección:** Dropdown para elegir website (mostrar dominio + nicho + idioma). Botón "Siguiente"
2. **Paso 2 — Fuente:** Radio buttons: "Modo Autónomo (sin video)" o "Desde Video YouTube (pegar URL)". Si elige video, input para URL. Botón "Generar"
3. **Paso 3 — Generación (visible en tiempo real):**
   - Stepper visual con los pasos:
     - [ ] Preparando contexto del nicho
     - [ ] Extrayendo transcripción (si es video)
     - [ ] Generando artículo con IA
     - [ ] Revisando calidad AEO (8 criterios)
     - [ ] Publicando en GitHub
     - [ ] Notificando IndexNow
   - Cada paso se marca con check verde cuando completa
   - El paso actual tiene spinner animado
   - Al lado, mostrar el log detallado en un panel scrollable (como una terminal) con timestamps
4. **Paso 4 — Resultado:**
   - Si aprobado (score ≥ 7): Mostrar card de éxito con confetti animation
     - Título del artículo
     - Score: X/8 con desglose de los 8 criterios
     - URL publicada (link clickeable)
     - Botón "Ver en GitHub"
     - Botón "Preview del artículo"
   - Si rechazado: Mostrar razones y botón "Reintentar con mejoras"

La ejecución real del pipeline se hace con llamadas desde el frontend:
- Llamar OpenAI API (usando key de tabla api_keys) para generar artículo
- Llamar OpenAI API para review
- Llamar GitHub API para push
- Llamar IndexNow API para ping
- Actualizar Supabase en cada paso
- Todo con update_execution_step() para el audit trail

### Sección 4: Preview de Artículo
- Modal o panel lateral que renderiza el Markdown del artículo como HTML
- Mostrar el frontmatter parseado arriba (title, meta, tags, faq)
- Renderizar el contenido markdown abajo con estilos bonitos
- Resaltar las menciones de "SaleADS" en amarillo para auditoría
- Mostrar word count, score, y status

## PÁGINA NUEVA: Dominios (`/dominios`)

Gestión de dominios personalizados para los sitios.

### Vista principal: Tabla de websites con dominio actual
- Columnas: Sitio, Dominio Actual (.pages.dev), Dominio Custom, SSL, DNS, Estado, Acciones
- Cada fila muestra el dominio .pages.dev actual y si tiene dominio custom asociado

### Agregar dominio custom — Modal:
1. Seleccionar website del dropdown
2. Input para el dominio custom (ej: "realestate-marketing.com")
3. Al guardar, insertar en `custom_domains` y mostrar instrucciones DNS:
   - "Agrega estos registros DNS en tu proveedor de dominios:"
   - Tipo: CNAME, Nombre: @, Valor: [cloudflare-project].pages.dev
   - Tipo: TXT, Nombre: @, Valor: [verification_txt_record]
4. Botón "Verificar DNS" que checkea si los registros están configurados
5. Status badges: Pendiente (amarillo), Verificado (verde), Error (rojo)

### Gestión de dominio existente:
- Botón "Verificar" para re-checkear DNS
- Botón "Hacer primario" para marcar como dominio principal
- Botón "Eliminar" con confirmación

## PÁGINA NUEVA: Logs de Ejecución (`/logs`)

Historial completo de todas las ejecuciones del sistema.

### Vista principal: Timeline de ejecuciones
- Query: `execution_logs` ordenado por started_at DESC, limit 50
- Cada ejecución como card con:
  - Flow name (badge con color según tipo)
  - Trigger type: manual (azul), scheduled (gris), webhook (violeta)
  - Status: running (spinner), completed (check verde), failed (X roja), cancelled (gris)
  - Barra de progreso: completed_steps / total_steps con animación
  - Timestamps: inicio, duración
  - Botón "Ver detalle" para expandir

### Detalle expandido de una ejecución:
- Timeline vertical de cada step (del array steps en jsonb):
  - Timestamp a la izquierda
  - Nombre del paso
  - Status (icono)
  - Detalle/resultado del paso
- Si status='failed': mostrar error_message en card roja
- Si status='running': el último paso tiene spinner + Realtime subscription para updates

### Filtros:
- Por flow_name (dropdown)
- Por status (botones: Todos | Corriendo | Completados | Fallidos)
- Por fecha (date picker)

### Ejecución en vivo:
- Si hay ejecuciones con status='running', mostrar banner arriba "X ejecuciones en progreso"
- Suscribirse a Realtime en execution_logs para ver updates en tiempo real
- Los pasos aparecen uno por uno con animación de slide-in

## PÁGINA NUEVA: API Keys (`/api-keys`)

Gestión centralizada de credenciales del sistema.

### Vista:
- Tabla de API keys registradas
- Columnas: Servicio (badge con ícono), Label, Key (enmascarada: ****...últimos 4 chars), Activa, Última vez usada, Acciones
- Botón "Agregar API Key"

### Modal de agregar/editar:
- Dropdown de servicio: GitHub, Cloudflare, OpenAI, YouTube, n8n, Reddit
- Input de label (descripción)
- Input de key (type=password con botón show/hide)
- Al guardar, encriptar con pgcrypto: llamar `encrypt_reddit_credentials(key_value)` y guardar el resultado en encrypted_key
- Toggle activa/inactiva

### Servicios y para qué se usan (mostrar como info):
- **GitHub:** Push de artículos a repos
- **Cloudflare:** Deploy de sitios + gestión DNS
- **OpenAI:** Generación y revisión de artículos
- **YouTube:** Búsqueda de canales y videos
- **n8n:** Trigger de workflows via webhook
- **Reddit:** Publicación de posts y verificación

## MEJORAS AL SIDEBAR

Agregar nuevas rutas al sidebar:
- Dashboard (/)
- Centro de Control (/control) ← NUEVO con badge "Live" animado
- Nichos (/nichos)
- Sitios Web (/sitios)
- Dominios (/dominios) ← NUEVO
- Reddit (/reddit)
- Configuración (/config)
- Recomendaciones (/recomendaciones)
- Logs (/logs) ← NUEVO
- API Keys (/api-keys) ← NUEVO

Separar con dividers:
- Operación: Dashboard, Centro de Control
- Contenido: Nichos, Sitios Web, Dominios
- Reddit: Reddit
- Sistema: Configuración, Recomendaciones, Logs, API Keys

## MEJORAS A PÁGINAS EXISTENTES

### Dashboard (/)
- Agregar widget de "Ejecuciones en Progreso" si hay alguna corriendo (con Realtime)
- Agregar mini-timeline de últimas 5 ejecuciones al final de la página
- El stat card de "Total Artículos" es clickeable → navega a /sitios
- El stat card de "Recomendaciones" es clickeable → navega a /recomendaciones

### Sitios Web (/sitios)
- Agregar columna "Dominio Custom" que muestra el dominio de custom_domains si existe
- Agregar botón "Generar Artículo" por cada sitio → abre el modal de generación del Centro de Control pre-seleccionando ese sitio
- Agregar botón "Ver en Vivo" que abre el dominio .pages.dev en nueva pestaña

### Nichos (/nichos)
- Agregar botón "Generar Artículos para este Nicho" en cada card → genera para los 2 sitios (EN+ES) del nicho
- Mostrar el accumulated_knowledge parseado si existe (como acordeón expandible)

### Config (/config)
- Agregar tab "API Keys" que redirige a /api-keys
- Agregar tab "Dominios" que redirige a /dominios

## REGLAS TÉCNICAS

1. Para llamar APIs externas (OpenAI, GitHub, IndexNow) desde el frontend, primero obtener la key de la tabla `api_keys` usando el service name, luego desencriptar con `decrypt_reddit_credentials(encrypted_key)` antes de usarla
2. Todas las operaciones largas deben crear un execution_log y actualizarlo paso a paso
3. Usar try/catch en todo — si algo falla, llamar `complete_execution_log(log_id, 'failed', error.message)`
4. Suscribirse a Realtime en execution_logs para mostrar progreso en vivo
5. Nunca mostrar API keys desencriptadas en la UI — siempre enmascarar
6. Mantener todo el diseño visual futurista actual
7. Todas las nuevas páginas deben tener animaciones de entrada (stagger fade-in)
8. Los modales deben tener backdrop blur y animación de scale al abrir
