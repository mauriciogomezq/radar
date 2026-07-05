# PRD v0.1 — Radar (simplificado)

**Estado:** revisión simplificada del borrador v0
**Fecha:** 2026-07-05
**Autor:** Mauricio Gómez (proyecto personal de práctica)

## Cambios respecto a v0

Se adoptan los 3 puntos identificados como "decisiones más discutibles" en v0, resueltos
así (no como plan de contingencia, sino como línea base):

1. **Fuentes:** ya no hay UI de gestión (CRUD) de feeds en el MVP. Las fuentes son fijas,
   definidas en un archivo de config y sembradas en la BD vía script. Elimina casi todo
   el trabajo de UI de S1.
2. **Digest:** ya no hay scoring de relevancia ni Top N. El digest incluye todos los
   artículos de la semana, agrupados por tag. Elimina una dimensión entera de
   incertidumbre en S3/S4.
3. **Cron local frágil:** en vez de depender de acertar "lunes 8am" exacto, el job de
   digest corre a diario y envía si pasaron 7+ días desde el último envío registrado.
   Resuelve el riesgo de "laptop apagada" sin agregar infraestructura ni deploy.

También se simplificó el modelo de datos y se ajustó la autenticación a la opción de
menor esfuerzo (ver sección 8).

## Decisiones de diseño

| Decisión | Elegido |
|---|---|
| Gestión de fuentes | Fijas en config, sembradas en BD por script (sin UI de gestión) |
| Frecuencia de ingesta | Cron diario (best-effort, sin garantía de horario exacto) |
| Criterio de digest | Todos los artículos de la semana, agrupados por tag (sin scoring) |
| Disparo del envío del digest | Diario, envía si pasaron ≥7 días desde el último envío |
| Proveedor LLM | Anthropic Claude API |
| Proveedor de correo | Resend |
| Deploy | Local únicamente |
| Autenticación | Email+password (Credentials provider de Auth.js), con modelo de usuario real |

---

## 1. Problema y usuario

**Usuario:** una sola persona (yo), que quiere mantenerse al día con tendencias de la
industria (tooling de IA, flujo de trabajo, métricas de ingeniería, liderazgo técnico)
sin revisar manualmente decenas de fuentes RSS.

**Problema:** la información relevante está dispersa y revisarla a diario es costoso.
No existe un mecanismo personal que consolide, resuma y entregue ese contenido de forma
recurrente.

**Propósito secundario:** el proyecto es un vehículo para practicar desarrollo asistido
por IA de punta a punta, dentro de un stack TypeScript/Next.js/Prisma con forma de
producto completo (BD, auth, job async, integración externa, UI, tests).

---

## 2. Alcance del MVP

- Fuentes RSS fijas (config + seed), sin UI de gestión.
- Job de ingesta diario que descarga y persiste artículos nuevos de las fuentes activas.
- Enriquecimiento por LLM: resumen en español + tags (tooling IA, flujo, métricas,
  liderazgo). Sin scoring de relevancia.
- Digest semanal por correo con todos los artículos de la semana, agrupados por tag.
- Autenticación simple (email+password) con modelo de usuario, single-user.
- UI web mínima: lista de artículos (con resumen/tags) y lista de digests enviados.
- Tests unitarios + al menos un flujo e2e con Playwright.
- Todo corre local, sin deploy.

## 3. Fuera de alcance explícito

- UI de gestión de fuentes (agregar/editar/quitar feeds) — se editan en config y se
  re-siembran manualmente.
- Scoring o priorización de relevancia de artículos.
- Multi-usuario, roles y permisos.
- Deploy en la nube, CI/CD, monitoreo productivo.
- Fuentes que no sean RSS/Atom.
- Personalización avanzada de preferencias (pesos, filtros guardados).
- Notificaciones push, app móvil, canales de entrega distintos al correo.
- Búsqueda full-text sobre el histórico.
- Feedback loop para mejorar el enriquecimiento con el tiempo.

---

## 4. Features por semana (F1–F6)

### S1 — F1: Fuentes fijas e ingesta RSS
- Modelo `Source` en Prisma; 3–5 fuentes definidas en un archivo de config y cargadas a
  la BD vía script de seed (no vía UI).
- Parser RSS/Atom (ej. `rss-parser`) tolerante a feeds mal formados.
- Job de ingesta: recorre fuentes activas, descarga items nuevos, persiste como
  `Article`, deduplicando por `link` normalizado.
