# aula-herramientas

Herramientas web estáticas para uso en clase. Cada carpeta documenta por separado su tratamiento
de datos; las herramientas existentes que no lo indiquen trabajan solo en el navegador.

Publicado con GitHub Pages: https://bengrez.github.io/aula-herramientas/

## Herramientas

- [`diagnostico-paes/`](diagnostico-paes/) — Atlas, diagnóstico formativo PAES Ciencias. PWA
  offline-first con sesión versionada, mapa cualitativo, impresión y recuperación CSV. La versión
  preparada actualmente es una demostración técnica bloqueada: los ítems son de relleno y no debe
  aplicarse a estudiantes. Su backend Supabase opcional todavía no está configurado.
- [`tabla-periodica-reactiva/`](tabla-periodica-reactiva/) — Tabla periódica reactiva, Imán y
  Escudo (8° Básico, Química, Guía N° 3). Explora tendencias por posición, compara dos elementos y
  predice el tipo de enlace, practica con preguntas al azar. Los datos de los 118 elementos viven en
  `elementos.js`, separados del `index.html`.
- [`vacunas-rebano/`](vacunas-rebano/) — Vacunas e inmunidad de rebaño (Cs. para la Ciudadanía,
  IV° medio, Bienestar y Salud). Página de lectura vertical para el celular, con el umbral
  `1 − 1/R₀`, un simulador animado de dos casos (cobertura alta y baja, 100 personas, contagio al
  azar) y una comparación de países con datos reales de COVID-19 de 2020 a 2022 (muertes en exceso,
  vacunación completa y rigurosidad de las medidas), que se reproduce mes a mes. Autocontenida, sin
  dependencias externas, sin envío ni almacenamiento de datos. Los datos vienen de Our World in Data
  (CC BY 4.0); `datos/construir_datos.py` los reduce desde el CSV original. Las cifras de
  la tabla de R₀ del sarampión son de libro; falta contrastarlas con fuentes oficiales.

- [`covid-mapa/`](covid-mapa/) — Mapa de la pandemia (Cs. para la Ciudadanía, IV° medio, Bienestar y
  salud). Mapa animado de 12 países con datos reales de COVID-19 de 2020 a 2022 (exceso de muertes del
  mes y vacunación completa), dos pares para comparar con un hilo de cinco
  pasos (predice, observa por hitos, contrasta, causas alternativas, concluye con límites), y una
  presentación de 12 láminas. Cada página es un solo archivo sin dependencias externas, sin envío ni
  almacenamiento de datos; hay copias `sin-conexion`. Funciona en computador (mouse y teclado) y en
  celular. Datos de Our World in Data (CC BY 4.0); contornos de Natural Earth mediante world-atlas
  (ISC). `datos/LEEME.md` explica cómo se generan los datos, la geometría y los enlaces por par.

- [`clase-covid-presentacion/`](clase-covid-presentacion/) — Presentación de la clase «Dos países frente al COVID-19» (Cs. para la
  Ciudadanía, IV° medio). 16 láminas de 1920 × 1080 que se escalan a la pantalla, con tres animaciones (R₀, inmunidad de rebaño, exceso del mes
  y acumulado), dos relojes con las etapas de la clase y los cinco supuestos del modelo, que aparecen de a uno. Flechas, espacio, Re Pág/Av Pág o
  clic para avanzar; `F` pantalla completa; `I` índice. Un solo archivo `index.html` sin dependencias externas ni almacenamiento de datos; las
  animaciones corren en `iframe` con `sandbox`. No incluye las notas del docente. La fuente DM Sans solo se usa si el equipo la tiene (si no, Arial).
  `datos/convertir.mjs` regenera el archivo desde las láminas originales.
- [`bioelementos-presentacion/`](bioelementos-presentacion/) — Bioelementos (8° básico, Química): por qué la vida usa
  C, H, O y N. 13 láminas animadas para proyectar, con notas del presentador (N/P), relojes y revelado por pasos.
  Autocontenida, sin dependencias externas ni envío de datos.
- [`cambios-quimicos-presentacion/`](cambios-quimicos-presentacion/) — Cambios químicos (7° básico, Química): físico o químico,
  pistas engañosas, reversibilidad, argumentación con evidencia, reactivos y productos y conservación de la masa. 13 láminas
  animadas con notas del presentador (N/P), relojes y revelado por pasos. Autocontenida, sin dependencias externas ni envío de datos.
- [`celula-organelos-presentacion/`](celula-organelos-presentacion/) — La célula y sus organelos (8° básico, Biología):
  procarionte y eucarionte, célula animal y vegetal, membrana, núcleo, ribosomas, mitocondria, cloroplasto, pared y vacuola,
  y relación estructura-función. 13 láminas animadas con notas del presentador (N/P), relojes y revelado por pasos.
