# Lista 2 de Autómatas — LaTeX

Este proyecto contiene el documento `main.tex`. Puedes editarlo con Visual Studio Code (VS Code) y generar un PDF usando LaTeX Workshop.

## 6. Guía rápida y ejemplos prácticos de Git

### Conceptos básicos: `git merge` vs `git pull`

Para entender cómo se mueven los cambios entre ramas y GitHub, conviene distinguir estos dos comandos:

- **`git merge` (fusionar ramas):** Une los cambios e historial de una rama dentro de la rama en la que estás parado actualmente. Por ejemplo, si estás en `main` y ejecutas `git merge ejercicio-1-ana`, los cambios de esa rama se integran en `main`.
- **`git pull` (descargar y fusionar):** Actualiza tu rama local con los cambios más recientes que están en GitHub. Internamente ejecuta dos pasos seguidos:
  1. `git fetch`: descarga los cambios nuevos del repositorio remoto sin modificar tus archivos locales.
  2. `git merge`: fusiona esos cambios descargados en tu rama activa.

> **En resumen:** Usa `git pull` para traer a tu computadora lo que otros subieron a GitHub, y `git merge` (o un Pull Request) para juntar el trabajo de dos ramas distintas.

---

### Ejemplo 1: Luis y Pedro colaborando en `main.tex`

Imagina que **Luis** y **Pedro** van a resolver distintos ejercicios de la lista en el mismo archivo `main.tex` sin estorbarse entre ellos:

1. **Cada quien trabaja en su propia rama:**
   - **Luis** crea su rama `luis` desde `main` y resuelve el **Ejercicio 1** en `main.tex`. Hace su commit y sube su rama a GitHub (`git push -u origin luis`).
   - **Pedro** crea su rama `pedro` desde `main` y resuelve el **Ejercicio 2** en `main.tex`. Hace su commit y sube su rama a GitHub (`git push -u origin pedro`).

2. **Integración al `main` (el primer cambio):**
   - **Luis** abre un Pull Request en GitHub de `luis` hacia `main`. El propietario lo revisa y lo fusiona (**Merge**).
   - Ahora `main` en GitHub tiene el **Ejercicio 1**, pero la rama `pedro` todavía no lo tiene.

3. **Pedro actualiza su trabajo antes de integrar (uso de `pull` y `merge`):**
   - Para asegurarse de que su solución convive bien con lo que ya hizo Luis, **Pedro** actualiza su copia local de `main` y trae esos cambios a su rama:
     ```powershell
     git switch main
     git pull origin main      # Descarga el Ejercicio 1 que ya está en main
     git switch pedro
     git merge main            # Fusiona el Ejercicio 1 dentro de la rama pedro
     ```
   - Ahora el archivo `main.tex` en la rama `pedro` tiene **ambos ejercicios** (el 1 de Luis y el 2 de Pedro). Si ambos editaron la misma línea, Git avisará para resolver el conflicto antes de continuar.

4. **Integración final al `main`:**
   - **Pedro** sube su rama actualizada (`git push`) y crea su Pull Request de `pedro` hacia `main`.
   - El propietario revisa y aprueba el Pull Request (**Merge**). ¡Listo! `main` contiene el trabajo completo de ambos.

---

### Ejemplo 2: Control sobre tu propia rama (regresar a una "fotografía" anterior)

Cada `commit` funciona como una fotografía del proyecto en un momento exacto. Si te equivocas en tu rama (por ejemplo, borras una sección por error o el documento deja de compilar), puedes volver atrás según lo que necesites:

#### Caso A: Aún NO has hecho `commit` (descartar cambios recientes)

Imagina que **Luis** está en su rama `luis`, modifica `main.tex` y rompe el código LaTeX, pero todavía no guarda un commit:

- **Desde VS Code:** En **Control de código fuente**, pasa el cursor sobre `main.tex` y pulsa el icono de flecha curva (**Descartar cambios**).
- **Desde la consola:**
  ```powershell
  git restore main.tex
  ```
  Esto devuelve `main.tex` exactamente al estado de su último commit.

#### Caso B: Ya hiciste `commit` del error (volver a una fotografía pasada)

Imagina que **Luis** hizo un commit llamado `"Agrega demostración"`, pero luego nota que la demostración está mal y quiere regresar al commit anterior (`"Completa ejercicio 1"`):

1. **Revisa el historial de fotografías (commits):**

   ```powershell
   git log --oneline
   ```

   Verás una lista con los códigos cortos (hash) de cada commit, de más reciente a más antiguo:

   ```text
   a1b2c3d (HEAD -> luis) Agrega demostración
   9f8e7d6 Completa ejercicio 1
   ```

2. **Elige cómo regresar (seguro vs. borrado):**
   - **Opción 1: Crear un commit nuevo que deshaga el error (Recomendada si ya hiciste `push`):**

     ```powershell
     git revert a1b2c3d
     ```

     Git crea una nueva fotografía que anula los cambios de `a1b2c3d` sin borrar el historial. Luego solo subes con `git push`.

   - **Opción 2: Mover tu rama literalmente al commit anterior (Solo si aún NO haces `push`):**
     ```powershell
     git reset --hard 9f8e7d6
     ```
     > **Advertencia:** `--hard` borra permanentemente los cambios hechos después de `9f8e7d6` y reescribe el historial. Úsalo únicamente en tu rama local antes de subirla a GitHub.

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
