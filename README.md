# Las Cuadernas Vías

Sitio web de 2004 del profesor **Marcelo Araya Aravena**, profesor de Diseño Industrial de la
e[ad] Escuela de Arquitectura y Diseño PUCV. Publica *Las Cuadernas Vías*, la bitácora
del viaje que hizo en 2003 desde Portugal hasta Colonia, siguiendo la ruta de
peregrinación del Camino de Santiago.

El sitio estuvo en línea en su web personal desde 2004 hasta alrededor de 2008. El material
escaneado de los cuadernos también está en Casiopea:
[wiki.ead.pucv.cl/Las_Cuadernas_Vías](https://wiki.ead.pucv.cl/Las_Cuadernas_V%C3%ADas).

## Cómo verlo hoy

El sitio está hecho en Flash (SWF versión 6, ActionScript 1/2) y ningún navegador actual
trae Flash Player. Por eso `index.html` carga [Ruffle](https://ruffle.rs), un emulador de
Flash escrito en Rust que se compila a WebAssembly:

```html
<script>window.RufflePlayer = window.RufflePlayer || {}; window.RufflePlayer.config = { autoplay: "on", unmuteOverlay: "hidden" };</script>
<script src="https://unpkg.com/@ruffle-rs/ruffle"></script>
```

La configuración hace que la película arranque sola, sin el botón de play. Si la película
tiene sonido, el navegador puede silenciarlo hasta el primer clic.

Esas líneas y la ruta local de los íconos de correo (ver Notas) son los únicos cambios al código original. Para verlo en local hay que servirlo por
HTTP, porque Ruffle no funciona desde `file://`:

```sh
python3 -m http.server
# abrir http://localhost:8000
```

En GitHub Pages funciona tal cual. Los `.swf` sueltos también se pueden abrir con
la [aplicación de escritorio de Ruffle](https://ruffle.rs/#downloads).

## Estructura

| Archivo | Contenido |
|---|---|
| `index.html` | Página de entrada (700 × 550) que incrusta `casita.swf` |
| `casita.swf` | Menú principal. Carga las demás películas en `_level1` |
| `a1`–`d2.swf` | Los cuatro cuadernos (a, b, c, d), en dos partes (`1` y `2`, presumiblemente tiro y retiro) |
| `araya.swf`, `id.swf` | Presentación del autor |
| `cargas/` | Precargadores |
| `images/` | Láminas y fotografías (bicicleta, carnet, escaneos de los cuadernos) |
| `estilos/` | Hojas de estilo del HTML |
| `old/` | Una versión anterior de los cuadernos (`01_t`, `01_r`, …) y el carnet |
| `*.fla` | Fuentes de Macromedia Flash MX de cada `.swf` |

Los `.fla` se abren con Adobe Animate. Para inspeccionarlos sin Adobe, o para extraer
imágenes y ActionScript de los `.swf`, sirve [JPEXS Free Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler).

## Notas

- Los íconos del botón de correo (`images/mail.gif`, `images/mail_f2.gif`) venían de
  `arquitecturaucv.cl`, el dominio antiguo de la escuela, que ya no existe. Se recuperaron
  del Wayback Machine y ahora se sirven desde el repo. La dirección de correo del enlace
  sigue siendo la original y probablemente ya no funciona.
- El HTML está en `iso-8859-1` y usa los scripts de rollover de Dreamweaver. Se conserva tal
  como estaba.
- El repositorio pesa ~200 MB, casi todo en `.fla` de ~10 MB. Ningún archivo supera el
  límite de 100 MB de GitHub.

## Créditos

Contenido y cuadernos: Marcelo Araya Aravena, e[ad] PUCV.
