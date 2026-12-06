# Tareas del equipo

Somos 5. Cada colaborador tiene un **frente de trabajo** con tareas de la página pública y del estudio (panel). Escribe tu nombre junto a tu frente y marca las casillas `[x]` cuando termines.

Las tareas están ordenadas de más fácil (⭐) a más difícil (⭐⭐⭐). Empieza por la primera de tu lista.

| Frente | Responsable | Tema |
|---|---|---|
| A | _(nombre)_ | Contenido institucional y página Nosotros |
| B | _(nombre)_ | Página pública: inicio, eventos y accesibilidad |
| C | _(nombre)_ | Estudio: flujo editorial y revisión |
| D | _(nombre)_ | Estudio: usabilidad, mensajes y pruebas |
| — | Luis | Coordinación, revisión de Pull Requests y publicación final |

---

## Cómo trabajar (léelo antes de empezar)

1. Actualiza tu copia: `git pull origin main` (o `Luis` mientras no se fusione).
2. Crea tu rama: `git checkout -b tarea-a1-correo` (frente + número + tema corto).
3. Enciende el sitio con `npm.cmd run sitio` y entra al estudio con tu cuenta en http://localhost:5500/admin/.
4. Antes de subir, ejecuta `npm.cmd install` (solo la primera vez) y `npm.cmd run comprobar`. Debe terminar sin errores.
5. Si cambiaste cuentas o borradores, incluye `datos-equipo/` en el commit.
6. Abre un **Pull Request** hacia `main` y pide revisión a Luis. No subas directo a `main`.
7. Una tarea por Pull Request. Si una tarea es grande, divídela.

Reglas del proyecto: HTML, CSS y JS sin frameworks; textos en español claro; cada imagen con descripción (`alt`); nada de contraseñas ni la carpeta `.ceri/` en Git. Los permisos se definen en `admin/permisos.js` y **siempre** se comprueban también en el servidor.

---

## Frente A · Contenido institucional y página Nosotros

Ideal para empezar: casi todo se hace desde el estudio, sin programar.

- [ ] **A1 ⭐ Completar los datos que faltan.** En el estudio, en **Contenido del sitio**, carga el correo institucional real, Instagram y Facebook, y en **Equipo** a la directiva con nombre, cargo, carrera y foto. Sube las fotos en **Imágenes**.
  *Listo cuando:* el panel **Pendientes** ya no muestra esos avisos y la página Nosotros muestra al equipo.
- [ ] **A2 ⭐ Revisión del informe de Brasil.** Confirmar con el equipo quién lo revisó y firmarlo desde el estudio (rol revisor o superior).
  *Listo cuando:* `npm run validar` ya no muestra el aviso «publicado sin indicar quién lo revisó».
- [ ] **A3 ⭐ Logo del CERI.** Subir el logo oficial (SVG o PNG con fondo transparente) y elegirlo en **Datos institucionales → Logo**. Comprobar que se vea bien en el encabezado en computadora y celular.
- [ ] **A4 ⭐⭐ Mejorar la página Nosotros** (`nosotros.html`, `js/main.js` → `paginaNosotros`). Agregar una línea de tiempo con los hitos del CERI (fundación, reconocimiento, primeros eventos) y un bloque de «Cómo trabajamos» que enlace a los principios editoriales (`#principios`).
- [ ] **A5 ⭐⭐ Página de principios editoriales propia** (`principios.html`). Explicar independencia, imparcialidad, fuentes y correcciones. Enlazarla desde el pie de página (`js/layout.js`) y agregarla a `PAGINAS_SITEMAP` en `herramientas/servidor.js`.
- [ ] **A6 ⭐⭐ Alianzas con logo.** Conseguir los logos de las organizaciones aliadas y cargarlos desde **Contenido del sitio → Alianzas**. Mostrar «Alianza confirmada» en la tarjeta cuando corresponda (`paginaAlianzas` en `js/main.js`).

## Frente B · Página pública: inicio, eventos y accesibilidad

- [ ] **B1 ⭐ Revisión en celular.** Recorrer todas las páginas en un celular real y anotar problemas (textos cortados, botones pequeños, imágenes deformadas). Corregir lo que esté en `css/styles.css` y `css/periodico.css`.
- [ ] **B2 ⭐⭐ Eventos más útiles** (`eventos.html`, `tarjetaEvento` en `js/main.js`). Mostrar el afiche del evento más grande, un botón **«Añadir a mi calendario»** que descargue un archivo `.ics` generado en el navegador, y la cuenta regresiva para el próximo evento.
- [ ] **B3 ⭐⭐ Accesibilidad.** Navegar todo el sitio solo con el teclado (Tab, Enter, Escape) y con un lector de pantalla (NVDA en Windows). Revisar el contraste de los textos grises con una herramienta como WebAIM Contrast Checker y corregir lo que no cumpla.
  *Listo cuando:* se puede usar el menú, los filtros de la biblioteca y el lector de informes sin ratón.
