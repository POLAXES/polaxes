# Resumen del proyecto — Web POL-AXES
_(Máx. 150 líneas. Última actualización: 2026-11-25, Sara)_

## Objetivo
Mantener la web oficial de POL-AXES (Fundación BBVA, *Prismas y Problemas* 2023; 23-12-2024 → 9-03-2027). Repo privado **SaraynesGS/POL-AXES_web**, compartido Sara + Manuel. (Detalle en CLAUDE.md.)

## Estructura
- `index.html` (página única): `#home`, `#about`, `#team`, `#research`, `#projects`, `#events`, `#contact`.
- Estilos propios y JS: dentro de `index.html` (+ Bootstrap 5.3.1 por CDN). `css/vendor.css`: estilo base de la plantilla, sí se carga.
- `images/`: `main-logo.png`, `banner-image.png`, `Fundacion-BBVA_principal.png`.
- `downloads/`: `POL-AXES_Data.csv` (no enlazado: los datos se sirven en Figshare; se mantiene en el repo por decisión de Sara) y `POL-AXES_codebook.pdf`.
- Seguimiento: `CLAUDE.md`, `resumen.md`, `diario.md`. `.gitignore` excluye `.DS_Store` y `.Rhistory`.

## Estado actual
- 2026-10-27: commit inicial de la web.
- 2026-10-28: actualizados contenido y equipo.
- 2026-11-03: actualizadas estructura y publicaciones de investigación.
- 2026-11-16: montada la forma de trabajo con Claude (CLAUDE.md, diario, resumen), copiada de la carpeta "Northern Ireland".
- 2026-11-16 (Sara): codebook renombrado sin espacio (404 resuelto); fechas unificadas a 23-12-2024 → 9-03-2027 (las de la web); README sin la línea de `.gitignore` del árbol; enlace a la página de las Jornadas de Topología de Datos 2027 en #events.
- 2026-11-25 (Sara): quitado de `index.html` el `<link>` a `polaxes_style_blue_red.css`, que nunca existió y daba 404 (aviso de Manuel). Los estilos propios están en los `<style>` de `index.html`; documentado en CLAUDE.md, resumen y README. Revisado en navegador (escritorio y móvil): sin cambios visuales.
- 2026-12-15 (Sara): cambios de Fernando: su enlace a Durham corregido, quitado el enlace muerto a la web de Myriam Noir, añadido el artículo publicado en Scientific Data (publicación + apartado de la encuesta).

## Decisiones clave
- Seguimiento: `diario.md` (todo, por día y persona) + `resumen.md` (≤150 líneas, único archivo a leer al empezar).
- Trabajo segmentado con subagentes; **revisión de cada bloque de cambios con agentes frescos**.
- Contenido de la web y README en inglés; trabajo y seguimiento en español.
- En `downloads/` solo material aprobado para redistribución. `POL-AXES_Data.csv` se mantiene aunque la web enlace a Figshare.

## Próximos pasos
- Revisión general de la web con agentes frescos (enlaces, imágenes, descargas, contenido, móvil).
- Manuel: confirmar acceso al repo y clonarlo (hacer `git pull`).
