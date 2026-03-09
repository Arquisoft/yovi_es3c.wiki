# Websockets para la conexión de GameY

Estado: `Cancelada` / por comunicación API Rest

Fecha: `2/03/2026`

**Justificación de cancelación**: Hemos decidido cancelar esta decisión por simplicidad de la aplicación y por falta de tiempo.

## Contexto
El microservicio GameY (Rust) debe gestionar partidas de el juego Y de forma interactiva. Al diseñar la comunicación entre la webapp y este servicio, se identificó la necesidad de un sistema que soporte:

* Eventos asíncronos: El servidor debe poder enviar movimientos (del bot o de un oponente) al cliente sin que este los solicite.

* Baja latencia: La interacción en el tablero debe sentirse instantánea.

* Gestión de estado en tiempo real: Mantener la sincronización del turno y el tablero entre los participantes de la partida.

## Decisión
* Se establece WebSocket como el protocolo de comunicación por defecto para la lógica de juego en GameY.

* La conexión se realizará mediante un handshake inicial desde el navegador, utilizando el token de sesión para identificar al usuario.

* Cada partida tendrá un identificador único (GameID) que formará parte de la ruta del socket (ej. ws://game-service/ws/{gameId}).

* El intercambio de información se realizará mediante mensajes JSON.

## Justificación
* Eficiencia en Juegos: Al ser un canal bidireccional abierto, eliminamos la necesidad de que el cliente pregunte constantemente por el estado del juego (polling). Esto reduce drásticamente la carga innecesaria en la red y en el microservicio.

* Reducción de Latencia: Al no tener que renegociar una conexión por cada movimiento de ficha (como ocurre en HTTP), la respuesta del sistema es mucho más rápida, mejorando la experiencia de usuario (UX).

* Simplicidad para Multijugador: Aunque inicialmente se juegue contra un bot, esta arquitectura permite escalar a partidas PvP (Jugador vs Jugador) sin modificar la lógica de comunicación del frontend, ya que el servidor simplemente actúa como un nodo que distribuye mensajes.

* Optimización de Rust: Rust maneja las conexiones persistentes de forma extremadamente eficiente mediante programación asíncrona, permitiendo gestionar miles de partidas simultáneas con un consumo de memoria mínimo.

## Consecuencias
* Estado en el Servidor: El microservicio de Rust debe ser capaz de mantener en memoria el estado de las conexiones activas y las partidas vinculadas a cada socket.

* Robustez del Cliente: La webapp debe implementar una lógica de "reconexión" para manejar posibles microcortes de red y asegurar que el usuario pueda retomar su partida.

* Infraestructura: Los componentes de red (proxies o balanceadores de carga) en el despliegue final deben estar configurados para soportar conexiones persistentes de larga duración.