# Pestis (codename) Game Design Document

## Visión general

### Concepto
Pestis es una aventura gráfica desarrollada un ambiente de terror.

En ella, nos meteremos en la piel de un par de niños que se ven forzados a escapar de numerosos monstruos, entre ellos un *cambiaformas* que se cuela en su habitación una noche...# 

### Resumen de las mecánicas base

* **Escondite**: Ciertas zonas del escenario permitirán al jugador esconderse del monstruo de la zona en la que se encuentre. De esta forma, deberá encontrar una forma de avanzar poco a poco, y siempre buscando escondites para evitar perder.
* **Chat por señales**: Habrá, a modo de única forma de comunicación, 4 o 5 “gestos”, como “avanza”, “cuidado”, “me sigue el monstruo” ...
* **Linterna del Miedo**: Indica el nivel de “cordura” (al ser un niño, nivel de “miedo”). Según se vaya llenando, el audio comenzará a engañarnos, sonando el monstruo en zonas en las que no está, pudiendo llevar al jugador en dirección al “monstruo”. Con el Miedo al máximo, el niño no podrá correr, y habrá una posibilidad de que se asuste y grite si se encuentra escondido. 
* **Iluminación**: Algunos enemigos pueden ver la luz de la linterna mejor que al propio jugador, de tal forma que el jugador se verá obligado a ir a oscuras en tramos del juego cercanos al monstruo. 
* **Muertes**: Cada vez que el jugador muera, habrá un temporizador variable que el jugador no verá, tras lo cual aparecerá un screamer de algún tipo. 
* **Zonas poco accesibles**: El jugador podrá acceder a zonas a las que ciertos monstruos no podrán acceder, para escapar de ellos (tales como grietas en paredes, resquicios en barricadas...).

### Plataformas
- PC/Mac (navegador web)
- Tablet (navegador web)
- Movil (navegador web)

### Influencias
* **Fran Bow**: Aventura gráfica 2D de resolución de puzzles, con temática de terror e historia por capítulos.
https://store.steampowered.com/app/362680/Fran_Bow/

* **Gnarled Hag**: Juego de "encuentra la salida", en 2D, con temática de terror e historia simple.
https://pompasaur.itch.io/gnarled-hag

* **Creepy Tale**: Juego de "encuentra la salida", en 2D, con temática deterror y elementos de plataformeo.
https://store.steampowered.com/app/1224020/Creepy_Tale/

## Modelo de negocio y formas de monetización

El juego final constará de diez episodios, de los cuales, los dos primeros (y el tutorial) se podrán descargar gratis. Sin embargo, se deberán comprar el resto de episodios (por separado o en packs), de forma parecida a los juegos de Telltale.

## Historia y Gameplay

Dos niños deberán escapar de una ciudad asolada por la peste negra, ayudados por un doctor. Por el camino descubrirán qué ha llevado a un grupo de monstruos, liderados por un demonio, a asolar la ciudad, y las oscuras causas de esta enfermedad.

### Historia
_-Aqui va la historia con el mayor nivel de detalle posible-_
#### Tutorial
_-historia del tutorial-_
#### Capítulo 1
_-historia del capítulo 1-_
#### Capítulo 2
_-historia del capítulo 2-_
#### Capítulo 3
_-historia del capítulo 3-_
#### Capítulo 4
_-historia del capítulo 4-_
#### Capítulo 5
_-historia del capítulo 5-_
#### Capítulo 6
_-historia del capítulo 6-_
#### Capítulo 7
_-historia del capítulo 7-_
#### Capítulo 8
_-historia del capítulo 8-_
#### Capítulo 9
_-historia del capítulo 9-_
#### Capítulo 10
_-historia del capítulo 10-_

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

