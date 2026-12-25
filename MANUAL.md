# Manual de Galerada

**Español** · [English](MANUAL.en.md)

Galerada edita y muestra documentos Markdown y LaTeX. Muestra el resultado con formato mientras
escribes y corrige los problemas de codificación. También entrega un texto limpio, listo para copiar o
exportar. Al guardar, conserva la codificación, los finales de línea y la marca BOM del fichero: lo que
no has tocado se queda byte a byte como estaba.

> La interfaz sigue el idioma del Mac: español o inglés, y en inglés si el Mac está en otro idioma. Para
> usar otro, elígelo en **Galerada > Ajustes…** y reinicia la app cuando lo pida.

## Abrir y crear documentos

| Desde | Cómo |
|---|---|
| Finder | Clic derecho > «Abrir con» > Galerada |
| La app | ⌘O. Si se abre sin documentos, muestra directamente el diálogo |
| Documento nuevo | ⌘N para Markdown; ⌥⌘N para LaTeX, con una plantilla mínima |
| Terminal | `open -a Galerada libro.tex` |

Extensiones admitidas: `md`, `markdown`, `mdown`, `mkd`, `mkdn`, `tex`, `latex` y `ltx`.

La app no se impone como predeterminada. Para que lo sea, selecciona un fichero en Finder, pulsa ⌘I,
elígela en «Abrir con» y pulsa «Cambiar todo». Hay que hacerlo una vez por extensión.

### Cambios hechos por otros programas

- **Sin cambios tuyos pendientes:** la ventana carga la versión nueva sola.
- **Con cambios tuyos:** nada se pierde. Aparece una barra con «Cargar la versión del disco» y «Mantener
  la mía».

Si un documento LaTeX incluye otros ficheros (`\input`, `.bib`, `.sty` propios), sus cambios también
actualizan la vista.

## La ventana

![Editor y Vista de un artículo de LaTeX](images/vista.png)

- **Índice lateral (⌃⌘S):** las secciones del documento. Un clic lleva a la sección en el editor y en la
  vista. Se abre solo en los documentos con títulos.
