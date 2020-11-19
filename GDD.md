# Pestis (codename) Game Design Document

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
    - [Protagonistas 1](#protagonistas-1)
    - [Protagonista 2](#protagonista-2)
    - [Médico de la Peste](#m%C3%A9dico-de-la-peste)
    - [Cambiaformas](#cambiaformas)
      - [*Sombra*](#sombra)
      - [*Cara*](#cara)
      - [*Niño*](#ni%C3%B1o)
      - [*Esqueleto*](#esqueleto)
    - [Demonio (Tutorial)](#demonio-tutorial)
    - [Cuervos](#cuervos)
  - [Gameplay](#gameplay)
    - [Multijugador: Comunicaciones](#multijugador-comunicaciones)
    - [Multijugador: Inventario](#multijugador-inventario)
    - [Interacciones con el entorno: Luces](#interacciones-con-el-entorno-luces)
    - [Interacciones con el entorno: Puertas laterales](#interacciones-con-el-entorno-puertas-laterales)
    - [Interacciones con el entorno: Objetos clave](#interacciones-con-el-entorno-objetos-clave)
    - [Interacciones con el entorno: Puertas frontales y grietas](#interacciones-con-el-entorno-puertas-frontales-y-grietas)
    - [Interacciones con el entorno: Lugares seguros](#interacciones-con-el-entorno-lugares-seguros)
    - [Interacciones con enemigos: Miedo](#interacciones-con-enemigos-miedo)
    - [Interacciones con enemigos: Sonido](#interacciones-con-enemigos-sonido)
    - [Interacciones con enemigos: Linterna del Miedo](#interacciones-con-enemigos-linterna-del-miedo)
    - [Interacciones con enemigos: Tiempo de Reacción](#interacciones-con-enemigos-tiempo-de-reacci%C3%B3n)
- [Especificaciones y Diseño](#especificaciones-y-dise%C3%B1o)
  - [Controles](#controles)
    - [In game](#in-game)
    - [En los menús](#en-los-men%C3%BAs)
  - [Mapas/Escenarios](#mapasescenarios)
    - [Capas de tiles y/o objetos de visualización:](#capas-de-tiles-yo-objetos-de-visualizaci%C3%B3n)
    - [Capas de objetos:](#capas-de-objetos)
  - [Animaciones de los personajes](#animaciones-de-los-personajes)
  - [Multiplayer](#multiplayer)
    - [Mensajes del sistema de comunicaciones](#mensajes-del-sistema-de-comunicaciones)
- [Arte visual](#arte-visual)
  - [Personajes](#personajes-1)
    - [Protagonista 1](#protagonista-1)
    - [Protagonista 2](#protagonista-2-1)
    - [Cuervo](#cuervo)
    - [Demonio](#demonio)
    - [Criatura Cambiaformas](#criatura-cambiaformas)
  - [Escenarios/Mapas](#escenariosmapas)
  - [Mapa 1](#mapa-1)
  - [Mapa 2](#mapa-2)
  - [Props](#props)
- [Arte sonoro](#arte-sonoro)
  - [Notas generales](#notas-generales)
  - [Tema princial](#tema-principal)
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
Pestis es un juego de plataformas y puzles en scroll lateral con elementos de terror.

En ella, nos meteremos en la piel de un par de niños que se ven forzados a escapar de numerosos monstruos, entre ellos un *cambiaformas* que se cuela en su habitación una noche...

### Resumen de las mecánicas base

* **Escondite**: Ciertas zonas del escenario permitirán al jugador esconderse del monstruo de la zona en la que se encuentre. De esta forma, deberá encontrar una forma de avanzar poco a poco, y siempre buscando escondites para evitar perder.
* **Linterna del Miedo**: Indica el nivel de “cordura” (al ser un niño, nivel de “miedo”). Según se vaya llenando, el audio comenzará a engañarnos, sonando el monstruo en zonas en las que no está, pudiendo llevar al jugador en dirección al “monstruo”. Con el Miedo al máximo, el niño no podrá correr, y habrá una posibilidad de que se asuste y grite si se encuentra escondido.
* **Iluminación**: Algunos enemigos pueden ver la luz de la linterna mejor que al propio jugador, de tal forma que el jugador se verá obligado a ir a oscuras en tramos del juego cercanos al monstruo.
* **Muertes**: Cada vez que el jugador muera, habrá un temporizador variable que el jugador no verá, tras lo cual aparecerá un screamer de algún tipo.
* **Zonas poco accesibles**: El jugador podrá acceder a zonas a las que ciertos monstruos no podrán acceder, para escapar de ellos (tales como grietas en paredes, resquicios en barricadas...).

### Plataformas
- PC/Mac (navegador web)
- Tablet (navegador web)
- Movil (navegador web)

### Influencias
* **Fran Bow**: Aventura gráfica de resolución de puzzles, con temática de terror e historia por capítulos.
https://store.steampowered.com/app/362680/Fran_Bow/

* **Gnarled Hag**: Juego de "encuentra la salida", en 2D, con temática de terror e historia simple.
https://pompasaur.itch.io/gnarled-hag

* **Creepy Tale**: Juego de "encuentra la salida", en 2D, con temática deterror y elementos de plataformeo.
https://store.steampowered.com/app/1224020/Creepy_Tale/

## Modelo de negocio y formas de monetización
El juego esta planteado para un publico joven, PEGI 12, debido a las escenas con cierta
violencia de fantasía y sonidos y situaciones de terror. [FUENTE](https://pegi.info/es/node/59)

gracias a que su primer capítulo será gratuito, consideramos que el juego
también será atrayente para este público joven. Las próximas entregas
serían de pago, haciendo que sea un producto cómodo de adquirir y consumir.

Tenemos planteado añadir bastantes métodos de monetización, los cuales incluyen
paquetes de capítulos como suscripción a nuestro "Pestis Pass", el cual permitirá
adquirir los episodios futuros con un ligero descuento.
nuestra tienda tendrá una moneda virtual llamada "Candle Coin", que permitirá a
los compradores adquirir nuestros productos de forma más cómoda, así como
utilizarlas para apoyar futuros proyectos.

Ofreceríamos Skins de personajes, para modificar visualmente nuestra
experiencia, y personalizar a nuestros jugadores. 
En un futuro implementaremos herramientas de desarrollo para contribuidores
con una licencia para desarrollar mapas e historias nuevas para nuestro
juego Pestis.
También tenemos una edición especial para los mecenas tempranos que 
incluiría el álbum de arte conceptual así como la banda sonora del juego.
Tendremos a disposición del publico un "Hall de la fama" donde en las redes
sociales mostraremos a los principales mecenas dependiendo del rango.

Para obtener financiación para el juego usaremos plataformas de crowdfunding.
Dependiendo del rango que se obtenga, los mecenas tendrán diferentes ventajas,
como libros de historia, ilustraciones personalizadas, bundles de cosméticos, etc.

## Historia y Gameplay

Dos niños deberán escapar de una ciudad asolada por la peste negra, ayudados por un doctor. Por el camino descubrirán qué ha llevado a un grupo de monstruos, liderados por un demonio, a asolar la ciudad, y las oscuras causas de esta enfermedad.

### Historia

#### Tutorial
[CINEMÁTICA] Dos niños vuelven a su casa, en las afueras de la ciudad (X), viéndose de fondo dos linternas sobre una mesa. Siguiente viñeta: (recuerdo) Los niños en la cama son tranquilizados por su padre, que les dice que son "linternas especiales, que siempre les ayudarán a ver los peligros". Siguiente viñeta: Los niños abren una puerta (linterna en mano) y en el fondo de una estancia a oscuras aparecen dos adultos tumbados en una cama. Siguiente viñeta: los niños alimentan a sus padres. Siguiente viñeta: Los niños lloran en la cama de su habitación (ventana de fondo, aparece el demonio sonriendo)[FIN]

Un niño pregunta que qué era lo de la ventana, y el otro le responde que deberían ir a comprobar si sus padres están bien. Se libera el movimiento y deberán recoger las linternas de la planta baja para ir a la habitación de sus padres, ya que ya es de noche. Tras llegar a la habitación de sus padres, se escucha un gruñido, y se tienen que esconder en 5 seg. Aparece el *cambiaformas* y mata a los padres en una cinemática. Los niños deberán esquivarlo por toda la casa para salir de la misma.

![](https://i.gyazo.com/c91b6c3796209d24d76a8cd9fdbd5f85.png)

#### Capítulo 1
[CINEMÁTICA] Los niños se encuentran corriendo, y la silueta de un médico de la peste les chista desde un callejón. Al acercarse se ve un grupo de niños escondidos. El médico / narrador les dice que está reuniendo niños para ayudarlos a escapar. Les avisa de que va a ir esperándolos en ciertos lugares para calmarlos y darles indicaciones. También les dice que la puerta de la muralla más próxima se encuentra yendo hacia el *Este* (derecha). Según se están yendo, la última escena muestra a un cambiaformas en su forma de "Sombra" al final del callejón [FIN]

A lo largo del nivel, habrá 2 encuentros/charlas con ese médico, que esperará al jugador en puntos concretos, para después de restaurar su barra de Miedo, se irá para ayudar al resto de niños. Puede informar sobre el lore, dar información del nivel, o simplemente tranquilizar a los niños (preguntando si se encuentran bien, o si han visto al resto). Tras ello, se irá, desapareciendo ese "lugar seguro".
El Plague Dr. les contará a los jugadores que aún no sabe qué quiere el demonio que ha entrado en la ciudad, pero que de ninguna forma va a permitir que este atrape a los niños, diciendo que "Al menos, salvará eso..."
En una segunda zona segura, hablará de que perdió unas notas sobre una investigación acerca de criaturas peligrosas que vivían cerca a lo largo de su última visita al bosque. Le hablará de una quimera que se encontraba cerca de un lago cercano, y de unos seres llamados doppelgänger, una tribu de caníbales que atraen gente adoptando la forma de animales y personas amistosas.

![](https://i.gyazo.com/1d5afcaedd7b801acf48e1b4732500dc.png)

#### Capítulo 2
El jugador se encontrará en la zona de la ciudad cercana a la muralla. en esta parte, no habrá apenas luces, y únicamente habrá una conversación entre el jugador y el Plague Dr. En esta, el médico le contará al jugador que el resto de plague drs. llevan desaparecidos desde el mediodía, y que no tiene ni idea de dónde están. Dice también que se pondrá a investigar sobre ello tras ponerlos a salvo. Al finalizar el nivel, inicia una cinemática.

[CINEMÁTICA] El plague dr. se encuentra en la puerta abierta, mientras un grupo de niños va saliendo, cuando aparece el demonio del tutorial aparece desde detrás de una esquina, y el plague dr. acciona el mecanismo que abría la puerta para que baje ahora, tras lo cual lo rompe. La última imagen muestra al plague dr. huyendo con unos cuantos niños mientras la puerta se encuentra ya medio cerrada, con el demonio y unos cuantos niños detrás [FIN]

![](https://i.gyazo.com/3b7b46c188c2e530abd3c4865d0cc089.png)

#### Capítulo 3
[CINEMÁTICA] El plague dr. se encuentra cabizbajo. A su alrededor hay unos pocos niños (entre ellos los protagonistas). Les informa de un pueblo cercano en el que deberían poder refugiarse, y que él irá investigando por el bosque, ya que hay ciertos rumores que ha oído y no le gustan mucho [FIN]

Primer capítulo en el bosque, perseguidos por hellhounds. Episodio sin mucha verticalidad, salvo por un par de pequeños túneles subterráneos en los que los jugadores se podrán meter, diseñado para que los jugadores distaigan a los perros para que el otro pueda avanzar. Al final del episodio, se encontrarán al plague dr, quien les dará indicaciones para llegar al pueblo a través de unas cuevas un poco más adelante. Los jugadores entrarán en ellas mientras (en algún punto del fondo) un hombre lobo sale de detrás de unos cuantos árboles en dirección a ellos.

#### Capítulo 4
En este capítulo, recorrerán un laberinto de túneles que conforman las cuevas, perseguidos por el hombre lobo. En este capítulo no habrá reuniones con el plague dr, el cual únicamente les hablará desde pequeños resquicios en las cuevas por donde pasa algo de luz para indicarles el camino a seguir. En cierto momento, y sin salir de los túneles, atravesarán una sima que el hombre lobo no podrá saltar, impidiendo así al mismo seguir con la persecución.

#### Capítulo 5
Capítulo que transcurre dentro de las cuevas, y donde todos los monstruos serán los doppelgänger que mencionaba el Plague Dr en su segundo monólogo del capítulo 2. Estos monstruos tomarán la forma del Plague Dr, y atacarán a los jugadores si intentan hablar con ellos en esas falsas "zonas seguras". Al salir de estas cuevas (final) se inicia una cinemática.

[CINEMÁTICA] Los niños, en el bosque, comienzan a ser perseguidos por el hombre lobo, y consiguen huir hasta una cabaña, donde una figura atranca la puerta. El Plague Dr, mientras el hombre lobo intenta entrar, explica que en esa cabaña había almacenadas unas cuantas monedas de plata en la casa, que ha conseguido fundir en la fragua de la parte trasera de la casa, desde donde vio un pueblo vacío, mientras va armando un perno en una ballesta. El hombre lobo irrumpe en la casa, siendo abatido inmediatamente por el plague doctor [FIN]

#### Capítulo 6
[CINEMÁTICA] El Plague Dr. se encuentra impaciente, sentado en una de las casas del pueblo frente a los dos protagonistas. Finalmente asume que no van a llegar más niños, y decide explicarles a los dos protagonistas que, ya que no va a llegar nadie más, que lo esperen allí, ya que irá a ver si los rumores de brujas eran reales en un claro en el que ha descubierto que se podían haber reunido. Los niños lo siguen sin que este se de cuenta [FIN]

En este capítulo, los niños tendrán que subir una colina (bosque en la superficie, con hellhounds y cuervos, y brujas en algunas cuevas dentro de la montaña). Cuando lleguen a la cima de la colina deberán detener, junto al Plague Dr, un ritual en el que las brujas están sacrificando al resto de niños (De fondo, puede observarse un pilar de luz que surge del castillo). Tras interrumpirlo (realmente los niños solo distraerán a las brujas mientras el Plague Dr. atacará a las que realizan el ritual), estas mueren, siendo arrastradas bajo tierra.

[CINEMÁTICA] El Plague Dr. se derrumba, en shock, ya que no ha logrado salvar a prácticamente nadie. A estas alturas está sangrando por varias heridas. Los niños vuelven a la casa del pueblo, siguiendo las órdenes del abatido Plague Dr. Tras irse los niños, este se levanta con mucho esfuerzo y se pone a investigar para qué servía el ritual en un libro que leía una de las brujas en el ritual (desde este plano se verá una daga que sostenía una de las brujas)[FIN]

#### Capítulo 7
[CINEMÁTICA] El Plague Dr. llega a la casa donde encuentra a los niños llorando. Sonríe (de forma siniestra) y les dice que el ritual de las brujas era para encerrar al demonio, y tras reír, les dice que vayan marchando para la ciudad, que él se adelanta. Añade finalmente que seguramente vayan más monstruos a la zona, así que deberían seguirlo de cerca. Tras lo cual sale corriendo en dirección a la ciudad [FIN]

Vuelta por las cuevas a la ciudad, aunque ahora los döpplegangers se convierten en los monstruos que han visto hasta el momento (salvo el demonio). Tras salir, avanzan por el bosque hasta que el dr. les hace unas señas en cierto punto del bosque. Les dice, con una extraña risa, que es más seguro avanzar por los desagües de la parte rica de la ciudad, ya que seguramente hayan cerrado las calles que comunican la parte rica de la ciudad con las afueras. Acto seguido, se va corriendo por las alcantarillas.

#### Capítulo 8
Los niños atraviesan las alcantarillas, donde una enorme cantidad de zombies (los que sobrevivieron a la peste negra, según les dice el Plague Dr.) les empieza a perseguir. No son especialmente rápidos, pero son muchos, y muy sensibles a la luz. En este nivel, habrá una única charla con el dr. aunque no aliviará el nivel de miedo, y el jugador necesitará estar mucho tiempo a oscuras. Lo que sí que hará será ayudar a los protagonistas, hablándoles desde el siguiente punto de control, para así guiarlos. Esta charla/guía recalcará la locura que, poco a poco, se va apoderando del personaje.

#### Capítulo 9
[CINEMÁTICA] El dr. saca de una fuente a los dos niños, riendo y diciendo que lo ha conseguido. Les repite que lo que las brujas querían era frenar al demonio, que usaba la enfermedad para robar la energía a la gente. Les cuenta que las brujas al menos completaron parte del ritual y dejaron un cuchillo que no mataría al demonio, pero lo conseguiría contener. Rápidamente corre en dirección al castillo, riendo y sin preocuparse por los niños [FIN]

Tras avanzar por la parte rica de la ciudad, perseguidos por doctores de la plaga de aspecto siniestro, encuentran el castillo con la puerta de la entrada rota. El demonio del tutorial los estará persiguiendo, y no podrán esconderse si les ve. Para huir del mismo deberán introducirse por huecos (ventanas, barricadas…) por los que no pueda pasar. Sin embargo será mucho más rápido que cualquier otro enemigo, y la cordura de los niños bajará muy rápido a su lado. Esta no se recuperará durante las conversaciones en las “zonas seguras” con el dr. Tras una pelea/puzzle/huida, saltará una cinemática.

[CINEMÁTICA] El dr, escondido en las sombras, consigue apuñalar al demonio mientras perseguía a los chicos, lo que parece acabar con el mismo. Poco después, se ríe y empieza a afirmar ser un “nuevo Mesías” mientras ataca a los niños [FIN]

#### Capítulo 10
[CINEMÁTICA] Los niños se despiertan, encontrándose atados en un sótano. Escuchan la voz distorsionada del Plague Dr desde una sala arriba. Vemos un plano del Plague Dr, que se encuentra en muy mal estado, dando un discurso en una catedral frente a una multitud de doctores, en el que habla de un “sacrificio final”, en el que quemará con los niños para renacer con el poder del Demonio [FIN]

Los niños deberán intentar escapar de la catedral en la que los han secuestrado (ya no poseen las linternas), dando lugar a una lucha/puzzle con el dr, en la que la catedral empezará a arder. A lo largo del nivel, el Plague Dr. empezará a revelar que, pese a que el gremio en un principio quería ayudar a la gente, acabó corrompiéndose debido a priorizar la riqueza de los que vivían en el castillo. Revela que todo lo ocurrido esa noche fue debido a que necesitaban un "Elegido" que derrotase a las brujas y se sacrificara con algo importante para él, para renacer con fuerza para guiar al Culto. A mitad del nivel, se iniciará un incendio. Tras llegar a un punto cercano a la salida, habrá una cinemática con elección (en la que cada jugador podrá elegir independientemente).

[CINEMÁTICA] El dr, herido y aparentemente cuerdo y arrepentido (ya sin máscara), les dice a los niños que sigue habiendo un riesgo de que uno de los tres tuviera aún al demonio en su interior. Dice que, si mueren sin seguir el ritual, el demonio seguirá muerto y no podrá matar a más gente, pero si escapan, podría regresar.

Si el jugador confía en su palabra, los 3 se abrazan, y en la siguiente imagen se ve cómo se derrumba la catedral. Momentos después, de los escombros y la ceniza empieza a asomar la garra del demonio. Créditos [FIN]

Si el jugador desconfía, los niños intentarán escapar, pero el dr. conseguirá retener a uno de ellos el tiempo suficiente para que una viga se derrumbe sobre ambos, sin poder hacer el otro niño nada. Tras volver a su casa, el niño superviviente irá a su habitación y comenzará a llorar en su cama. Al rato, se enfocará a la ventana, donde el demonio se asomará de repente sonriendo. Créditos [FIN]

### Personajes
#### Protagonistas 1
Niño (o niña) asustadizo, pobre, que (desde mitad del tutorial) siempre lleva encima una linterna que, aparte de aportar visión, indica el nivel de miedo del personaje. Sus enormes ojos, linterna, y la mochila que cuelga de su cinturón (sobre la que siempre tendrá una mano) son sus elementos más destacables, además de su ropa en tonos de rojo.
Altura: 130cm

#### Protagonista 2
Es como el protagonista 1, pero en azul

#### Médico de la Peste
Alto y delgado, siempre va encapuchado y usando su traje, que se irá deteriorando según avance la partida. Será simpático y estará siempre preocupado por todos los niños, que serán su principal motivación para investigar qué está pasando. No tendrá animación de movimiento, aunque sí tendrá animación en la que se le vea respirar (más que nada para que destaque si se le ha colocado en un sitio oscuro o en el que es difícil de ver).
Los monsruos no se acercarán a 10m de él.
Altura: 165cm
Recuperación de "miedo": 7/seg durante 10 segs tras iniciar su conversación a todos los jugadores que se encuentren a 10m de él.

#### Cambiaformas
Este enemigo perseguirá a los dos protagonistas en las afueras de la ciudad. Adoptará, según la situación, cuatro aspectos distintos, con diferentes características:
##### *Sombra*
Forma que usará de transición entre la forma *Cara*, la que más usa, y su forma *Esqueleto*. La utilizará para no llamar la atención, ya que es translúcida, aunque no podrá atacar al jugador usando esta forma. El punto débil de esta transformación es su escasa velocidad. Los ojos tendrán un color morado muy claro, casi blanco.
Daños al "miedo": 1/seg
Radio de búsqueda: 0 (no tiene, ya que no ataca)
Radio de terror: 5m
Altura: 100cm
##### *Cara*
En esta forma, el monstruo tendrá unas manos muy largas que alargará en dirección al jugador cuando se acerque un poco a él. Caminará “enchepado”, moviendo la cabeza hacia arriba y abajo, tanto para andar o para perseguir a los jugadores.
La nariz asomará un poco, y en el momento que detecte al protagonista (animación de correr), una sonrisa alargada y antinatural asomará a la altura de los ojos.
Lo único visible serán las manos, acabadas en dedos alargados y la cara (de un morado muy claro) semitapada por una capa negra que tapa el resto de su cuerpo. Es la forma más recurrente del Cambiaformas, y con la que más cómodo se siente.
Altura: 160cm
Daños al "miedo": 3/seg
Radio de búsqueda: 5m
Radio de terror: 10m
##### *Niño*
En esta forma, el monstruo se desplazará lento, con un andar torpe. Podrá seguir al jugador aunque atraviese resquicios por los que los monstruos de tamaño normal no lo pueden seguir.
No será capaz de mantener esta forma durante mucho tiempo, y cada cierto tiempo tendrá una posibilidad de adoptar esta forma desde la forma *Caras*. También usará esta forma para seguir al jugador si este ha pasado por una abertura muy pequeña (entre 10 y 20 segundos después de que el jugador haya pasado).
En cuanto a sudescripción física, se trata de un niño con colmillos prominentes y garras, además de enormes ojos. La ropa es irrelevante, pero la cara tendrá el mismo tono morado claro que la de la forma “Caras”.
Altura: 110cm
Daños al "miedo": 2/seg
Radio de búsqueda: 5m
Radio de terror: 5m
##### *Esqueleto*
La forma más peligrosa del monstruo es prácticamente un esqueleto con piel, que siempre sonreirá, enseñando unos dientes muy alargados, y con unos ojos brillando en rojo. A diferencia de la forma del niño, esta forma requerirá pasar primero por la forma Sombra (y estar 5 segundos en ella).
Sus ojos brillan en la oscuridad, y tendrá un rango de visión mucho más largo que el resto de formas, viendo al jugador desde fuera de la pantalla de visión, y siendo además capaz de ver ligeramente en la oscuridad, pudiendo detectar al jugador si se encuentra muy cerca (aunque esté a oscuras), y verá también al jugador si tiene la linterna encendida (aunque esté escondido). Sus movimientos serán muy exagerados, andando con grandes zancadas, y moviendo los brazos de forma exagerada.
Altura: 180cm
Daños al "miedo": 4/seg
Radio de búsqueda: 10m
Radio de terror: 20m

####
Los cambiaformas estarán inicialmente en su forma "caras" al cargarse cualquier nivel. Al encontrarse los jugadores a 20m o menos, y no haberlos detectado, tendrán un 10% de probabilidades cada 10s de adoptar la forma "sombra", transformándose en la forma "caras" tan pronto como detecten a los jugadores, comenzando a perseguirles.
Cuando (a partir del nivel 1) el cambiaformas se acerque a alguna zona con muchos escondites / obstáculos, podrá adoptar la forma de "niño" para emboscar al jugador desde el escondite (dependiendo de lo rápido que se pueda implementar) / atravesar el obstáculo.
Cuando se encuentren en zonas sin iluminación, si detectan a los jugadores, tomarán durante 5 segundos la forma "sombras", tras lo que pasarán a la forma "esqueleto".
Todos los cambiaformas detectarán al jugador si se encuentran en los límites de la pantalla y miran en su dirección y no hay una pared u obstáculo de por medio (salvo en la forma "esqueleto", que podrá detectarlo desde 2m más adelante que el límite de la pantalla, y la forma "sombra" queúnicamente lo seguirá).
Al dejar de perseguir al jugador (tras esconderse este, habrá unos 10 segundos en los que los enemigos se mantendrán cerca del escondite), los enemigos volverán a su spawnpoint, en la misma posición que al iniciarse la partida.

#### Demonio (Tutorial)
Este enemigo se dedicará a bajar nuestra cordura apareciendo mirando tras las ventanas, apareciendo con una muy baja frecuencia para aumentar en gran medida el nivel de miedo. En este punto, el demonio no tendrá animación de movimiento, más allá de un posible breve parpadeo. El físico que el jugador percibirá será su cara, enormes colmillos y sus cuernos, con unos ojos amarillos que destacan sobre su cara roja.
Cada 20 - 30 segs del juego, aparecerá en una ventana al azar de la casa, estén en la habitación los jugadores o no.
Altura: 250cm
Daños al "miedo": 4/seg
Radio de búsqueda: 10m
Radio de terror: 10m

#### Cuervos
Este enemigo aparecerá a lo largo de todo el juego en zonas altas o abiertas, pudiendo llegar a acumularse varios en una misma zona. Verlos o esconderse de ellos no influirá en el nivel de miedo del protagonista, pero ser atrapado por uno le subirá de forma considerable el nivel de miedo, y lo dejará quieto un breve periodo de tiempo.
Tendrán 3 posibles formas: Un cuervo con un ojo colgando, un cuervo "normal" (sin ninguna deformidad aparente), y un cuervo con las tripas colgando. Se desplazarán volando, aunque podrán posarse en el suelo, y seguirán al jugador por grietas y puertas abiertas, pero no podrán abrirlas, volviendo a su punto de respawn en el caso de no poder alcanzar al jugador.
Todas ellas atacarán a los jugadores, pero se saldrán de pantalla cuando se escondan los jugadores (o cuando pasen a un nivel inferior a aquel en el que se han encontrado a los jugadores)
Altura: 80cm

### Gameplay
_-aqui van todas las mecanicas del juego-_

#### Multijugador: Inventario
En el modo multijugador, los jugadores dispondrán de un inventario compartido, de tal forma que lo que recoja cualquiera de los jugadores podrá ser utilizado por cualquiera de ellos, de forma que se eviten problemas con los objetos clave en los puzles
#### Interacciones con el entorno: Luces
Los jugadores podrán encender y apagar luces, que les servirán, tanto para avanzar con los puzles como para evitar ser detectados al usar la linterna (o, simplemente para ver mejor).
#### Interacciones con el entorno: Puertas laterales
Los jugadores podrán abrir y cerrar puertas. Cerradas, les impedirán avanzar o ver la habitación contigua, y la luz tampoco podrá iluminar a través de la puerta.
#### Interacciones con el entorno: Objetos clave
Los jugadores podrán recoger objetos que necesiten para avanzar si interactúan con ellos. De esta forma, los guardarán en un inventario compartido, pudiendo cualquiera de ellos utilizar todos los objetos almacenados para avanzar en la historia.
#### Interacciones con el entorno: Puertas frontales y grietas
Los jugadores podrán interactuar con grietas y puertas para acceder a zonas a las que algunos enemigos no pueden acceder, cambiando de zona de juego (pasando al interior de una casa, una cueva...). Estas puertas estarán siempre cerradas y no dejarán pasar la luz.
#### Interacciones con el entorno: Lugares seguros
Los jugadores podrán restaurar el nivel de miedo cuando se encuentren con el médico de la peste (a partir del cap. 1). En esta zona no pasarán monstruos, que cesarán su persecución cuando se aproximen a estas zonas. Si ignoran el encuentro, no recuperarán su medidor de miedo, y el médico se irá.
#### Interacciones con el entorno: Escondites
Los jugadores podrán agacharse cuando se encuentren al lado de objetos como cajas, armarios, mesas... De esta forma, su personaje se "esconderá" tras ellos, lo que impedirá a los enemigos localizarles. Si se encontraban en persecución, los enemigos se quedarán cerca del escondite, bajando su cordura

#### Interacciones con enemigos: Miedo
Los jugadores jugadores, al verse expuestos a los monstruos, verán aumentar el mivel de miedo de su personaje (el nivel aumenta más rápido cuando huye que cuando se esconde cerca de un enemigo, y a su vez, cuando se esconde cerca de un enemigo aumenta más que en la oscuridad).

Cada segundo que el jugador se encuentre bajo los efectos de **miedo** de un enemigo, aumentará 2X su nivel de miedo (X está especificado en la sección del enemigo en cuestión de este GDD) si se encuentra en el "radio de búsqueda" de un enemigo (X si se encuentra escondido), mientras que aumentará 1.5 X si se encuentra huyendo, y 0.25 si se encuentra en el "radio de terror" del enemigo.

Cada jugador solo podrá sufrir UN efecto de miedo a la vez, es decir, si se encuentra escondiéndose de un enemigo que le causa 1 de miedo cada segundo, y bajo el "radio de terror" de un enemigo que le causa 2 de miedo por segundo, se tiene en cuenta únicamente el segundo (recibiendo 2 de daño por segundo).

#### Interacciones con enemigos: Sonido
Los jugadores jugadores podrán escuchar a todos los enemigos, que harán distintos tipos de sonidos (en función del monstruo), lo que le indicará al jugador cuándo debe esconderse.
#### Interacciones con enemigos: Linterna del Miedo
Los jugadores jugadores poseen un nivel de Miedo, que indicará la Linterna del Miedo, iluminando cada vez menos. Sin embargo, ese no es el único efecto de que aumente el nivel del Miedo. Si el jugador tiene el nivel de miedo suficientemente alto, escuchará a los enemigos en sitios en los que no están (hay una pequeña posibilidad de que grite aleatoriamente si se acerca al límite), y si llega al límite, recuperará algo del nivel quedándose inmediatamente quieto.
#### Interacciones con enemigos: Tiempo de Reacción
Los enemigos poseerán distintos límites de visión para detectar al jugador, así como tiempos de reacción una vez han visto al jugador.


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

En el juego, aparecerá un mensaje al poder interactuar con algún objeto, en el que señale la tecla para interactuar. (Por ejemplo, al acercarnos a una escalera, mostrará "Bajar escalera [S]")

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
- El formato de exportación en Tiled para el juego será **JSON**
#### Capas de tiles y/o objetos de visualización:
Estos son ejemplos, pero se pueden incluir tantas capas de tiles como se quiera...
importante, todas las capas de tiles deben tener una propiedad **depth** para ser renderizadas.

  - **foreground**: (elementos por delante del personaje)
  - **world**: (elementos justo por detras)
  - **background**: (elementos de fondo)

Propiedades de las capas de tiles

  - **depth**: (int, custom): Profundidad en la escena. Profundidad 1 es la capa mas profunda. De ahí en adelante 
    se organizan aumentando la profundidad para acercarnos al jugador. 
    
#### Capas de objetos:
En principio una capa de objetos.

  - **collisions**: (los objetos con los que colisiona - muros, paredes - y/o interactua el personaje)

| Objeto  | type | Otras propiedades | Descripcion |
|---|---|---|---|
| Suelo  | ground | level | Suelo. No se puede atravesar. |
| Pared | ground | level | Paredes. No se pueden atravesar. |
| Techos | ground | level | Techos. No se pueden atravesar. |
| Puerta | door | opened, key | Puertas. Atravesables cuando están abiertas |
| Escaleras | stairs | level | Escaleras. |
| Hueco escaleras | stairs_top | level | Hueco para escaleras. Se pueden atravesar mientras se sube o baja la escalera. |
| Inicio escalera | stairs_bottom | level | Área de subida de escaleras. |
| Éscondite | hideout |  | Lugar donde el personaje puede esconderse |
| Spawn points | spawnpoint | spawn_object |  Punto de inicio en la escena para los personajes, enemimgos, ... |
| Puntos de luz | light | light_on | Punto de luz en la escena. |
| Llaves | key |  | las llaves |
| Salida | exit | to_scene | salida del nivel |

- Propiedades de los objetos:
  - **Type**: (string, incluida):
    - ground: suelo
    - door: puerta (id)
    - key: las llaves que se usan (id) para abrir las puertas
    - hideout: escondite
    - stairs: escaleras
    - stairs_top: área para descender de nivel, normalmente el comienzo de una escalera
    - stairs_bottom: área para ascender de nivel, normalmente el comienzo de una escalera
    - light: punto de luz
    - exit: llegada al final del mapa
  - **level**: (int, custom) Nivel sobre el suelo, 0 es el nivel base. Todos los objetos en el mismo nivel (incluido el suelo) tendrán el mismo valor en esta propiedad.
  - **spawn_object**: (string, custom) Id del personaje a situar en el spawn point.
  - **object_type**: (string, custom) tipo de objeto a spawnear. (playercharacter, enemy, doctor...)
  - **opened**: (bool, custom) Si la puerta está abierta o no.
  - **light_on**: (bool, custom) Si la luz está encendida o no.
  - **to_scene**: (string, custom). la escena a la que se pasa.

[[https://github.com/Candle-Games/pestis/wiki/images/tiled-map.png|alt=Ejemplo de mapa]]

### Animaciones de los personajes

Las animaciones de los personajes se empaquetaran en un atlas de texturas por personaje,
con una carpeta dentro del atlas para cada animación con el nombre de la animación. Se generará un descriptor
JSON del atlas de textura empleando texture packer o alguna herramienta similar. Cosas a tener
en cuenta:

- El nombre del fichero json descriptor del atlas corresponderá con el ID del personaje en cuestión 
  (p.e. **pc1.json** para el player character 1)
- El json del atlas de textura tendrá "carpetas" con el nombre de la animación correspondiente (p.e. **walk**)
- Las texturas y json del atlas generados se subirán al proyecto en la carpeta **resources/sprites** dentro de una subcarpeta
  con el mismo nombre que el ID del personaje (p.e. **resources/sprites/pc1**)
- Además de las texturas y el json del atlas, dentro de la carpeta del personaje se creará un 
  fichero de descripción de las animaciones. Este fichero tendra como nombre el ID del personaje seguido del 
  sufijo **-animations** (p.e. **pc1-animations.json**). Este fichero tendrá un objeto con array de descriptores 
  de animaciones dentro de la clave **animations**, cada una con al menos
  los siguientes campos:
  - **key**: nombre clave de la animación
  - **prefix**: prefijo (carpeta+prefijo de nombre) de los archivos de esta animación dentro del atlas
  - **suffix**: sufijo y/o extensión de los archivos de esta animación dentro del atlas
  - **start**: número del primer frame de la animación
  - **end**: número del último frame de la animación
  - **zeroPad**: numero total de digitos de los números de frames de la animación
  - **frameRate**: frame rate al que hay que ejecutar la animación en su velocidad normal
  - **repeat**: numero de veces a repetir la animación, -1 para repetir de forma infinita
  
Un ejemplo de este fichero de descripción de animaciones con una animación de caminar:

```
{
  "animations": [
    {
      "key": "walk",
        "prefix": "walk/Character",
        "suffix": ".png",
        "start": 1,
        "end": 73,
        "zeroPad":  4,
        "frameRate": 25,
        "repeat": -1
      }
  ]
}
```

### Multiplayer

El modo multijugador permitirá a un segundo jugador controlar el segundo personaje del juego. El juego debe poder
cambiar entre el modo singleplayer y el modo multiplayer de forma transparente, cuando uno de los jugadores se
desconecte o la conectividad con el servidor se pierda, o cuando el jugador desee jugar offline sin consumir los
datos de su movil.

Para conseguir esto se ha desarrollado una arquitectura como la presentada a continuación.

[[https://github.com/Candle-Games/pestis/wiki/images/client-server-architecture.png|alt=Arquitectura multijugador]]

#### Mensajes del sistema de comunicaciones

* Evento **Input**: emitido por el input-system, recibido por el game-enginge, representa la entrada del usuario

Representado como un Integer de javascript (64 bits) en el que el byte menos significativo contiene flags de comandos
tipo switch (0 - no activo, 1 - activo) para teclas y similares, y el byte mas significativo para comandos sin estado.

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

* Evento **GameState**: emitido por el game-engine, recibido por el input system, representa el estado actual de la partida

Se representa como un ArrayBuffer de UInt8Array de javascript (n x 8 bits) que contiene una lista de definiciones de estado
de distintos elementos del videojuego. Puede contener el estado completo o parcial de la partida en cualquier momento
del tiempo. Normalmente en el arranque de la partida se enviará el estado completo y posteriormente tan solo actualizaciones
del estado del juego, con el objetivo de que otros sistemas como el render-system representen el estado del juego actual.



## Arte visual

El arte del videojuego tiene una fuerte inspiración en las ilustraciones de libros y cuadros medievales, y se ha buscado imitar este estilo. El mayor ejemplo de esto son los personajes protagonistas y sus adversarios, como se muestra a continuación:

### Personajes
#### Protagonista 1

El primer protagonista es un niño de unos diez años. Por las mecánicas del propio videojuego, deberá tratarse de un niño asustado y en consecuencia ligeramente encorvado. Además, lleva siempre una linterna de mano con la que guiarse por los escenarios. Se buscaron referencias medievales, siguiendo con la tónica ya mencionada. Estos son algunos ejemplos:

Referencia 1            |  Referencia 2
:-------------------------:|:-------------------------:
<img src="https://github.com/Candle-Games/pestis/wiki/images/medieval-reference-01.jpg" width="450"/> |  <img src="https://github.com/Candle-Games/pestis/wiki/images/medieval-reference-02.jpg" width="400"/>

Partiendo de esta base, se empezó abocetando al personaje, siendo este el primer vistazo del protagonista:

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/character-first-concept.png" width="600">
</p>

Después de eso, se decidió añadirle color al personaje, con especial atención a la iluminación que tendría el juego y como afectaría al personaje:

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/charater-first-color-test.png" width="600">
</p>

Posteriormente, se hizo una prueba de estilo para poder comprobar cómo encajaba el estilo medieval en nuestro personaje:

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/character-style-concept.png" width="600">
</p>

Finalmente, y después de varias versiones del mismo personaje probando diferentes estilos para el cuerpo y la cara, se optó por la siguiente versión del protagonista:

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/character-final.png" width="600">
</p>

Lo siguiente que se hizo, fue pasar el boceto a vectorial. Se usó Adobe Illustrator, ya que resultaba más sencillo para exportarlo a Adobe Animate, donde el personaje fue animado. Este es el personaje vectorizado:

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/pc1-vectorized.png" width="600">
</p>

#### Doctor Plaga

En un inicio, se pensó en que el personaje llevase una linterna al igual que el jugador, pero al final se decidió que llevase un bastón que indicase su profesión.

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/PlagueDr.png" width="600">
</p>

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/PlagueDrvectorized.png" width="600">
</p>

#### Cuervo

El primer enemigo es un cuervo que ha mutado debido a la peste. Por culpa de esta, le cuelgan los ojos pero aún así es capaz de rastrear a los pobres niños desvalidos a través de su olfato.
Este cuervo está basado en las pinturas medievales de pájaros en manuscritos.

<p align="center">
       <img src="https://gyazo.com/ca6476de08f29bac5ef8a09f306c1b9e.png">
</p>

<p align="center">
       <img src="https://gyazo.com/1435439e8d6e5647cbefdab8aee237fc.png">
</p>

#### Demonio

El segundo enemigo es el demonio, basado en la representación de un demonio en la pintura medieval.

<p align="center">
<img src="https://gyazo.com/ec738437ed285f3759fc8840ad8e891f.jpg">

<img src="https://gyazo.com/aafde8b71f73256afc021abb6bb0bdf9.png">
</p>

#### Criatura Cambiaformas
Por último, el cambiaformas. Está basado en Agramón, el demonio del miedo. No hay mucha documentación de este demonio pero suele representarse como una sombra que se convierte en el mayor miedo de quien lo vea. Se empezó con varios bocetos de su forma.

<p align="center">
<img src="https://gyazo.com/c7d9361b3f2dffcfb9ed30520875764d.png">
</p>

Acabando siendo el elegido este:

<p align="center">
<img src="https://gyazo.com/8a9ae611323f911f98902f0a45d7c09e.png">
</p>

Más tarde se decidió que tendría 3 formas: cara, niño y esqueleto

<p align="center">
<img src="https://gyazo.com/08e8b9dc19f21e18478e11d43155dee1.png">

<img src="https://gyazo.com/699860a729c507d83aa7078fc64de138.png">

<img src="https://gyazo.com/4ddde43f6d031a7bd3459fe7ddef5922.png">
</p>

### Escenarios/Mapas

### Tutorial

El escenario del tutorial sería la casa del protagonista. Entro otras decisiones que se tomaron, destaca haber ajustado la altura del edificio y de sus puertas, a la media de altura de la época en la que se inspira nuestro videojuego. 

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/pestis-tutorial-scene.png">
</p>

### Mapa 1

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/level1.png">
</p>

### Mapa 2

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/level2.png">
</p>

### Props
_- Como los anteriores, para cada objeto del gameplay-_

Estos son algunos de los objetos con los que el jugador puede interactuar dentro de los mapas de Pestis:

Cama protagonista  |  Cama padres  | Chimenea | Silla | Cofre |
:-------------------------:|:-------------------------:|:-------------------------:|:-------------------------:|:-------------------------:
<img src="https://github.com/Candle-Games/pestis/wiki/images/child-bed.png" width="250"/> |  <img src="https://github.com/Candle-Games/pestis/wiki/images/parents-bed.png" width="250"/> |  <img src="https://github.com/Candle-Games/pestis/wiki/images/chimney.png" width="250"/>|  <img src="https://github.com/Candle-Games/pestis/wiki/images/chair.png" width="250"/>|  <img src="https://github.com/Candle-Games/pestis/wiki/images/chest.png" width="250"/>

Leña  |  Armario  | Mesilla | Abrigos | Mesa |
:-------------------------:|:-------------------------:|:-------------------------:|:-------------------------:|:-------------------------:
<img src="https://github.com/Candle-Games/pestis/wiki/images/firewood.png" width="250"/> |  <img src="https://github.com/Candle-Games/pestis/wiki/images/closet.png" width="250"/> |  <img src="https://github.com/Candle-Games/pestis/wiki/images/sidetable.png" width="250"/>|  <img src="https://github.com/Candle-Games/pestis/wiki/images/coats.png" width="250"/>|  <img src="https://github.com/Candle-Games/pestis/wiki/images/table.png" width="250"/>

Mercadillo01 |  Mercadillo02  | Mercadillo03 | Mercadillo04 |
:-------------------------:|:-------------------------:|:-------------------------:|:-------------------------:|
<img src="https://github.com/Candle-Games/pestis/wiki/images/stall01.png" width="250"/> |  <img src="https://github.com/Candle-Games/pestis/wiki/images/stall02.png" width="250"/> |  <img src="https://github.com/Candle-Games/pestis/wiki/images/stall03.png" width="250"/>|  <img src="https://github.com/Candle-Games/pestis/wiki/images/stalldrplague.png" width="250"/>| 

## Arte sonoro

### Notas generales
La banda sonora ha sido compuesta de forma original por el compositor del juego haciendo uso del programa FL Studio 20. Los instrumentos usados han sido instrumentos de cuerda, pads o drones graves sintetizados y campanas sintetizadas. La idea era crear una banda sonora que produzca en el jugador miedo pero que también le haga sentir la tragedia causada por la propagación de la peste negra en la ciudad de los protagonistas.

### Tema principal
El tema principal del juego se titula **"The Black Plague"**. En el juego es la música que se escucha en el menú principal. Se trata de un tema musical corto (dura un minuto escaso) con dos partes. La primera parte es una pequeña intro en la que suenan una serie de campanas hechas en un sintetizador tocando una melodía sencilla y lenta (típica de videojuegos o películas de terror) que da paso a la segunda parte que es la principal. En esta segunda parte tenemos unos instrumentos de cuerda tocando una melodía lenta y con un tono trágico.

### Banda sonora
Además del tema principal explicado en el apartado anterior, se han realizado más temas musicales para el juego.

Para empezar todos los niveles han tenido un tema musical ambiental distinto. El objetivo de estos temas ambientales es colocar música de fondo que le produzca una cierta inquietud al jugador y lo haga estar en alerta durante los niveles. Sin embargo, esta música ambiental no debe desviar la atención del jugador con partes melódicas complejas o pegadizas, es por ello que los temas ambientales están compuestos siguiendo un mismo esquema. Por un lado tenemos una serie de instrumentos graves tocando notas largas en bucle (de tal manera que producen una sensación de inquietud) y un instrumento más agudo (unas campanas, unas voces...) que interrumpe la calma que crea el bucle para dar algo de incertidumbre y poner al jugador en alerta. Estos temas son:

**- "Home Scary Home":** Es el tema del nivel de tutorial que tiene lugar en la casa de los protagonistas. El objetivo de este tema es meter al jugador dentro de la piel de los niños, que se han despertado durante la noche en su casa y están merodeando solos por ella sintiendo que no están solos ni seguros.

**- "Desolation":** Es el tema del primer nivel, el cual tiene lugar en la ciudad en la que residen los protagonistas. Lo más destacable del tema son las voces ahogadas que se escuchan de vez en cuando, que interrumpen la calma y dan al jugador esa sensación de estar por la noche en una ciudad desolada por la peste.

**- "Lost Souls":** Es el tema del segundo nivel que también tiene lugar en la ciudad. Sigue una estructura similar al tema anterior.

Además de las músicas ambientales también se ha realizado un tema para situaciones de persecución con los enemigos. Este tema se titula **"Run... or die"** y se trata de una progresión frenética tocada por instrumentos de cuerda que van subiendo y bajando las notas con una percusión metálica de fondo. El tema tiene como objetivo hacer sentir al jugador que está en peligro y hacerle entender que tiene que huir del enemigo. Por otro lado, **"Run... or die"** aparece dentro del juego como música dinámica, es decir, el tema seguirá tocando la progresión de tensión mientras el jugador este huyendo del enemigo en busca de un escondite que lo ponga a salvo, en el momento en el que lo encuentre y se esconda en él durante unos segundos, el tema finalizará y dará paso a la música ambiental del nivel correspondiente.

Por último se ha realizado un tema para los créditos del juego (titulado **"Credits"**), de un tono similar a **"The Black Plague"**.

Enlace a la banda sonora completa del juego: https://soundcloud.com/arodriguezmu/sets/pestis-ost

### Incluir música

Se ha incluido en la carpeta music un archivo .json para indicar la música que se debe añadir al juego y la manera, para ello en el apartado "music" se encuentra un array con todos los sonidos que existen en el juego donde se pueden encontrar dos tipos:

-Música que solo tiene un archivo a reproducir que poseen los siguientes campos:
 - **id:** Indica cual va a ser el identificador de ese sonido
 - **file:** Indica el nombre del fichero de música que se debe cargar en el juego
 - **entry:** (Campo no obligatorio) En el caso de que antes de ejecutar ese sonido se deba reproducir otro antes, indicar el id de ese sonido

Un ejemplo de este fichero de un sonido sería:

```
{
  "music": [
    {
      "id": "desolation",
      "file": "desolation.ogg",
      "entry": "desolation-init"
    },
    {
      "id": "desolation-init",
      "file": "desolation-init.ogg"
    }
  ]
}
```
-Música que se divide en fragmentos para reproducirse en un cierto orden que poseen los siguientes campos:
 - **id:** Indica el identificador de ese grupo de sonidos
 - **prefix:** Indica el prefijo común del archivo de carga de esos sonidos
 - **extension:** Indica la extensión del archivo
 - **first:** Indica el primer número a cargar
 - **last:** Indica el último número a cargar
 - **padding:** relleno numérico
 - **sequence:** (Campo no obligatorio) Objeto que contiene el apartado **start** que indica la secuencia que se debe reproducir antes de que comience el loop y el apartado **loop** que indica la secuencia de ese loop
 - **transition:** (Campo no obligatorio) Indica el id del sonido que se deberá reproducir cuando finalice su reproducción

Un ejemplo de este fichero de sonido sería:

```
{
  "music": [
    {
      "id": "run-or-die",
      "prefix": "run-or-die-",
      "extension": ".ogg",
      "first": 1,
      "last": 6,
      "padding": 4,
      "sequence": {
        "start": "1,2",
        "loop": "3,4,5,6,5,3,4,5,6,3,5,4,6"
      },
      "transition": "run-or-die-transition"
    }
  ]
}
```

También se ha incluido el apartado "scenes" para indicar cual es el música de fondo que se deberá reproducir, para ello se debe añadir un objeto por cada escena, cuyo nombre debe coincidir con la clave de cada escena con un atributo background con el "id" de esa música de fondo

Un ejemplo de este fichero de sonido sería:

```
{
  "scenes": {
    "MainMenu": {
      "background": "black-plague"
    }
  }
}
```

### Efectos de sonido
Se han diseñado múltiples efectos de sonido para el juego. Múltiples efectos de sonido para los enemigos, un efecto de sonido para la muerte del personaje, un efecto de sonido para coger las llaves y otro para las puertas.

## UX/UI

### Esquema de Navegación
_-Esquema/diagrama de navegación-_

### Pantallas e interfaces de usuario

### Pantalla Menu principal

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/mainmenu.jpeg" width="600">
</p>
### Pantalla de configuración

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/optionsmenu.jpeg" width="600">
</p>
### Pantalla de Créditos

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/creditsmenu.jpeg" width="600">
</p>

### Pantalla de Pausa

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/ingamepause.jpeg" width="600">
</p>

### Pantalla de Partidas guardadas


<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/savedgamesmenu.jpeg" width="600">
</p>

<p align="center">
  <img src="https://github.com/Candle-Games/pestis/wiki/images/savedmenu.jpeg" width="600">
</p>

### Esquemas de control
_- Esquemas de control en movil y desktop-_
![](https://i.gyazo.com/03ee604e08f60c26b49f5dc4e29e585d.png)
