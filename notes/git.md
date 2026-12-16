# Git notes

## Idea general

Mis cambios pasan por cuatro lugares:

1. **Mi carpeta:** donde edito los archivos.
2. **La caja (staging):** donde dejo lo que quiero guardar en el próximo commit.
3. **El historial local:** donde quedan guardados mis commits, solo en mi Mac.
4. **GitHub:** donde subo mis commits para respaldarlos.

## Qué es un commit

Un commit es una «foto» de todo mi proyecto en un momento dado, guardada de forma permanente en el historial. Cada commit tiene:

- Un identificador único (el código corto que se ve en `git log --oneline`).
- Un mensaje que explica qué cambió.
- Autor y fecha.
- Un enlace al commit anterior, por eso el historial es una cadena y puedo volver a cualquier punto.

Es como una partida guardada de un videojuego.

## Comandos

- `git clone <url>`: descarga un repositorio de GitHub a mi Mac y lo deja conectado con el original (origin).
- `git status`: me dice cómo está mi proyecto: qué archivos cambiaron y cuáles están en la caja. No modifica nada.
- `git add .`: mueve a la caja todos los cambios de la carpeta actual. Todavía no guarda nada en el historial.
- `git commit -m "mensaje"`: toma la «foto» con lo que hay en la caja y la guarda en mi historial local, con un mensaje que explica el cambio.
- `git branch -M main`: renombra la rama actual como `main`. Una rama es una línea de historial del proyecto.
- `git push -u origin main`: sube mis commits a GitHub. El `-u` enlaza mi rama local con la de GitHub, y solo hace falta la primera vez.
- `git push`: sube mis commits a GitHub (después de la primera vez).
- `git log --oneline`: muestra mis commits, uno por línea, con su código corto y su mensaje.
- `git diff`: muestra los cambios que hice en mis archivos y todavía no están en la caja.
- `git diff --staged`: muestra lo que ya está en la caja, o sea, lo que va a entrar en el próximo commit. Es mi última revisión antes de hacer commit.
- `git rm -r --cached carpeta`: deja de rastrear una carpeta con Git, sin borrarla de mi Mac.

## Archivo .gitignore

Es un archivo de texto con la lista de cosas que Git debe ignorar: configuración del editor (como `.idea/`), archivos generados al compilar (como `target/`) y secretos (como contraseñas o archivos `.env`). Solo evita que se agreguen archivos nuevos; los que ya se subieron hay que sacarlos del seguimiento con `git rm --cached`.

## Flujo básico

1. Edito mis archivos.
2. `git status` para ver qué cambió.
3. `git add .` para pasar los cambios a la caja.
4. `git diff --staged` para revisar lo que voy a guardar.
5. `git commit -m "mensaje claro"` para guardar la foto.
6. `git push` para subirla a GitHub.