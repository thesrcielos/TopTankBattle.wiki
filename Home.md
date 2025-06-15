# **TankBattle Arena**

# Autor

Diego Armando Macia Diaz

# Resumen

TankBattle Arena es una aplicación web de colaboración en tiempo real orientada al entretenimiento, en la que dos equipos de jugadores compiten controlando tanques en un entorno 2D. El objetivo principal es defender la fortaliza de su equipo y destruir la fortaleza del equipo contrario. El sistema permite a los jugadores interactuar simultáneamente dentro de una misma partida, tomando decisiones en tiempo real, y coordinando estrategias de defensa y ataque.

# Descripción

## Antecedentes

Los videojuegos multijugador en tiempo real se han convertido en una de las principales formas de colaboración digital entre usuarios. Juegos como League of Legends, Brawl Stars y ShellShock proporcionan ambientes donde se combinan acción, estrategia y trabajo en equipo. Sin embargo, la mayoría de estos juegos requieren instalaciones pesadas o no están diseñados como aplicaciones web puras.

## Problema que se resuelve

El proyecto busca ofrecer una plataforma 100% basada en la web, accesible desde cualquier navegador, en la que usuarios puedan colaborar y competir en tiempo real sin necesidad de instalar software adicional. Se resuelven las limitaciones de accesibilidad y colaboración mediante una arquitectura ligera y de alta concurrencia.

## Arquitectura

- **Frontend:** React + TypeScript + Phaser para la lógica del juego 2D.
- **Backend:** Go con Echo, implementando API REST  y WebSockets para comunicación en tiempo real.
- **Persistencia:** PostgreSQL para usuarios y estadísticas; Redis para estado de partidas activas.
- **Despliegue:** Azure (App Services + PostgreSQL + Redis).

## Diagrama de Arquitectura



# Historias de Usuario

## Historia 1: Registro de usuario

**Como** nuevo jugador,  
**Quiero** registrarme con un correo y contraseña,  
**Para que** pueda acceder al juego y guardar mi progreso.

**Criterios de Aceptación**

- El correo debe ser único.
- La contraseña debe tener al menos 6 caracteres.
- Se debe recibir una respuesta de éxito o error al registrarse.

---

## Historia 2: Ingreso al lobby

**Como** jugador autenticado,  
**Quiero** ver una lista de partidas disponibles,  
**Para que** pueda unirme a una partida existente o crear una nueva.

**Criterios de Aceptación**

- El lobby debe actualizarse en tiempo real (WebSocket).
- Las partidas deben tener información básica: nombre, jugadores, estado.
- Debe haber botón para crear nueva partida o unirse.

---

## Historia 3: Participar en una partida

**Como** jugador en una partida,  
**Quiero** controlar mi tanque en tiempo real,  
**Para que** pueda colaborar con mi equipo y derrotar al enemigo.

**Criterios de Aceptación**

- Los movimientos deben reflejarse instantáneamente en los demás clientes.
- Cada jugador debe poder disparar y recibir daño.
- Si se destruye el cristal enemigo, se declara ganador al equipo contrario.

---

## Historia 4: Consultar estadísticas

**Como** jugador registrado,  
**Quiero** ver mi cantidad de victorias y derrotas,  
**Para que** pueda hacer seguimiento a mi rendimiento.

**Criterios de Aceptación**

- Las estadísticas deben almacenarse por usuario.
- Se debe poder consultar desde un dashboard.
- Se mostrarán como gráficas y números.

---

## Historia 5: Chat en tiempo real durante la partida

**Como** jugador activo en una partida,  
**Quiero** poder enviar y recibir mensajes en un chat,  
**Para que** pueda comunicarme y coordinar estrategias con mi equipo en tiempo real.

**Criterios de Aceptación**

- El chat debe mostrar los mensajes instantáneamente usando WebSockets.
- Solo los jugadores de un mismo equipo pueden ver los mensajes entre sí.
- El chat debe tener soporte para mensajes de texto y nombre del remitente.
- El historial de chat solo se mantiene durante la duración de la partida.
- El input de texto debe bloquearse si el jugador ha sido desconectado.


# Planeación del Proyecto

- El repositorio se alojará en GitHub, con wiki para documentación.
- El desarrollo se organizará por Sprints bajo metodología Scrum.
- Azure DevOps se usará para la gestión de tareas, tableros y CI/CD.
