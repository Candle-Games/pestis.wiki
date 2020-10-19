# Pestis (codename) Game Design Document

# Tabla de contenidos

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Visión general](#visi%C3%B3n-general)
  - [Concepto](#concepto)
  - [Resumen de las mecánicas base](#resumen-de-las-mec%C3%A1nicas-base)
  - [Plataformas](#plataformas)
  - [Influencias](#influencias)
- [Modelo de negocio y formas de monetización](#modelo-de-negocio-y-formas-de-monetizaci%C3%B3n)
- [Historia y Gameplay](#historia-y-gameplay)
  - [Historia](#historia)
    - [Tutorial](#tutorial)
    - [Capítulo 1](#cap%C3%ADtulo-1)
    - [Capítulo 2](#cap%C3%ADtulo-2)
    - [Capítulo 3](#cap%C3%ADtulo-3)
    - [Capítulo 4](#cap%C3%ADtulo-4)
    - [Capítulo 5](#cap%C3%ADtulo-5)
    - [Capítulo 6](#cap%C3%ADtulo-6)
    - [Capítulo 7](#cap%C3%ADtulo-7)
    - [Capítulo 8](#cap%C3%ADtulo-8)
    - [Capítulo 9](#cap%C3%ADtulo-9)
    - [Capítulo 10](#cap%C3%ADtulo-10)
  - [Personajes](#personajes)
    - [Protagonista 1](#protagonista-1)
    - [Protagonista 2](#protagonista-2)
    - [Cambiaformas](#cambiaformas)
      - [*Sombra*](#sombra)
      - [*Cara*](#cara)
      - [*Niño*](#ni%C3%B1o)
      - [*Esqueleto*](#esqueleto)
    - [Enemigo 2](#enemigo-2)
  - [Gameplay](#gameplay)
    - [**Multijugador: Comunicaciones**](#multijugador-comunicaciones)
    - [**Multijugador: Inventario**](#multijugador-inventario)
- [Especificaciones y Diseño](#especificaciones-y-dise%C3%B1o)
  - [Controles](#controles)
    - [In game](#in-game)
    - [En los menús](#en-los-men%C3%BAs)
  - [Mapas/Escenarios](#mapasescenarios)
  - [Multiplayer](#multiplayer)
    - [Mensajes del sistema de comunicaciones](#mensajes-del-sistema-de-comunicaciones)
- [Arte visual](#arte-visual)
  - [Personajes](#personajes-1)
    - [Protagonista 1](#protagonista-1-1)
    - [Protagonista 2](#protagonista-2-1)
    - [Enemigo 1](#enemigo-1)
    - [Enemigo 2](#enemigo-2-1)
  - [Escenarios/Mapas](#escenariosmapas)
  - [Mapa 1](#mapa-1)
  - [Mapa 2](#mapa-2)
  - [Props](#props)
- [Arte sonoro](#arte-sonoro)
  - [Main theme](#main-theme)
  - [Banda sonora](#banda-sonora)
  - [Efectos de sonido](#efectos-de-sonido)
- [UX/UI](#uxui)
  - [Esquema de Navegación](#esquema-de-navegaci%C3%B3n)
  - [Pantallas e interfaces de usuario](#pantallas-e-interfaces-de-usuario)
    - [Boot/splash screens](#bootsplash-screens)
    - [Pantalla Menu principal](#pantalla-menu-principal)
    - [Pantalla de configuración](#pantalla-de-configuraci%C3%B3n)
    - [Pantalla de Créditos](#pantalla-de-cr%C3%A9ditos)
  - [Esquemas de control](#esquemas-de-control)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Visión general

### Concepto

Pestis es una aventura gráfica desarrollada un ambiente de terror.

En ella, nos meteremos en la piel de un par de niños que se ven forzados
a escapar de numerosos monstruos, entre ellos un *cambiaformas* que se
cuela en su habitación una noche...

### Resumen de las mecánicas base

* **Escondite**: Ciertas zonas del escenario permitirán al jugador
  esconderse del monstruo de la zona en la que se encuentre. De esta
  forma, deberá encontrar una forma de avanzar poco a poco, y siempre
  buscando escondites para evitar perder.
* **Chat por señales**: Habrá, a modo de única forma de comunicación, 4
  o 5 “gestos”, como “avanza”, “cuidado”, “me sigue el monstruo” ...
* **Linterna del Miedo**: Indica el nivel de “cordura” (al ser un niño,
  nivel de “miedo”). Según se vaya llenando, el audio comenzará a
  engañarnos, sonando el monstruo en zonas en las que no está, pudiendo
  llevar al jugador en dirección al “monstruo”. Con el Miedo al máximo,
  el niño no podrá correr, y habrá una posibilidad de que se asuste y
  grite si se encuentra escondido.
* **Iluminación**: Algunos enemigos pueden ver la luz de la linterna
  mejor que al propio jugador, de tal forma que el jugador se verá
  obligado a ir a oscuras en tramos del juego cercanos al monstruo.
* **Muertes**: Cada vez que el jugador muera, habrá un temporizador
  variable que el jugador no verá, tras lo cual aparecerá un screamer de
  algún tipo.
* **Zonas poco accesibles**: El jugador podrá acceder a zonas a las que
  ciertos monstruos no podrán acceder, para escapar de ellos (tales como
  grietas en paredes, resquicios en barricadas...).

### Plataformas

- PC/Mac (navegador web)
- Tablet (navegador web)
- Movil (navegador web)

### Influencias

* **Fran Bow**: Aventura gráfica 2D de resolución de puzzles, con
  temática de terror e historia por capítulos.
  https://store.steampowered.com/app/362680/Fran_Bow/

* **Gnarled Hag**: Juego de "encuentra la salida", en 2D, con temática
  de terror e historia simple. https://pompasaur.itch.io/gnarled-hag

* **Creepy Tale**: Juego de "encuentra la salida", en 2D, con temática
  deterror y elementos de plataformeo.
  https://store.steampowered.com/app/1224020/Creepy_Tale/

## Modelo de negocio y formas de monetización

El juego final constará de diez episodios, de los cuales, los dos
primeros (y el tutorial) se podrán descargar gratis. Sin embargo, se
deberán comprar el resto de episodios (por separado o en packs), de
forma parecida a los juegos de Telltale.

## Historia y Gameplay

Dos niños deberán escapar de una ciudad asolada por la peste negra,
ayudados por un doctor. Por el camino descubrirán qué ha llevado a un
grupo de monstruos, liderados por un demonio, a asolar la ciudad, y las
oscuras causas de esta enfermedad.

### Historia

_-Aqui va la historia con el mayor nivel de detalle posible-_

#### Tutorial

_-historia del tutorial-_ [CINEMÁTICA] Dos niños vuelven a su casa, en
las afueras de la ciudad (X), viéndose de fondo dos linternas sobre una
mesa. Siguiente viñeta: (recuerdo) Los niños en la cama son
tranquilizados por su padre, que les dice que son "linternas especiales,
que siempre les ayudarán a ver los peligros". Siguiente viñeta: Los
niños abren una puerta (linterna en mano) y en el fondo de una estancia
a oscuras aparecen dos adultos tumbados en una cama. Siguiente viñeta:
los niños alimentan a sus padres. Siguiente viñeta: Los niños lloran en
la cama de su habitación (ventana de fondo, aparece el demonio
sonriendo)[FIN]

Un niño pregunta que qué era lo de la ventana, y el otro le responde que
deberían ir a comprobar si sus padres están bien. Se libera el
movimiento y deberán recoger las linternas de la planta baja para ir a
la habitación de sus padres, ya que ya es de noche. Tras llegar a la
habitación de sus padres, se escucha un gruñido, y se tienen que
esconder en 5 seg. Aparece el *cambiaformas* y mata a los padres en una
cinemática. Los niños deberán esquivarlo por toda la casa para salir de
la misma. [FIN DEL EPISODIO]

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

#### Cambiaformas

Este enemigo perseguirá a los dos protagonistas en las afueras de la
ciudad. Adoptará, según la situación, cuatro aspectos distintos, con
diferentes características:

##### *Sombra*

Forma que usará de transición entre la forma *Cara*, la que más usa, y
su forma *Esqueleto*. La utilizará para no llamar la atención, ya que es
translúcida, aunque no podrá atacar al jugador usando esta forma. El
punto débil de esta transformación es su escasa velocidad. Los ojos
tendrán un color morado muy claro, casi blanco.

##### *Cara*

En esta forma, el monstruo tendrá unas manos muy largas que alargará en
dirección al jugador cuando se acerque un poco a él. Caminará
“enchepado”, moviendo la cabeza hacia arriba y abajo, tanto para andar o
para perseguir a los jugadores. La nariz asomará un poco, y en el
momento que detecte al protagonista (animación de correr), una sonrisa
alargada y antinatural asomará a la altura de los ojos.  
Lo único visible serán las manos, acabadas en dedos alargados y la cara
(de un morado muy claro) semitapada por una capa negra que tapa el resto
de su cuerpo. Es la forma más recurrente del Cambiaformas, y con la que
más cómodo se siente.

##### *Niño*

En esta forma, el monstruo se desplazará lento, con un andar torpe.
Podrá seguir al jugador aunque atraviese resquicios por los que los
monstruos de tamaño normal no lo pueden seguir. No será capaz de
mantener esta forma durante mucho tiempo, y cada cierto tiempo tendrá
una posibilidad de adoptar esta forma desde la forma *Caras*. También
usará esta forma para seguir al jugador si este ha pasado por una
abertura muy pequeña (entre 10 y 20 segundos después de que el jugador
haya pasado). En cuanto a sudescripción física, se trata de un niño con
colmillos prominentes y garras, además de enormes ojos. La ropa es
irrelevante, pero la cara tendrá el mismo tono morado claro que la de la
forma “Caras”.

##### *Esqueleto*

La forma más peligrosa del monstruo es prácticamente un esqueleto con
piel, que siempre sonreirá, enseñando unos dientes muy alargados, y con
unos ojos brillando en rojo. A diferencia de la forma del niño, esta
forma requerirá pasar primero por la forma Sombra (y estar 5 segundos en
ella). Sus ojos brillan en la oscuridad, y tendrá un rango de visión
mucho más largo que el resto de formas, viendo al jugador desde fuera de
la pantalla de visión, y siendo además capaz de ver ligeramente en la
oscuridad, pudiendo detectar al jugador si se encuentra muy cerca
(aunque esté a oscuras), y verá también al jugador si tiene la linterna
encendida (aunque esté escondido).

#### Enemigo 2

_-descripción del enemigo 2-_

### Gameplay

_-aqui van todas las mecanicas del juego-_

#### **Multijugador: Comunicaciones**

En el modo multijugador, los jugadores dispondrán de una serie de gestos
con el fin de comunicarse y avisar al otro jugador de peligros:
* **Cuidado!** avisará de algún peligro cercano
* **Ayuda!** avisará de que el jugador se encuentra en problemas con
  algún monstruo
* **Yo haré de cebo!** avisará de que el jugador intentará atraer la
  atención de algún enemigo para que su compañero resuelva algún puzle
* **Ven!** avisará de que el jugador necesita que el otro jugador vaya a
  su posición

#### **Multijugador: Inventario**

En el modo multijugador, los jugadores dispondrán de un inventario
compartido, de tal forma que lo que recoja cualquiera de los jugadores
podrá ser utilizado por cualquiera de ellos, de forma que se eviten
problemas con los objetos clave en los puzles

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
- **Enter - Space - Ratón - Touch**: para seleccionar una opción del
  menú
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
  - **collisions**: (los objetos con los que colisiona - muros, paredes
    \- y/o interactua el personaje)
- El formato de exportación en Tiled será **JSON**

### Multiplayer

El modo multijugador permitirá a un segundo jugador controlar el segundo
personaje del juego. El juego debe poder cambiar entre el modo
singleplayer y el modo multiplayer de forma transparente, cuando uno de
los jugadores se desconecte o la conectividad con el servidor se pierda,
o cuando el jugador desee jugar offline sin consumir los datos de su
movil.

Para conseguir esto se ha desarrollado una arquitectura como la
presentada a continuación.

[[https://github.com/Candle-Games/pestis/wiki/images/client-server-architecture.png|alt=Arquitectura multijugador]]

#### Mensajes del sistema de comunicaciones

* Evento **Input**: emitido por el input-system, recibido por el
  game-enginge, representa la entrada del usuario

Representado como un Integer de javascript (64 bits) en el que el byte
menos significativo contiene flags de comandos tipo switch (0 - no
activo, 1 - activo) para teclas y similares, y el byte mas significativo
para comandos sin estado.

```
0 0 0 0 0 0 0 0 X 0 0 0 0 0 0 0 
--------------- | | | | | | | --> UP
      |         | | | | | | ----> DOWN
      |         | | | | | ------> LEFT
      |         | | | | --------> RIGHT
      |         | | | ----------> ACTION1
      |         | | ------------> ACTION2
      |         | --------------> ACTION3
      |         ----------------> ** no usado **
      --------------------------> Comandos
```

* Evento **GameState**: emitido por el game-engine, recibido por el
  input system, representa el estado actual de la partida

Se representa como un ArrayBuffer de UInt8Array de javascript (n x 8
bits) que contiene una lista de definiciones de estado de distintos
elementos del videojuego. Puede contener el estado completo o parcial de
la partida en cualquier momento del tiempo. Normalmente en el arranque
de la partida se enviará el estado completo y posteriormente tan solo
actualizaciones del estado del juego, con el objetivo de que otros
sistemas como el render-system representen el estado del juego actual.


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

