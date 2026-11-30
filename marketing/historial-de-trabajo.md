# Historial de trabajo con Claude

Resumen de lo que se ha hecho en las sesiones con Claude Code, para que una sesión nueva sepa dónde vamos. Lo más nuevo va primero.

---

## Sesión de noviembre de 2026 (26 al 30): página web y guía de marca

### Lo que se hizo
1. **Página web (landing)** publicada en https://juanpa1764.github.io/Ferreteria/ con GitHub Pages. El código está en `landing/` (rama `landing-page`) y lo publicado sale de la rama `gh-pages`. Tiene botón flotante de WhatsApp, cotización por WhatsApp, líneas de producto, domicilios (Mariquita, Honda, Fresno, Armero, Lérida), marcas (Corona, Alion, Grival, Pavco, Pegaperfecto) y ubicación con Google Maps.
2. **El repo pasó a ser público** para poder usar GitHub Pages gratis.
3. **Guía de marca guardada** en `marca/guia-de-marca.md`, con los tres logos originales en `marca/logos/`. `CLAUDE.md` ya la menciona.

### Decisiones tomadas
- **Horario confirmado por el dueño (30 de noviembre):** lunes a viernes 7:30 a. m. a 6:00 p. m., sábado 8:00 a. m. a 5:00 p. m., domingo 9:00 a. m. a 1:00 p. m. Reemplaza el horario anterior (7:45 a 5:45 y sábado hasta 4:30).
- En botones naranja el texto va en negro, no en blanco, para que se lea bien.
- La página web no usa modo oscuro: el logo está hecho para fondos claros.
- Para cambiar la página: editar `landing/` y copiar los archivos a la rama `gh-pages`.

### Pendientes
- Revisar que el perfil de Google tenga el horario confirmado (ver abajo).
- Enlace de Facebook para la página web.
- Fotos reales del local y de obras para la página.
- Unir la rama `landing-page` a `main`.

---

## Sesión de noviembre de 2026 (11 al 29)

### Lo que se hizo
1. **Habilidades de marketing instaladas** en `.claude/skills/` (53 habilidades de coreyhaines31/marketingskills, licencia MIT).
2. **Español como idioma principal:** `CLAUDE.md` le indica a Claude responder y escribir siempre en español y adaptar todo a una ferretería local.
3. **Documento de contexto del negocio** en `.agents/product-marketing.md` (v5): nombre, dirección, horario, WhatsApp, pagos, clientes, diferenciadores, competencia y datos de Google.
4. **Revisión del perfil de Google:** sale de primero al buscar "ferreteria" en Mariquita, con 5,0 ★ y 21 opiniones. La competencia tiene muchas más opiniones (Centro Ferretero: 195; Ferretería Guali: 116).
5. **Plan de marketing de 90 días** en `marketing/plan-de-marketing.md`.
6. **Publicaciones de la semana 1** (16 al 22 de noviembre) en `marketing/publicaciones/semana-01.md`. El lunes es un video de presentación con los 5 del equipo.

### Decisiones tomadas
- No se ofrece crédito; nunca mencionar "fiado" ni "crédito" en publicaciones.
- Meta principal: darse a conocer en Mariquita, sobre todo entre maestros de obra y hogares.
- Meta de opiniones en Google: 50 en 90 días.
- Primero lo gratis (Google, WhatsApp Business, redes, grupos de Facebook, visitas a obras). La pauta pagada es opcional, desde la semana 5.
- Conexión con Meta: se dejó para después. Opciones: Metricool como conector, o un token de Meta guardado en el formulario seguro del entorno (nunca pegarlo en el chat).

### Pendientes
**En el perfil de Google:**
- Cambiar la categoría principal de "Tienda de herramientas" a "Ferretería".
- ~~Corregir el horario entre semana~~ Resuelto el 30 de noviembre: el horario correcto es 7:30 a. m. a 6:00 p. m. Revisar que el domingo esté puesto en Google.
- Pegar la descripción sugerida y subir más fotos (cemento, varilla, teja, pinturas, domicilio).

**Otros:**
- Pasar el número a WhatsApp Business y armar el catálogo.
- Nombres y cargos de los 5 empleados, para completar el guion del video.
- Datos que faltan en el contexto: seguidores en redes, presupuesto para pauta, hasta dónde llega el domicilio, premio del programa de referidos.
- Resultados de la semana 1 (qué publicación funcionó mejor y cuántos WhatsApp llegaron), para armar la semana 2.
