# WORKLOG — CBI Viale (Front)

Registro de estado del front. La sección ESTADO se sobrescribe en cada `/cerrar`; el REGISTRO solo crece (entrada nueva arriba de la anterior, nunca se borra). Decisiones, trampas y preguntas abiertas en `MEMORY.md`. El back lleva su propio log en `../back/PROGRESS.md`.

---

## ESTADO

| Campo | Valor |
|---|---|
| Tarea actual | Migración del front de Vercel a Cloudflare Workers: hecha. El dominio ya apunta a Cloudflare. |
| Status real | En producción en `https://cbiviale.com.ar` sobre Cloudflare Workers (Worker `cbi-viale-front`, cuenta de Nodotech; zona activa desde 2026-12-11 10:15). Back sin cambios en Railway. Rama `cloudflare` pusheada; `main` sin tocar (sigue con Next 14). |
| Último chat | 2026-12-11 |
| Espera de Mateo | OK para pasar la rama `cloudflare` a `main`. Mirar el sitio en el celular y probar el login del panel. Decidir si el back también se va de Railway. |
| Espera de terceros | Foto del equipo para Nosotros, del cliente. |
| Próxima acción | Pasar `cloudflare` a `main` con OK; sacar el dominio del proyecto de Vercel; probar login y un formulario reales; confirmar en el panel de Resend que el dominio sigue verificado; armar la skill de verificación. |
| Qué no se toca | Reglas de `AvailabilityRule` en prod (D-002). Nunca publicar desde esta carpeta: `public/info-cbi-viale/` e `public/images-cbi/` son material privado fuera de git (D-003). |
| Publicación | 2026-12-11 · `fca59a4` · versión `262b1797` del Worker · vuelve a la versión `e81c6841` (mismo código sin las imágenes WebP). Vercel ya no sirve de vuelta atrás: está deshabilitado. |
| Radar de seguridad | 2026-12-11 (parcial: `npm audit` de front y back; sin revisar Dependabot ni avisos por paquete). Back: 3 críticas y 13 altas pendientes, `engines` admite Node 20 sin soporte. Front después de subir a Next 15: sin volver a correr. |
| Auditoría de código | Sin fecha. Hay `AUDITORIA-SISTEMA.md` (sin trackear, 2026-06-01). |

---

## REGISTRO

### 2026-12-11 — Migración del front a Cloudflare Workers (sitio caído en Vercel)

**Pedido** (literal): «neceistamos migrar le sistema a cloudflare urgnete». Respuestas: «GO-AHEAD front» (solo el front; el back sigue en Railway), «Ok, publicá», «Yo» (él cambia los nameservers en DonWeb), «quiero que este todo listo».

**Hecho**
- Next 14.2.15 → 15.5.29, React 18 → 19.2.9, framer-motion 11.11.4 → 11.18.2, `@opennextjs/cloudflare` 1.20.20 y `wrangler` 4.170.0. `cookies()` asincrónico en los 8 archivos de `src/app/admin/`.
- `wrangler.jsonc`, `open-next.config.ts`, scripts `cf:build`/`cf:preview`/`cf:publicar`; `images.unoptimized` en `next.config.mjs`.
- 20 fotos en uso de más de 400 KB pasadas a WebP (50,5 MB → 2,2 MB) y sus referencias actualizadas.
- Worker publicado desde un clon limpio. Zona `cbiviale.com.ar` creada en Cloudflare (pendiente), con los registros de Resend y Google copiados de DonWeb, dominio conectado al Worker, `www` → dominio con 308 y HTTPS forzado.
- Mateo cargó los nameservers de Cloudflare en DonWeb.

**Verificado**
- `tsc --noEmit` OK · lint con 4 advertencias que ya estaban · build OK.
- En `workers.dev`: 12 rutas 200, `/admin` redirige a `/login`, `/api/v1/*` llega al back, cabeceras de seguridad, material privado en 404. Mirado en Chrome a 1440 y 1920.
- **Sin verificar:** vista de celular, login real del panel, envío de formularios, chequeo de saltos de línea, el sitio en el dominio real, si el límite de intentos del back cuenta por visitante o por la IP de Cloudflare.

