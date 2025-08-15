# Guía Básica de .gitignore

El archivo `.gitignore` le dice a Git qué archivos o carpetas debe ignorar, es decir, cuáles no debe subir al repositorio. Esto es útil para no compartir archivos temporales, configuraciones personales o archivos grandes que no son necesarios para otros.

---

## ¿Por qué usar .gitignore?

- Evita subir archivos innecesarios o privados (por ejemplo, contraseñas, configuraciones locales).
- Mantiene tu repositorio limpio y profesional.
- Reduce el tamaño del repositorio.

---

## ¿Cómo funciona?

1. Crea un archivo llamado `.gitignore` en la raíz de tu proyecto.
2. Escribe en él los nombres o patrones de los archivos/carpetas que quieres ignorar, uno por línea.
3. Git no subirá ni mostrará cambios en esos archivos.

---

## Ejemplos Comunes

Ignorar todos los archivos `.log`:
```
*.log
```

Ignorar una carpeta llamada `node_modules`:
```
node_modules/
```

Ignorar archivos de configuración personal:
```
.env
config.local.json
```

Ignorar todo el contenido de una carpeta `temp`:
```
temp/
```

---

## Buenas Prácticas

- Crea el `.gitignore` antes de hacer tu primer commit.
- Si ya subiste archivos que quieres ignorar, primero elimínalos del repositorio con:
	```bash
	git rm --cached archivo_o_carpeta
	```
- Usa plantillas según el lenguaje o framework (por ejemplo, busca "Node gitignore" o "Python gitignore").
- No ignores archivos importantes para el funcionamiento del proyecto.

---

## Recursos Útiles

- [Documentación oficial de .gitignore](https://git-scm.com/docs/gitignore)
- [Plantillas de .gitignore para muchos lenguajes](https://github.com/github/gitignore)

---

Ahora ya sabes cómo funciona `.gitignore` y por qué es importante en tus proyectos con Git. ¡Úsalo siempre para mantener tu código limpio y seguro!
