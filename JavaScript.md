# JavaScript

## 1. E-Commerce con Mercado Pago — `JavaScript/E-Commerce`

Tienda hecha con HTML, CSS y JavaScript puro.

- **client/**: catálogo de productos, carrito en un modal (sumar y restar cantidades, total, contador en el botón del carrito) y botón de compra.
- **server/**: servidor **Express** (`server.js`) con `cors` y el SDK de **Mercado Pago**, que crea la preferencia de pago.
- Se trabaja con **cuentas de prueba** de Mercado Pago (vendedor y comprador). El token y la public key van por variables de entorno, no en el código.

```bash
cd JavaScript/E-Commerce/server
pnpm install
node server.js
```

## 2. PERN Stack — `JavaScript/PERN-STACK`

App de tareas con usuarios: **P**ostgreSQL + **E**xpress + **R**eact + **N**ode.

| Parte | Detalle |
|---|---|
| Backend (`src/`) | Express con `express-promise-router`, `morgan`, `cookie-parser`, validación con `zod` |
| Autenticación | Registro (`signup`), ingreso (`signin`), salida (`signout`) y perfil. Contraseñas con `bcrypt`, token **JWT** guardado en cookie, middleware `auth.middleware.js` |
| Base de datos | PostgreSQL (`pg`). Tablas `usuarios` y `tareas` en `src/database/init.sql`; cada tarea pertenece a un usuario. Avatar con gravatar (`md5` del email) |
| Frontend | React + Vite + Tailwind CSS. Páginas: Home, About, Login, Register, Profile, Tareas, formulario de tarea y 404. Rutas protegidas, navbar y contexto de tareas |
| Deploy | Preparado para producción y publicado en **Railway** (workspace de pnpm) |

## 3. Bomba JS — `JavaScript/BOMBA-JS`

Ejercicio de DOM y eventos: una "bomba" con tapa que se abre, cuenta regresiva con `setInterval`, alarma y explosión con sonido, y opción de abortar o reiniciar. Archivos: `index.html`, `css/style.css`, `prueba.js` y `sound/`.