**Dominio (10:52)**
- NIC Argentina publicó los nameservers de Cloudflare cerca de las 10:15 (guardados en DonWeb ~09:08). Zona activa. Probado contra la IP de Cloudflare: 12 rutas 200, `/admin` → `/login`, `www` → dominio (308), `http` → `https` (301), certificado Let's Encrypt hasta 2027-03-11, registros de Resend y Google respondiendo igual que antes.
- Algunos DNS (8.8.8.8) siguieron devolviendo la IP de Vercel por caché: el registro viejo tenía TTL de 4 horas.

**Hallazgos sin arreglar**
- `/servicios/agro-alimentos` pide `catalogo.jpg` y `preparacion.jpg`, y la metadata pide `/og-default.jpg`: ninguno existe en el repo (404 desde antes).
- `back/PROJECT-BRAIN.md` nombra `src/cron/`: no existe; no hay recordatorios de turno programados.

**Commits** (rama `cloudflare`, sin push): `56d8882`, `d2613cc`, `fca59a4`.

### 2026-12-03 — Baja de Gonzalo Alvarez, horarios nuevos y turnero abierto

**Pedido** (literal): «Debemos borrar dentro del sitio web público a Gonzalo y en donde pertenezca, porque yo no pertenece más al sistema. Entonces debemos borrarlo del sitio público y cambiar los horarios, que son de 7 de la mañana a 12 de la mañana y de 16 de la tarde a 19 de la tarde.»
Respuestas al plan: «La primera sii» (sábados siguen 08–12) · «La segunda tamb pero con aviso previo! Se coordina porque necesitamos material especial» (Genética pasa a 7–12 y 16–19, con turno coordinado). Tomado como GO-AHEAD. Después: «mostreame el ssitema», «Pusheá los dos», «hace eso que falta vos porfavor», «Sí, abrilo», «No hace falta» (turno de prueba), «Cerrá».

**Hecho**
- Nosotros: eliminado el perfil completo de Gonzalo (card con foto, MP 1178, timeline, cita). Daniela quedó inmediatamente después de Nahir y tomó el fondo alternado (`bg-beige/30`, card `bg-white`, `ringColor="ring-beige/30"`). El placeholder del hero ya no lo nombra.
- Horarios: Lun–Vie 07:00–12:00 · 16:00–19:00, Sáb 08:00–12:00, Dom cerrado, en Contacto, Footer, sección de ubicación del inicio y JSON-LD (los tres primeros + JSON-LD leen `CONTACT.hours`; `LocationSection` tiene su propio texto).
- Genética: «Avisar con anticipación para coordinar el turno: preparamos material especial para cada toma.» y «Horarios de toma de muestra: 7 a 12 hs y de 16 a 19 hs, siempre con turno coordinado.»
- Back: pie de los mails con el horario nuevo (ver `../back/PROGRESS.md`, Sesión 9).
- Turnero: la tabla `AvailabilityRule` de prod estaba vacía (el turnero no ofrecía días; 0 turnos históricos). Se cargaron por SQL 11 reglas globales + 11 filas de `AuditLog`. Ver D-002.

**Archivos**
- `src/app/(marketing)/nosotros/page.tsx` — quitados import `GonzaloPhoto`, constante `GONZALO_TIMELINE` y la `<section>` «PERFIL · GONZALO ÁLVAREZ»; sección de Daniela con fondo alternado.
- `src/app/(marketing)/nosotros/GonzaloPhoto.tsx` — borrado.
- `src/app/(marketing)/nosotros/NosotrosHero.tsx` — texto del placeholder y comentario sin el nombre de Gonzalo.
- `src/lib/constants.ts` — `CONTACT.hours` nuevo, con espacios duros (ver G-001) y comentario que lo explica.
- `src/components/marketing/LocationSection.tsx` — `Lun–Vie 07:00–12:00 · 16:00–19:00`.
- `src/lib/service-content.ts` — preparación de Genética (dos ítems), con U+00A0 en «para coordinar», «el turno», «para cada», «7 a 12 hs», «de 16 a 19 hs», «con turno».
- `src/app/(marketing)/servicios/genetica/page.tsx` — mismo texto en `PREPARATION`.
- `../back/src/emails/templates/components/Layout.tsx` — footer del mail.

