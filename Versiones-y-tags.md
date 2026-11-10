# Versiones y tags

Los tags son del repositorio entero, por eso cada uno lleva el **nombre del proyecto como prefijo** (`proyecto-vX.Y.Z`). Todos apuntan a commits que están en `main`.

## Tags existentes

| Tag | Commit | Qué marca |
|---|---|---|
| `v-04-app` | `3d381f4` | Python: app de la clase 11.1 con entorno virtual |
| `v-01-03-csv` | `79c6d77` | Python: gráficas con matplotlib desde CSV |
| `v-02-01-tiendalibros01` | `30d7d81` | Java: inicio de la Tienda de libros |
| `planificador-v0.1.0` | `0cbb69a` | Planificador: base de datos y modelo |
| `planificador-v0.2.0` | `fa3ed8c` | Planificador: API REST completa |
| `planificador-v0.3.0` | `00a9d5d` | Planificador: backend testeado |
| `planificador-v0.4.0` | `d72cdf3` | Planificador: front completo |
| `planificador-v1.1.0` | `09418bd` | Planificador: versión final |

## Tags de cierre de cada proyecto

| Tag | Commit | Fecha | Qué marca |
|---|---|---|---|
| `python-usuarios-v1.0.0` | `d6800da` | 24/08 | Laboratorio de usuarios con MySQL (Leccion07) |
| `java-estudiantes-jdbc-v1.0.0` | `b6b930e` | 18/08 | Sistema de estudiantes con JDBC |
| `java-estudiantes-spring-v1.0.0` | `101a2c9` | 16/09 | Sistema de estudiantes con Spring Boot |
| `js-ecommerce-v1.0.0` | `251c1f6` | 10/09 | E-Commerce JS con Mercado Pago |
| `python-juego-naves-v1.0.0` | `9779dcf` | 12/10 | Juego de naves con pygame terminado |
| `node-asincronia-v1.0.0` | `b37568f` | 21/10 | Callbacks, callback hell y promesas |
| `tienda-libros-v1.0.0` | `aefb68d` | 19/10 | Tienda de libros con Swing terminada |
| `avatar-v1.0.0` | `c763b51` | 28/10 | Juego Avatar con mapa, enemigos y combate |
| `python-docker-v1.0.0` | `686ad57` | 01/11 | FastAPI + Docker (Clase 8 y 9) |
| `pern-v1.0.0` | `aa627e5` | 09/11 | PERN Stack desplegado en Railway |
| `bomba-js-v1.0.0` | `d032ae7` | 10/11 | Bomba JS terminada |

## Cómo crear y subir un tag

```bash
git checkout main
git pull
git tag -a pern-v1.0.0 aa627e5 -m "PERN Stack desplegado en Railway"
git push origin pern-v1.0.0
```

Se sube cada tag por nombre. No usar `git push --tags`, que sube cualquier tag local que haya quedado de prueba.
