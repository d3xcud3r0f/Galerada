# Novedades de Galerada

**Español** · [English](CHANGELOG.en.md)

Lo nuevo en cada versión, de la más reciente a la primera. La última se descarga desde el [README](README.md#descargar), y todas en [Releases](https://github.com/d3xcud3r0f/Galerada/releases).

## 2.4 · 25 de diciembre de 2026

- Nueva edición con TeX incluido: hace el PDF de LaTeX sin instalar nada más. Trae pdfLaTeX, XeLaTeX, LuaLaTeX, BibTeX, Biber y casi 4.000 paquetes, con las clases de IEEE, Elsevier, Springer, ACM y APA. La edición de siempre sigue disponible.
- Si ya tienes TeX, esa edición usa el tuyo primero, y el suyo cuando al tuyo le falta un paquete o Biber.
- La app ya no contiene rutas del Mac en el que se compiló.

## 2.3 · 25 de diciembre de 2026

- Autocompletado en Markdown: lenguajes de los bloques de código, bloques destacados, enlaces a títulos, ficheros e imágenes de la carpeta del documento, notas al pie y comandos de LaTeX en las fórmulas.
- Si falta Biber, la app lo dice, con la orden para instalarlo. Antes, el PDF salía sin bibliografía y sin explicación.
- Cuando falta un paquete de TeX, las órdenes que muestra la app ponen antes al día `tlmgr`, que si no se negaba a instalarlo.
- El manual explica paso a paso cómo instalar TeX, los paquetes que falten y Biber.
- En el menú Archivo, **Nuevo archivo Markdown** y **Nuevo archivo LaTeX** dicen qué crea cada uno.

## 2.2 · 24 de diciembre de 2026

- Seguridad: cada documento LaTeX compila con sus propias cachés de TeX, que se vacían al abrirlo. Lo que deje uno no afecta a otro.
- TeX ya no lee toda tu carpeta personal: solo la carpeta del documento o su repositorio Git, `~/Library/texmf` y tus fuentes. Si un documento usa ficheros de otra carpeta, muévelos a una de esas.
- TeX no puede abrir ni controlar otras apps.
- Los enlaces del PDF siguen las mismas reglas que los de la vista: web y correo se abren fuera, los `.md` y `.tex` en la app, y el resto de ficheros solo se señalan en Finder.
- La vista solo muestra imágenes y ficheros incluidos (`\input`, `.bib`, `.sty`) de la carpeta del documento o de su repositorio Git.
- Al copiar de la vista se copia lo que ves: un documento no puede colar otro texto ni imágenes remotas.
- El límite de tamaño de los ficheros que incluye un documento vale también a través de enlaces simbólicos.

## 2.1 · 24 de diciembre de 2026

- La interfaz, en español y en inglés: sigue el idioma del Mac (en inglés si es otro), y **Galerada > Ajustes…** permite elegir otro. Los textos de ejemplo de Insertar y la plantilla LaTeX siguen el idioma elegido.
- Singular y plural correctos: «1 palabra», «1 aviso».
- Los nombres de las fuentes no se traducen: Roman, Sans Serif, Monospaced.
- Los bloques de código LaTeX aceptan las letras acentuadas del francés y las comillas « ».
- La app lleva el manual en los dos idiomas, y el menú Ayuda abre el del idioma de la interfaz.

## 2.0 · 23 de diciembre de 2026

- Primera versión pública, para Apple Silicon e Intel, con la interfaz en español.