- Cron diario local (ej. `node-cron`) que dispara el job; también ejecutable a mano.
- Migraciones Prisma iniciales (`Source`, `Article`).

**Entregable:** correr el seed + el job (a mano o por cron) deja artículos nuevos
persistidos en la BD, visibles con una query directa.

### S2 — F2: Autenticación y modelo de usuario
- Modelo `User`.
- Auth.js con **Credentials provider** (email+password, hash con bcrypt) — se descarta
  magic link para evitar depender de envío de correo desde el arranque del proyecto.
- Middleware que protege las rutas de la UI (artículos, digests).
- Seed script que crea el único usuario (sin registro público).
- Campo `digestEmail` en `User` (destino del digest).

**Entregable:** no se puede ver nada sin iniciar sesión; existe un usuario real en BD.

### S3 — F3: Enriquecimiento con LLM
- Job que toma artículos con `status = PENDING` y llama a la API de Anthropic.
- Structured output (tool use) para obtener: resumen en español (2–3 líneas) y tags
  (subset de: tooling IA, flujo, métricas, liderazgo).
- Persistencia de `summary` y `tags` en `Article`; `status = ENRICHED`.
- Reintento simple en error/rate limit; `status = FAILED` si falla persistentemente.
- Idempotencia: no reprocesar artículos ya enriquecidos.

**Entregable:** los artículos ingeridos en S1 muestran resumen y tags generados
automáticamente.

### S4 — F4: Envío del digest semanal
- Job diario (mismo cron de S1) que revisa si pasaron ≥7 días desde el último
  `DigestSend`; si es así, junta todos los artículos `ENRICHED` desde esa fecha.
- Template de email HTML simple, agrupado por tag.
- Envío vía Resend al `digestEmail` del usuario.
- Registro `DigestSend` (fecha, artículos incluidos) para no reenviar duplicados.
- Vista en la UI para listar digests pasados.

**Entregable:** recibo un correo semanal con los artículos enriquecidos de esa semana,
agrupados por tag, y lo veo también en la UI.

### S5 — F5: Lote de mejoras chicas ejecutables por agentes
Backlog de tickets pequeños y acotados (timeboxed, ~30–60 min cada uno) sobre la base ya
funcional, para practicar delegar trabajo a agentes con supervisión. Candidatos:
- Botón "marcar como leído" / ocultar artículo.
- Reintentar manualmente un artículo `FAILED`.
- Mejorar el template de email (solo CSS inline básico, sin rediseño completo).
- Paginación simple en la lista de artículos.
- Tests unitarios faltantes (parser RSS, cliente LLM).
- Auto-desactivar una fuente que falla repetidamente.

**Entregable:** un conjunto de tickets chicos completados; el objetivo es medir el
flujo de delegación, no una feature específica. Cualquier ticket que no quepa en ~1h se
pospone, no se fuerza dentro de la semana.

### S6 — F6: Export
- Exportar un digest como Markdown descargable (sin PDF — ver sección 8).
- Un test e2e de Playwright cubriendo **un solo** flujo crítico: login → ver artículos
  enriquecidos → trigger manual del digest → ver/exportar el digest.
- README del proyecto y checklist de criterios de éxito (sección 7).

**Entregable:** MVP cerrado, con una forma de sacar un digest fuera de la app y un
flujo e2e automatizado.

---

## 5. Modelo de datos preliminar

```
User
- id            String   @id @default(cuid())
- email         String   @unique
- passwordHash  String
- digestEmail   String
- createdAt     DateTime @default(now())

Source
- id             String    @id @default(cuid())
- url            String    @unique
- name           String
- isActive       Boolean   @default(true)
- lastFetchedAt  DateTime?
- createdAt      DateTime  @default(now())

Article
- id               String        @id @default(cuid())
- sourceId         String        // FK -> Source
- title            String
- link             String        @unique
- guid             String?
- publishedAt      DateTime?
- contentSnippet   String?
- status           ArticleStatus @default(PENDING)  // PENDING | ENRICHED | FAILED
- summary          String?
- tags             String[]
- createdAt        DateTime      @default(now())

DigestSend
- id           String   @id @default(cuid())
- userId       String   // FK -> User
- sentAt       DateTime @default(now())
- subject      String
- articleIds   String[]
```