- [`cerro-vivo/`](cerro-vivo/) — El cerro vivo, simulación de ecología para el celular (I° medio, Biología): recurso de la Guía 04.
  Una escena dibujada de un cerro de la zona central con cuatro lentes: Niveles (individuo a ecosistema, biótico y abiótico),
  Interacciones (pareja y signos), Población (degús con sequía, más zorros o se corta el matorral, con capacidad de carga) y
  Energía (trama, cadena con la regla del 10 %, tres pirámides de un quillay y terreno). Cifras ilustrativas. Sin envío de datos.
- [`piramides-troficas-simulador/`](piramides-troficas-simulador/) — Dirección antigua del simulador de ecología (la del QR de la guía impresa): redirige a `cerro-vivo/`. La versión anterior queda en el historial de git:
  recurso de la Guía 04. Población de degús (sequía, depredadores, pérdida de hábitat), cadena con la regla del 10 %, pirámides de energía, número y biomasa (Silver Springs, pradera de Odum,
  Canal de la Mancha y ejemplos ilustrativos), eslabones que caben, terreno de un depredador tope y campo de trigo vs vacuno. Sin envío de datos.
- [`tramas-troficas-presentacion/`](tramas-troficas-presentacion/) — Cadenas y tramas tróficas (I° medio, Biología):
  productores, consumidores y descomponedores, niveles tróficos, sentido de las flechas, pérdida de energía (~10 %),
  reciclaje de la materia, trama de la zona central de Chile y de la costa rocosa. 13 láminas animadas con notas (N/P) y relojes.
- [`energy-lesson/`](energy-lesson/) — Energy: types, transformations and efficiency (Year 8 Science, en inglés). 15 diapositivas
  interactivas (clasificador, montaña rusa, cadenas de energía, eficiencia y diagramas de Sankey) y checkpoint tipo prueba; notas para el adulto en español (N).
- [`chemistry-study/`](chemistry-study/) — Atoms and the periodic table (Year 8 Science, en inglés): constructor de átomo, tabla periódica
  de 118 elementos con cuatro modos de color, tendencias periódicas y metales/no metales.
- [`rock-cycle/`](rock-cycle/) — The rock cycle (Year 8 Science, en inglés). 10 diapositivas: tipos de roca, modelo de tamaño de cristal,
  ciclo con procesos clicables, escalas de tiempo, propiedades y usos, «rock detective»; notas para el adulto en español (N).
- [`sustancias-sinapsis-presentacion/`](sustancias-sinapsis-presentacion/) — Presentación de la sesión 1 de «Sustancias y sinapsis» (Cs. para la
  Ciudadanía, III° medio, Bienestar y Salud OA 1). 12 láminas de 1920 × 1080 que se escalan a la pantalla: pregunta de entrada sobre el café,
  sinapsis química en 4 pasos (SVG), las 4 formas en que una sustancia altera una sinapsis con el curare como ejemplo resuelto, sistema de
  recompensa, cerebro adolescente, tolerancia y dependencia, y la organización del trabajo en parejas (8 sustancias para elegir, reparto de partes, ruta de 3 sesiones con infografía en Canva, partes A y B), con notas del presentador (`N`, `P`).
  Misma navegación que la presentación del COVID (flechas, clic, deslizar, `F`, `I`). Un solo `index.html` sin dependencias externas.

## Aparte: material en inglés

Material en inglés, alineado al currículo australiano (Year 8). No forma parte del trabajo de aula;
se lista separado para no mezclarlo.

- [`black-death-skills-lab/`](black-death-skills-lab/) — *The Black Death: a historian's skills
  lab* (Year 8 HASS, History). Worksheet en inglés australiano con cuatro fuentes (mapa de
  propagación 1347–1353, crónica de Henry Knighton c. 1390, población de Inglaterra 1290–1522,
  G. M. Trevelyan 1942), diez preguntas en cuatro bloques y tres herramientas del historiador
  reutilizables; definiciones al pasar el mouse y glosario impreso. Se completa junto a un adulto;
  incluye una página de apoyo para el adulto, oculta por defecto (tecla N).
  Autocontenido, sin dependencias externas. Las respuestas escritas se guardan sólo en
  `localStorage` del navegador; no envía datos.

## El hub (`index.html`): «Aula Recursos»

El hub se llama **Aula Recursos** desde el 2026-12-03 (la dirección `aula-herramientas/` no cambia, por los QR impresos). Es una página
más del sitio de su autor: lleva su nombre y la barra completa del sitio (enlaces absolutos a `bengrez.github.io`). El Autodiagnóstico de
Bienestar y Salud se borró ese día (carpeta, ficha, captura y mapeo); su dirección ya no existe.

