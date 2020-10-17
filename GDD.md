# Pestis (codename) Game Design Document

## Especificaciones y Diseño técnico
### Mapas/Escenarios
Requerimientos técnicos básicos:
- Los escenarios se mapean en [**Tiled**](https://www.mapeditor.org/). 
- El tamaño de tiles en tiled es de **16x16 pixels**. 
- El videojuego se presentará en **resolución 720p (1280x720)**. 
- La pantalla de juego ocupa **80x45 tiles** en tiled.
- El archivo Tiled se grabará en formato **Base64 sin comprimir**.
- **Tileset incrustado** (embebed) en el archivo tiled.
- Capas de tiles: 
  - **foreground** (elementos por delante del personaje)
  - **world** (elementos justo por detras)
  - **background** (elementos de fondo)
- Capas de objetos: 
  - **collisions** (los objetos con los que colisiona - muros, paredes - y/o interactua el personaje)
- El formato de exportación en Tiled será **JSON**