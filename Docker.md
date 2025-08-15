---
# Guía de Docker para Todos los Niveles

Esta guía está pensada para acompañarte desde tus primeros pasos con Docker hasta conceptos y prácticas avanzadas. Está dividida en tres niveles: Principiante, Intermedio y Avanzado.

---

## Tabla de Contenido

### Nivel Principiante
1. [¿Qué es Docker?](#qué-es-docker)
2. [Instalación y Primeros Pasos](#instalación-y-primeros-pasos)
3. [Comandos Básicos](#comandos-básicos)

### Nivel Intermedio
4. [Imágenes y Contenedores](#imágenes-y-contenedores)
5. [Gestión de Volúmenes](#gestión-de-volúmenes)
6. [Redes en Docker](#redes-en-docker)

### Nivel Avanzado
7. [Dockerfile: Crear Imágenes Propias](#dockerfile-crear-imágenes-propias)
8. [Docker Compose: Orquestación](#docker-compose-orquestación)
9. [Buenas Prácticas y Consejos](#buenas-prácticas-y-consejos)

---

## Nivel Principiante

### ¿Qué es Docker?

Docker es una plataforma que te permite crear, ejecutar y gestionar aplicaciones dentro de contenedores. Un contenedor es como una "caja" que incluye todo lo necesario para que tu aplicación funcione, sin importar el sistema operativo.

> **Nota:** No necesitas ser experto en sistemas para empezar a usar Docker.

### Instalación y Primeros Pasos

1. Descarga Docker Desktop desde [docker.com](https://www.docker.com/products/docker-desktop/).
2. Instálalo siguiendo las instrucciones para tu sistema operativo.
3. Abre una terminal y ejecuta:

```bash
docker run hello-world
```
Esto descargará y ejecutará una imagen de prueba para verificar que Docker funciona correctamente.

> **Advertencia:** Si ves un error, revisa que Docker esté iniciado y que tu usuario tenga permisos para usar Docker.

### Comandos Básicos

Estos son los comandos más usados al comenzar:

- **Verifica la versión de Docker instalada:**
  ```bash
  docker --version
  ```
- **Listar imágenes descargadas:**
  ```bash
  docker images
  ```
- **Listar contenedores activos:**
  ```bash
  docker ps
  ```
- **Listar todos los contenedores (activos y detenidos):**
  ```bash
  docker ps -a
  ```
- **Ejecutar una terminal interactiva de Ubuntu:**
  ```bash
  docker run -it ubuntu
  ```
  Esto abrirá una terminal dentro de un contenedor Ubuntu.

> **Consejo:** Usa `Ctrl+C` para salir de la terminal del contenedor.

---

### Ejercicio Nivel Principiante

Pon en práctica lo aprendido:

1. Verifica que Docker está instalado ejecutando:
  ```bash
  docker --version
  ```
2. Ejecuta el contenedor de prueba:
  ```bash
  docker run hello-world
  ```
3. Abre una terminal de Ubuntu en un contenedor y escribe `ls` para ver los archivos:
  ```bash
  docker run -it ubuntu
  ```
  Dentro del contenedor, ejecuta:
  ```bash
  ls
  ```
  Luego escribe `exit` para salir.

¿Qué observaste? ¿El entorno es diferente al de tu sistema?

---

## Nivel Intermedio

### Imágenes y Contenedores

- **Descargar una imagen sin ejecutarla:**
  ```bash
  docker pull nginx
  ```
- **Eliminar una imagen:**
  ```bash
  docker rmi ubuntu
  ```
- **Detener un contenedor:**
  ```bash
  docker stop [nombre_o_id_contenedor]
  ```
- **Eliminar un contenedor:**
  ```bash
  docker rm [nombre_o_id_contenedor]
  ```

> **Nota:** Puedes ver el nombre o ID de los contenedores con `docker ps -a`.

### Gestión de Volúmenes

Los volúmenes permiten guardar datos fuera del contenedor, así no se pierden si el contenedor se elimina.

- **Crear y usar un volumen:**
  ```bash
  docker volume create mis-datos
  docker run -it -v mis-datos:/data ubuntu
  ```
- **Montar una carpeta local en el contenedor:**
  ```bash
  docker run -it -v $(pwd)/carpeta-local:/data ubuntu
  ```

> **Advertencia:** En Windows, usa la ruta completa, por ejemplo: `C:/ruta/carpeta-local:/data`

### Redes en Docker

Permiten que los contenedores se comuniquen entre sí.

- **Ver redes disponibles:**
  ```bash
  docker network ls
  ```
- **Crear una red personalizada:**
  ```bash
  docker network create mi-red
  ```
- **Conectar un contenedor a una red:**
  ```bash
  docker run -it --network=mi-red ubuntu
  ```

---

### Ejercicio Nivel Intermedio

Pon a prueba tus conocimientos:

1. Descarga la imagen de nginx y verifica que aparece en la lista de imágenes:
  ```bash
  docker pull nginx
  docker images
  ```
2. Crea un volumen y úsalo en un contenedor Ubuntu. Dentro del contenedor, crea un archivo en `/data`:
  ```bash
  docker volume create mis-datos
  docker run -it -v mis-datos:/data ubuntu
  ```
  Dentro del contenedor, ejecuta:
  ```bash
  echo "Hola Docker" > /data/saludo.txt
  exit
  ```
  Luego, inicia otro contenedor con el mismo volumen y verifica que el archivo sigue ahí:
  ```bash
  docker run -it -v mis-datos:/data ubuntu
  cat /data/saludo.txt
  ```
3. Crea una red personalizada y conecta dos contenedores a ella:
  ```bash
  docker network create mi-red
  docker run -it --name cont1 --network=mi-red ubuntu
  # En otra terminal:
  docker run -it --name cont2 --network=mi-red ubuntu
  ```
  Prueba que ambos están en la misma red ejecutando `ping cont1` desde `cont2` (puede que necesites instalar `iputils-ping` dentro del contenedor).

¿Pudiste compartir datos y comunicarte entre contenedores?

---

## Nivel Avanzado

### Dockerfile: Crear Imágenes Propias

Un `Dockerfile` es un archivo de texto con instrucciones para construir una imagen personalizada.

Ejemplo básico:

```dockerfile
FROM ubuntu:latest
RUN apt update && apt install -y cowsay
ENTRYPOINT ["cowsay"]
CMD ["¡Hola desde mi propia imagen de Docker!"]
```

Para construir y ejecutar:
```bash
docker build -t mi-cowsay .
docker run mi-cowsay
```

### Docker Compose: Orquestación

Permite definir y administrar varios contenedores en un solo archivo.

Ejemplo `docker-compose.yml`:

```yaml
version: '3'
services:
  web:
    image: nginx
    ports:
      - "8080:80"
  db:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: ejemplo123
```
Inicia los servicios:
```bash
docker-compose up
```

### Buenas Prácticas y Consejos

- Usa `.dockerignore` para excluir archivos innecesarios al construir imágenes.
- Mantén tus imágenes lo más ligeras posible.
- Aprovecha las redes y volúmenes para separar servicios y datos.
- Usa etiquetas (`tags`) para versiones de imágenes.
- Explora herramientas como [Portainer](https://www.portainer.io/) para gestión visual de contenedores.
- Integra Docker en tus flujos de CI/CD.

> **Recurso Extra:** Consulta la [documentación oficial de Docker](https://docs.docker.com/) para aprender más.

---

### Ejercicio Nivel Avanzado

Pon en práctica conceptos avanzados:

1. Crea un archivo `Dockerfile` con el siguiente contenido:
   ```dockerfile
   FROM ubuntu:latest
   RUN apt update && apt install -y cowsay
   ENTRYPOINT ["cowsay"]
   CMD ["¡Hola desde mi propia imagen de Docker!"]
   ```
   Construye la imagen y ejecútala:
   ```bash
   docker build -t mi-cowsay .
   docker run mi-cowsay
   ```
2. Crea un archivo `docker-compose.yml` como el ejemplo y levanta los servicios:
   ```yaml
   version: '3'
   services:
     web:
       image: nginx
       ports:
         - "8080:80"
     db:
       image: mysql
       environment:
         MYSQL_ROOT_PASSWORD: ejemplo123
   ```
   Ejecuta:
   ```bash
   docker-compose up
   ```
   Accede a `http://localhost:8080` en tu navegador para ver el servidor nginx funcionando.

¿Lograste crear tu propia imagen y levantar varios servicios con Docker Compose?
