# Lista 2 de Autómatas — LaTeX

Este proyecto contiene el documento `main.tex`. Puedes editarlo con Visual Studio Code (VS Code) y generar un PDF usando LaTeX Workshop.

## 1. Programas necesarios

Instala estos programas antes de empezar:

1. **Git for Windows**: <https://git-scm.com/download/win>. Durante la instalación puedes dejar las opciones predeterminadas.
2. **Visual Studio Code**: <https://code.visualstudio.com/>.
3. **MiKTeX**: <https://miktex.org/download>. Es la distribución de LaTeX recomendada para Windows. Durante la instalación, permite que MiKTeX instale paquetes faltantes cuando los solicite.

Después de instalar Git, cierra y vuelve a abrir VS Code para que reconozca el programa.

## 2. Extensiones de VS Code

En VS Code, abre **Extensiones** desde la barra lateral (o presiona `Ctrl+Shift+X`) y busca e instala:

- **LaTeX Workshop** (`James-Yu.latex-workshop`): compilar el documento, ver el PDF y actualizarlo al guardar cambios.
- **Spanish - Code Spell Checker** (`streetsidesoftware.code-spell-checker-spanish`): revisión opcional de ortografía en español.

Para administrar el código con Git puedes usar la vista **Control de código fuente** que ya incluye VS Code; no hace falta instalar otra extensión.

## 3. Descargar el proyecto por primera vez

La primera vez se debe **clonar** el repositorio. Clonar descarga los archivos y prepara la conexión con Git; `pull` se usa después para traer cambios nuevos.

1. Pide al responsable del proyecto la URL del repositorio. Se verá parecida a `https://github.com/usuario/nombre-del-repositorio.git`.
2. En VS Code abre la paleta de comandos con `Ctrl+Shift+P`.
3. Escribe y selecciona **Git: Clone**.
4. Pega la URL del repositorio y presiona `Enter`.
5. Elige una carpeta de tu computadora donde guardar el proyecto.
6. Cuando termine, selecciona **Open** o **Abrir** para abrir la carpeta clonada en VS Code.
7. Si el repositorio es privado, inicia sesión o autoriza VS Code cuando lo solicite.

> No descargues el proyecto como ZIP si vas a colaborar con Git: un ZIP no conserva la conexión necesaria para hacer `pull` y `push`.

## 4. Configurar tu nombre y correo de Git

Git guarda quién realizó cada cambio. Esta configuración se hace una sola vez en cada computadora:

1. En VS Code abre **Terminal > Nuevo terminal**.
2. Ejecuta los siguientes comandos, sustituyendo los valores por tu nombre y el correo asociado a tu cuenta de GitHub (o el que use el equipo):

   ```powershell
   git config --global user.name "Tu Nombre"
   git config --global user.email "tu-correo@ejemplo.com"
   ```

3. Comprueba la configuración:

   ```powershell
   git config --global --list
   ```

Esto configura la identidad de los cambios; no inicia sesión ni concede acceso al repositorio. Para un repositorio privado, también necesitarás autorización de su responsable.

## 5. Traer cambios antes de trabajar

Antes de editar, abre la carpeta clonada en VS Code y actualiza tu copia:

1. Selecciona **Control de código fuente** en la barra lateral.
2. Abre el menú `...` y selecciona **Pull** (o **Pull from...** y la rama principal, normalmente `main`).
3. También puedes pulsar el botón **Sincronizar cambios** si aparece. Si VS Code pregunta si quieres descargar y luego subir cambios, confirma la descarga cuando todavía no tengas cambios locales que subir.

La primera descarga se hizo con **Git: Clone**. En adelante, **Pull** trae los cambios que otras personas ya subieron al repositorio.

## 6. Editar y compilar el documento

1. Abre `main.tex` desde el explorador de archivos de VS Code.
2. Edita el texto de los ejercicios y guarda con `Ctrl+S`.
3. Para generar el PDF, usa el botón **Build LaTeX project** (icono de compilación) de LaTeX Workshop, o abre la paleta con `Ctrl+Shift+P` y ejecuta **LaTeX Workshop: Build LaTeX project**.
4. Para abrir el PDF, ejecuta **LaTeX Workshop: View LaTeX PDF** desde la paleta de comandos.

El archivo de entrada es `main.tex`. LaTeX Workshop suele guardar el PDF y los archivos temporales de compilación en la misma carpeta. Los archivos temporales como `.log` están excluidos de Git.

## 7. Guardar y compartir tus cambios desde VS Code

Git distingue entre **guardar** un archivo y **compartir** un cambio: `Ctrl+S` solo lo guarda en tu computadora. Para compartirlo, crea un commit y súbelo:

1. Revisa y guarda los archivos que modificaste (`Ctrl+S`).
2. Abre **Control de código fuente**. Revisa la lista de cambios y selecciona un archivo para inspeccionar sus diferencias.
3. Pulsa `+` junto a los archivos que quieras incluir para **preparar** los cambios. Puedes usar el `+` de **Cambios** para preparar todos.
4. Escribe un mensaje breve que describa el cambio, por ejemplo `Completa ejercicio 1`.
5. Pulsa **Commit** (o el icono de marca de verificación).
6. Pulsa **Sincronizar cambios** o abre `...` y selecciona **Push** para subir el commit.
7. Si VS Code pide publicar una rama nueva, confirma solo si el equipo está trabajando en esa rama y sigue las instrucciones acordadas.

Un **commit** es un punto guardado en el historial local; **Push** lo comparte con el repositorio. Después de subir tus cambios, avisa al equipo si necesitan revisarlos o integrarlos.

### Si aparece un conflicto

Un conflicto significa que tú y otra persona modificaron la misma parte del documento. No descartes ni sobrescribas cambios a ciegas:

1. Guarda una copia de tu trabajo si no estás seguro.
2. En el archivo afectado, VS Code mostrará las secciones en conflicto y opciones como **Accept Current Change**, **Accept Incoming Change** y **Accept Both Changes**.
3. Compara ambas versiones, conserva el contenido correcto y elimina los marcadores de conflicto (`<<<<<<<`, `=======`, `>>>>>>>`).
4. Guarda el archivo, compílalo para verificarlo y luego prepara y confirma la resolución.

Si no sabes qué versión conservar, consulta al equipo antes de continuar.

## Flujo recomendado

**Al empezar:** Pull → editar y guardar → compilar y revisar el PDF.  
**Al terminar:** revisar cambios → preparar archivos → Commit → Push/Sincronizar.