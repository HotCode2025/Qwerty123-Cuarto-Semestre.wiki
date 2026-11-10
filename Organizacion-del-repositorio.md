# Organización del repositorio

## Carpetas

```
Qwerty123-Cuarto-Semestre/
├── Java/
│   ├── Clase 1/estudiante/          Sistema de estudiantes con JDBC (consola)
│   ├── Leccion01/estudiantes/       Sistema de estudiantes con Spring Boot (consola)
│   ├── Leccion03/tienda_libros/     Tienda de libros con Spring Boot + Swing
│   └── Clase10-12/planificador_tareas/   Planificador de tareas (API REST + front)
├── JavaScript/
│   ├── E-Commerce/                  Carrito + Mercado Pago (client / server)
│   ├── PERN-STACK/                  App de tareas PostgreSQL + Express + React + Node
│   └── BOMBA-JS/                    Bomba con cuenta regresiva (HTML, CSS, JS)
├── Node/
│   ├── 01-Hola-Mundo/               Primeros pasos, entorno y monohilo
│   └── 02-Fundamentos_node/         Asincronía, callbacks, promesas, módulos, fs
├── Python/
│   ├── Clase01/                     Tipos de datos y métodos de str
│   ├── Leccion07/                   Laboratorio de usuarios con MySQL (DAO + pool)
│   ├── Clase03 … Clase9_Entorno_Profesional/   Python en entorno profesional
│   └── Juego_Tecnicatura/           Juego de naves con pygame
└── Practica/
    └── Avatar/                      Juego web "AVATAR: Combate Elemental"
```

## Ramas

| Rama | Uso |
|---|---|
| `main` | Rama estable. Solo recibe merges desde `respaldo-main` por pull request. |
| `respaldo-main` | Rama de trabajo diaria: cada integrante sube acá sus commits. |

Los pull requests de `respaldo-main` → `main` se hacen como **merge commit** (no *squash*), para que los tags sigan apuntando a commits que existen en `main`.

## Issues y commits

- Cada tema de una clase tiene su issue. El commit lo menciona al final: `#N` o `refs #N`.
- El mensaje empieza con el número del tema de la clase, por ejemplo:
  - `12.7 Comenzamos con las pruebas del Método -> agregarEstudiante() Parte 1 y 2 #21`
  - `11.4 Enemigos en el mapa, colisiones y conexión con el combate #247`
- En el planificador se usó un prefijo por área: `backend:`, `base de datos:`, `pruebas:`, `frontend:`, `docs:`.

## Secretos

Las contraseñas y claves (MySQL, Mercado Pago, JWT) **no se suben**: van en un archivo `.env` que está en el `.gitignore`, y el código las lee como variables de entorno.
