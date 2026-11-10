# Python

## Clase01 — Tipos de datos y cadenas

Un archivo por tema: sistemas de numeración (decimal, binario, octal, hexadecimal), `float` y exponenciales, valores infinitos, `NaN`, `bool`, `str` (concatenación, inmutabilidad, docstrings y `__doc__`), y los métodos `join`, `split`, `format` y f-strings.

## Leccion07 — Laboratorio de usuarios con MySQL

CRUD de usuarios por consola:

| Archivo | Rol |
|---|---|
| `conexion.py` | Pool de conexiones, configurado con variables de entorno |
| `cursor_del_pool.py` | Context manager que pide y devuelve conexiones del pool |
| `logger_base.py` | Configuración del logging |
| `Clase_entidad_Usuario.py` | Entidad `Usuario` |
| `usuario_dao.py` | Operaciones CRUD |
| `menu_app_usuario.py` / `main.py` | Menú de la aplicación |
| `DB/usuario.sql` | Script de la base |
| `diagrama.uxf` | Diagrama UML (UMLet) |

## Python en entorno profesional (Clase03 a Clase9)

| Carpeta | Tema |
|---|---|
| `Clase03_Python_Entorno_Profesional` | Terminal Linux, instalación de Python y dependencias, primer `main.py`. Registro de comandos en su README |
| `Clase04_Entorno_Profesional` | Proyecto `game` ejecutado desde la terminal |
| `Clase05_Entorno_Profesional/app` | Gráficos con **matplotlib** a partir de un CSV de población (barras y torta), entorno virtual y Docker |
| `Clase8_Entorno_Profesional` | `requirements.txt`, librería **Requests**, servidor web con **FastAPI** dentro de **Docker** (`web-server/`). Incluye teoría, bitácora y README de Docker |
| `Clase9_Entorno_Profesional/app` | Mini API "Population API" con FastAPI + matplotlib, que se corre local o con Docker (uvicorn, WSL) |

Ejecutar una app con entorno virtual:

```bash
python3 -m venv env
source env/bin/activate        # en Windows: env\Scripts\activate
pip install -r requirements.txt
python main.py
```

Con Docker: `docker compose up --build` dentro de la carpeta de la app.

## Juego_Tecnicatura — Juego de naves

Juego hecho con **pygame**: pantalla de inicio, personaje con energía, armas y movimiento, enemigos aleatorios que se mueven y disparan, explosiones, puntos, cambio de nivel y música de inicio y cierre.

```bash
cd Python/Juego_Tecnicatura
pip install pygame
python main.py
```
