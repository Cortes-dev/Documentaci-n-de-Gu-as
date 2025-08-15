# Guía de JavaScript Intermedio

Esta guía te ayudará a avanzar en tus conocimientos de JavaScript, aprendiendo conceptos más útiles para crear programas y páginas web más complejas. Incluye explicaciones sencillas y ejercicios prácticos.

---

## Conceptos Clave

### 1. Arreglos (Arrays)
Permiten guardar varios valores en una sola variable.
```js
let frutas = ["manzana", "banana", "naranja"];
console.log(frutas[0]); // "manzana"
```

Puedes recorrerlos con un ciclo:
```js
for (let i = 0; i < frutas.length; i++) {
	console.log(frutas[i]);
}
```

### 2. Objetos
Sirven para agrupar datos relacionados.
```js
let persona = {
	nombre: "Ana",
	edad: 30,
	esEstudiante: true
};
console.log(persona.nombre); // "Ana"
```

### 3. Métodos de Arrays
Funciones útiles para trabajar con arreglos:
- `push()`: agrega un elemento al final
- `pop()`: quita el último elemento
- `shift()`: quita el primero
- `unshift()`: agrega al inicio
- `forEach()`: ejecuta una función para cada elemento

Ejemplo:
```js
let numeros = [1, 2, 3];
numeros.push(4); // [1,2,3,4]
numeros.forEach(function(n) {
	console.log(n);
});
```

### 4. Funciones Flecha (Arrow Functions)
Una forma más corta de escribir funciones:
```js
let saludar = nombre => {
	console.log("Hola, " + nombre);
};
saludar("Luis");
```

### 5. Manipulación del DOM (páginas web)
Puedes cambiar el contenido de una página desde JavaScript:
```js
document.getElementById("titulo").textContent = "Nuevo título";
```

---

## Ejercicios para Practicar

### 1. Lista de tareas
Crea un array vacío llamado `tareas`. Pide al usuario 3 tareas y guárdalas en el array. Luego muestra todas las tareas en la consola.

### 2. Objeto persona
Crea un objeto llamado `persona` con las propiedades `nombre`, `edad` y `profesion`. Muestra un mensaje como: "Hola, soy Ana, tengo 30 años y soy ingeniera" usando los valores del objeto.

### 3. Cambiar el texto de una página
Crea un archivo HTML con un elemento `<h1 id="titulo">Hola</h1>`. Escribe un script que cambie el texto del título a "Bienvenido" cuando se ejecute.

```js
document.getElementById("titulo").textContent = "Bienvenido";
```

---

¡Sigue practicando! Estos conceptos te ayudarán a crear programas y páginas web más útiles e interactivas.
