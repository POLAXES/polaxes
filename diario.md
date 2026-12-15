# Diario de trabajo — Web POL-AXES

## 2026-11-16
### Sara
- Se copia la forma de trabajo con Claude de la carpeta "Northern Ireland" (proyecto BCA/Troubles) a este repo:
  - `CLAUDE.md`: instrucciones para Claude (preguntar Sara/Manuel al inicio, leer solo `resumen.md`, diario solo si hace falta, `git pull` al empezar, trabajo agéntico segmentado y revisión con agentes frescos).
  - `diario.md`: registro completo diario, separado por Sara / Manuel.
  - `resumen.md`: estado del proyecto, máximo 150 líneas.
- Adaptaciones respecto a Northern Ireland: sin `data/raw/` ni literatura; se añaden la estructura de la web, cómo verla en local (`python3 -m http.server 8000`) y una lista de revisiones típicas para agentes frescos (HTML, enlaces, imágenes/descargas, contenido, móvil).
- Estado del repo al empezar: `main` limpio, 3 commits (27-oct, 28-oct, 3-nov), remoto `origin` = SaraynesGS/POL-AXES_web.
- Revisión de los tres archivos con un agente fresco. No falta ninguna regla y los hechos sobre el repo son correctos. Se aplican sus correcciones:
  - el enlace al codebook está roto;
  - las fechas no coinciden;
  - el CSV no se enlaza;
  - se precisa qué archivos de `css/` y `js/` son de terceros;
  - Claude no ve el navegador.
- Incidencias detectadas (anotadas en Próximos pasos de `resumen.md`):
  - El README cita un `.gitignore` que no existe.
  - **Codebook roto (404):** `index.html:1066` apunta a `downloads/POL-AXES_codebook.pdf`, pero el archivo es `POL-AXES_codebook .pdf`, con un espacio.
  - **Fechas del proyecto:** el README dice que termina el 22-12-2026 y `index.html` (#projects) el 9-03-2027.
  - `downloads/POL-AXES_Data.csv` no se enlaza desde la web (los datos están en Figshare).
- Sara quita el espacio del nombre del codebook (`downloads/POL-AXES_codebook.pdf`): el enlace de `index.html` ya funciona.
- Decisión (Sara): `POL-AXES_Data.csv` se queda en `downloads/` aunque la web enlace a Figshare.
- Fechas: Sara está comprobando cuál es la buena. Texto relevante:
  - README.md:7: "23 December 2024 to 22 December 2026".
  - `index.html` 1037–1042: "Prismas y Problemas 2023" y "23 December 2024 – 9 March 2027".
  - En #events hay un evento "Upcoming · January 27–29, 2027".
- Sara revisa las fechas y **se queda con las de la web: 23-12-2024 → 9-03-2027**. README actualizado (además: "inquiries", "acknowledgment", "program"). CLAUDE.md y resumen.md actualizados.
- Sara borra del árbol del README la línea `.gitignore`. Se decide no crear `.gitignore` por ahora (sale de Próximos pasos).
- Sara añade en #events (tarjeta "Topological Data Analysis Conference", 27–29 ene 2027) el enlace https://www.cunef.edu/jornadas-de-topologia-de-datos-2027/.
- Problemas vistos en los cambios (pendientes de la revisión con agente fresco):
  - en `index.html` falta el `</p>` de cierre tras el enlace nuevo;
  - el README aún cita `.gitignore` en la nota de la línea 50;
  - aparecen `.DS_Store` y `.Rhistory` sin seguir, que no deben subirse.
- Revisión con un agente fresco: la URL de las jornadas responde 200 y corresponde al congreso (27–29 ene 2027, CUNEF); no quedan otras fechas contradictorias. Correcciones aplicadas:
  - `</p>` de cierre en la tarjeta TDA (`index.html`);
  - quitada la frase sobre `.gitignore` de la nota del README;
  - README: "9 March" sin cero y "programme" → "program" (ortografía americana, como la web).
- Pendiente de decidir: `.DS_Store` y `.Rhistory` no se suben; ¿crear `.gitignore` mínimo? ¿CLAUDE.md, diario.md y resumen.md en el repo, si la web se sirve con GitHub Pages?
- Sara decide crear `.gitignore` mínimo (`.DS_Store`, `.Rhistory`) y volver a listarlo en el árbol del README. El `</p>` de la tarjeta TDA ya estaba añadido (comprobado).
- Commit `6619db7` ("Set up Claude workflow files and fix website details") y push a `origin/main`.

## 2026-11-25
### Sara
- Manuel avisó (vía su Claude) de que `index.html` cargaba `polaxes_style_blue_red.css`, que no está en el repo. Diagnóstico: el archivo no ha existido nunca (ni en git ni en el equipo de Sara); el `<link>` venía del commit inicial y solo daba un 404. Los estilos propios (azul `--pol-navy #192e53` / rojo `--pol-red #a73b45`) están en los bloques `<style>` de `index.html` (líneas ~26–331), que cubren todas las clases propias salvo `vertical-menu`. `style.css` es la hoja de la plantilla Julie (TemplatesJungle), no se carga y solo coincide con 7/86 clases → no conviene cargarla.
- Eliminado el `<link>` huérfano de `index.html`. Actualizados `CLAUDE.md`, `resumen.md` y `README.md`: los estilos van en `index.html`; `style.css` no se carga.
- Pendiente de decidir: borrar o no `style.css`. Observado también que `js/script.js`, `plugins.js` y jQuery no se cargan en `index.html` (solo Bootstrap + `<script>` inline).
- Comprobada la web en local (escritorio y móvil): se ve bien. Commit y push.
- Limpieza de archivos no usados (`git rm`): `style.css`, `js/` entera (`script.js`, `plugins.js`, `jquery-1.11.0.min.js`), `css/ajax-loader.gif`, `images/Fundacion-BBVA_Secundario.png`. Ninguno se referenciaba desde `index.html` ni `vendor.css`. Borrado también `.Rhistory` local (vacío, ignorado). Se mantienen `css/vendor.css` (sí se carga: estilo base de contenedores, títulos, botones) y `downloads/POL-AXES_Data.csv` (decisión de Sara).
- Estructura final: `index.html` (estilos y JS inline + Bootstrap CDN), `css/vendor.css`, `images/` (3), `downloads/` (2), docs. Actualizados CLAUDE.md, README.md y resumen.md.
- Comprobada en local (escritorio y móvil): se ve igual. Commit y push.

## 2026-12-15
### Sara
- Cambios pedidos por Fernando Galaz-García (correo de feedback sobre la web):
  - Enlace de Fernando: `terminalfour.net/...geometry-and-topology/` → `https://www.durham.ac.uk/staff/fernando-galaz-garcia/`.
  - Myriam Noir: su web personal (`myriamnoir.com/home`) ya no existe → quitado el enlace "Website" (se mantiene el email).
  - Artículo publicado de la encuesta (Scientific Data, `https://www.nature.com/articles/s41597-026-08839-z`): enlace "Read the article" en la publicación (estado cambiado de "Survey research · Manuscript" a "Data descriptor · Scientific Data · 2026") y botón nuevo en el apartado "POL-AXES Survey".
- Pendiente: enviar a Fernando el enlace actualizado cuando esté publicado.
