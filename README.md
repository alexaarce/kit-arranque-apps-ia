# kit-arranque-apps-ia

[English version](README.en.md)

## El problema que resuelve

Cuando le pides a un asistente de código (Claude Code o Codex) que te haga una app, suele ponerse a programar enseguida. El resultado: archivos sin orden, decisiones que nadie apuntó, claves metidas en el código y una app que escucha en toda la red sin que lo sepas.

Este kit hace que el asistente **piense antes de programar** y que las **reglas de seguridad viajen con el proyecto desde el primer día**.

## Qué hace, en 4 pasos

1. **Te pregunta** lo necesario antes de empezar: para quién es la app, qué problema resuelve, qué datos toca y dónde va a vivir.
2. **Escribe la estrategia** de la app en un documento que tú apruebas. Sin tu OK, no se programa.
3. **Le da al asistente unas reglas fijas** (`CLAUDE.md` y `AGENTS.md`): trabajar en pasos pequeños, sin claves en el código, la app solo accesible desde tu computadora y nada se borra sin preguntarte.
4. **Te deja una lista de comprobación** de seguridad y calidad para revisar antes de dar la app por terminada.

## Requisitos

- Un asistente de código: [Claude Code](https://claude.com/claude-code) o [Codex](https://openai.com/codex).
- [Git](https://git-scm.com) instalado (para descargar el kit y guardar tu app).
- Nada más. El kit no instala programas ni lleva código: son documentos y archivos de ejemplo.
- Opcional, solo si quieres abrir tus apps desde el celular u otra computadora:
  - una red privada como [Tailscale](https://tailscale.com);
  - un portal de login central (una sola sesión para todas tus apps). El kit **no lo incluye**; sin él, usa la app solo en tu computadora.

## Instalación

1. Descarga el kit:

   ```
   git clone https://github.com/alexaarce/kit-arranque-apps-ia.git
   ```

   O, sin git: botón verde **Code** → **Download ZIP** en GitHub, y descomprímelo.

2. Crea una carpeta vacía para tu app nueva.
3. Copia dentro **el contenido** de la carpeta `plantilla/` del kit.
4. Abre esa carpeta con Claude Code o Codex.

## Cómo se usa (sin ser ingeniera ni ingeniero)

Piensa en el kit como el encargo que le dejas a alguien antes de que empiece una obra: qué quieres, qué no se toca y cómo se revisa al final.

1. **Abre la carpeta de tu app con el asistente y escríbele:**
   > Lee CLAUDE.md y hazme las preguntas de PREGUNTAS-ANTES-DE-EMPEZAR.md, una a una.

   (El archivo de preguntas está en el kit; puedes copiarlo también a tu carpeta.)
2. **Contesta con tus palabras.** No hace falta saber de tecnología: si no sabes algo, dilo y el asistente te propondrá opciones.
3. **Lee la estrategia que te escribe** (`docs/estrategia.md`). Si algo no es lo que querías, pídele que lo cambie. Cuando esté bien, dile «apruebo la estrategia».
4. **Déjale construir en pasos pequeños.** Después de cada paso te enseña qué hizo. Pruébalo tú: «probado» es lo que viste funcionar, no lo que el asistente dice que arrancó.
5. **Claves y contraseñas, solo tú.** Copia `.env.example` como `.env` y rellénalo en tu computadora. Ese archivo nunca se sube a internet ni se pega en el chat.
6. **Antes de darla por terminada**, pídele que repase contigo la lista de [`SEGURIDAD.md`](SEGURIDAD.md) y la de [`PRINCIPIOS.md`](PRINCIPIOS.md).

Qué hay en el kit:

| Archivo | Para qué sirve |
|---|---|
| [`PREGUNTAS-ANTES-DE-EMPEZAR.md`](PREGUNTAS-ANTES-DE-EMPEZAR.md) | Las preguntas que se contestan antes de escribir código. |
| [`plantilla/`](plantilla/) | La carpeta que copias: instrucciones para el asistente, `.gitignore`, `.env.example` y configuración de ejemplo. |
| [`SEGURIDAD.md`](SEGURIDAD.md) | Reglas mínimas de seguridad para apps que corren en tu computadora. |
| [`PRINCIPIOS.md`](PRINCIPIOS.md) | Principios para decidir, construir y cerrar una app, con lista rápida. |

Pensado para apps personales o de equipos pequeños. Una app abierta al público necesita además una revisión de seguridad hecha por una persona.

## Licencia

MIT: puedes usarlo, cambiarlo y compartirlo. Ver [`LICENSE`](LICENSE).
