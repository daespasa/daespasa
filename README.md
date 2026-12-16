<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/header.png">
  <img src="./assets/nocturno.webp" width="100%" alt="Daniel Espasa · Arquitecto de software. Acuarela de un escritorio con una terminal Linux, servidores y una taza de café junto a la ventana bajo la lluvia.">
</picture>

Trabajo con **agentes de IA**, diseño **arquitecturas de software** y gestiono **infraestructura en Linux**. Aquí van cuatro proyectos y las decisiones técnicas que hay detrás.

---

<img align="left" src="./assets/terminal.svg" width="42" height="42" alt="" />

**[Termy](https://github.com/daespasa/termy)** · Terminal con IA<br><sub>@daespasa · Fijado</sub>

Cada vez que cambiaba de proyecto, tenía que recordar qué cuenta de Codex usar y qué instrucciones había dado a cada agente. Acabé construyendo mi propia terminal.

En **Termy**, cada proyecto tiene sus agentes, su historial y sus flujos de trabajo. Rust gestiona los procesos locales y Tauri integra la terminal con Linux, macOS y Windows.

[Descargar Termy](https://github.com/daespasa/termy/releases/latest) · [Código en Rust](https://github.com/daespasa/termy/tree/main/src-tauri/src)

---

<img align="left" src="./assets/handheld.svg" width="42" height="42" alt="" />

**[Lockemon](https://github.com/daespasa/lockemon)** · Android y emulación<br><sub>@daespasa · Kotlin · mGBA</sub>

Quería jugar un Nuzlocke con amigos sin tener que mandar una captura de pantalla cada vez que perdía un Pokémon.

Integré un emulador en Android y escribí un lector de partidas en Kotlin. Al guardar, la app extrae el equipo, las bajas y las medallas. El servidor distribuye los cambios al resto de la sala en tiempo real.

[Sincronización](https://github.com/daespasa/lockemon#arquitectura) · [Servidor con Docker](https://github.com/daespasa/lockemon/tree/main/deploy)

---

<img align="left" src="./assets/sound.svg" width="42" height="42" alt="" />

**[Gramola](https://github.com/daespasa/bingo-musical)** · Tiempo real<br><sub>@daespasa · WebSockets · Redis</sub>

¿Qué tienen en común un bingo musical y un concurso de preguntas? En Gramola, casi todo salvo las reglas.

Los cinco modos de juego comparten las salas, el audio sincronizado y la puntuación. Para añadir un sexto, basta con implementar y registrar un `GameModeHandler`.

[Decisiones de diseño](https://github.com/daespasa/bingo-musical/blob/main/DECISIONS.md) · [Arquitectura](https://github.com/daespasa/bingo-musical#arquitectura)

---

<img align="left" src="./assets/lab.svg" width="42" height="42" alt="" />

**[Polymarket AI Lab](https://github.com/daespasa/trading-bot)** · ML<br><sub>@daespasa · Python · LightGBM</sub>

¿Cómo sé si un modelo predice algo útil o si, sin querer, le he enseñado el futuro?

Monté un laboratorio que recoge datos de mercado por WebSocket, entrena modelos con datos del pasado y los evalúa en periodos posteriores. Las operaciones son simuladas e incluyen costes de ejecución.

[Metodología de validación](https://github.com/daespasa/trading-bot/blob/main/docs/ML_METHODOLOGY.md) · [Arquitectura](https://github.com/daespasa/trading-bot#architecture)

---

[Todos mis repositorios](https://github.com/daespasa?tab=repositories)
