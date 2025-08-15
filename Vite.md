# Vite

Vite es una herramienta de build y desarrollo frontend moderna, rápida y ligera. Permite crear proyectos con tiempos de arranque y recarga casi instantáneos, ideal para frameworks como React, Vue, Svelte y más.

---

## Índice

- ¿Qué es Vite?
- Ventajas principales
- Instalación y creación de proyecto
- Estructura de proyecto
- Scripts principales
- Configuración básica (`vite.config.js`)
- Integración con frameworks
- Uso de plugins
- Despliegue
- Recursos útiles

---

## ¿Qué es Vite?

Vite es una herramienta que facilita el desarrollo frontend con un servidor de desarrollo ultrarrápido y una build optimizada para producción. Utiliza ES Modules nativos y aprovecha tecnologías modernas.

## Ventajas principales

- Arranque y recarga en caliente casi instantáneos.
- Configuración mínima por defecto.
- Soporte para TypeScript, JSX, CSS Modules, PostCSS, etc.
- Integración sencilla con React, Vue, Svelte, Lit, Preact, y más.
- Ecosistema de plugins.

## Instalación y creación de proyecto

```powershell
npm create vite@latest
# o usando yarn
yarn create vite
```

Sigue las instrucciones para elegir el framework (React, Vue, etc.) y el template (JavaScript, TypeScript).

Luego instala dependencias:

```powershell
cd mi-proyecto
npm install
npm run dev
```

## Estructura de proyecto

```
mi-proyecto/
├── index.html
├── package.json
├── vite.config.js
├── src/
│   └── main.jsx
└── node_modules/
```

## Scripts principales

- `npm run dev`: Inicia el servidor de desarrollo.
- `npm run build`: Genera la build optimizada para producción.
- `npm run preview`: Previsualiza la build de producción localmente.

## Configuración básica (`vite.config.js`)

El archivo de configuración permite personalizar el comportamiento de Vite:

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
	plugins: [react()],
	server: {
		port: 3000,
		open: true
	},
	build: {
		outDir: 'dist'
	}
});
```

## Integración con frameworks

Vite soporta múltiples frameworks. Ejemplo para React:

```powershell
npm create vite@latest
# Elige React y TypeScript si lo deseas
npm install
npm run dev
```

Para Vue, Svelte, Lit, etc., elige el framework correspondiente al crear el proyecto.

## Uso de plugins

Puedes agregar plugins para ampliar funcionalidades (ejemplo: soporte para SVG, PWA, análisis de bundle, etc.).

```powershell
npm install @vitejs/plugin-react
```

Y agrégalo en `vite.config.js` como en el ejemplo anterior.

## Despliegue

Después de correr `npm run build`, los archivos listos para producción estarán en la carpeta `dist/`. Puedes subirlos a cualquier hosting estático (Vercel, Netlify, GitHub Pages, etc.).

## Recursos útiles

- [Documentación oficial de Vite](https://vitejs.dev/)
- [Lista de plugins](https://vitejs.dev/plugins/)
- [Guía de integración con frameworks](https://vitejs.dev/guide/#scaffolding-your-first-vite-project)

---

¿Quieres ejemplos avanzados de configuración, integración con APIs, o despliegue en plataformas específicas? ¡Pídelo!
