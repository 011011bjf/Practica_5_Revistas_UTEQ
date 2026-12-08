# Revistas Científicas UTEQ

Aplicación Android nativa en Kotlin que consume el servicio web de **revistas científicas de la Universidad Técnica Estatal de Quevedo (UTEQ)**. Muestra en tres pantallas encadenadas las revistas, sus ediciones y los artículos de cada edición. Cada artículo se puede descargar en **PDF** o leer en **HTML** dentro de la app.

Las listas usan `RecyclerView` con **adaptadores personalizados**, los datos se piden con **Volley** y las portadas se cargan con **Glide**. El diseño sigue la identidad visual de la UTEQ (verde y dorado).

## Capturas

<table>
  <tr>
    <th>Revistas</th>
    <th>Ediciones</th>
    <th>Artículos</th>
  </tr>
  <tr>
    <td><img src="docs/revistas.png" alt="Pantalla de revistas científicas" width="260"></td>
    <td><img src="docs/ediciones.png" alt="Pantalla de ediciones agrupadas por año" width="260"></td>
    <td><img src="docs/articulos.png" alt="Pantalla de artículos de una edición" width="260"></td>
  </tr>
</table>

## ¿Cómo funciona?

La navegación va de lo general a lo particular. Cada pantalla le pasa a la siguiente el identificador del elemento pulsado mediante un `Intent`:

```
RevistasActivity ──journal_id──▶ IssuesActivity ──issue_id──▶ PubsActivity ──url──▶ HtmlActivity
   (revistas)                      (ediciones)                  (artículos)          (visor HTML)
```

| Pantalla | Servicio consultado | Qué muestra | Al pulsar |
|---|---|---|---|
| **Revistas** (`RevistasActivity`) | `journals.php` | Portada con anillo dorado, sigla, nombre y descripción de cada revista | Abre sus ediciones |
| **Ediciones** (`IssuesActivity`) | `issues.php?j_id=<journal_id>` | Ediciones **agrupadas por año** con una banda verde (por ejemplo "2026 · 2 ediciones"); cada tarjeta muestra portada, volumen y número, fecha y DOI | Abre los artículos de esa edición |
| **Artículos** (`PubsActivity`) | `pubs.php?i_id=<issue_id>` | Sección, título, autores, fecha, DOI y las primeras líneas del resumen | La tarjeta abre el resumen completo; **PDF** descarga el archivo; **HTML** abre el visor |

Todas las URLs del servicio parten de `https://revistas.uteq.edu.ec/ws/`.

### Detalles de comportamiento

- **Cabecera institucional:** logotipo "UTEQ", nombre de la universidad, la sobrelínea dorada "REVISTAS CIENTÍFICAS UTEQ", el título de la pantalla y un subtítulo con contexto (la revista o la edición elegida). Un borde dorado sigue la curva inferior. Al bajar por la lista la cabecera se oculta, y vuelve al subir.
- **Encabezado de sección** con contador, por ejemplo "EDICIONES PUBLICADAS · 15 registros".
- **Estados de la lista:**
  - Una barra de progreso dorada mientras carga.
  - Un mensaje con botón **Reintentar** si no hay datos o falla la conexión.
  - Un aviso amarillo si falla una actualización pero ya había datos en pantalla.
- **Rotación:** los datos se guardan en un `ViewModel`, así que al girar el teléfono no se vuelven a pedir al servidor.
- **Descarga de PDF:** usa `DownloadManager` y guarda el archivo en la carpeta pública **Descargas**. Al terminar aparece un `Snackbar` con el botón **Abrir**.
- **Visor HTML:** carga la versión `?inline=1` de la galerada de OJS, sin la página envoltorio. JavaScript y el acceso a archivos están desactivados porque la galerada es HTML estático.
- **Seguridad de enlaces:** solo se abren y descargan enlaces **HTTPS** del dominio `revistas.uteq.edu.ec` (`Enlaces.seguro`).
- **Animación:** las tarjetas entran con un desplazamiento suave la primera vez que se carga la lista.

## Estructura del proyecto

```
app/src/main/java/com/uteq/software/app_revista_cientifica_uteq/
├── ListaActivity.kt          # Base común: cabecera, contador, estados, ViewModel y carga
├── RevistasActivity.kt       # Pantalla 1: revistas
├── IssuesActivity.kt         # Pantalla 2: ediciones agrupadas por año
├── PubsActivity.kt           # Pantalla 3: artículos
├── HtmlActivity.kt           # Visor de la galerada HTML
├── adapters/
│   ├── RevistaAdapter.kt     # Tarjeta de revista
│   ├── IssueAdapter.kt       # Dos tipos de fila: banda de año y tarjeta de edición
│   └── PublicacionAdapter.kt # Tarjeta de artículo con botones PDF / HTML
├── api/Api.kt                # Cola única de Volley y mensajes de error amigables
├── Model/                    # Revista, Issue y Publicacion (se crean desde JSONObject)
└── utils/
    ├── DescargasPdf.kt       # Descarga a "Descargas" y Snackbar "Abrir"
    ├── Enlaces.kt            # Validación de dominio y URLs de descarga / inline
    ├── Pantalla.kt           # Insets del sistema (edge-to-edge)
    └── Vistas.kt             # HTML a texto plano, ocultar filas vacías, formato de fecha
```

### Recursos principales

| Archivo | Contenido |
|---|---|
| `res/layout/activity_list.xml` | Pantalla compartida por las tres listas: cabecera, sección con contador, lista y estado vacío |
| `res/layout/activity_html.xml` | Barra superior, progreso y `WebView` del visor |
| `res/layout/item_revista.xml`, `item_issue.xml`, `item_pub.xml` | Tarjetas de cada lista |
| `res/layout/item_anio.xml` | Banda verde que agrupa las ediciones por año |
| `res/values/colors.xml` | Paleta UTEQ: verdes, dorados, superficies y texto |
| `res/values/style.xml` | Tema Material 3 y estilos reutilizables (`Card.Uteq`, `Chip.Uteq`, `Cover`, filas con icono) |
| `res/values/strings.xml` | Todos los textos de la interfaz |
| `res/drawable/` | Iconos vectoriales (`ic_*`), fondos (`bg_header`, `bg_chip`, `bg_banda`…) y `ph_cover` como imagen de respaldo |
| `res/anim/` | Animación de entrada de las tarjetas |

### Modelos

| Modelo | Campos del JSON |
|---|---|
| `Revista` | `journal_id`, `name`, `abbreviation`, `portada`, `description` |
| `Issue` | `issue_id`, `title`, `volume`, `number`, `year`, `date_published`, `doi`, `cover` |
| `Publicacion` | `title`, `section`, `authors[].nombres`, `date_published`, `doi`, `abstract` y `galeys[]`, de donde se toman las URLs `PDF` y `HTML` |

## Tecnologías

- Kotlin, Android Gradle Plugin 9.5.3, Java 11
- `minSdk` 34, `targetSdk` / `compileSdk` 37
- Material Components 1.14 (Material 3), RecyclerView 1.4, ConstraintLayout, Activity KTX (`viewModels`)
- [Volley](https://google.github.io/volley/) 1.2.1 para las peticiones HTTP
- [Glide](https://github.com/bumptech/glide) 4.16.0 para las portadas
- `DownloadManager` y `WebView` del sistema

## Cómo ejecutarlo

1. Abre la carpeta `APP_revista_cientifica_UTEQ` en Android Studio.
2. Espera a que termine la sincronización de Gradle.
3. Elige un emulador o dispositivo con Android 14 (API 34) o superior y con acceso a Internet.
4. Presiona **Run ▶**.
