# **TankBattle Arena**

# Autor

Diego Armando Macia Diaz

# Resumen

TankBattle Arena es una aplicación web de colaboración en tiempo real orientada al entretenimiento, en la que dos equipos de jugadores compiten controlando tanques en un entorno 2D. El objetivo principal es defender la fortaleza de su equipo y destruir la fortaleza del equipo contrario. El sistema permite a los jugadores interactuar simultáneamente dentro de una misma partida, tomando decisiones en tiempo real, y coordinando estrategias de defensa y ataque.

# Descripción

## Antecedentes

Los videojuegos multijugador en tiempo real se han convertido en una de las principales formas de colaboración digital entre usuarios. Juegos como League of Legends, Brawl Stars y ShellShock proporcionan ambientes donde se combinan acción, estrategia y trabajo en equipo. Sin embargo, la mayoría de estos juegos requieren instalaciones pesadas o no están diseñados como aplicaciones web puras.

## Problema que se resuelve

El proyecto busca ofrecer una plataforma 100% basada en la web, accesible desde cualquier navegador, en la que usuarios puedan colaborar y competir en tiempo real sin necesidad de instalar software adicional. Se resuelven las limitaciones de accesibilidad y colaboración mediante una arquitectura ligera y de alta concurrencia.

## Arquitectura

- **Frontend:** React + TypeScript + Phaser para la lógica del juego 2D.
- **Backend:** Go con Echo, implementando API REST  y WebSockets para comunicación en tiempo real.
- **Persistencia:** PostgreSQL para usuarios y estadísticas; Redis para estado de partidas activas.
- **Despliegue:** AWS.

## Diagrama de Arquitectura

![Diagrama de arquitectura](https://drive.google.com/file/d/1OCp9E2XNyTHs1lZMhWf2qnc6jC49CgVE/view?usp=drive_link)

# Historias de Usuario

## US-01: Registro de usuario

**Como** nuevo jugador,  
**Quiero** registrarme con un correo y contraseña,  
**Para que** pueda acceder al juego y guardar mi progreso.

**Criterios de Aceptación**

- El correo debe ser único.
- La contraseña debe tener al menos 8 caracteres.
- Se debe recibir una respuesta de éxito o error al registrarse.

---

## US-02: Ingreso al lobby

**Como** jugador autenticado,  
**Quiero** ver una lista de partidas disponibles,  
**Para que** pueda unirme a una partida existente o crear una nueva.

**Criterios de Aceptación**

- El lobby debe actualizarse en tiempo real.
- Las partidas deben tener información básica: nombre, jugadores, estado.
- Debe haber botón para crear nueva partida o unirse.
- La partida permite al menos 2 equipos.
- Existe un lobby donde los jugadores pueden esperar a que la partida empiece.

---

## US-03: Movimiento del Tanque

**Como** jugador,  
**Quiero** mover mi tanque en las cuatro direcciones (arriba, abajo, izquierda, derecha) usando las teclas WASD o las flechas del teclado,  
**Para** poder navegar por el mapa y esquivar ataques enemigos.

**Criterios de Aceptación**

- El tanque responde a las teclas de manera fluida.
- No puede atravesar obstáculos ni salirse del mapa.
- La velocidad de movimiento es consistente.
- Los movimientos deben reflejarse instantáneamente en los demás clientes.

---

## US-04: Disparar Proyectiles

**Como** jugador,  
**Quiero** disparar proyectiles con un clic del mouse o la barra espaciadora,  
**Para** poder atacar a los enemigos y destruir su base.

**Criterios de Aceptación**

- El disparo puede realizarse presionando barra espaciadora o haciendo clic con el mouse.
- Los proyectiles viajan en línea recta en la dirección del tanque si son disparados con la barra espaciadora.
- Los proyectiles viajan en línea recta en la dirección del mouse si son disparados con un clic del mouse.
- Un proyectil colisiona con obstáculos, tanques o estructuras y desaparece.
- Se aplica 20 de daño por impacto a tanques enemigos.
- Se debe reflejar la animación de impacto tanto local como remotamente.

---

## US-05: Sistema de Salud y Daño

**Como** jugador,  
**Quiero** que mi tanque tenga una barra de salud que disminuya al recibir impactos,  
**Para** saber cuándo debo retirarme o buscar reparación.

**Criterios de Aceptación**

- Cada tanque tiene 100 puntos de salud iniciales.
- Los proyectiles enemigos reducen en 20 la salud.
- Si la salud llega a 0, el tanque es destruido y reaparece después de 15 segundos.

---

## US-06: Consultar estadísticas

**Como** jugador registrado,  
**Quiero** ver mi cantidad de victorias y derrotas,  
**Para que** pueda hacer seguimiento a mi rendimiento.

**Criterios de Aceptación**

- Las estadísticas deben almacenarse por usuario.
- Se debe poder consultar desde un dashboard.
- Se mostrarán como gráficas y números.

---

## US-07: Chat en tiempo real durante la partida

**Como** jugador activo en una partida,  
**Quiero** poder enviar y recibir mensajes en un chat,  
**Para que** pueda comunicarme y coordinar estrategias con mi equipo en tiempo real.

**Criterios de Aceptación**

- El chat debe mostrar los mensajes instantáneamente usando WebSockets.
- Solo los jugadores de un mismo equipo pueden ver los mensajes entre sí.
- El chat debe tener soporte para mensajes de texto y nombre del remitente.
- El historial de chat solo se mantiene durante la duración de la partida.
- El input de texto debe bloquearse si el jugador ha sido desconectado.

---

## US-08: Crear una nueva partida

**Como** jugador autenticado,  
**Quiero** poder crear una nueva partida,  
**Para que** mis amigos y otros jugadores puedan unirse y jugar conmigo.

**Criterios de Aceptación**

- El jugador puede asignar un nombre a la partida.
- La partida aparece inmediatamente en el lobby.
- El jugador que crea la partida es asignado automáticamente a un equipo.

---

## US-09: Finalizar la partida

**Como** sistema,  
**Quiero** finalizar automáticamente una partida cuando se destruye una fortaleza,  
**Para que** los jugadores puedan ver el resultado y regresar al lobby.

**Criterios de Aceptación**

- La destrucción de la fortaleza enemiga finaliza la partida.
- Se notifica a todos los jugadores el equipo ganador.
- Se redirecciona al lobby después de unos segundos.
- Se actualizan las estadísticas individuales.

---