- [ ] **B4 ⭐⭐ Filtros que se recuerdan en la biblioteca** (`paginaAnalisis` en `js/main.js`). Al cambiar tipo, ámbito, tema o búsqueda, actualizar la dirección (`?tema=…`) para poder compartir una búsqueda y volver a ella.
- [ ] **B5 ⭐⭐ Página de autores.** En `articulo.html`, que el nombre del autor sea un enlace a la biblioteca filtrada por ese autor, y en la biblioteca agregar el filtro **Autor**.
- [ ] **B6 ⭐⭐⭐ Modo oscuro opcional.** Respetar la preferencia del sistema (`prefers-color-scheme`) y añadir un botón en el encabezado. Usar variables CSS y mantener la paleta institucional.

## Frente C · Estudio: flujo editorial y revisión

Requiere conocer `admin/studio.js`, `admin/model.js` y `herramientas/admin-api.js`.

- [ ] **C1 ⭐⭐ Comentarios de revisión.** Que el revisor pueda dejar observaciones en un informe (campo `observaciones`: lista de `{autor, fecha, texto, resuelta}`) y que la autora las vea al abrirlo y las marque como resueltas. Las observaciones no deben salir en la web: quitarlas en `soloPublicadas` (`herramientas/almacen.js`).
- [ ] **C2 ⭐⭐ Avisos dentro del estudio.** En **Pendientes**, mostrar a cada autor sus informes devueltos con observaciones, y al revisor los que esperan revisión con el nombre de quien los envió.
- [ ] **C3 ⭐⭐ Devolver a borrador con motivo.** Botón para que revisión o edición devuelva un informe en revisión a borrador, escribiendo el motivo (se guarda como observación y queda en el registro de actividad).
- [ ] **C4 ⭐⭐⭐ Historial de versiones por informe.** Mostrar en el editor las versiones anteriores de un informe (a partir de los respaldos de `.ceri/backups/`), con fecha y quién guardó, y permitir recuperar una.
- [ ] **C5 ⭐⭐⭐ Programar una publicación.** Opción «Publicar el día…»: el informe queda en estado `programado` y el servidor lo publica solo al llegar la fecha. Debe respetar los permisos (solo edición o administración).

Para C1, C3 y C5, agrega pruebas en `herramientas/admin.test.js` que comprueben los permisos de cada rol.

## Frente D · Estudio: usabilidad, mensajes y pruebas

- [ ] **D1 ⭐ Letra más legible en el panel.** Varias etiquetas del estudio miden 8–9 px (`admin/studio.css`). Llevar el mínimo a 11 px sin romper el diseño en computadora ni en celular.
- [ ] **D2 ⭐⭐ Biblioteca del estudio: filtros y orden.** Agregar filtros por autor y por tipo (edición o nota), un filtro «Mis publicaciones» y ordenar por fecha, título o estado (`renderLibrary` en `admin/studio.js`).
- [ ] **D3 ⭐⭐ Mensajes: filtros y exportación** (`admin/secciones.js`). Pestañas «No leídos / Todos», búsqueda por nombre o motivo, y un botón para descargar los mensajes en CSV.
- [ ] **D4 ⭐⭐ Aviso de cambios sin guardar en todas las secciones.** Hoy solo el editor de informes avisa al cambiar de sección. Hacer que **Contenido del sitio** también pregunte antes de salir (`showView` en `admin/studio.js` y `salirDeColeccion` en `admin/secciones.js`).
- [ ] **D5 ⭐⭐ Recorte de imágenes al subir.** Al elegir la foto de portada, permitir elegir el encuadre (punto de foco) para que no se corten las caras. Guardar el foco con la imagen y aplicarlo con `object-position`.
- [ ] **D6 ⭐⭐⭐ Pruebas del navegador.** Agregar una prueba con Playwright que recorra el flujo completo: autora crea una nota → envía a revisión → editor la publica → aparece en la web. Ejecutarla con un nuevo script `npm run test:navegador`.

---

## Ideas para después (sin asignar)

- Avisos por correo cuando llega un mensaje o un informe pasa a revisión.
- Verificación en dos pasos para las cuentas de administración.
- Postulaciones a la convocatoria dentro del sitio (definir antes quién ve los datos personales y por cuánto tiempo).
- Versión en inglés de las páginas principales.
- Publicar el sitio en internet siguiendo `DESPLIEGUE.md` cuando el equipo lo apruebe.
