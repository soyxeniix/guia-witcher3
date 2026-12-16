# Guía Witcher 3 en español latino

Orden óptimo de misiones de **The Witcher 3: Wild Hunt** (juego base, Hearts of Stone y Blood and Wine) en una guía web, con nombres de la versión latinoamericana del juego.

**Ábrela aquí:** https://soyxeniix.github.io/guia-witcher3/

![Capturas de la guía: orden de misiones, cartas de gwynt y equipo de brujo](captura.jpg)

## Qué trae
- Orden de misiones por región, con nivel recomendado, tipo de misión y detalles para no perderte nada.
- Aviso de las misiones que se pueden perder y hasta cuándo hacerlas.
- «Tu próxima misión», para saber siempre qué sigue.
- Un resumen en español de cada misión (451 en total): recompensa, lugares, enemigos, qué se pierde al empezarla y el recorrido paso a paso, con las decisiones importantes marcadas.
- Debajo del resumen, los detalles extras de la misión y un enlace pequeño a la Witcher Wiki, además de botones a los mapas (tiva85 y MapGenie).
- Cartas de gwynt por facción, equipo de las escuelas de brujo, alquimia, logros y retos.
- Buscador, sonidos al marcar y música de fondo (se puede apagar).
- Se puede instalar en el celular o el computador desde **Más → Instalar guía**: queda con su ícono, se abre a pantalla completa y funciona sin internet.
- En tres idiomas: español latino, inglés y portugués de Brasil. Se elige al entrar la primera vez y se cambia en **Más**. Los resúmenes de las misiones por ahora están solo en español.
- Tu progreso se guarda en tu navegador. Usa **Progreso → Copiar código** para hacer una copia de seguridad o pasarlo a otro dispositivo.

## Arquitectura

Es una página **100 % estática**: no hay servidor propio, base de datos, cuentas ni proceso de compilación. GitHub Pages solo entrega los archivos, y todo lo demás pasa en el navegador de cada persona.

```
Navegador ──► GitHub Pages ──► index.html + data.json + g/*.json + musica.mp3
   │
   └── localStorage (progreso de cada persona, nunca sale de su navegador)
```

### Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la página en un solo archivo: estilos (CSS), estructura (HTML) y lógica (JavaScript puro, sin librerías). |
| `data.json` | El contenido de la guía: misiones, gwynt, equipo, alquimia, logros, retos, enlaces y textos. |
| `data.en.json`, `data.pt.json` | El mismo contenido en inglés (texto original de ChrisRi) y en portugués de Brasil (nombres oficiales de la versión brasileña del juego). Mismos `id`, así que el progreso sirve en los tres idiomas. |
| `i18n/en.json`, `i18n/pt.json` | Traducción de los textos de la interfaz (botones, menús, avisos), con el texto en español como clave. |
| `g/` | Los resúmenes de las misiones: un archivo `.json` por misión y `g/q.json`, que dice qué archivo le toca a cada misión (`id` → archivo). Varias misiones pueden compartir el mismo resumen. |
| `manifest.webmanifest` | Nombre, colores e íconos que usa el celular al instalar la guía. |
| `sw.js` | *Service worker*: guarda una copia de la guía para abrirla sin internet. |
| `lobo-*.png` | Íconos de la guía instalada (180 px para iPhone, 192 y 512 px para Android y computador). |
| `musica.mp3` | Música de fondo (CC0). Solo se descarga si alguien la activa. |
| `captura.jpg` | La imagen de este README. |
| `soyxenix.svg` | Logo de SoyXenix, en la sección «Acerca de». |
| `thumb.png` | Miniatura de la página. |
| `.nojekyll` | Le dice a GitHub Pages que sirva los archivos tal cual, sin procesarlos. |

### Cómo funciona

1. El navegador abre `index.html`, que trae el diseño y el código.
2. El código pide `data.json` y dibuja la sección elegida a partir de esos datos.
3. Al abrir una misión, el código busca su archivo en `g/q.json` y descarga solo ese resumen (unos pocos KB). Así la carga inicial sigue siendo ligera.
4. Al marcar una casilla, se guarda en el `localStorage` del navegador y se actualizan las barras y porcentajes.
5. La primera visita registra `sw.js`, que guarda una copia de `index.html`, `data.json` e íconos. Con internet siempre pide la versión más nueva (si tarda más de 4 s usa la copia); sin internet abre la copia guardada. Los resúmenes que ya abriste también quedan guardados. La música no se guarda, siempre viene de internet.

Por eso la guía es la misma para todos, pero el progreso es individual: cada navegador guarda sus propias marcas y nadie ve las de otros.

### `data.json`

