# Node.js

## 01-Hola-Mundo

Primeros pasos con Node: ejecutar archivos desde la terminal, `let` y `const`, variables de entorno (`entorno.js`) y cómo funciona el modelo **monohilo** (`monohilo.js`). Incluye pruebas para aclarar conceptos y buenas prácticas.

```bash
cd Node/01-Hola-Mundo
node app.js
```

## 02-Fundamentos_node

Carpeta `async/`, en el orden en que se vio:

| Archivo / carpeta | Tema |
|---|---|
| `callback.js` | Callbacks: cómo manejar algo asíncrono |
| `callbackHell.js` | El "callback hell" y cómo salir de él con funciones separadas y recursividad |
| `promises.js` | Promesas: `resolve`, `reject`, `.then` y `.catch` (funciones hola, hablar y adiós) |
| `modulos/` | Módulos y objeto global (`globales.js`, `setInterval`), y **File System**: leer, escribir/crear y eliminar archivos con sintaxis ES6 |

```bash
cd Node/02-Fundamentos_node
npm install
node async/promises.js
```