Cambios vs. v0: se quita `relevanceScore` (ya no hay scoring) y `Source.userId` (single
user, la relación no aporta nada en el MVP — `User` solo necesita `digestEmail`).

---

## 6. Riesgos técnicos

1. **Ingesta puede saltarse un día si la laptop está apagada.** Impacto bajo: solo
   retrasa ver artículos nuevos, no rompe el digest (mitigado por diseño, ver riesgo 2).
2. **Digest podría no enviarse en la fecha "esperada".** Mitigado por diseño: el job
   corre a diario y envía apenas pasan 7+ días desde el último `DigestSend`, sin lógica
   adicional de recuperación.
3. **Feeds RSS mal formados o que cambian de esquema.** Mitigación: parser tolerante por
   fuente, un feed roto no debe tumbar el job completo.
4. **Costos/rate limits de la API de Anthropic.** Mitigación: no reprocesar artículos ya
   enriquecidos, límite diario configurable.
5. **Deduplicación de artículos entre corridas.** Mitigación: normalizar URL (quitar
   tracking params, forzar https) antes de comparar/guardar.

---

## 7. Criterios de éxito medibles

- Al menos 3 fuentes ingeridas automáticamente durante 2 semanas consecutivas sin
  intervención manual.
- Al menos 1 digest semanal enviado por correo, cada semana, durante S3–S6.
- Ingesta + enriquecimiento de ~20 artículos nuevos corre en menos de 5 minutos.
- Costo de la API de Anthropic por semana bajo un umbral definido (ej. < USD 1).
- Existe al menos un test e2e de Playwright y tests unitarios para el parser RSS y el
  cliente LLM.
- Abro y leo al menos el 50% de los digests enviados durante el proyecto (proxy de
  utilidad real).

---

## 8. Análisis de esfuerzo (¿algo excede ~4h de implementación?)

Con 4–6h/semana de presupuesto total, cualquier tarea individual que sola se acerque a
4h pone en riesgo el resto de la semana. Revisión por semana:

| Semana | Riesgo | Detalle y ajuste aplicado |
|---|---|---|
| S1 | Bajo | Sin UI de fuentes, el trabajo se reduce a parser + dedupe + cron (~3h). |
| S2 | **Alto** | Auth.js completo (setup, adapter de sesión, callbacks, middleware) puede tomar 4–6h si es la primera vez. Ajuste: usar solo Credentials provider (email+password), sin magic link ni OAuth — evita wiring de envío de correo y de tokens en esta semana. |
| S3 | Medio | Structured output del LLM puede requerir iteración para que el parseo sea confiable (~3h). Sin scoring, se acota el problema a solo resumen+tags. |
| S4 | Medio | Template de email + lógica de "días desde último envío" (~3h). Ajuste: template HTML mínimo (sin diseño elaborado) para no gastar tiempo ahí. |
| S5 | Bajo (por diseño) | Es un backlog de tickets timeboxed; el riesgo se controla pausando cualquier ticket que supere ~1h en vez de forzarlo. |
| S6 | **Alto si se combinan ambas cosas** | Export a PDF (fuentes, headless browser) y un e2e de Playwright completo son, cada uno, capaces de tomar 3–4h por separado. Ajuste: se descarta PDF (solo Markdown, ~30min) y el e2e cubre un único flujo, no todo el sistema. |

**Conclusión:** las dos áreas que originalmente hubieran excedido el presupuesto semanal
eran auth completo (S2) y export+e2e combinados (S6). Ambas ya quedaron recortadas en la
sección 4 de este documento (Credentials-only en S2, Markdown-only + un solo flujo e2e
en S6); no queda pendiente ningún ajuste adicional.

---

## 9. Si el tiempo se reduce a la mitad (3 semanas)

Con la línea base ya simplificada, los siguientes recortes adicionales:

- Eliminar S5 y S6 por completo — el MVP termina en S4 con el digest funcionando.
- Reemplazar Auth.js por un gate simple: un password único en `.env`, sin modelo de
  usuario ni tabla `User` (se pierde parte del requisito de "forma mínima" a cambio de
  tiempo).
- Reducir a 1 sola fuente en vez de 3–5, para minimizar volumen y superficie de bugs.
- Enviar la lista completa de artículos en orden cronológico, sin agrupar por tag.

Flujo mínimo sobreviviente: ingesta diaria de 1 fuente → enriquecimiento (resumen+tags)
→ envío semanal por correo de todos los artículos, sin agrupar y sin auth robusta.
