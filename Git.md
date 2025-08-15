# Guía de Git para Todos los Niveles

Esta guía te ayudará a aprender Git desde cero, con explicaciones sencillas y ejercicios prácticos para cada nivel: Principiante, Intermedio y Avanzado.

---

## Tabla de Contenido

### Nivel Principiante
1. [¿Qué es Git?](#qué-es-git)
2. [Instalación y Configuración Básica](#instalación-y-configuración-básica)
3. [Primeros Comandos](#primeros-comandos)
4. [Ejercicio Nivel Principiante](#ejercicio-nivel-principiante)

### Nivel Intermedio
5. [Ramas (Branches)](#ramas-branches)
6. [Trabajo Colaborativo y Remotos](#trabajo-colaborativo-y-remotos)
7. [Resolución de Conflictos](#resolución-de-conflictos)
8. [Ejercicio Nivel Intermedio](#ejercicio-nivel-intermedio)

### Nivel Avanzado
9. [Rebase, Cherry-pick y Stash](#rebase-cherry-pick-y-stash)
10. [Buenas Prácticas y Consejos](#buenas-prácticas-y-consejos)
11. [Ejercicio Nivel Avanzado](#ejercicio-nivel-avanzado)

---

## Nivel Principiante

### ¿Qué es Git?

Git es un sistema de control de versiones. Permite guardar el historial de cambios de tus archivos y trabajar en equipo sin perder información. Es como una "máquina del tiempo" para tu código.

### Instalación y Configuración Básica

1. Descarga Git desde [git-scm.com](https://git-scm.com/).
2. Instálalo siguiendo las instrucciones para tu sistema operativo.
3. Configura tu nombre y correo (esto aparecerá en tus commits):
	 ```bash
	 git config --global user.name "Tu Nombre"
	 git config --global user.email "tu@email.com"
	 ```

### Primeros Comandos

- **Inicializar un repositorio:**
	```bash
	git init
	```
	Esto crea una carpeta oculta `.git` donde se guarda el historial.
- **Ver el estado de los archivos:**
	```bash
	git status
	```
- **Agregar archivos al área de preparación (staging):**
	```bash
	git add archivo.txt
	```
- **Guardar los cambios (commit):**
	```bash
	git commit -m "Mensaje descriptivo"
	```
- **Ver el historial de commits:**
	```bash
	git log
	```

> **Nota:** Siempre usa mensajes claros en tus commits para saber qué cambiaste.

### Ejercicio Nivel Principiante

1. Crea una carpeta nueva y entra en ella.
2. Inicializa un repositorio Git:
	 ```bash
	 git init
	 ```
3. Crea un archivo llamado `hola.txt` y escribe algo dentro.
4. Agrega el archivo y haz un commit:
	 ```bash
	 git add hola.txt
	 git commit -m "Primer commit"
	 ```
5. Modifica el archivo y haz otro commit. Luego revisa el historial con `git log`.


### Subir un Proyecto Existente a GitHub (sin entrar a la web)

Si ya tienes un proyecto en tu computadora y quieres subirlo a GitHub desde la terminal:

1. Crea un repositorio vacío en GitHub (solo una vez, desde la web).
2. En tu proyecto local, inicializa Git si no lo has hecho:
	```bash
	git init
	```
3. Agrega todos los archivos y haz tu primer commit:
	```bash
	git add .
	git commit -m "Primer commit"
	```
4. Vincula tu repositorio local con el de GitHub (cambia la URL por la de tu repo):
	```bash
	git remote add origin https://github.com/usuario/tu-repo.git
	```
5. Sube tu código a GitHub:
	```bash
	git branch -M main
	git push -u origin main
	```

¡Listo! Tu proyecto ya está en GitHub sin necesidad de entrar a la web para subir archivos.

---

### Crear un Proyecto Nuevo y Vincularlo a GitHub

Si quieres empezar un proyecto desde cero y tenerlo en GitHub:

1. Crea una carpeta nueva y entra en ella:
	```bash
	mkdir mi-proyecto
	cd mi-proyecto
	```
2. Inicializa Git:
	```bash
	git init
	```
3. Crea un archivo (por ejemplo, `README.md`) y agrégalo:
	```bash
	echo "# Mi Proyecto" > README.md
	git add README.md
	git commit -m "Primer commit"
	```
4. Crea un repositorio vacío en GitHub (desde la web) y copia la URL.
5. Vincula tu carpeta local con el repositorio de GitHub:
	```bash
	git remote add origin https://github.com/usuario/mi-proyecto.git
	git branch -M main
	git push -u origin main
	```

Así tu proyecto nuevo queda vinculado y subido a GitHub desde el inicio.

---

## Nivel Intermedio

### Ramas (Branches)

Las ramas permiten trabajar en diferentes versiones del código al mismo tiempo. Por ejemplo, puedes crear una rama para una nueva funcionalidad sin afectar el código principal.

- **Crear una rama nueva:**
	```bash
	git branch mi-rama
	```
- **Cambiar de rama:**
	```bash
	git checkout mi-rama
	```
- **Crear y cambiar de rama en un solo paso:**
	```bash
	git checkout -b nueva-funcionalidad
	```
- **Ver todas las ramas:**
	```bash
	git branch
	```

### Trabajo Colaborativo y Remotos

Un repositorio remoto es una copia de tu proyecto en la nube (por ejemplo, en GitHub).

- **Agregar un repositorio remoto:**
	```bash
	git remote add origin https://github.com/usuario/repositorio.git
	```
- **Enviar tus cambios al remoto:**
	```bash
	git push origin main
	```
- **Obtener cambios del remoto:**
	```bash
	git pull origin main
	```

### Resolución de Conflictos

Cuando dos personas cambian la misma parte de un archivo, Git genera un conflicto. Debes editar el archivo para elegir qué cambios conservar y luego hacer un commit.

> **Consejo:** Lee los mensajes de Git, te dirán dónde está el conflicto.

### Ejercicio Nivel Intermedio

1. Crea una rama llamada `experimento` y cámbiate a ella.
2. Modifica el archivo `hola.txt` y haz un commit.
3. Vuelve a la rama principal (`main` o `master`), haz un cambio diferente en el mismo archivo y haz commit.
4. Intenta fusionar la rama `experimento` con la principal:
	 ```bash
	 git merge experimento
	 ```
5. Si hay conflicto, resuélvelo editando el archivo y haciendo un commit.

¿Pudiste trabajar con ramas y resolver un conflicto?

---

## Nivel Avanzado

### Rebase, Cherry-pick y Stash

- **Rebase:** Permite "reaplicar" tus cambios sobre otra rama, manteniendo un historial más limpio.
	```bash
	git checkout mi-rama
	git rebase main
	```
- **Cherry-pick:** Aplica un commit específico de otra rama en la rama actual.
	```bash
	git cherry-pick <hash-del-commit>
	```
- **Stash:** Guarda cambios temporales sin hacer commit.
	```bash
	git stash
	git stash pop
	```

### Buenas Prácticas y Consejos

- Haz commits pequeños y frecuentes.
- Usa ramas para nuevas funcionalidades o correcciones.
- Escribe mensajes de commit claros y descriptivos.
- Sincroniza seguido con el repositorio remoto para evitar conflictos.
- No subas archivos innecesarios, usa `.gitignore`.

> **Recurso Extra:** Consulta la [documentación oficial de Git](https://git-scm.com/doc) para aprender más.

### Ejercicio Nivel Avanzado

1. Haz un cambio en un archivo, pero antes de hacer commit, usa `git stash` para guardarlo temporalmente. Luego recupéralo con `git stash pop`.
2. Elige un commit antiguo (usa `git log` para ver el hash) y aplícalo en tu rama actual con `git cherry-pick`.
3. Practica un `rebase` entre dos ramas para ver cómo cambia el historial.

¿Lograste usar estas herramientas avanzadas?
