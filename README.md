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

## 5. Flujo de trabajo para contribuyentes

Cada contribuyente debe trabajar en su propia rama y no hacer commits directamente en `main`. Así, el propietario puede revisar los cambios antes de integrarlos.

### Opción A: trabajar desde VS Code

#### Crear una rama desde `main`

1. Abre **Control de código fuente** y confirma que no tengas cambios sin guardar o sin commit.
2. Cambia a la rama `main`: haz clic en el nombre de la rama en la esquina inferior izquierda y selecciona `main`. Si no aparece, usa `Ctrl+Shift+P` → **Git: Checkout to...** → `main`.
3. Trae la versión más reciente de `main`: abre `...` en **Control de código fuente** y selecciona **Pull**.
4. Vuelve a hacer clic en el nombre de la rama y selecciona **Create new branch...**.
5. Escribe un nombre descriptivo, por ejemplo `ejercicio-1-ana` o `correccion-notacion`. Esta rama se crea a partir de la rama actual (`main`).

#### Editar, hacer commits y subir la rama

1. Edita `main.tex`, guarda con `Ctrl+S` y compílalo (consulta [Editar y compilar](#6-editar-y-compilar-el-documento)).
2. En **Control de código fuente**, revisa los archivos modificados y sus diferencias.
3. Pulsa `+` junto a los archivos que quieras incluir (o el `+` junto a **Cambios** para preparar todos).
4. Escribe un mensaje breve, por ejemplo `Completa ejercicio 1`, y pulsa **Commit** (marca de verificación). Un commit guarda un conjunto de cambios en el historial local.
5. Puedes repetir los pasos anteriores para hacer varios commits en la misma rama.
6. Para subir la rama por primera vez, selecciona **Publish Branch** si aparece. En otras versiones, abre `...` y selecciona **Push**. Autoriza VS Code si lo solicita.
7. Cuando termines, crea un **Pull Request** en GitHub desde tu rama hacia `main`. En el Pull Request describe qué cambiaste y solicita revisión al propietario. No integres tu rama directamente en `main`.

Para posteriores cambios, vuelve a la misma rama, crea commits y usa **Push**. El Pull Request se actualizará con esos commits.

### Opción B: trabajar desde la consola

Abre **Terminal > Nuevo terminal** en VS Code. Los comandos siguientes asumen que la rama principal se llama `main` y que ya clonaste el repositorio.

#### Crear una rama nueva desde `main`

```powershell
git switch main
git pull origin main
git switch -c ejercicio-1-ana
```

Usa un nombre único y descriptivo en lugar de `ejercicio-1-ana`. `git pull` actualiza tu rama local `main`; `git switch -c` crea y cambia a tu rama de trabajo.

#### Guardar commits y subir la rama

Después de editar `main.tex`, compílalo y revisa el resultado. Luego ejecuta:

```powershell
git status
git add main.tex
git commit -m "Completa ejercicio 1"
git push -u origin ejercicio-1-ana
```

`git add` prepara el archivo, `git commit` guarda el cambio localmente y `git push` lo sube al repositorio. Para subir commits posteriores hechos en esa misma rama:

```powershell
git add main.tex
git commit -m "Corrige solución del ejercicio 1"
git push
```

Al terminar, crea un Pull Request en GitHub con `ejercicio-1-ana` como rama de origen y `main` como destino, y solicita la revisión del propietario.

## 6. Editar y compilar el documento

1. Abre `main.tex` desde el explorador de archivos de VS Code.
2. Edita el texto de los ejercicios y guarda con `Ctrl+S`.
3. Para generar el PDF, usa **Build LaTeX project** (icono de compilación) de LaTeX Workshop, o abre la paleta con `Ctrl+Shift+P` y ejecuta **LaTeX Workshop: Build LaTeX project**.
4. Para abrir el PDF, ejecuta **LaTeX Workshop: View LaTeX PDF** desde la paleta.

El archivo de entrada es `main.tex`. LaTeX Workshop suele guardar el PDF y los archivos temporales de compilación en la misma carpeta. Los archivos temporales como `.log` están excluidos de Git.

## 7. Instrucciones para el propietario: revisar e integrar cambios

El propietario revisa cada Pull Request y decide cuándo integrarlo en `main`. Se recomienda hacerlo desde GitHub, donde quedan registradas la revisión y la conversación.

### Opción recomendada: integrar el Pull Request en GitHub

1. Abre el Pull Request y confirma que su rama de destino sea `main`.
2. Revisa la descripción y los cambios. Comprueba que el documento compile; pide correcciones si hace falta.
3. Si los cambios son adecuados y no hay conflictos, pulsa **Merge pull request** y confirma **Confirm merge**. Si el equipo utiliza otra estrategia de merge, sigue la acordada.
4. Cuando la integración termine, puedes seleccionar **Delete branch** en GitHub para borrar la rama ya integrada.
5. En tu computadora, actualiza tu copia local de `main` antes de seguir trabajando:

   ```powershell
   git switch main
   git pull origin main
   ```

### Alternativa: integrar desde VS Code

Usa esta opción únicamente si tienes permiso para subir cambios a `main` y el equipo permite integrar sin Pull Request. Si `main` está protegida, usa el método de GitHub.

1. Asegúrate de que no haya cambios locales pendientes. En **Control de código fuente**, selecciona `...` → **Fetch** para consultar las ramas remotas.
2. Cambia a `main` desde el selector de ramas y selecciona **Pull** para actualizarla.
3. Abre `Ctrl+Shift+P` → **Git: Merge Branch...** y selecciona la rama remota que quieres integrar, por ejemplo `origin/ejercicio-1-ana`.
4. Revisa el resultado y compila `main.tex`.
5. En **Control de código fuente**, confirma el merge si VS Code lo solicita; después usa **Push** para subir `main`.

### Alternativa: integrar desde la consola

Ejecuta estos comandos desde la carpeta del proyecto. Sustituye el nombre de rama por el que se revisó:

```powershell
git status
git fetch origin
git switch main
git pull --ff-only origin main
git merge --no-ff origin/ejercicio-1-ana
```

Revisa y compila `main.tex`. Si todo está correcto, sube `main`:

```powershell
git push origin main
```

No uses este método si la rama principal está protegida o si el equipo exige Pull Requests; en ese caso, integra desde el Pull Request en GitHub.

## 8. Si aparece un conflicto

Un conflicto significa que se modificó la misma parte del documento de maneras incompatibles. No descartes ni sobrescribas cambios a ciegas:

1. Guarda una copia del trabajo si no estás seguro de cómo resolverlo.
2. En VS Code, abre el archivo afectado y compara las secciones marcadas. Las opciones **Accept Current Change**, **Accept Incoming Change** y **Accept Both Changes** eligen qué versión conservar; no selecciones una sin revisar el contenido.
3. Conserva el contenido correcto, elimina los marcadores `<<<<<<<`, `=======` y `>>>>>>>`, y guarda.
4. Compila el documento. Si estabas haciendo un merge desde la consola, ejecuta `git add main.tex` y `git commit` para completar la resolución. Luego sube los cambios con `git push`.

Si no sabes qué versión conservar, consulta al propietario antes de continuar.

## Flujo resumido

- **Contribuyente:** actualizar `main` → crear rama propia → editar y compilar → hacer commits → subir la rama → abrir Pull Request.
- **Propietario:** revisar Pull Request → integrar en `main` → avisar al equipo para que actualice su copia.