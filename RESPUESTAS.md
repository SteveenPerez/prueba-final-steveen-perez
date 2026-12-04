# Respuestas de Evaluación Final

## a. ¿Qué diferencia hay entre fork, clone y rama?
- **Fork:** Es una copia independiente de un repositorio ajeno dentro de mi propia cuenta de GitHub, usada para proponer cambios a proyectos externos sin tener permisos directos.
- **Clone:** Es la descarga de un repositorio remoto de GitHub hacia mi computador local, conservando todo su historial de commits y conexiones remotas.
- **Rama (branch):** Es una línea paralela de desarrollo dentro del mismo repositorio que permite crear funcionalidades o corregir errores sin afectar el código estable de `main`.

## b. ¿Cuándo se usa `git revert` y cuándo `git reset --soft`?
- **`git revert`:** Se usa cuando el commit erróneo **ya se subió a GitHub (`push`)** o se comparte con el equipo, porque crea un commit nuevo que deshace los cambios sin borrar ni reescribir el historial público.
- **`git reset --soft`:** Se usa **únicamente en local** (antes de hacer `push`) cuando quiero deshacer uno o varios commits para corregir su mensaje o agruparlos, manteniendo intactos mis archivos modificados en el área de preparación (*staging*).

## c. Si un proyecto está en la versión `1.2.0`, ¿qué versión sigue si se agrega una funcionalidad? ¿Y si se corrige un error?
Según el Versionamiento Semántico (`MAJOR.MINOR.PATCH`):
- Si se **agrega una funcionalidad** compatible hacia atrás, aumenta el número menor (`MINOR`) y el parche vuelve a cero: **`1.3.0`**.
- Si se **corrige un error** (`bug fix`) sin añadir funciones nuevas, aumenta el número de parche (`PATCH`): **`1.2.1`**.

## d. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?
Un **Pull Request (PR)** sirve para solicitar la integración de los cambios de una rama hacia otra (por ejemplo, hacia `main`), mostrando exactamente qué líneas se agregaron o borraron. Debe revisarlo otra persona para detectar errores lógicos, verificar que se cumpla el estándar de codificación (`ESTANDAR.md`) y asegurar la calidad antes de que el código llegue a producción.

## e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?
No se deben subir archivos con **información sensible** (como `.env` con contraseñas, tokens o llaves de base de datos), **dependencias pesadas generadas automáticamente** (como `node_modules/` o `vendor/`) ni **archivos temporales del sistema operativo**. Se evita listando sus nombres o extensiones dentro del archivo **`.gitignore`** en la raíz del proyecto.