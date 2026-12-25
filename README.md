# Galerada

**Español** · [English](README.en.md)

Editor y visor nativo de macOS para Markdown (`.md`) y LaTeX (`.tex`). Escribes a la izquierda y ves el
resultado compuesto a la derecha, como en una galerada de imprenta. Funciona sin conexión.

> La interfaz sigue el idioma del Mac, español o inglés (en inglés si es otro); **Galerada > Ajustes…**
> permite elegir otro.

![Visión general de Galerada: editor, vista, menús Insertar e Ir a, modos PDF y texto limpio](images/vision-general.png)

- **Editor con vista al lado:** la vista se actualiza mientras escribes y los dos paneles se desplazan
  juntos. Colores, números de línea, buscar y reemplazar, e índice de secciones.
- **Menús Insertar e Ir a,** para los dos formatos. Insertar crea el documento LaTeX o cambia su
  clase; aplica fuente, tamaño, color, títulos, listas, tablas, fórmulas, figuras, código por lenguaje
  o avisos, y añade los `\usepackage` que falten. Ir a salta a secciones, figuras, tablas, fórmulas,
  código, etiquetas o pendientes.
- **LaTeX completo:** autocompletado de comandos, entornos, `\ref` y `\cite`. PDF exacto con TeX, que
  se recompila solo, y SyncTeX en los dos sentidos. Los errores llevan a su línea.
- **Codificación:** UTF-8, UTF-16, Windows-1252, Mac OS Roman y otras. Repara el texto dañado
  (&Atilde;&iexcl; → á) y al guardar respeta la codificación original.
- **Fórmulas que se pueden copiar:** se pegan como Unicode (`E = mc²`), y hay un modo de texto limpio.
- **Segura con ficheros ajenos:** sin scripts ni descargas, y TeX aislado.

## Descargar

Hay dos ediciones de la misma app. Solo cambia si llevan dentro **TeX**, el programa que hace el PDF de LaTeX:

| Edición | Descarga | Instalada | Elígela si… |
|---|---|---|---|
| **[Galerada 2.4 con TeX](https://github.com/d3xcud3r0f/Galerada/releases/download/v2.4/Galerada-2.4-TeX.dmg)** | 553 MB | 1,1 GB | Quieres el PDF de LaTeX **sin instalar nada más** |
| **[Galerada 2.4](https://github.com/d3xcud3r0f/Galerada/releases/download/v2.4/Galerada-2.4.dmg)** | 7 MB | Unos 12 MB | Solo usas Markdown, o ya tienes TeX |

Lo nuevo de cada versión, en [Novedades](CHANGELOG.md); todas las descargas, en
[Releases](https://github.com/d3xcud3r0f/Galerada/releases). Para pasar de una edición a otra, sustituye la app.

| Equipo | Sistema |
|---|---|
| Mac con Apple Silicon (M1 y posteriores) | macOS 15 Sequoia o posterior |
| Mac con Intel | macOS 15 Sequoia a macOS 26 Tahoe, el último que Apple publica para Intel |

### Qué hay que instalar además

| Para usar | Con TeX | Sin TeX |
|---|---|---|
| Markdown, con fórmulas y código en color | Nada más | Nada más |
| La vista de LaTeX y el texto limpio | Nada más | Nada más |
| El **PDF de LaTeX** | Nada más | Una distribución **TeX**, gratuita, que se instala aparte |

La edición con TeX trae pdfLaTeX, XeLaTeX, LuaLaTeX, BibTeX, Biber y casi 4.000 paquetes: los de uso
general, las clases de las principales editoriales (IEEE, Elsevier, Springer, ACM, APA…) y muchas de
universidades, en español, inglés, francés, alemán, italiano, portugués y otros idiomas europeos. Si ya
tienes TeX, Galerada usa el tuyo primero, y el suyo solo cuando al tuyo le falta algo.

Con la edición sin TeX, para el PDF elige una de estas distribuciones:

| Distribución | Tamaño | Qué trae | Cómo se instala |
|---|---|---|---|
| **MacTeX** | Varios GB | Casi todos los paquetes, y Biber | [tug.org/mactex](https://tug.org/mactex/) o `brew install --cask mactex-no-gui` |
| **BasicTeX** | Unos 400 MB | Lo básico: faltarán paquetes en muchos documentos | [tug.org/mactex/morepackages.html](https://tug.org/mactex/morepackages.html) o `brew install --cask basictex` |

Si a un documento le falta un paquete, Galerada dice cuál y cómo conseguirlo. El manual explica
[cómo instalar TeX, los paquetes y Biber](MANUAL.md#instalar-tex) paso a paso.

## Instalar

1. Abre el `.dmg` que hayas descargado y arrastra **Galerada** a la carpeta **Aplicaciones** (el enlace se llama *Applications*).
2. Abre Galerada desde Aplicaciones. La primera vez, macOS la bloquea (ver abajo).

### La primera vez: «No se ha abierto Galerada»

Galerada no está firmada con un certificado de desarrollador de Apple, así que macOS no la abre
directamente la primera vez. Solo hay que autorizarla una vez:

1. Abre Galerada. Cuando macOS avise de que no se ha abierto, pulsa **OK** (no «Trasladar a la
   papelera»).
2. Ve a **Ajustes del Sistema > Privacidad y seguridad**. Al final de la página aparece «Se ha bloqueado
   "Galerada"…»: pulsa **Abrir igualmente** y escribe tu contraseña.
3. Vuelve a abrir Galerada y confirma con **Abrir igualmente**.

Desde la Terminal se consigue lo mismo:

```bash
xattr -dr com.apple.quarantine /Applications/Galerada.app
```

### Comprobar la descarga

Cada versión publica la huella SHA-256 de cada `.dmg`. Debe coincidir con la que da:

```bash
shasum -a 256 ~/Downloads/Galerada-*.dmg
```

## Manual

El **[manual](MANUAL.md)** explica la edición, los modos, el guardado y la codificación, los atajos y los
problemas frecuentes. También se abre desde el menú Ayuda de la app.

## Privacidad

Galerada no envía datos a ningún sitio ni comprueba actualizaciones. Las imágenes remotas de los
documentos están bloqueadas hasta que las permites, y los scripts de los documentos no se ejecutan nunca.

## Problemas y sugerencias

Abre una incidencia en la pestaña [Issues](https://github.com/d3xcud3r0f/Galerada/issues).

## Licencia

Uso gratuito; el código no es público. Ver [LICENSE.md](LICENSE.md). Incluye software de terceros con
sus propias licencias: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
