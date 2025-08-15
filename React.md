# React

React es una biblioteca de JavaScript para construir interfaces de usuario interactivas y reutilizables. Es mantenida por Meta (Facebook) y una gran comunidad de desarrolladores.

---

## Índice

- ¿Qué es React?
- Instalación y primer proyecto
- Estructura de un componente
- JSX
- Props
- Estado (State)
- Ciclo de vida
- Hooks principales
- Manejo de eventos
- Manejo de formularios
- Estilos en React
- Rutas (React Router)
- Buenas prácticas
- Recursos útiles

---

## ¿Qué es React?

React permite crear aplicaciones web modernas de forma declarativa, componiendo la interfaz a partir de componentes reutilizables.

## Instalación y primer proyecto

La forma más sencilla de iniciar un proyecto es usando Create React App:

```powershell
npx create-react-app mi-app
cd mi-app
npm start
```

Esto crea una estructura básica y levanta un servidor de desarrollo.

## Estructura de un componente

Un componente es una función o clase que retorna JSX (una sintaxis similar a HTML):

```jsx
function Saludo() {
	return <h1>¡Hola, React!</h1>;
}
```

## JSX

JSX permite escribir HTML dentro de JavaScript. Ejemplo:

```jsx
const elemento = <button>Click aquí</button>;
```

## Props

Las props permiten pasar datos a los componentes:

```jsx
function Saludo(props) {
	return <h1>Hola, {props.nombre}</h1>;
}

<Saludo nombre="Ana" />
```

## Estado (State)

El estado permite que los componentes sean dinámicos:

```jsx
import { useState } from 'react';

function Contador() {
	const [cuenta, setCuenta] = useState(0);
	return (
		<div>
			<p>Cuenta: {cuenta}</p>
			<button onClick={() => setCuenta(cuenta + 1)}>Sumar</button>
		</div>
	);
}
```

## Ciclo de vida

En componentes de clase, se usan métodos como `componentDidMount`, `componentDidUpdate` y `componentWillUnmount`.
En componentes funcionales, se usan hooks como `useEffect`:

```jsx
import { useEffect } from 'react';

useEffect(() => {
	// Código que se ejecuta al montar o actualizar
	return () => {
		// Código que se ejecuta al desmontar
	};
}, []); // [] indica que solo se ejecuta al montar
```

## Hooks principales

- `useState`: Manejo de estado local.
- `useEffect`: Efectos secundarios (peticiones, suscripciones, etc).
- `useContext`: Compartir datos globales.
- `useRef`: Referencias a elementos o valores persistentes.

Ejemplo de `useEffect` para cargar datos:

```jsx
import { useEffect, useState } from 'react';

function Usuarios() {
	const [usuarios, setUsuarios] = useState([]);

	useEffect(() => {
		fetch('https://jsonplaceholder.typicode.com/users')
			.then(res => res.json())
			.then(data => setUsuarios(data));
	}, []);

	return (
		<ul>
			{usuarios.map(u => <li key={u.id}>{u.name}</li>)}
		</ul>
	);
}
```

## Manejo de eventos

Los eventos se manejan como atributos en JSX:

```jsx
<button onClick={() => alert('¡Click!')}>Haz click</button>
```

## Manejo de formularios

```jsx
import { useState } from 'react';

function Formulario() {
	const [nombre, setNombre] = useState('');
	const handleSubmit = e => {
		e.preventDefault();
		alert('Nombre: ' + nombre);
	};
	return (
		<form onSubmit={handleSubmit}>
			<input value={nombre} onChange={e => setNombre(e.target.value)} />
			<button type="submit">Enviar</button>
		</form>
	);
}
```

## Estilos en React

Puedes usar CSS tradicional, módulos CSS o estilos en línea:

```jsx
<div style={{ color: 'red', fontWeight: 'bold' }}>Texto rojo</div>
```

O importar archivos CSS:

```jsx
import './App.css';
```

## Rutas (React Router)

Para navegación entre páginas, se usa React Router:

```powershell
npm install react-router-dom
```

Ejemplo básico:

```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function App() {
	return (
		<BrowserRouter>
			<nav>
				<Link to="/">Inicio</Link>
				<Link to="/acerca">Acerca</Link>
			</nav>
			<Routes>
				<Route path="/" element={<h1>Inicio</h1>} />
				<Route path="/acerca" element={<h1>Acerca</h1>} />
			</Routes>
		</BrowserRouter>
	);
}
```

## Buenas prácticas

- Divide la UI en componentes pequeños y reutilizables.
- Usa hooks para lógica reutilizable.
- Mantén el estado lo más local posible.
- Usa prop-types o TypeScript para tipar props.
- Nombra los archivos y componentes de forma clara.
- Usa carpetas para organizar componentes, hooks y utilidades.

## Recursos útiles

- [Documentación oficial de React](https://es.react.dev/)
- [React Router](https://reactrouter.com/)
- [Create React App](https://create-react-app.dev/)
