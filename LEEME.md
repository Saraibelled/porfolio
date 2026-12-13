# Un mar de cosas: cómo subirlo a GitHub

## Archivos

- `index.html` y `en.html`: el mar entero en español y en inglés, comprimidos para que pesen poco.
- `piezas_porfolio.csv`: tus piezas. El mar lee este archivo cada vez que alguien entra.
- `piezas.js`: copia de seguridad de las piezas. Solo se descarga si el CSV no se puede leer.
- `og.jpg` y `og-en.jpg`: la imagen que sale al compartir el enlace en LinkedIn, WhatsApp o X.
- `sitemap.xml`: el mapa del sitio para Google (sustituye al antiguo).
- `CNAME`: le dice a GitHub que la web vive en saraibelled.com. No lo borres.

Todos tienen que estar **en la misma carpeta**.

## Subirlo (repositorio `Saraibelled/porfolio`)

1. Si quieres conservar el porfolio actual, crea una carpeta `version-2025/` y mueve ahí el `index.html` actual y su CSV. Así seguirá visible en `saraibelled.com/version-2025/`.
2. En la raíz del repositorio, usa **Add file → Upload files**, arrastra todos los archivos de la carpeta (`index.html`, `en.html`, `piezas_porfolio.csv`, `piezas.js`, `og.jpg`, `og-en.jpg` y `sitemap.xml`) y haz **Commit**.
3. GitHub Pages ya está activado en ese repositorio. En uno o dos minutos el mar estará en **https://saraibelled.com/**.

> Si abres `index.html` con doble clic en tu ordenador, el navegador no deja leer el CSV y el mar usa la copia de `piezas.js`. En GitHub Pages lee siempre `piezas_porfolio.csv`, así que lo que cambies en el CSV es lo que se verá online. No hace falta actualizar `piezas.js` cada vez.

## Actualizarlo

Solo hay que tocar el CSV y volver a subirlo. Columnas que usa el mar:

| Columna | Qué hace |
|---|---|
| `en_el_mar` | `sí` = la botella flota en el mar |
| `formato` | La zona: `Datos e IA`, `Juegos`, `Última hora`, `Narrativas` o `Grandes investigaciones` |
| `premio` | Nombre del premio. La botella lleva corcho dorado y guarda un trozo del mapa del tesoro |
| `candidata_premios` | `sí` = etiqueta "Candidata a premios" |
| `mi_nota` | Texto libre: lo que hiciste en la pieza. Sale en el recuadro «Lo que hice». Vacía = no sale |
| `rota` | `sí` = botella agrietada y aviso de pieza dañada |
| `nota_rota` | Opcional: qué falla |
| `captura` | Opcional: enlace a un vídeo o captura de cómo era |
| `imagen` | Imagen que se ve al abrir la botella |
| `imagen_alt` | Descripción de la imagen, para la accesibilidad |
| `titulo`, `url`, `fecha`, `medio`, `antetitulo`, `subtitulo`, `autores`, `tipo_multimedia` | Datos de la pieza |

## Imágenes

Para rellenar o arreglar las imágenes automáticamente, abre una terminal en la carpeta del repositorio y ejecuta `python3 actualizar_imagenes.py`. Entra en cada pieza del mar, coge su imagen de portada (la que sale al compartirla en redes) y la escribe en la columna `imagen`. Antes guarda una copia del CSV. Con `--todas` revisa todas las piezas, no solo las del mar.

Las imágenes que son vídeo (`.mp4`) se reproducen en bucle y sin sonido al abrir la botella.

Ahora la columna `imagen` apunta al servidor de imágenes de Vocento. Algunas imágenes ya fallan, y en ese caso el mensaje muestra un bloque de color con el antetítulo. Para que no dependan de nadie, crea una carpeta `img/` en el repositorio, sube ahí las imágenes y escribe en el CSV la ruta relativa, por ejemplo `img/adamuz.jpg`.

## Textos fijos

Los textos del puerto ("Sobre mí"), del Astillero, del faro, del tesoro y del diploma están dentro de `index.html`, en la función `openMsg`. Puedes editarlos con cualquier editor de texto.

## Estadísticas (Umami)

1. Crea una cuenta gratuita en https://cloud.umami.is/signup (plan Hobby).
2. Añade la web `saraibelled.github.io` y copia su **Website ID**.
3. Ya está configurado en `index.html` y `en.html` (ID b95301f6-41be-4e6d-a2d2-fa3e8d129957).

Eventos que verás en Umami (Events):
- **Abrir botella**: título, zona, medio, si es premiada y si llegó navegando o por un remolino.
- **Leer pieza**: clic en "Leer la pieza" (desde la botella o desde la lista).
- **Lugar**: puerto, astillero, faro, tesoro, diploma.
- **Contacto**: clics en Gmail, mailto o LinkedIn.
- **Buscar**: lo que escriben en el buscador.
- **Remolino**, **Botón** (lista, novedades, seguir buscando, copiar correo, empezar de cero).
- **Salida**: al irse, cuántas botellas abrió, % explorado y trozos de mapa.

Solo cuenta visitas en saraibelled.github.io (no cuando lo abres en local). No usa cookies.

## Versión en inglés

- Sube también `en.html` junto a `index.html` y `piezas_porfolio.csv`.
- El botón ES / EN cambia de una página a otra y recuerda la elección. Si alguien entra con el navegador en otro idioma que no sea español, va directo a la versión inglesa.
- Las botellas abiertas, la niebla y el mapa del tesoro se comparten entre las dos versiones.
- Textos de las piezas en inglés: columnas `titulo_en`, `antetitulo_en`, `subtitulo_en`, `mi_nota_en` y `nota_rota_en` del CSV. Si una está vacía, se muestra la española.

## Google (SEO)

La página ya lleva título, descripción, vista previa para redes, datos estructurados de quién eres y la lista completa de piezas en el propio HTML, para que Google la lea.

Para que Google la encuentre antes:

1. Entra en **Google Search Console** (search.google.com/search-console) y añade la propiedad de tipo «Prefijo de URL» con `https://saraibelled.com/`.
2. Para verificarla, elige «Etiqueta HTML», copia la línea `<meta name="google-site-verification" …>` y pásamela: la meto en la página.
3. En **Sitemaps**, envía `sitemap.xml`.
4. En **Inspección de URL**, pega la dirección del porfolio y pulsa «Solicitar indexación».

Cuando añadas piezas al CSV, la lista que lee Google se actualiza la próxima vez que se regenere la página; el mar, en cambio, las muestra al momento.
