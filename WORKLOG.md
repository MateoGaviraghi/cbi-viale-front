# WORKLOG — CBI Viale (Front)

Registro de estado del front. La sección ESTADO se sobrescribe en cada `/cerrar`; el REGISTRO solo crece (entrada nueva arriba de la anterior, nunca se borra). Decisiones, trampas y preguntas abiertas en `MEMORY.md`. El back lleva su propio log en `../back/PROGRESS.md`.

---

## ESTADO

| Campo | Valor |
|---|---|
| Tarea actual | Ninguna en curso. Cerrada la baja de Gonzalo Alvarez + horarios nuevos + apertura del turnero. |
| Status real | En producción (`https://cbiviale.com.ar`, Vercel, deploy automático desde `main`). Front `5b105f7` y back `9cde2c0` pusheados a `main`. |
| Último chat | 2026-12-03 |
| Espera de Mateo | Nada bloqueante. Opcional: decidir si se arreglan los cortes de línea viejos de Nosotros (OQ-001). |
| Espera de terceros | Nada. La foto del equipo para el hero de Nosotros sigue pendiente del cliente (placeholder «Foto del equipo»). |
| Próxima acción | Cuando salga el primer mail real del sistema (turno o formulario), mirar que el pie diga `Lun–Vie 07:00–12:00 y 16:00–19:00 · Sáb 08:00–12:00`. Si no, revisar que Railway haya deployado `9cde2c0` del back. |
| Qué no se toca | Las reglas de `AvailabilityRule` en prod (cargadas 2026-12-03, ver D-002): se cambian desde Panel admin → Disponibilidad, no por SQL. |
| Radar de seguridad | Sin fecha registrada: nunca corrió el radar en este repo. |
| Auditoría de código | Hay `AUDITORIA-SISTEMA.md` (sin trackear, fecha no registrada aquí). |

---

## REGISTRO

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
