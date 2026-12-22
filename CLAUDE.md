# Reporte de Indicadores — Insumos

App web interna de FECOVITA para seguimiento de abastecimiento de insumos.
Node + Express sirviendo un frontend de una sola página, con **PostgreSQL en
Railway** como única fuente de datos.

## Arquitectura

Tres archivos hacen toda la app:

| Archivo | Qué es |
|---|---|
| `server.js` (~500 líneas) | Express: sesión/login, ABM de usuarios y endpoints `/api/pg/*`. **Todo el SQL vive acá**, embebido como strings. |
| `public/index.html` (~4.000 líneas) | La app entera: HTML, CSS y JS **inline** en un solo archivo. Sin build, sin framework, sin módulos. |
| `public/login.html` | Pantalla de login, standalone. |

Librerías del frontend por CDN (Chart.js + datalabels, jsPDF + autotable, xlsx).
No hay bundler ni `npm run build`: se edita el HTML y listo.

### El punto clave del frontend

`public/index.html` es un archivo enorme con 8 pestañas conviviendo. Lo que hace
que eso sea manejable es una convención estricta: **cada pestaña prefija todos
sus identificadores** (ids de HTML, funciones y variables de JS).

| Pestaña | Prefijo | Init |
|---|---|---|
| Avance | `av*` | `initAvance()` |
| Rotación | `rot*` | `initRotacion()` |
| Cobertura y faltantes | `cob*` | `initCobertura()` |
| Inmovilizados | `inm*` | `initInmovilizados()` |
| Recepciones | `rec*` | `initRecepciones()` |
| Nivel de servicio | `ns*` | `initNivelServicio()` |
| Necesidad Final | `nf*` | `initNecesidadFinal()` |
| Consumo Histórico | `ch*` | `initConsumoHistorico()` |
| BOM | `bom*` | `initBom()` |
| Catálogo | `cat*` | `initCatalogo()` |
| Cambios de programa (clave `reportes`) | `rp*` | `initReportes()` |

**Respetar el prefijo al agregar código.** Es lo único que evita colisiones de
nombres en un archivo de este tamaño. El router de pestañas está en el listener
de `.tab` y llama al `init` correspondiente.

Helpers compartidos (reutilizarlos, no duplicarlos): `fmtNum`, `renderPagination`,
`toast`, `nsEsc`, `recNormRubro`.

## Base de datos

Todo sale de funciones y vistas de PostgreSQL; la app **no calcula lógica de
negocio**, solo la consulta y la presenta.

- **Funciones**: `avance_x_rubro`, `avance_x_articulo`, `cobertura_semanal`,
  `indicador_cobertura`, `necesidad_final`
- **Vistas**: `view_recepciones_2026`, `view_avance_inmovilizados`, `rotacion_2026`,
  `view_stock_x_rubro`
- **Tablas de datos**: `consumos_im_if_consolidado` (consumos históricos, base de
  Consumo Histórico), `bd_productos` (familia y mercado por `cod_corto` del
  producto = `cod_corto_ppal` de los consumos),
  `bd_articulos_x_rubro` (descripción y rubro por `cod_corto`),
  `bd_maestro_insumos` (subrubro y maestro de insumos por `cod_corto`),
  `bd_bom_m_multiplanta` (lista de piezas; una fila por planta + producto +
  componente, con sufijo `_ppal` para el padre y `_comp` para el componente),
  `bd_stock_x_sucursales` (existencias por sucursal; se agrega por `cod_corto`
  **antes** de unir al maestro, si no multiplica las filas)
- **Tablas propias de la app**: `app_users` (login; se crea sola al arrancar),
  `registro_nivel_servicio` (histórico que se inserta al generar el PDF),
  `rec_grupos_rubro` y `rec_grupos_articulo` (grupo de cada rubro y de
  artículos puntuales para "Costo de recepciones"; la de artículo tiene
  prioridad. Las edita el usuario desde la pestaña, se crean solas al arrancar
  y son compartidas por todos los usuarios), `app_reportes` (HTML
  autocontenidos de "Cambios de programa": uno por nombre, los sube un admin)

