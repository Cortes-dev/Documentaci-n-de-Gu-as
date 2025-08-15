# Guía de JavaScript para Principiantes

Esta guía te ayudará a entender qué es JavaScript, para qué sirve y cómo empezar a programar desde cero. Todo explicado de forma sencilla, con ejemplos y ejercicios prácticos.

---

## ¿Qué es JavaScript?

JavaScript es un lenguaje de programación que se usa principalmente para crear páginas web interactivas. Permite que los sitios web respondan a lo que hace el usuario, muestren mensajes, cambien colores, validen formularios y mucho más.

---

## ¿Dónde se usa JavaScript?

- En el navegador (Chrome, Firefox, Edge, etc.) para hacer páginas web dinámicas.
- En servidores (con Node.js) para crear aplicaciones web y APIs.
- En aplicaciones móviles y de escritorio (con tecnologías como React Native o Electron).

---

## Conceptos Básicos

### 1. Variables
Sirven para guardar información. Ejemplo:
```js
let nombre = "Juan";
let edad = 25;
```

### 2. Tipos de datos
- Números: `let numero = 10;`
- Texto (string): `let saludo = "Hola";`
- Booleanos (verdadero/falso): `let esMayor = true;`

### 3. Operadores
Permiten hacer operaciones:
```js
let suma = 5 + 3; // 8
let texto = "Hola" + " mundo"; // "Hola mundo"
```

### 4. Condicionales
Permiten tomar decisiones:
```js
if (edad >= 18) {
	console.log("Eres mayor de edad");
} else {
	console.log("Eres menor de edad");
}
```

### 5. Funciones
Bloques de código que puedes reutilizar:
```js
function saludar(nombre) {
	console.log("Hola, " + nombre);
}

saludar("Ana"); // Imprime: Hola, Ana
```

### 6. Ciclos (bucles)
Sirven para repetir acciones:
```js
for (let i = 1; i <= 5; i++) {
	console.log(i);
}
// Imprime del 1 al 5
```

---

## ¿Cómo probar tu código?

Puedes escribir y probar código JavaScript en la consola del navegador:
1. Abre tu navegador (Chrome, Firefox, etc.).
2. Presiona F12 o haz clic derecho y selecciona "Inspeccionar".
3. Ve a la pestaña "Consola" y escribe tu código.

---

## Ejercicios para Practicar

Pon a prueba lo aprendido resolviendo estos ejercicios:

### 1. Saludo personalizado
Pide al usuario su nombre y muestra un saludo en la consola. (Pista: usa `prompt` y `console.log`)

```js
let nombre = prompt("¿Cómo te llamas?");
console.log("Hola, " + nombre + "!");
```

### 2. Suma de dos números
Pide dos números al usuario, súmalos y muestra el resultado.

```js
let num1 = Number(prompt("Escribe un número:"));
let num2 = Number(prompt("Escribe otro número:"));
let suma = num1 + num2;
console.log("La suma es: " + suma);
```

### 3. Contar hasta un número
Pide un número al usuario y muestra en la consola los números del 1 hasta ese número.

```js
let limite = Number(prompt("¿Hasta qué número quieres contar?"));
for (let i = 1; i <= limite; i++) {
	console.log(i);
}
```

---

¡Felicidades! Si lograste hacer estos ejercicios, ya diste tus primeros pasos en JavaScript. Sigue practicando y experimentando con el código.