Página de entrada en papel y tinta, claro y oscuro (clave `tema` del navegador), con una ficha «Para / Entrena» por herramienta.
Las secciones siguen una estructura de riel: rótulo y título a la izquierda, fichas a la derecha con una línea fina encima; en el celular el
título queda fijo bajo la barra.

- **Por tema** (desde 2026-12-03): un índice (`#temas`) con cada tema, su asignatura y nivel, y los nombres de sus recursos; debajo, una
  sección por tema (`<section class="seccion tema" data-tema="…">`) con sus fichas, primero lo que usa cada
  estudiante y después lo que se proyecta (desde el 2026-12-03, sin una pregunta de apertura). Lo que está en inglés va aparte, al final.
- **Dos filtros que se combinan** (2026-12-03): «Cómo se usa» y «Asignatura». Los botones de asignatura los arma el script con las asignaturas
  de las etiquetas de las fichas (la clase `a-…`), en su orden y con su color; no hay una lista aparte que mantener.
- **Filtro por forma de uso**: cada ficha lleva `data-tipo="est"` (cada estudiante la abre en su celular o computador) o `data-tipo="pro"`
  (se proyecta en la sala). Los botones «Todo / Para cada estudiante / Para proyectar» ocultan las fichas y los temas que no calzan; sin JS
  no aparecen y se ve todo. Para agregar una herramienta: su ficha dentro del tema que corresponde, con su `data-tipo`, su nombre en la
  línea del índice y su entrada en `datos/herramienta-conceptos.js`.
- **Etiquetas de asignatura y nivel** (2026-12-03; más chicas y tenues desde la ronda 4, para no competir con la red): cada ficha y cada tema del índice llevan dos etiquetas, la asignatura con su color fijo
  (`.asig .a-qui|a-bio|a-fis|a-tie|a-ciu|a-his|a-cie`: texto, borde y punto; química, biología, física y Tierra son los tonos de la red) y el
  nivel con una escala sobria de papel a tinta (`.nivel .n1` 7.º básico … `.n6` IV° medio; `.nm`, enseñanza media, borde punteado; Year 8 = `n2`).
  Desde el 2026-12-03, aún más tenues (punto al 50 %, nivel en `--n-txt` sobre una escala de la mitad de intensidad), con los niveles de media en
  romano (I° a IV° medio) y la asignatura con su nombre completo («Ciencias para la Ciudadanía»).
  Contraste ≥ 4,5:1 en claro y oscuro, también sobre el píxel más oscuro de la textura (peor caso 5,0:1 en claro y 4,8:1 en oscuro); el texto dice siempre la asignatura y el nivel. Al agregar una ficha, agregar
  también su `<p class="etiquetas">` (después del subtítulo y antes del estado).
- **Medidas y componentes** (2026-12-03): barra (marca, índice, pausa y tema), columna, márgenes, títulos, secciones (riel a la izquierda y texto a la
  derecha, mitad y mitad), índice, fichas, botones y pie siguen un solo sistema de medidas; no cambiar uno sin revisar los demás. La red del fondo vive
  en el margen izquierdo y sólo se dibuja desde 960 px (`--riel` es el piso de ese margen entre 960 y 1247 px); bajo 960 px la columna usa todo el
  ancho, no hay red ni botón de pausa, y la lista de conceptos queda en la sección «La red de conceptos».
- **Textura del fondo** (2026-12-03): papel con grano en toda la página, una capa fija `body::after` (tono de la tinta al 3 % y una tesela de
  grano de 128 px del dispositivo, `img/textura-claro.png` e `img/textura-oscuro.png`, 9 KB cada una; sólo se descarga la del tema activo).
  Sin JS, `pointer-events:none`, oculta al imprimir; no cambia el rendimiento al desplazar en el celular.
- **Autoría** (cambia el 2026-12-03; antes era anónimo): el hub lleva el nombre de su autor en la barra y el título, y enlaza al resto de su sitio.
  Las herramientas siguen sin nombrar al colegio ni a cursos con letra, y no traen datos de estudiantes. Sus pies no se tocaron: siguen sin nombre.
- **Contrato de las fichas** (hay un lector automático que toma el estado de algunas): cada ficha es un `<article class="herr" …>` con `<h3><a href="carpeta/">` y un
  `<p class="estado …">texto</p>` sin etiquetas dentro; los textos de estado son un vocabulario cerrado («en uso en clases», «recién
  publicada», «publicada», «versión anterior»…). No cambiarlos sin avisar. El fondo es una **red de conceptos que crece como una raíz y aprende**, dibujada en un canvas