| Clave | Contenido |
|---|---|
| `orden` | Lista de 470 entradas en el orden recomendado: encabezados de región y misiones. Cada misión tiene `id`, `name`, `zone`, `cat` (principal, secundaria, contrato…), enlace `wiki`, ids de mapas (`tv`, `mg`), `miss` (si se puede perder y hasta cuándo) y `det` (detalles con su propia casilla). |
| `gwynt` | Cartas por facción, con dónde conseguir cada copia. |
| `equipo` | Equipo de las escuelas de brujo (diagrama encontrado y fabricado). |
| `alquimia` | Fórmulas por categoría. |
| `logros`, `retos` | Logros del juego y retos extra. |
| `corr`, `corrIntro` | Novedades y correcciones de la guía original. |
| `links`, `mgMaps` | Enlaces útiles y mapas interactivos. |
| `intro`, `howto`, `support` | Textos de bienvenida, cómo usarla y créditos. |
| `ids` | Todos los ids de casillas en un orden fijo. El código de progreso guarda cada casilla como un bit en ese orden, por eso es tan corto. |

### `index.html` por dentro

- **CSS**: variables de color en `:root` (paleta Acero y plata), estilos de tarjetas, filtros, banners de región, animaciones y adaptación a pantallas pequeñas y grandes.
- **HTML**: encabezado (medallón, contador circular de progreso, música y buscador), el contenedor donde se dibuja cada sección y la barra de navegación inferior.
- **JavaScript**:
  - Carga de datos con `fetch('data.json')`.
  - Un mapa de secciones (`VIEWS`): orden, regiones, gwynt, equipo, alquimia, logros, retos, mapas, novedades y progreso. `render()` dibuja la sección activa.
  - Dibujos SVG propios: iconos de categoría, siluetas de cada región, medallones de las escuelas y cartas por facción.
  - Progreso: guardar, deshacer, exportar e importar el código, y recordatorio de copia de seguridad cada 20 misiones.
  - Sonido: efectos generados con Web Audio (sin archivos) y música de fondo opcional.

### Instalar guía

El botón **Más → Instalar guía** solo aparece cuando la guía no está instalada todavía.

- **Android y computador (Chrome, Edge):** abre el aviso de instalación del navegador. Si el navegador no lo ofrece, muestra los pasos para hacerlo desde su menú.
- **iPhone y iPad:** Apple no permite el aviso automático, así que muestra los pasos (Compartir → «Agregar a inicio»). En iPhone la guía instalada guarda su progreso aparte de Safari, por eso el mismo cuadro ofrece copiar el código de progreso para pegarlo después.

Sigue siendo la misma página web: no pasa por ninguna tienda de apps.

### Lo que se guarda en el navegador

| Clave de `localStorage` | Para qué |
|---|---|
| `w3guia-progreso-v1` | Las casillas marcadas. |
| `w3-sfx`, `w3-music` | Si los sonidos y la música están activados. |
| `w3-welcome`, `w3-credit-x` | Si ya se vio la bienvenida y el aviso de créditos. |
| `w3-bk-n` | Contador para el recordatorio de copia de seguridad. |

### Probarla en tu computador

`data.json` se carga con `fetch`, así que abrir `index.html` con doble clic no funciona. Hay que servir la carpeta:

```
python -m http.server 8000
```

Y abrir http://localhost:8000

### Publicación

GitHub Pages publica la rama `main` desde la raíz del repositorio. Cada cambio que se sube a `main` aparece en la página al cabo de uno o dos minutos.

## Créditos
- Guía original: **ChrisRi** (publicada en Reddit por u/TormundGiantsBane44), con detalles extra de **xLetalis**. Si te sirve, [invítale un café a ChrisRi](https://buymeacoffee.com/ChrisRi).
- [Hoja original en inglés](https://docs.google.com/spreadsheets/d/12H5lZC6vLFj0JToLSD2ZE7EcMN6MrmltL9SM_G6EUNU/edit?usp=sharing)
- Traducción al español latino y versión web: **SoyXenix** ([soyxeniix en GitHub](https://github.com/soyxeniix)). La parte visual y la página se hicieron con ayuda de inteligencia artificial.
- Resúmenes de las misiones: escritos en español a partir de la [Witcher Wiki](https://witcher.fandom.com/) (Fandom, licencia [CC BY-SA](https://creativecommons.org/licenses/by-sa/3.0/)). Los resúmenes (carpeta `g/`) se comparten con la misma licencia.
- Música de fondo: «The Old Tower Inn» de RandomMind ([OpenGameArt](https://opengameart.org/content/medieval-the-old-tower-inn), licencia CC0).

The Witcher es una marca de CD PROJEKT RED. Este es un proyecto de fans sin fines de lucro.
