# Pestis (codename) Game Design Document

## Visión general

### Concepto
Pestis es una aventura gráfica desarrollada un ambiente de terror.
<aqui se pueden describir los 2 primeros "minutos" de juego>

### Resumen de las mecánicas base
_-Mecanicas principales y distintivas-_

### Plataformas
- PC/Mac (navegador web)
- Tablet (navegador web)
- Movil (navegador web)

### Influencias

## Modelo de negocio y formas de monetización
_-Aqui se describe el modelo del negocio y las formas de monetización-_

## Historia y Gameplay

_-Resumen breve de la historia-_

### Historia
_-Aqui va la historia con el mayor nivel de detalle posible-_

### Personajes
#### Protagonista 1
_-descripción del protagonista 1-_
#### Protagonista 2
_-descripción del protagonista 2-_
#### Enemigo 1
_-descripción del enemigo 1-_
#### Enemigo 2
_-descripción del enemigo 2-_

### Gameplay
_-aqui van todas las mecanicas del juego-_

## Especificaciones y Diseño
### Controles

#### In game
- Controles del personaje (configurables)
  - **UP**: arriba, subir escaleras, escalar obstáculos
  - **DOWN**: abajo, bajar escaleras, esconderse
  - **RIGHT**: derecha, avanzar hacia la derecha
  - **LEFT**: izquierda, avanzar hacia la izquierda
  - **ACTION1**: interactuar con objetos
  - **ACTION2**: correr
  - **ACTION3**: comms (menú de comunicaciones)
- Controles del juego
  - **ESC**: menú en juego / pausa
  
#### En los menús
- **WASD - CURSOR**: para moverse dentro del menú
- **Enter - Space - Ratón - Touch**: para seleccionar una opción del menú
- **Esc**: acceso rápido para salir de una pantalla

### Mapas/Escenarios
Requerimientos técnicos básicos:
- Los escenarios se mapean en [**Tiled**](https://www.mapeditor.org/). 
- El tamaño de tiles en tiled es de **16x16 pixels**. 
- El videojuego se presentará en **resolución 720p (1280x720)**. 
- La pantalla de juego ocupa **80x45 tiles** en tiled.
- El archivo Tiled se grabará en formato **Base64 sin comprimir**.
- **Tileset incrustado** (embebed) en el archivo tiled.
- Capas de tiles: 
  - **foreground**: (elementos por delante del personaje)
  - **world**: (elementos justo por detras)
  - **background**: (elementos de fondo)
- Capas de objetos: 
  - **collisions**: (los objetos con los que colisiona - muros, paredes - y/o interactua el personaje)
- El formato de exportación en Tiled será **JSON**

### Multiplayer

El modo multijugador permitirá a un segundo jugador controlar el segundo personaje del juego. El juego debe poder
cambiar entre el modo singleplayer y el modo multiplayer de forma transparente, cuando uno de los jugadores se 
desconecte o la conectividad con el servidor se pierda, o cuando el jugador desee jugar offline sin consumir los
datos de su movil.

Para conseguir esto se ha desarrollado una arquitectura como la presentada a continuación.

[[https://github.com/Candle-Games/pestis/wiki/images/client-server-architecture.png|alt=Arquitectura multijugador]]

## Arte visual
### Personajes
#### Protagonista 1
_-Concepto, bocetos, beauties, animaciones, ... del personaje 1-_
#### Protagonista 2
_-Concepto, bocetos, beauties, animaciones, ... del personaje 2-_
#### Enemigo 1
_-Concepto, bocetos, beauties, animaciones, ... del enemigo 1-_
#### Enemigo 2
_-Concepto, bocetos, beauties, animaciones, ... del enemigo 2-_

### Escenarios/Mapas

### Mapa 1
_-Concepto, bocetos, diseño, ... del escenario 1-_

### Mapa 2
_-Concepto, bocetos, diseño, ... del escenario 1-_

### Props
_- Como los anteriores, para cada objeto del gameplay-_

## Arte sonoro

### Main theme
_-Influencias, ideas, tema principal-_

### Banda sonora
_-Influencias, ideas, banda sonora in game-_

### Efectos de sonido
_-Influencias, ideas, otros efectos de sonido-_

## UX/UI

### Esquema de Navegación
_-Esquema/diagrama de navegación-_

### Pantallas e interfaces de usuario

#### Boot/splash screens

#### Pantalla Menu principal
_- Bocetos, diseños, versiones desktop y movil -_

#### Pantalla de configuración
_- Bocetos, diseños, versiones desktop y movil -_

#### Pantalla de Créditos
_- Bocetos, diseños, versiones desktop y movil -_

### Esquemas de control
_- Esquemas de control en movil y desktop-_

