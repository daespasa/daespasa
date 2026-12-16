<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/escritorio.png">
  <img src="./assets/escritorio.webp" width="100%" alt="Daniel Espasa · Arquitecto de software. Un terminal de sobremesa, un teclado y una taza de café en acuarela.">
</picture>

Soy Daniel, arquitecto de software en Valencia. Trabajo con **agentes de IA**, desarrollo aplicaciones en tiempo real y gestiono **infraestructura en Linux**.

`$ cd ~/termy`

<img align="left" src="./assets/terminal.svg" width="42" height="42" alt="" />

**[Termy](https://github.com/daespasa/termy)** · Mi terminal de trabajo<br><sub>Rust · Tauri · Codex</sub>

*¿Dónde lo dejé? Me hacía esa pregunta cada vez que cambiaba de proyecto.*

Construí una terminal que guarda los comandos y las instrucciones de cada proyecto. Puedo retomar una sesión de Codex, elegir la cuenta adecuada y revisar el último error antes de enviárselo al agente.

[Descargar Termy](https://github.com/daespasa/termy/releases/latest) · [Código en Rust](https://github.com/daespasa/termy/tree/main/src-tauri/src)

`$ cd ~/lockemon`

<img align="left" src="./assets/handheld.svg" width="42" height="42" alt="" />

**[Lockemon](https://github.com/daespasa/lockemon)** · Partidas compartidas<br><sub>Kotlin · mGBA · Docker</sub>

*Quería jugar un Nuzlocke con amigos sin mandar una captura de pantalla cada vez que perdía un Pokémon.*

Integré el emulador en Android y escribí un lector de partidas en Kotlin. Al guardar, la app lee el equipo, las bajas y las medallas. Un servidor con PocketBase reparte los cambios al resto de la sala en tiempo real.

[Cómo se sincroniza la partida](https://github.com/daespasa/lockemon#arquitectura) · [Despliegue](https://github.com/daespasa/lockemon/tree/main/deploy)

`$ cd ~/bingo-musical`

<img align="left" src="./assets/sound.svg" width="42" height="42" alt="" />

**[Gramola](https://github.com/daespasa/bingo-musical)** · Una sala, cinco juegos<br><sub>WebSockets · Redis</sub>

*¿Qué comparten un bingo musical y un concurso de preguntas? En Gramola, casi todo salvo las reglas.*

Separé las reglas de cada juego del motor que gestiona las salas, sincroniza el audio y lleva la puntuación. Para añadir un sexto modo basta con implementar y registrar un <code>GameModeHandler</code>.

[Decisiones de diseño](https://github.com/daespasa/bingo-musical/blob/main/DECISIONS.md) · [Arquitectura](https://github.com/daespasa/bingo-musical#arquitectura)

`$ cd ~/trading-bot`

<img align="left" src="./assets/lab.svg" width="42" height="42" alt="" />

**[Polymarket AI Lab](https://github.com/daespasa/trading-bot)** · Predicción<br><sub>Python · LightGBM</sub>

*¿Cómo sé si un modelo ha aprendido algo útil o si, sin querer, le he enseñado el futuro?*

En este laboratorio recojo datos de mercado por WebSocket. Entreno cada modelo con los datos disponibles hasta una fecha, lo evalúo en el periodo siguiente y repito el proceso. Las operaciones se simulan con dinero ficticio e incluyen los costes de ejecución.

[Cómo valido los modelos](https://github.com/daespasa/trading-bot/blob/main/docs/ML_METHODOLOGY.md) · [Arquitectura](https://github.com/daespasa/trading-bot#architecture)

`$ cd ~` · [Todos mis repositorios](https://github.com/daespasa?tab=repositories)
