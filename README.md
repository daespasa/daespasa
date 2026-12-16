<img src="./assets/header.svg" width="100%" alt="Daniel Espasa · Arquitecto de software en Valencia" />

Soy **arquitecto de software**. Trabajo con **agentes de IA** y gestiono **infraestructura en Linux**. Aquí comparto las decisiones que tomo al construir y mantener mis proyectos.

---

<img align="left" src="./assets/terminal.svg" width="42" height="42" alt="" />

**[Termy](https://github.com/daespasa/termy)** · IA aplicada<br><sub>@daespasa · Fijado</sub>

Cada vez que cambiaba de proyecto, tenía que recordar qué cuenta de Codex usar, qué comandos había ejecutado y qué le había pedido al agente.

Por eso creé **Termy**. Ahora abro el proyecto y tengo a mano sus agentes, sus instrucciones y su historial de terminal.

[Descargar Termy](https://github.com/daespasa/termy/releases/latest) · [Ver el código en Rust](https://github.com/daespasa/termy/tree/main/src-tauri/src)

---

<img align="left" src="./assets/office.svg" width="42" height="42" alt="" />

**[Agent Office](https://github.com/daespasa/agent-office)** · Arquitectura de IA<br><sub>@daespasa · En diseño</sub>

¿Qué verías si cada proyecto tuviera una sala y cada agente, un escritorio?

Estoy diseñando una oficina virtual donde se vea quién trabaja en cada tarea y qué decisiones esperan mi aprobación. En el diseño, el modelo propone una acción y un proceso independiente comprueba los permisos antes de ejecutarla.

[Propuesta en español](https://github.com/daespasa/agent-office/blob/main/README.es.md) · [Arquitectura](https://github.com/daespasa/agent-office/blob/main/docs/architecture.md)

---

<img align="left" src="./assets/server.svg" width="42" height="42" alt="" />

**[Jellyfin](https://github.com/daespasa/jellyfin-telegram-notifier)** · Linux e infraestructura<br><sub>@daespasa · Autoalojamiento</sub>

Un escaneo de Jellyfin puede cambiar la fecha de miles de películas. Si usas esa fecha para detectar novedades, Telegram acaba anunciando la colección entera.

Mi solución fue guardar el identificador de cada título anunciado en un volumen de Docker. Así puedo reiniciar el contenedor sin que el bot repita los avisos.

[Ver cómo desplegarlo con Docker Compose](https://github.com/daespasa/jellyfin-telegram-notifier#readme)

---

<img align="left" src="./assets/sound.svg" width="42" height="42" alt="" />

**[Gramola](https://github.com/daespasa/bingo-musical)** · Sistemas en tiempo real<br><sub>@daespasa · Arquitectura de software</sub>

¿Qué tienen en común un bingo musical y un concurso de preguntas? En Gramola, casi todo salvo las reglas.

Los cinco modos de juego comparten las salas, el audio sincronizado y la puntuación. Para añadir un sexto, basta con implementar y registrar un `GameModeHandler`.

[Decisiones de diseño](https://github.com/daespasa/bingo-musical/blob/main/DECISIONS.md)

---

[Todos mis repositorios](https://github.com/daespasa?tab=repositories)