**Cambios de programa** (clave de pestaña `reportes`, rutas `/api/reportes`): el HTML lo sube un usuario y trae sus propios scripts,
así que se sirve **aislado** (`iframe sandbox` sin `allow-same-origin` y cabecera
`Content-Security-Policy: sandbox` en `/api/reportes/:id/html`). No agregarle
`allow-same-origin`: le daría acceso a la sesión y a la API con los permisos de
quien lo mira.

Las dos tablas de referencia pueden traer más de una fila por `cod_corto`. Al
unirlas hay que deduplicarlas antes (`DISTINCT ON`): un `LEFT JOIN` directo
multiplica las filas de consumo e infla todos los totales sin avisar.

## Permisos por pestaña

`app_users.pestanas` es un `TEXT[]` con las claves de `data-tab` que el usuario
puede ver. **`NULL` significa todas** — es lo que tienen los usuarios que ya
existían y los que se crean sin elegir nada. Los administradores ven todo
siempre; **Dashboard es exclusivo de ellos** y por eso no está en `PESTANAS`.
Un usuario sin ninguna pestaña habilitada ve un cartel explicándolo, no una
pantalla en blanco.

El permiso vive en dos lugares y los dos hacen falta:

- **Frontend**: `aplicarPermisos()` saca del DOM la solapa y el panel de cada
  pestaña restringida, después de que `/api/me` responde. Como corre después
  del script principal, los escuchas ya quedaron enganchados. **Ojo con los
  escuchas globales** (`document`/`window`): esos sí se ejecutan aunque el panel
  no exista, así que tienen que chequear el elemento antes de usarlo.
- **Servidor**: el middleware que mapea `RUTA_PESTANA` responde 403 a los datos
  de una pestaña restringida. Esconder la solapa es cosmético; esto es el
  permiso real. **Al agregar una pestaña con endpoints propios, sumarla a
  `PESTANAS` y a `RUTA_PESTANA`.** Una ruta puede servir a varias pestañas
  (array): alcanza con poder ver una. Gana la primera regla que coincide por
  prefijo, así que las específicas van antes que las generales — por ejemplo
  `/api/r2/imagen-codigo` (Catálogo e Inmovilizados) antes que `/api/r2`.

`/api/me` relee los permisos de la base en cada carga, así un cambio del admin
se aplica cuando el usuario refresca, sin necesidad de volver a entrar.

Variables de entorno: `DATABASE_URL`, `SESSION_SECRET`, `ADMIN_USER`, `ADMIN_PASS`, `PORT`,
`DB_SSL` (`false` solo para un PostgreSQL local sin SSL; por defecto SSL activado).
`ADMIN_USER`/`ADMIN_PASS` solo se usan la primera vez, cuando `app_users` está vacía.

## Dos accesos: Railway y local

La app corre en Railway y también en una PC con `iniciar-local.bat`, a la vez y
contra la misma base. En local la configuración sale de un `.env` (plantilla:
`.env.example`), que `server.js` lee al arrancar con `cargarEnv()` **sin pisar**
variables ya definidas: por eso en Railway, donde no hay `.env`, no cambia nada.
**El `.env` nunca se commitea** (tiene contraseñas; está en `.gitignore`).
Cualquier cambio de configuración tiene que seguir funcionando en los dos lados:
nada de rutas absolutas ni supuestos de HTTPS (la cookie usa `secure: "auto"`).

## Consumo Histórico local (`consumo-local/`)

Versión aparte con **solo** la pestaña Consumo Histórico, conectada a un
PostgreSQL local (`consumo-local/.env`, plantilla `.env.example`; arranca con
`consumo-local/iniciar.bat` en `http://localhost:3001`, sin login y escuchando
solo en 127.0.0.1). No duplica código:

- El SQL y las rutas viven en **`consumo-historico.js`**, módulo que registran
  tanto `server.js` como `consumo-local/servidor.js`. Los cambios de consultas
  de esta pestaña van ahí, no en `server.js`.
