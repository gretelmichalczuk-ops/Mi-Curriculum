# Mi-Curriculum

este repositorio contiene una página web donde muestro mis antecedentes, experiencias laborales, etc

## Convención de registro

A pedido del usuario, todo el trabajo se documenta en dos lugares:

- **`C:\IAGenerativa\HISTORIAL.md`** (y el `HISTORIAL.md` de cada carpeta de trabajo): memoria detallada con los apartados *Especificaciones*, *Tareas*, *Trabajos realizados* y *Temas pendientes a resolver*.
- **Este README**: registro cronológico y resumido de las actividades del repositorio. Cada nueva tarea se agrega como una fila al final de la tabla.

## Registro de actividades

| Fecha | Actividad | Detalle |
| --- | --- | --- |
| 2026-11-30 | Instalación de Git | No había Git en la PC. Se instaló `Git.Git 2.56.1` con winget; ejecutable en `C:\Program Files\Git\cmd\git.exe` y disponible como `git` en terminales nuevas. |
| 2026-11-30 | Clonación del repositorio | Se clonó `https://github.com/gretelmichalczuk-ops/Mi-Curriculum.git` en `C:\IAGenerativa\Mi-Curriculum`. Rama `main`, remote `origin` configurado, carpeta abierta en el Explorador. |
| 2026-11-30 | Registro de actividades | Se agregó esta sección al README y se actualizó el `HISTORIAL.md` de la carpeta de trabajo, según la nueva convención. |
| 2026-11-30 | Configuración de Git | Se configuró la identidad global: `user.name = Gretel` y `user.email = gretelmichalczuk@gmail.com`, guardada en `C:\Users\GRETEL\.gitconfig`. |
| 2026-11-30 | Primer commit | Se confirmó este `README.md` en la rama `main` con el mensaje `Documentar instalacion de Git, clonacion y convencion de registro`. |
| 2026-11-30 | Datos del currículum | Se incorporó `MI CURRICULUM.txt` con los datos personales de Gretel Michalczuk. |
| 2026-11-30 | Subida a GitHub | Se subieron todos los datos y commits a `origin/main` (`gretelmichalczuk-ops/Mi-Curriculum`). |
| 2026-11-30 | Verificación de sincronización | Ante un nuevo pedido de subida se revisó el repo: no había cambios pendientes ni commits por enviar; `git push origin main` respondió `Everything up-to-date`. |
| 2026-12-01 | Creación del curso 7 | Se creó `C:\IAGenerativa\CLASE 7 IA` con la clase vacía `CLASE 7.31` y su `HISTORIAL.md`; se actualizaron `AGENTS.md` y el `HISTORIAL.md` de la raíz. |
| 2026-12-01 | Clonación de `mi-primera-web` | Se clonó `https://github.com/gretelmichalczuk-ops/mi-primera-web.git` en `C:\IAGenerativa\mi-primera-web`. Rama `main` sincronizada con `origin/main`, commit `cb8a723` ("Initial commit"), solo `README.md`. |
| 2026-12-01 | Sitio de productos regionales | Se creó `index.html`, `css/estilos.css` y `js/app.js` en `mi-primera-web`: catálogo de 12 productos con filtros, buscador, ficha modal y formulario validado. |
| 2026-12-01 | Subida del sitio a GitHub | Commit `e48c8f9` («Agregar sitio de productos regionales») subido a `origin/main` del repositorio `mi-primera-web`; la rama remota quedó sincronizada. |
| 2026-12-03 | README actualizado | Se incorporaron al registro las actividades del 01/12/2026 (curso 7, clonación de `mi-primera-web`, sitio de productos regionales y su subida) y se ajustó el estado actual del repositorio. |
| 2026-12-03 | Sitio TODO PARA LA CASA | Se creó `todo-para-la-casa` con servicios de herrería, pintura, albañilería, cerámicos, plomería y arreglos generales; contacto por WhatsApp y presupuesto rápido. |
| 2026-12-03 | Repositorio y publicación del sitio | Se creó el repositorio público `todo-para-la-casa` en GitHub y se publicó con Vercel en https://todo-para-la-casa.vercel.app. |
| 2026-12-03 | Diseño responsive del sitio | Se adaptó TODO PARA LA CASA a celular y tablet: grillas de una columna, menú móvil, áreas táctiles de 44 px, anclas debajo de la cabecera y pie sin superposición del botón flotante. Probado con Playwright en 280, 320, 360, 390, 430, 768, 1024 y 681–820 px, sin desbordes y con 0 errores de consola (commit `af44cda`). |
| 2026-12-03 | Catálogo de muebles | Se creó `catalogo-muebles` a partir del flyer de Industrias Ariova: cuatro ambientes, selector de colores, medidas y precios, y consulta por WhatsApp. Probado con Playwright de 280 a 1920 px sin desbordes, con menú móvil y áreas táctiles de 44 px o más. Precios, medidas y WhatsApp quedan como datos de ejemplo; todavía no está publicado. |
| 2026-12-03 | Ampliación del catálogo de muebles | Se agregó cabecera fija con sombra al hacer scroll, portada grande con un botón principal, catálogo en tarjetas de a tres y preguntas frecuentes en acordeón. Probado con Playwright de 280 a 1920 px, con teclado y sin errores de consola. |
| 2026-12-03 | Rediseño formal del catálogo de muebles | Se rehízo el estilo de `catalogo-muebles`: marfil, carbón y bronce, tipografía serif, barra superior, portada editorial y tarjetas de bordes finos. Probado con Playwright en 18 anchos, sin desbordes ni errores de consola. |
| 2026-12-03 | Cambio de marca del catálogo de muebles | El sitio `catalogo-muebles` pasó de «Industrias Ariova» a «LABRANZAS CATAMARCA de Gretel Michalczuk»: título, descripción, cabecera, pie, copyright, monograma y favicon (A → L), `NEGOCIO.marca`, README e HISTORIAL. Probado con Playwright de 280 a 1200 px, sin desbordes ni errores de consola. |
| 2026-12-03 | Creación del curso 8 | Se creó `C:\IAGenerativa\CLASE 8 IA` con la clase vacía `CLASE 8.36` y su `HISTORIAL.md`; se actualizaron `AGENTS.md` y el `HISTORIAL.md` de la raíz. |
| 2026-12-03 | Repositorios movidos a `CLASE 7 IA` | Las carpetas `Mi-Curriculum`, `mi-primera-web` y `todo-para-la-casa` se movieron desde la raíz de `C:\IAGenerativa` a `C:\IAGenerativa\CLASE 7 IA`; los repositorios Git siguen sincronizados con `origin/main`. |
| 2026-12-06 | Repositorio ANALISISCENSO | Se creó el repositorio público `ANALISISCENSO` en GitHub (`gretelmichalczuk-ops/ANALISISCENSO`) y se subió el tablero del Censo 2022 de `TP2 IA` (`index.html`, `datos_censo_2022.xlsx`, `README.md`, `HISTORIAL.md`). |
| 2026-12-06 | Publicación con GitHub Pages | Se activó GitHub Pages sobre la rama `main` del repositorio `ANALISISCENSO`; el tablero quedó en línea en https://gretelmichalczuk-ops.github.io/ANALISISCENSO/ (verificado con HTTP 200). |
| 2026-12-14 | Publicación del tablero en Vercel | Se verificó que el proyecto `analisiscenso` (importado desde `gretelmichalczuk-ops/ANALISISCENSO`) tiene un despliegue de producción listo en https://analisiscenso-psi.vercel.app: responde HTTP 200 sin pedir login y renderiza las 11 secciones y los 19 gráficos. Se documentó el enlace en el `README.md` del repositorio. |

## Estado actual

- Repositorio local clonado, en la rama `main` y sincronizado con `origin/main`.
- Contenido: este `README.md` (con el registro cronológico de actividades) y `MI CURRICULUM.txt`.
- Identidad de Git configurada (Gretel / gretelmichalczuk@gmail.com).
- Commits locales subidos a GitHub en la rama `main` (`origin/main`).