**Verificado**
- `npx tsc --noEmit` front y back: sin errores. `npm run build` del front: OK.
- Chequeo de saltos de línea (script ad hoc en el navegador, no hay `saltos-de-linea.js` en este repo) sobre los textos tocados, a 360, 375, 390, 768, 1440 y 1920 en `/`, `/contacto`, `/servicios/genetica`, `/nosotros`: 0 viudas, 0 líneas terminadas en palabra de enlace, después de corregir (ver «Resuelto»). Captura de celular de Genética mirada a ojo.
- Producción después del push: `/nosotros` sin «Gonzalo», `/contacto` e inicio con 16:00–19:00, `/servicios/genetica` con «turno coordinado».
- Turnero prod: lunes 7/12 slots 07:00–11:30 y 16:00–18:30; sábado 5/12 08:00–11:30; domingos deshabilitados.
- **Sin verificar:** el mail real con el pie nuevo y el deploy del back en Railway.

**Resuelto en el camino**
- Los rangos de hora se cortaban después del guion «–» aun con U+00A0 alrededor: el guion largo es oportunidad de corte por sí mismo (UAX #14). Fix: U+2060 (word joiner) a cada lado del guion. Ver G-001.
- En tablet el Footer dejaba un «·» solo en un renglón: el separador tenía espacios normales a los dos lados. Fix: U+00A0 antes del «·».
- `preview_start` del built-in browser busca `.claude/launch.json` en la carpeta raíz de la sesión (`cbi-viale/`), no en `front/`. Se levantó el dev con `npm run dev -- -p 3002` por Bash.
- Un `next dev` viejo quedó vivo en :3002 después de `TaskStop`; se mató por PID.

**Leído y no leído**
- Entero: `front/CLAUDE.md`, `nosotros/page.tsx` (líneas 1–20, 60–369), `NosotrosHero.tsx` (10–60), tramos de `constants.ts`, `schema-org.ts`, `LocationSection.tsx`, `service-content.ts`, `genetica/page.tsx`, `Footer.tsx` (160–172), `back/src/availability/availability.service.ts` (`getEffectiveRulesForService`), modelos `AvailabilityRule`/`AuditLog`/`Weekday` del schema, `back/PROGRESS.md` (encabezado + Sesión 8).
- Por arriba: `front/PROJECT-BRAIN.md` (solo encabezados y §7 Landmines), `back/PROJECT-BRAIN.md` (grep).
- Sin abrir: `AUDITORIA-SISTEMA.md` (solo por grep), `README.md`, `PLAN.md`, `TAREAS.md`, `CONTENT.md`.

**Abierto**
- Nada. Dev server de :3002 apagado. No quedan sesiones, ramas ni tareas programadas.

**Gates**
- Front: `tsc --noEmit` OK · `next build` OK · lint no corrido completo (solo `eslint` sobre `nosotros/`, sin salida).
- Back: `tsc --noEmit` OK · tests no corridos.

**Commits**
- Front `5b105f7` «fix(contenido): quita a Gonzalo Alvarez del sitio y actualiza horarios» — pusheado.
- Back `9cde2c0` «fix(emails): horario de la tarde 16-19 en el pie de los mails» — pusheado.
- Este WORKLOG, `MEMORY.md` y la entrada nueva de `../back/PROGRESS.md` quedaron **sin commitear**.

**Sigue**
- Mirar el pie del primer mail real. Decidir OQ-001.
