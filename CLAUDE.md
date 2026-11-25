# CLAUDE.md — Web del proyecto POL-AXES

Repositorio **compartido** entre **Sara** y **Manuel**: web oficial de POL-AXES
(*Charting Political Ideological Landscapes in Europe: Fault Lines and Opportunities*, Fundación BBVA, *Prismas y Problemas* 2023, 23-12-2024 → 9-03-2027).
Repo privado en GitHub: **SaraynesGS/POL-AXES_web** (`origin`, rama `main`).

## Objetivo
- Mantener y actualizar la web del proyecto: equipo, investigación/publicaciones, proyectos, eventos, contacto y descargas (encuesta POL-AXES: España, Reino Unido y Alemania, 6.600 casos).
- El detalle operativo y el avance se llevan en `resumen.md`.

## Al iniciar cada conversación
1. **Pregunta siempre: "¿Eres Sara o Manuel?"** — es necesario para anotar bien el diario.
2. **Lee solo `resumen.md`** para retomar el trabajo. Es la única lectura obligatoria.
3. **No abras `diario.md`** salvo que de verdad haga falta (buscar un detalle concreto, una decisión antigua, un comando exacto…).
4. Haz `git pull` antes de tocar nada: trabajamos dos personas sobre el mismo repo.

## Archivos de seguimiento
### `diario.md` — registro completo
- Se apunta **TODO** lo que se hace cada día: cambios en la web, decisiones, archivos creados/modificados, problemas, ideas.
- Estructura: una sección por fecha (`## AAAA-MM-DD`, la más reciente al final) y dentro, subsecciones `### Sara` y `### Manuel` según quién haya trabajado.
- Actualízalo a medida que se avanza en la sesión, no solo al final.
- Para añadir entradas, **anexa** al final (p. ej. con `cat >> diario.md`) en lugar de leer el archivo entero.

### `resumen.md` — estado actual del proyecto
- **Límite estricto: nunca más de 150 líneas.** Compruébalo (`wc -l resumen.md`) tras cada edición.
- Contiene lo necesario para retomar: objetivo, estructura del repo, estado actual de cada sección de la web, decisiones clave, próximos pasos.
- Se reescribe/condensa (no se acumula): si crece, resume y elimina lo obsoleto; el detalle histórico vive en el diario.
- Actualízalo al terminar cada bloque de trabajo relevante.

## Trabajo agéntico (somos fans de segmentar)
Para no saturar el contexto de la conversación principal:
- **Delega en subagentes** las tareas que impliquen leer mucho (`index.html` tiene >1.100 líneas, el CSV de descargas, PDFs), búsquedas amplias o cambios largos. Pídeles que devuelvan **solo conclusiones**, no volcados de código.
- Lanza subagentes **en paralelo** cuando las tareas sean independientes (p. ej. una sección de la web por agente: team, research, projects, events…).
- **Revisa siempre con agentes frescos**: tras cada bloque de cambios, uno o varios agentes nuevos (sin el contexto de quien hizo el cambio) revisan el resultado. Dales el código/los archivos, no nuestras conclusiones. Revisiones típicas:
  - HTML válido y bien anidado; enlaces internos (`#anclas`) y externos que funcionan; imágenes y descargas que existen.
  - Contenido: nombres, afiliaciones, referencias y fechas correctos y coherentes entre secciones.
  - Diseño: vista en móvil y escritorio, sin roturas de maquetación.
  - Si hay conflictos entre revisores, un árbitro nuevo decide.
- Divide el trabajo grande en pasos pequeños y verificables.
- Evita leer archivos enteros grandes en el hilo principal; usa extractos (`grep -n`, `sed -n 'a,bp'`).
- Los archivos temporales e intermedios van al scratchpad, no a esta carpeta.

## Estructura del repo
- `index.html` — página única con secciones `#home`, `#about`, `#team`, `#research`, `#projects`, `#events`, `#contact`.
- `index.html` — contiene **los estilos propios de la web** (bloques `<style>` en el `<head>`, colores `--pol-navy`/`--pol-red`) y el JavaScript (`<script>` al final, más Bootstrap 5.3.1 por CDN): los cambios de diseño se hacen ahí. `css/vendor.css` — hoja de la plantilla original (Julie, TemplatesJungle), de terceros; se carga y da estilo base (contenedores, títulos, botones).
- `images/` — logo POL-AXES, banner y logo de la Fundación BBVA.
- `downloads/` — `POL-AXES_Data.csv` (~3 MB; la web **no** lo enlaza: los datos se sirven en Figshare, pero se mantiene en el repo) y `POL-AXES_codebook.pdf`. **Solo material aprobado para redistribución.**
- `README.md` — documentación pública del repo (en inglés).
- `.gitignore` — excluye `.DS_Store` y `.Rhistory`; añadir ahí otros temporales que aparezcan.

## Ver la web en local
```bash
python3 -m http.server 8000   # y abrir http://localhost:8000
```
Antes de hacer commit, hay que comprobar los cambios en el navegador (escritorio y ancho de móvil): usa una herramienta de navegador si está disponible o pide a Sara/Manuel que lo comprueben.

## Git / GitHub
- Rama `main`; para cambios grandes o que se solapen con Manuel/Sara, rama aparte + pull request.
- `git pull` al empezar; commit y push al cerrar bloques de trabajo relevantes, con mensajes descriptivos.
- No crear copias versionadas (`index_v2.html`…): el historial de git ya versiona.
- No subir datos sin permiso de redistribución ni archivos pesados innecesarios.

## Idioma
Trabajamos en español. El contenido de la web y el `README.md` están en inglés.