- La página se arma en cada pedido leyendo `public/index.html` y cortando por
  **marcadores**: el comentario CSS `/* ── Consumo Histórico: tema claro`, el
  `<div class="pane" id="tab-consumo-historico">` hasta `<!-- ═══ BOM ═══ -->`,
  y el JS desde `// ── Consumo histórico ──` hasta `// ── BOM (lista de piezas
  multiplanta) ──`. Además copia los ayudantes `MES_NOMBRES`, `fmtNum`,
  `nsEsc`, `recNormRubro` y `renderPagination`. **No renombrar esos marcadores
  ni esos ayudantes**, y si la pestaña empieza a usar otro ayudante compartido,
  sumarlo a la lista de `armarPagina()`. Probarlo con `node consumo-local/servidor.js`
  (sin base responde 503, pero la página tiene que cargar sin errores).

## "GENERAR HTML" (foto de una pestaña): Inmovilizados y Recepciones

El botón descarga un HTML autocontenido que **vuelve a dibujar la pestaña con
su propio código**. Lo común vive en el bloque "Foto HTML de una pestaña"
(`fotoCodigo`, `fotoArmar`, `fotoDescargar`): corta de la página el bloque de
JS de la pestaña entre su marcador y el de la siguiente (`// ── Inmovilizados ──`
→ `// ── Recepciones ──` → `// ── Nivel de servicio ──`), toma el panel tal como
vino en el HTML (`inmPanelOriginal` / `recPanelOriginal`), las últimas
respuestas guardadas por `inmPedir` / `recPedir` y Chart.js embebido. Dentro de
la foto un `fetch` falso responde con esos datos y rechaza todo lo que no sea
GET. Cada pestaña agrega lo suyo en `inmGenerarHtml` / `recGenerarHtml`: el
estado de la pantalla y un `arranque` que la deja igual (Inmovilizados suma las
miniaturas de R2 en base64, vía `inmImgUrl`; Recepciones, el orden exacto de
las filas y la clasificación guardada).

Por eso: **no renombrar esos marcadores**; las consultas nuevas de esas
pestañas van con `inmPedir` / `recPedir` (no con `fetch`), las imágenes de
Inmovilizados con `inmImgUrl`; si el bloque empieza a usar un ayudante de
afuera, sumarlo a `ayudantes` / `constantes` en su `GenerarHtml`; y un estado
nuevo de la pantalla (filtro, orden, plegable) hay que guardarlo y restaurarlo
ahí o la foto no saldrá igual. Un elemento que el código toca al arrancar no se
puede quitar del panel: se esconde con `ocultar`.
En `index.html` nunca escribir el cierre de etiqueta script literal, ni en un
comentario: corta el script principal (va como `<\/script>`).

## Mapeo y Dependencias — mantenerlo SIEMPRE al día

El botón ⓘ junto a "Cerrar sesión" abre un panel que muestra, para la pestaña
activa, de qué tablas, vistas y funciones sale y qué columna alimenta cada
campo. Los datos viven en el objeto **`MAPEO`** de `public/index.html` (una
entrada por `data-tab`).

**Regla fija pedida por el usuario: cada cambio en una pestaña actualiza su
entrada en `MAPEO` en el mismo commit.** Columna nueva, columna quitada, otra
tabla, otro filtro, otro parámetro: si cambia lo que la pestaña lee de la
base, cambia el mapeo. Una pestaña nueva lleva su entrada desde el primer
commit. Si no se hace, el panel empieza a mentir y es peor que no tenerlo.

El mapeo se escribe **leyendo el código**, no de memoria: el SQL de
`server.js` y el render de la pestaña. Ojo con las consultas `SELECT *`
(Avance, Cobertura): ahí las columnas reales son las que usa el render.

Para verificarlo, contrastar cada identificador del `MAPEO` contra el código
**excluyendo el propio bloque del mapeo** (si no, se encuentra a sí mismo y la
prueba no prueba nada).

## Catálogo de imágenes (Cloudflare R2)