- **Ir a e Insertar:** los dos menús con nombre que siguen a los botones de los paneles. Se explican en
  [Ir a una parte del documento](#ir-a-una-parte-del-documento) e [Insertar formato](#insertar-formato).
- **Editor (⌘4) y Vista previa (⌥⌘4):** los dos botones de la izquierda de la barra. Siempre queda al
  menos uno visible. Arrastra el divisor para repartir el ancho; la app recuerda el reparto.
- **Selector de modo:** Vista, PDF o Texto limpio en el panel de la derecha.
- **Botones de la derecha:** copiar todo el texto limpio, exportar o imprimir, y buscar en la vista.
- **Barra inferior:** codificación y finales de línea (con su menú), avisos, línea y columna, motor de TeX
  y errores, y número de palabras.

## Editar

- **Colores** para comandos, entornos, fórmulas, claves de `\ref` y `\cite`, comentarios, títulos,
  enlaces y bloques de código.
- **Números de línea.** Un clic en el número selecciona la línea. ⌘L lleva a una línea concreta.
- **Caracteres invisibles y controles bidireccionales** con fondo rojo, para que no pasen desapercibidos.
- **Deshacer sin límite** (⌘Z). El documento se guarda solo, como en el resto de apps de macOS. Archivo >
  Volver a > Explorar todas las versiones recupera cualquier estado anterior.
- **Ortografía:** activa en Markdown y apagada en LaTeX. Se cambia en Edición > Ortografía.
- **Sin sustituciones automáticas:** las comillas, rayas y correcciones automáticas están apagadas para no
  estropear el código. Se activan en Edición > Sustituciones.

### Autocompletado

![Autocompletado de una referencia](images/completado.png)

La lista aparece sola mientras escribes. En LaTeX:

| Al escribir | Propone |
|---|---|
| `\` y dos letras | Comandos de LaTeX y los que define el documento |
| `\ref{`, `\eqref{`, `\autoref{`… | Las etiquetas de `\label` |
| `\cite{`, `\citep{`, `\parencite{`… | Las claves de la bibliografía, también tras una coma |
| `\begin{` | Entornos; al aceptar, añade el `\end` y deja el cursor dentro |

En Markdown:

| Al escribir | Propone |
|---|---|
| ` ``` ` y una letra | El lenguaje del bloque de código |
| `> [!` | Los bloques destacados: `NOTE`, `TIP`… |
| `](#` | Los títulos del documento |
| `](` y `![](` | Los ficheros de la carpeta del documento; tras `![](`, solo imágenes. Al aceptar una carpeta, muestra lo que contiene |
| `[^` | Las notas al pie que ya tienen texto |
| `\` y dos letras, en una fórmula | Comandos de LaTeX; tras `\begin{`, entornos |

↑ y ↓ eligen, Intro o Tab aceptan y Esc cierra. Si lo escrito ya coincide con un nombre completo, Intro
hace un salto de línea normal. ⌥⎋ abre la lista a mano; en el texto normal de Markdown, completa la
palabra con el diccionario de macOS.

### Insertar formato

El botón Insertar de la barra y el menú Formato ofrecen, por grupos, el marcado del formato del
documento. Al dejar el puntero sobre un elemento se ve lo que escribe.

| Formato | Grupos |
|---|---|
| Markdown | Texto, Fuente y color, Títulos, Listas y citas, Código, Bloques (cabecera YAML, tabla, desplegable, nota al pie, separador), Avisos y Fórmulas |
| LaTeX | Documento, Texto, Fuente, Color, Estructura, Referencias, Listas, Fórmulas, Figuras y tablas, Código y Bloques |

- **Documento (LaTeX):** *Documento completo* rodea el texto con `\documentclass`, el preámbulo habitual,
  `\begin{document}` y `\end{document}`; solo aparece si el fichero aún no tiene `\documentclass`. *Clase*
  cambia solo el nombre de la clase y conserva sus opciones. *Paquete* y *Título, autor y fecha* van al
  preámbulo, estés donde estés.
- **Fuente y color:** en LaTeX, familia (`\textsf`, `\texttt`, `\textsc`…), tamaño (`{\small …}`) y color
  (`\textcolor`, `\colorbox`, `\definecolor`). En Markdown son etiquetas HTML con `style`, que la vista
  respeta: color, fondo, fuente, tamaño, subrayado. Las fuentes se llaman igual en todos los idiomas: Roman,
  Sans Serif, Monospaced, Palatino…
- **Fuente del documento (LaTeX):** Latin Modern o *Todo en Sans Serif*, con pdfLaTeX. Las fuentes de macOS
  (Palatino, Times New Roman, Georgia, Helvetica Neue, Avenir Next, Menlo para el código u otra por su
  nombre) añaden `fontspec` y `\setmainfont`, y la app compila entonces con XeLaTeX. Elegir otra fuente
  sustituye la línea `\setmainfont` en vez de añadir otra.
- **Código:** en línea, sin formato (`verbatim`) o con colores por lenguaje (`lstlisting`). La primera vez
  se añade la configuración de `listings`: fuente monoespaciada y acentos, que pdfLaTeX no acepta dentro
  de un listado sin ella. *Estilo del código con colores* añade palabras clave en azul, números de línea
  y marco. En Markdown, bloques con el lenguaje ya puesto y diagramas Mermaid.
- **Los paquetes que faltan se añaden solos.** `\textcolor` trae `\usepackage{xcolor}`, una figura
  `graphicx`, `\href` `hyperref`, `align` `amsmath` y una demostración `amsthm`, tras el último
  `\usepackage` del preámbulo. No se repite un paquete ya cargado, aunque esté en una lista o lo cargue la
  clase (beamer carga xcolor y hyperref, por ejemplo). En un fragmento sin preámbulo no se añade nada.

- **Con texto seleccionado, lo envuelve:** `**selección**` o `\textbf{selección}`. Los bloques rodean las
  líneas elegidas, y en una cita, un aviso o una lista de LaTeX cada línea recibe su `> ` o su `\item`.
- **Sin selección,** escribe un texto de muestra y lo deja seleccionado, para que lo sustituyas al escribir.
- **Repetido sobre texto ya marcado, quita la marca.** Un título cambia de nivel, una lista cambia de tipo
  y la numerada se renumera.
- **En un enlace o una imagen con el texto seleccionado,** queda seleccionada la dirección. Tras `\ref{`,
  `\eqref{` o `\cite{` se abre la lista de etiquetas o de claves.
- Los bloques ocupan sus propias líneas; en Markdown, con una línea en blanco antes y después.
- ⌘Z lo deshace de una vez, con los paquetes que haya añadido.

Atajos, en los dos formatos: ⇧⌘B negrita, ⌘I cursiva y ⌘K enlace.

## Ir a una parte del documento

El botón Ir a de la barra, y Edición > Ir a, despliegan los títulos o secciones, con una marca en la que
tiene el cursor. Debajo, en submenús con su número de línea:

| Submenú | Qué lista |
|---|---|
| Figuras o Imágenes | Figuras con su pie; imágenes de Markdown con su texto alternativo |
| Tablas | Tablas con su pie o su fila de cabecera |
| Fórmulas | Ecuaciones y bloques de fórmulas, con su etiqueta y su primera línea |
| Código | Bloques de código, con su lenguaje y su primera línea |
| Etiquetas | Cada `\label` de LaTeX |
| Notas al pie | Los textos de las notas de Markdown |
| Pendientes | Tareas sin marcar, comentarios `TODO`, `FIXME` o `PENDIENTE` y `\todo` |

Elegir un elemento lleva el editor a su línea. Si el editor está oculto, se desplaza la vista.

## Vista y editor, sincronizados

Al desplazar uno de los dos paneles, el otro le sigue, con la misma línea arriba. ⌘-clic en la Vista
lleva el editor a esa línea. La sincronización funciona en el modo Vista con los dos paneles visibles.

## Modos

### Vista (⌘1)

El documento con formato, actualizado mientras escribes: fórmulas, tablas, notas, citas y código
coloreado. Al copiar una selección, las fórmulas se pegan como texto Unicode legible (`E = mc²`), no como
fragmentos sueltos.

### PDF (⌘2)

![Modo PDF con la línea del cursor marcada](images/pdf.png)

Solo para LaTeX. Compila el documento con el TeX instalado y muestra el resultado exacto:

- **Se recompila solo** un segundo después de que dejes de escribir, sin necesidad de guardar. ⌘B fuerza
  la compilación.
- **Del código al PDF (⌥⌘J):** marca en el PDF lo que corresponde a la línea del cursor. También está en
  el menú contextual del editor, como «Mostrar en el PDF».
- **Del PDF al código:** ⌘-clic en el PDF lleva el editor a esa línea, aunque esté en un fichero incluido.
- **Errores:** sus números de línea salen en rojo en el editor. En la lista de errores, un clic lleva a la
  línea.

Consulta [Modo PDF en detalle](#modo-pdf-en-detalle).

### Texto limpio (⌘3)

![Modo Texto limpio con el editor oculto](images/texto-limpio.png)

El contenido sin marcado, pensado para pegarlo en un correo, un procesador de textos o un formulario:

| Elemento | Resultado |
|---|---|
| Fórmulas | Unicode: `$x^2 \in \mathbb{R}$` pasa a x² ∈ ℝ |
| Tablas | Columnas separadas por tabuladores; se pegan bien en una hoja de cálculo |
| Listas y tareas | `•`, `1.`, `☑` y `☐`, con sangría |
| Enlaces | Texto seguido de la dirección entre paréntesis |
| Notas y citas | Numeradas, con las notas y la bibliografía al final |
| Espacios especiales y ligaduras | Espacios normales y letras sueltas (`ﬁ` pasa a `fi`) |

### Modo oscuro

![Markdown en modo oscuro](images/oscuro.png)

Editor, Vista y Texto limpio siguen la apariencia del sistema. El PDF se muestra tal cual.

## Codificación

La app decide cómo leer el fichero a partir de sus bytes. Si el documento declara una codificación que
no encaja con ellos, mandan los bytes y aparece un aviso.

La Vista corrige estos problemas sin tocar tu texto:

- **Doble codificación:** `á` convertida en &Atilde;&iexcl;, incluso si el daño se repitió varias veces.
- **Mezclas:** bytes sueltos de Windows-1252 dentro de un fichero UTF-8.
- **Acentos descompuestos:** letra y tilde guardadas por separado se unen en un solo carácter.
- **Caracteres invisibles** y controles bidireccionales, que pueden hacer que se lea algo distinto de lo
  que está escrito.

Para llevar esas correcciones al propio texto, pulsa los avisos de la barra inferior y luego «Aplicar al
texto», o usa Edición > Aplicar reparaciones al texto. Se puede deshacer.

### Al guardar

Se guarda en la misma codificación, con los mismos finales de línea y la misma marca BOM.

Si escribes un carácter que no existe en esa codificación (por ejemplo `漢` en un fichero Latin-1),
aparece un aviso y no se guarda. Para resolverlo:

1. Pulsa «Convertir a UTF-8» en el aviso, o usa Edición > Convertir a UTF-8.
2. En un `.tex`, la conversión también cambia `\usepackage[latin1]{inputenc}` a `utf8`, para que TeX lo
   siga leyendo bien.
3. Todo se deshace con un solo ⌘Z.

### Cambiarla a mano

Pulsa el nombre de la codificación en la barra inferior:

| Opción | Qué hace |
|---|---|
| Convertir a ▸ | Guarda a partir de ahora en otra codificación. El texto no cambia |
| Volver a abrir con ▸ | Lee los mismos bytes con otra codificación, para cuando la detección falla. Solo sin cambios pendientes |
| Finales LF, CRLF o CR | Cambia los finales de línea del fichero |
| Marca de orden de bytes (BOM) | La añade o la quita |
| Reparar doble codificación en la vista | Apágalo en documentos que hablan precisamente de ese problema |

### Avisos

| Aviso | Significado |
|---|---|
| «Codificación estimada…» | No había indicios claros. Revisa el texto y usa «Volver a abrir con» si hace falta |
| «El fichero declara … pero está en …» | La declaración era falsa. «Convertir a UTF-8» la corrige |
| «… reparados por doble codificación» | Corregido en la Vista. «Aplicar al texto» lo corrige también en el fichero |
| «… irrecuperables» (&#xFFFD;) | El carácter ya se había perdido en el fichero o la codificación elegida no es la correcta |
| «… no existe en …: así no se puede guardar» | Ver [Al guardar](#al-guardar) |
| «Al guardar cambiarán también partes que no has editado…» | El fichero mezclaba finales de línea o tenía bytes que no eran texto. Al guardar se unifican |
| «No se encuentra: …» | Falta un fichero incluido, una imagen o una bibliografía |
| «… solo visibles en el modo PDF» | Dibujos TikZ o similares: usa ⌘2 |
| «Comandos sin equivalente en la vista rápida…» | Se muestra su texto, pero sin el formato que tendría en TeX |
| «Vista incompleta…» | Las macros se expanden sin fin y la app ha parado. Usa ⌘2 |

## Markdown admitido

- Todo CommonMark, además de tablas, tachado, tareas, notas al pie y enlace automático de
  direcciones completas (`https://…`).
- Bloques destacados: `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` y `[!CAUTION]`.
- Fórmulas con `$…$`, `$$…$$`, `\(…\)`, `\[…\]`, bloques `math` y entornos como `align`. Los importes no
  se confunden con fórmulas: «entre $5 y $10» se queda igual.
- Cabecera YAML, que se muestra como una ficha al principio.
- HTML incrustado, sin scripts.
- Imágenes locales de la carpeta del documento o de su repositorio Git, en los formatos de macOS y
  también en PDF.

Los diagramas Mermaid se muestran como código.

## LaTeX admitido

La Vista interpreta el documento sin ejecutar TeX, así que es inmediata y funciona aunque no lo tengas
instalado.

| Área | Qué entiende |
|---|---|
| Macros | `\newcommand`, `\def`, `\NewDocumentCommand`, entornos propios, `.sty` junto al documento |
| Estructura | Partes, capítulos, secciones, apéndices, índice, numeración y referencias cruzadas |
| Matemáticas | Todo lo que admite KaTeX, con ecuaciones numeradas, `\eqref` y `\ce` |
| Tablas | `tabular`, `tabularx`, `longtable`, `tblr`, `booktabs`, `\multicolumn`, `\multirow` |
| Bibliografía | BibTeX y biblatex, numérica o autor-año, y `thebibliography` |
| Figuras | `\includegraphics` (PDF, PNG, JPEG, SVG, TIFF, HEIC, WebP), subfiguras y pies |
| Bloques | Listas, teoremas, demostraciones, algoritmos, código, citas y marcos de Beamer |
| Otros | `siunitx`, siglas y glosarios, `\enquote`, colores, notas al margen |
| Idiomas | Español, inglés, francés, alemán, portugués, italiano y catalán para «Figura», «Resumen»… |

Un capítulo suelto también se puede abrir. Si empieza por `% !TEX root = ../libro.tex`, usa las macros
del documento principal.

## Modo PDF en detalle

Necesita TeX: lo trae la edición de Galerada con TeX, o se instala aparte. Ver [Instalar TeX](#instalar-tex).

El motor se elige solo: el que indique `% !TEX program = …`; si no, LuaLaTeX cuando hay código Lua,
XeLaTeX cuando se usan `fontspec` o similares, y pdfLaTeX en el resto. BibTeX o Biber y las pasadas
adicionales también son automáticos. La barra inferior muestra el motor usado y los errores, si los hay.

Con cambios sin guardar, TeX compila lo que hay en el editor, no lo que hay en el disco. Un documento
nuevo hay que guardarlo antes: TeX necesita su carpeta para encontrar figuras y bibliografía.

Si la codificación del fichero está mal declarada, se compila una copia corregida.

Los ficheros auxiliares van a `~/Library/Caches/com.descudero.Galerada`, nunca a la carpeta del
documento. Esa caché se puede borrar sin riesgo.

### Instalar TeX

Solo hace falta para el modo PDF, y solo si tu Galerada no lo trae. Lo demás funciona sin instalar nada.

**La edición con TeX no necesita nada más.** Para saber cuál tienes, mira **Galerada > Acerca de Galerada**: la
que lo trae dice «Incluye una copia reducida de TeX Live». Para cambiar de edición, descarga la otra y sustituye
la app.

| Edición con TeX | |
|---|---|
| Qué trae | pdfLaTeX, XeLaTeX, LuaLaTeX, BibTeX, Biber y casi 4.000 paquetes: los de uso general, y las clases de las principales editoriales y de muchas universidades |
| Idiomas | Español, inglés, francés, alemán, italiano, portugués y otros europeos. Chino, japonés y coreano, con XeLaTeX o LuaLaTeX; griego y cirílico, también mejor con ellos |
| Si además tienes tu propio TeX | Usa el tuyo primero, y el suyo cuando al tuyo le falta un paquete o Biber |
| Si no trae un paquete | Descárgalo de [CTAN](https://ctan.org/) y pon sus ficheros junto al documento o en `~/Library/texmf/tex/latex`, o instala MacTeX |

Para la otra edición, sigue estos pasos.

**1. Elige una distribución.** Las dos son gratuitas y piden la contraseña de administrador:

| Distribución | Tamaño | Cuándo conviene |
|---|---|---|
| MacTeX | Varios GB | Si no quieres preocuparte de los paquetes: trae casi todos, y Biber |
| BasicTeX | Unos 400 MB | Si te falta espacio: trae lo básico, y el resto se instala según haga falta |

**2. Instálala,** de una de estas dos formas:

- **Con el instalador:** descarga el `.pkg` de [MacTeX](https://tug.org/mactex/) o el de
  [BasicTeX](https://tug.org/mactex/morepackages.html) y ábrelo.
- **Con [Homebrew](https://brew.sh/es/),** si lo tienes, con una de estas dos órdenes en la app Terminal:

```bash
brew install --cask mactex-no-gui
brew install --cask basictex
```

**3. Compruébalo.** Abre una ventana nueva de Terminal y escribe:

```bash
pdflatex --version
```

Si responde con una versión, vuelve a Galerada y pulsa «Reintentar». Galerada busca TeX en
`/Library/TeX/texbin`, `/opt/homebrew/bin` y `/usr/local/bin`.

### Instalar paquetes que faltan

Con BasicTeX es normal ver «Falta X.sty en tu instalación de TeX». Copia en Terminal las órdenes que
muestra Galerada, por ejemplo:

```bash
sudo tlmgr update --self
sudo tlmgr install multirow
```

La primera pone al día `tlmgr`, el instalador de paquetes, que sin eso puede negarse a instalar nada.

`sudo` pide tu contraseña, porque la carpeta de TeX pertenece al sistema; al escribirla no se ve nada.
Después, pulsa «Reintentar». LaTeX se detiene en el primer paquete que falta, así que puede pedirte otro.

| Situación | Orden |
|---|---|
| El paquete no se llama como el fichero | `tlmgr search --global --file /tikz.sty` dice que está en `pgf` |
| Instalar de una vez los más habituales | `sudo tlmgr install collection-latexrecommended collection-latexextra collection-fontsrecommended` |
| Falta un idioma de `babel` | `sudo tlmgr install collection-langspanish`, o el de tu idioma |
| No tienes contraseña de administrador | `tlmgr init-usertree` una vez, y luego `tlmgr --usermode install multirow` |

### Instalar Biber

Los documentos con `biblatex` hacen la bibliografía con Biber. MacTeX lo trae; BasicTeX, no. Si falta, el
PDF sale sin bibliografía y Galerada lo dice en la lista de errores:

```bash
sudo tlmgr update --self
sudo tlmgr install biber biblatex
```

Los que usan `\bibliography` y `\bibliographystyle` funcionan con BibTeX, que viene en las dos.

## Copiar, exportar e imprimir

| Acción | Atajo | Resultado |
|---|---|---|
| Copiar selección | ⌘C | En la Vista, texto y formato, con fórmulas en Unicode; en el editor, el código |
| Copiar todo el texto limpio | ⇧⌘C | El contenido de ⌘3 completo, sin cambiar de modo |
| Exportar texto limpio | ⇧⌘E | Fichero `.txt` en UTF-8 |
| Exportar copia en UTF-8 | Menú Archivo | El código normalizado: en `.tex`, `\'a` pasa a `á` e `inputenc` a `utf8` |
| Duplicar | ⇧⌘S | Una copia del documento para editar aparte |
| Imprimir o exportar PDF | ⌘P | El panel de la derecha; si está oculto, el código del editor |

La copia en UTF-8 respeta los comentarios, el código literal y las fórmulas.

## Buscar

| Dónde | Cómo |
|---|---|
| Editor | Con el cursor en el editor, ⌘F abre la barra de búsqueda. ⌥⌘F añade reemplazar |
| Vista | Fuera del editor, ⌘F va al campo «Buscar en la vista» de la barra de herramientas. Intro o ⌘G saltan a la siguiente coincidencia y, al llegar al final, se vuelve al principio. No distingue mayúsculas de minúsculas |

⌘E usa la selección como texto de búsqueda y ⌘J lleva a la selección.

## Todos los atajos

| Atajo | Acción | Atajo | Acción |
|---|---|---|---|
| ⌘N | Nuevo archivo Markdown | ⌘1 | Vista |
| ⌥⌘N | Nuevo archivo LaTeX | ⌘2 | PDF |
| ⌘O | Abrir | ⌘3 | Texto limpio |
| ⌘S | Guardar | ⌘4 | Mostrar u ocultar el editor |
| ⇧⌘S | Duplicar | ⌥⌘4 | Mostrar u ocultar la vista previa |
| ⇧⌘E | Exportar texto limpio | ⌃⌘S | Mostrar u ocultar el índice |
| ⇧⌘C | Copiar todo el texto limpio | ⌘B | Compilar |
| ⌘P | Imprimir o exportar PDF | ⌥⌘J | Mostrar en el PDF |
| ⌘F | Buscar | ⌘R | Actualizar |
| ⌥⌘F | Buscar y reemplazar | ⌘+ | Aumentar |
| ⌘G / ⇧⌘G | Siguiente / anterior | ⌘− | Reducir |
| ⌘L | Ir a la línea | ⌘0 | Tamaño real |
| ⌥⎋ | Completar | ⌘? | Este manual |
| ⇧⌘B | Negrita | ⌘I | Cursiva |
| ⌘K | Enlace | | |

## Privacidad y seguridad

- Funciona sin conexión y no envía datos a ningún sitio.
- Las imágenes remotas están bloqueadas, porque descargarlas revela que has abierto el documento. Cuando
  las hay, aparece la casilla «Cargar imágenes remotas» en la barra inferior; vale solo para esa ventana.
- Los scripts de los documentos no se ejecutan nunca, tampoco al actualizar la vista mientras escribes.
- Los enlaces web se abren en el navegador, también los del PDF. Los enlaces a otros `.md` o `.tex` se
  abren en la app, y los demás ficheros solo se señalan en Finder: un enlace nunca ejecuta nada.
- La vista solo muestra imágenes y ficheros incluidos (`\input`, `.bib`, `.sty`, listados) de la carpeta
  del documento o de su repositorio Git, no de otras carpetas de tu disco. Si un documento LaTeX pide otros,
  lo dice en los avisos.
- Al copiar de la vista se copia lo que ves: un documento no puede colar otro texto.
- En modo PDF, TeX no tiene red ni puede lanzar otros programas mediante `\write18`, abrir apps ni escribir fuera de
  la carpeta de compilación del documento. Cada documento tiene sus propias cachés de TeX, que se vacían al
  abrirlo, así que lo que deje uno no afecta a otro. De tu carpeta personal,
  TeX solo lee la carpeta del documento o su repositorio Git, tus paquetes (`~/Library/texmf`) y tus
  fuentes. Sí puede leer otros discos, así que revisa antes los documentos de origen dudoso.
- Las guías del menú Ayuda son de solo lectura. Archivo > Duplicar crea una copia editable.

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| Caracteres raros | En la barra inferior, «Volver a abrir con» y otra codificación |
| «… no existe en …: así no se puede guardar» | Pulsa «Convertir a UTF-8» en el aviso |
| «No se encuentra pdflatex» | No hay TeX: descarga la edición que lo trae o ve a [Instalar TeX](#instalar-tex) |
| «X.sty no está en el TeX que incluye Galerada» | Pon el fichero junto al documento o en `~/Library/texmf/tex/latex`, o instala MacTeX |
| «Falta X.sty en tu instalación de TeX» | Ejecuta las órdenes `tlmgr` que muestra la app y pulsa «Reintentar». Más casos en [Instalar paquetes que faltan](#instalar-paquetes-que-faltan) |
| «Falta Biber…», o el PDF sale sin bibliografía | Ver [Instalar Biber](#instalar-biber) |
| «Guarda el documento para compilarlo» | Un documento nuevo necesita una carpeta: guárdalo con ⌘S |
| «Este fichero es un fragmento sin `\begin{document}`» | Para el PDF, abre el documento principal |
| «La compilación se ha detenido tras 2 minutos» | TeX no terminaba. Mira si hay un bucle en las macros |
| El PDF no encuentra un fichero que sí existe | TeX no lee otras carpetas de tu carpeta personal, tampoco mediante enlaces simbólicos. Pon el fichero en la carpeta del documento o en su repositorio Git; los `.bib` y `.sty` comunes, en `~/Library/texmf` |
| El primer PDF tarda | TeX está generando las fuentes, o macOS está revisando los programas de TeX; ocurre una sola vez |
| Una fórmula aparece como código en rojo | KaTeX no la admite. Pasa el cursor para ver el motivo o usa ⌘2 |
| Falta una imagen EPS | macOS ya no la interpreta. Conviértela a PDF o usa ⌘2 |
| Mientras escribes `\ref{` la Vista muestra «??» | Normal: la llave sin cerrar se come el resto. Se arregla al cerrarla |