(bloque `RED-CONCEPTOS-START … END` del propio `index.html`, sin dependencias ni llamadas externas). Las fuentes (Bricolage Grotesque, Source Serif 4 e IBM Plex Mono) están en `fuentes/` como WOFF2 con subconjunto latino y su licencia OFL; no se pide nada a Google Fonts:

- **Crece como una raíz**: nace arriba, en el margen izquierdo, centrada entre el borde
  de la ventana y la columna de texto, y baja por colonización del espacio (atractores, puntas que compiten, gravitropismo en el eje y
  plagiotropismo en las laterales). Cada punta que avanza **descubre un concepto**: el eje es una cadena de prerrequisitos (flecha) y las
  laterales brotan de él como relaciones (punteadas); algunas relaciones cruzadas cierran la red. La raíz vive siempre en el margen, sin velo sobre
  el texto: la columna es la del sitio (72 rem) y, si el margen natural queda bajo `--riel` (de 7 rem en el celular a 11,5 rem), el CSS corre el texto lo justo para
  dar ese ancho (`.pagina`). Así los nombres caben y se leen también en pantallas angostas (en el celular se parten en dos líneas).
- **Nodos** = conceptos de ciencias del currículum escolar (biología, química, física y Tierra; incluyen los temas de las herramientas), con su nombre
  al lado. Cada disciplina tiene un tono (derivado del acento del tema) y una forma (círculo, hexágono, triángulo, rombo). Los conceptos están en el
  arreglo `C` al comienzo del bloque (`[id, etiqueta, disciplina, padre, tipo, rol, prioridad]`) y las relaciones cruzadas en `EX`.
- **Aprende:** una punta crece desde su prerrequisito (si está a la vista) y al llegar deja el concepto; si la luz del cursor (o del dedo) se
  queda cerca ≥ 0,9 s se **repasa** (la memoria vuelve a 1 y su estabilidad crece, más cuanto más se había olvidado); sin repaso se
  **olvida** (≈ 45 s). Los vínculos repasados duran más. Tono pleno y aro = consolidado.
- **Feeling del sitio:** luz con borde difuso y estela de ≈ 1,5 s; con el scroll quieto 4 s el tiempo baja un 40 %.
- **Celular:** el toque hace de cursor, 20 conceptos como tope (28 en tablet, 38 en escritorio) y 30 cuadros por segundo como máximo.
  Con la pestaña oculta o con el botón «Pausar fondo» no dibuja. Con `prefers-reduced-motion` muestra un estado final fijo.
- **Sin texto al pasar el cursor:** el nodo sólo se resalta (la luz lo agranda y lo hace más opaco); no hay línea ni cuadro que lo describa. La alternativa
  accesible es la lista plegada «Conceptos y relaciones de la red» (`#red-lista`). La red no se guarda entre visitas (sin `localStorage`; ése sólo guarda el tema).
- **Herramienta ↔ conceptos:** al pasar el cursor por una tarjeta (o enfocarla con el teclado, o apoyar el dedo en ella) se iluminan en la red los conceptos que
  esa herramienta trabaja y los vínculos entre ellos, y el resto se atenúa; al salir, vuelve. Sin texto nuevo. Lo enfocado se muestra aunque la red lo hubiera
  olvidado, sin contar como repaso. En pantallas táctiles, donde un toque abre la herramienta, además se ilumina la que está en la línea de lectura (45 % del alto)
  mientras te desplazas. **El mapeo está en un solo archivo, `datos/herramienta-conceptos.js`** (herramienta → ids de conceptos, con el criterio de cada una);
  `node tests/mapeo.mjs` comprueba que sus ids existan en `C` y que cada tarjeta (`data-herr`) tenga entrada.
- Para pruebas: `window.redConceptos` (`estado()`, `avanzar(seg)`, `apuntar(x, y)`, `soltar()`, `costoMs()`, `desglose()`, `rotulos()`, `llenar(luz)`, `pausa(b)`, `enfocar(id)`).

Cada herramienta trae un enlace «← Aula Recursos» al principio y un pie con él. En `diagnostico-paes/` (PWA con service worker y CSP que no admite estilos
en línea) el estilo está en `src/styles.css` y se subió `CACHE_VERSION` en `sw.js` para que el modo sin conexión recoja el cambio. Las imágenes de `img/` son fragmentos de la interfaz de cada herramienta.

## Convención

Cada herramienta vive en su propia carpeta y se enlaza desde este README y desde `index.html`.
Debe poder publicarse como archivos estáticos sin un paso de compilación; puede ser autocontenida o
usar módulos y datos locales cuando eso facilite versionado, pruebas y funcionamiento offline.