La pestaña Catálogo no usa PostgreSQL: lee un bucket de **Cloudflare R2**, que
habla el protocolo S3. Variables: `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`,
`R2_SECRET_ACCESS_KEY` y `R2_BUCKET` (por defecto `imagenes-insumos`). Sin
ellas la pestaña explica qué falta en vez de romperse.

Las imágenes **no se exponen con URL pública**: las proxea `/api/r2/imagen`,
así quedan detrás del login como el resto de la app. El listado se cachea en
memoria 10 minutos; el botón Actualizar lo fuerza con `?refresh=1`.

El panel de archivos sale de `bd_maestro_insumos` (vía `/api/pg/maestro-insumos`)
y cada fila se vincula con su imagen por **nombre de archivo sin extensión =
`cod_corto`**, comparado sin espacios ni mayúsculas. Las dos fuentes se piden
con `Promise.allSettled`: si R2 falla, el maestro igual se muestra sin
miniaturas, y al revés el aviso explica qué falta.

## Cómo verificar cambios (importante)

Node ya está instalado en esta PC: `node --check archivo.js` valida la sintaxis
del servidor, y la app puede arrancar sin base (`DATABASE_URL=` vacía) para
comprobar que levanta. Para probar el frontend con datos, sigue sirviendo el
método con Python y respuestas simuladas:

1. Copiar `public/index.html` a un archivo temporal en la raíz del proyecto,
   inyectando un `<script>` que pise `window.fetch` para simular las respuestas
   del backend (hay que mockear al menos `/api/me`, si no la página redirige al login).
   El marcador para insertarlo es la línea `<script>\n  const API = "";`.
2. `python -m http.server 8765 --bind 127.0.0.1`
3. Abrir con `preview_start` y verificar con `javascript_tool` **midiendo**
   (posiciones, estilos computados, cantidad de filas), que es más confiable que
   mirar capturas.
4. **Borrar el archivo temporal y matar el servidor** antes de commitear.

El panel del navegador solo renderiza en vivo desde dentro del proyecto o URLs de
localhost ya aprobadas; los `file://` de fuera del proyecto quedan como snapshot
estático y no sirven para probar.

## Convenciones y trampas conocidas

- **Rubros**: los listados están hardcodeados en varios lugares y siempre **sin
  tilde** (`ETIQUETA Rotulo`, `FILM Termocontraible`). Al comparar rubros contra
  datos de la base, usar `recNormRubro` (normaliza tildes y mayúsculas): si la
  base los tuviera con tilde, una comparación exacta haría desaparecer filas en
  silencio.
- **Filtros del lado del cliente**: el patrón general es traer los datos una vez
  y filtrar/ordenar/paginar en el navegador, para que los filtros respondan al
  instante. Los parámetros de las funciones SQL sí van al servidor.
- **Parámetros por pestaña**: se guardan en `localStorage` con una clave propia
  (`cobertura-params`, `nivel-servicio-params`, `necesidad-final-params`,
  `consumo-historico-params`) y se
  restauran al entrar.
- **`position: sticky` en tablas**: se ancla al ancestro scrolleable más cercano.
  Como `.table-wrap` tiene `overflow-x: auto` (y por spec eso hace que el eje Y
  también sea `auto`), el contenedor necesita `max-height` propio o el encabezado
  no se fija a nada. Además hay que usar `border-collapse: separate`, porque con
  `collapse` los bordes no acompañan a las celdas fijas.
- **Atributo `hidden` + `display` en CSS**: `hidden` es solo un `display:none`
  de baja prioridad del navegador. Si la clase del elemento fija `display`
  (flex, grid, block), le gana y el elemento queda **siempre visible**, y
  `el.hidden = true` no lo oculta. Agregar `.clase[hidden] { display: none; }`.
  Al probar, medir `getComputedStyle(el).display`, no `el.hidden`: el atributo
  cambia aunque el elemento siga en pantalla.
- **Commits desde PowerShell**: los mensajes con `:` rompen los here-strings.
  Usar `git commit -F archivo`.

## Flujo de trabajo

El usuario espera **commit y push a `main` después de cada tarea terminada**.
Mensajes de commit en inglés; la UI, los comentarios del código y la conversación,
en español (rioplatense).
