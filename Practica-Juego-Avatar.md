# Juego Avatar — "AVATAR: Combate Elemental"

Juego web inspirado en *Avatar: La Leyenda de Aang*, hecho con HTML, CSS y JavaScript puro. Carpeta: `Practica/Avatar/public/`.

## Cómo jugar

Abrir `avatar.html` en el navegador (o con Live Server).

1. Elegir un personaje.
2. Moverse por el mapa con el teclado.
3. Al chocar con un enemigo empieza el combate elemental.

## Cómo está hecho

| Archivo | Contenido |
|---|---|
| `avatar.html` | Estructura de las pantallas |
| `style.css` | Estilos |
| `crear-personaje.js` | Clase `Avatar` (POO) y creación de personajes: manual, aleatoria y de varios a la vez |
| `script.js` | Selección de personajes, combate, mapa en `canvas`, movimiento, enemigos y colisiones |
| `imagenes/`, `fuentes/` | Recursos gráficos y tipografías |

## Etapas

- Tarjetas de personajes creadas dinámicamente con la clase `Avatar`.
- Creación de múltiples personajes y corrección del clic para elegirlos.
- Documentación de la POO del juego.
- Mapa con `canvas`, personaje dibujado, movimiento con teclado y fondo.
- Enemigos en el mapa, colisiones y conexión con el combate.
