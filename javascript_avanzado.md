# Guía de JavaScript Avanzado

Esta guía te ayudará a comprender conceptos avanzados de JavaScript, útiles para crear aplicaciones modernas y resolver problemas complejos. Incluye explicaciones claras y ejercicios prácticos.

---

## Conceptos Clave

### 1. Funciones Asíncronas y Promesas
Permiten trabajar con operaciones que tardan (como leer archivos o pedir datos a internet) sin detener el programa.
```js
// Promesa
let promesa = new Promise((resolve, reject) => {
	setTimeout(() => resolve("Listo!"), 1000);
});
promesa.then(resultado => console.log(resultado));

// async/await
async function demo() {
	let resultado = await promesa;
	console.log("Con await:", resultado);
}
demo();
```

### 2. Clases
Permiten crear "plantillas" para objetos, facilitando la programación orientada a objetos.
```js
class Persona {
	constructor(nombre, edad) {
		this.nombre = nombre;
		this.edad = edad;
	}
	saludar() {
		console.log(`Hola, soy ${this.nombre} y tengo ${this.edad} años.`);
	}
}
let ana = new Persona("Ana", 28);
ana.saludar();
```

### 3. Módulos
Permiten dividir el código en archivos reutilizables y organizados.
```js
// archivo saludo.js
export function saludar(nombre) {
	console.log("Hola, " + nombre);
}

// archivo principal.js
import { saludar } from "./saludo.js";
saludar("Luis");
```

### 4. Manipulación avanzada del DOM y eventos
Puedes crear, modificar y eliminar elementos de la página, y responder a eventos del usuario.
```js
let boton = document.getElementById("miBoton");
boton.addEventListener("click", function() {
	alert("¡Hiciste clic!");
});
```

---

## Ejercicios para Practicar

### 1. Llamada asíncrona simulada
Crea una función que simule pedir datos a un servidor usando una promesa y `setTimeout`. Muestra el resultado en consola usando `then` y luego con `async/await`.

### 2. Clase y herencia
Crea una clase `Animal` con una propiedad `nombre` y un método `hablar()`. Luego crea una clase `Perro` que herede de `Animal` y sobrescriba el método para decir "Guau". Crea un objeto y llama a su método.

### 3. Crear y eliminar elementos del DOM
Crea un botón en HTML. Al hacer clic, agrega un nuevo elemento `<li>` a una lista `<ul>`. Agrega otro botón para eliminar el último elemento de la lista.

```js
// Supón que tienes en tu HTML:
// <button id="agregar">Agregar</button>
// <button id="eliminar">Eliminar</button>
// <ul id="lista"></ul>

document.getElementById("agregar").onclick = function() {
	let li = document.createElement("li");
	li.textContent = "Nuevo elemento";
	document.getElementById("lista").appendChild(li);
};
document.getElementById("eliminar").onclick = function() {
	let lista = document.getElementById("lista");
	if (lista.lastChild) lista.removeChild(lista.lastChild);
};
```

---

¡Felicidades! Si entiendes y practicas estos conceptos, ya tienes una base sólida para crear aplicaciones modernas con JavaScript.
