# MEMORY — CBI Viale (Front)

Decisiones (D), trampas (G), deuda técnica (TD) y preguntas abiertas (OQ). Solo se agrega; si algo cambia, una entrada nueva dice «reemplaza X».

---

## Decisiones

**D-001 · 2026-12-03 · Gonzalo Alvarez fuera del sitio público**
Mateo: ya no pertenece al centro. Se borró su perfil entero de Nosotros (no se ocultó) y el archivo `GonzaloPhoto.tsx`. El equipo público queda Nahir Gastaldi (fundadora) + Daniela Barboza. No existía en el back ni en la base. Se reabre solo si vuelve o hay que sumar a otra persona (seguir la misma estructura card + timeline + cita, alternando fondo).

**D-002 · 2026-12-03 · Horarios y apertura del turnero**
Horario de atención: Lun–Vie 07:00–12:00 y 16:00–19:00, Sáb 08:00–12:00, Dom cerrado. Genética toma muestra en ese mismo horario pero siempre con turno coordinado antes, porque se prepara material especial. Mateo dijo «Sí, abrilo»: el turnero en prod pasó de 0 reglas (sin días) a 11 reglas globales cargadas por SQL, con su `AuditLog` a nombre del admin y `metadata.origen` explicando la carga. Se descartó cargarlas desde el panel porque Mateo pidió que lo hiciera Claude. De acá en adelante los cambios de horario del turnero van por Panel admin → Disponibilidad.

## Gotchas

**G-001 · Los rangos de hora se cortan en el guion aunque tengan espacios duros**
Causa: «–» (en dash) es oportunidad de corte por sí mismo según UAX #14, así que U+00A0 a los lados no alcanza. Fix usado en `CONTACT.hours`: U+00A0 + U+2060 (word joiner) a cada lado del guion, y U+00A0 antes del «·» para que el separador no quede solo en un renglón. Son caracteres invisibles: el comentario de `constants.ts` lo avisa. Los horarios están duplicados: `CONTACT.hours` (Contacto, Footer, JSON-LD), `LocationSection.tsx` (texto propio), Genética en `service-content.ts` + `genetica/page.tsx`, y el pie de los mails en `../back/src/emails/templates/components/Layout.tsx`. Un cambio de horario se hace en los cinco.

**G-002 · El turnero depende 100 % de `AvailabilityRule`**
`getEffectiveRulesForService` usa reglas del servicio y, si no hay, las globales (`serviceId NULL`). Si la tabla queda vacía, el turnero no muestra ningún día y no da error. Así estuvo en prod hasta 2026-12-03 sin que nadie lo notara.

## Deuda técnica

**TD-001 · Sin `pegar()` ni chequeo de saltos de línea en el repo**
No existe un helper que pegue las palabras de enlace con U+00A0 ni un script tipo `saltos-de-linea.js`. Los textos tocados el 2026-12-03 se arreglaron a mano con U+00A0. Se paga en una unidad de trabajo de «saltos de línea» sobre todo el sitio (ver OQ-001).

## Preguntas abiertas

**OQ-001 · ¿Se arreglan los cortes de línea viejos?**
El chequeo del 2026-12-03 en `/nosotros` (1024 px) encontró renglones que terminan en «de», «en», «y», «la», «el» y viudas en textos que ya estaban (timelines de Nahir y Daniela, ProfileRow «SAEM — Endocrinología y Metabolismo», hero «Un equipo humano. Un trabajo preciso.», CTA final). Fuera del alcance de ese pedido. Decide Mateo.
