# TypeScript

TypeScript es un superset de JavaScript que añade tipado estático y otras características avanzadas al lenguaje. Permite detectar errores en tiempo de desarrollo y facilita el mantenimiento de aplicaciones grandes.

---

## Índice

- ¿Por qué usar TypeScript?
- Instalación
- Primer archivo TypeScript
- Tipos básicos
- Funciones
- Interfaces
- Clases
- Tipos avanzados
- Tipos literales
- Enums
- Genéricos (Generics)
- Módulos y exportaciones
- Manejo de errores
- Buenas prácticas
- Configuración de proyecto
- Recursos útiles


## ¿Por qué usar TypeScript?

- **Tipado estático:** Permite definir tipos de variables, parámetros y retornos de funciones.
- **Mejor autocompletado y refactorización:** Los editores pueden ofrecer mejores sugerencias y detectar errores antes de ejecutar el código.
- **Compatibilidad:** Todo código JavaScript es válido en TypeScript.
- **Escalabilidad:** Ideal para proyectos grandes y equipos de trabajo.

## Instalación

Para instalar TypeScript globalmente:

```powershell
npm install -g typescript
```

Verifica la instalación:

```powershell
tsc --version
```

## Primer archivo TypeScript

1. Crea un archivo `hola.ts`:
		```typescript
		let mensaje: string = 'Hola TypeScript';
		console.log(mensaje);
		```
2. Compila el archivo:
		```powershell
		tsc hola.ts
		```
		Esto generará un archivo `hola.js` que puedes ejecutar con Node.js:
		```powershell
		node hola.js
		```

## Tipos básicos

```typescript
let nombre: string = 'Juan';
let edad: number = 25;
let esActivo: boolean = true;
let lista: number[] = [1, 2, 3];
```

## Funciones

```typescript
function saludar(nombre: string): string {
	return `Hola, ${nombre}`;
}
```

## Interfaces

Las interfaces permiten definir la forma de un objeto:

```typescript
interface Persona {
	nombre: string;
	edad: number;
}

const persona: Persona = {
	nombre: 'Ana',
	edad: 30
};
```

## Clases

```typescript
class Animal {
	nombre: string;
	constructor(nombre: string) {
		this.nombre = nombre;
	}
	saludar() {
		console.log(`Hola, soy ${this.nombre}`);
	}
}

const perro = new Animal('Firulais');
perro.saludar();
```

## Tipos avanzados

- **Union types:**
	```typescript
	let id: number | string;
	id = 10;
	id = 'abc';
	```
- **Type aliases:**
	```typescript
	type Punto = { x: number; y: number };
	let p: Punto = { x: 1, y: 2 };
	```

## Tipos literales

Permiten restringir el valor de una variable a un conjunto específico:

```typescript
let direccion: 'izquierda' | 'derecha' | 'arriba' | 'abajo';
direccion = 'izquierda'; // válido
direccion = 'centro'; // Error
```

## Enums

Los enums permiten definir un conjunto de constantes con nombre:

```typescript
enum Color {
	Rojo,
	Verde,
	Azul
}

let c: Color = Color.Verde;
console.log(c); // 1
```

También pueden tener valores personalizados:

```typescript
enum Estado {
	Activo = 'activo',
	Inactivo = 'inactivo'
}
let estado: Estado = Estado.Activo;
```

## Genéricos (Generics)

Permiten crear componentes reutilizables que funcionan con cualquier tipo:

```typescript
function identidad<T>(valor: T): T {
	return valor;
}

let num = identidad<number>(5);
let str = identidad<string>('hola');
```

También se usan en interfaces y clases:

```typescript
interface Caja<T> {
	contenido: T;
}
let cajaDeNumero: Caja<number> = { contenido: 123 };
let cajaDeTexto: Caja<string> = { contenido: 'texto' };
```

## Módulos y exportaciones

TypeScript permite dividir el código en módulos para organizar mejor los proyectos.

**Exportar:**
```typescript
// archivo: saludos.ts
export function saludar(nombre: string) {
	return `Hola, ${nombre}`;
}
```

**Importar:**
```typescript
// archivo: app.ts
import { saludar } from './saludos';
console.log(saludar('Juan'));
```

## Manejo de errores

Puedes usar try/catch para manejar errores, igual que en JavaScript, pero puedes tipar los errores:

```typescript
try {
	throw new Error('Algo salió mal');
} catch (error: any) {
	console.error(error.message);
}
```

## Buenas prácticas

- Usa siempre tipos explícitos cuando sea posible.
- Prefiere interfaces para definir la forma de objetos.
- Usa enums para valores constantes y claros.
- Divide el código en módulos.
- Configura un linter y formateador (como ESLint y Prettier).
- Aprovecha el archivo `tsconfig.json` para personalizar el comportamiento del compilador.

## Ejemplo de configuración de tsconfig.json

```json
{
	"compilerOptions": {
		"target": "es6",
		"module": "commonjs",
		"strict": true,
		"esModuleInterop": true,
		"outDir": "./dist"
	},
	"include": ["src/**/*"]
}
```

## Ejemplo de estructura de proyecto

```
mi-proyecto/
├── src/
│   ├── index.ts
│   └── util.ts
├── dist/
├── package.json
├── tsconfig.json
└── README.md
```

---

## Configuración de proyecto

Para iniciar un proyecto TypeScript:

```powershell
tsc --init
```
Esto crea un archivo `tsconfig.json` donde puedes personalizar la configuración del compilador.

## Recursos útiles

- [Documentación oficial](https://www.typescriptlang.org/docs/)
- [Playground de TypeScript](https://www.typescriptlang.org/play)

---
Esta guía cubre los conceptos básicos y esenciales para comenzar a trabajar con TypeScript. Si tienes dudas sobre algún tema específico, ¡pregunta!

---

¿Quieres que agregue ejemplos de integración con frameworks (React, Node.js) o temas más avanzados? ¡Dímelo!
