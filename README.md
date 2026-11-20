# kit-arranque-apps-ia

Una plantilla para empezar una app con **Claude Code** o **Codex** de forma ordenada y segura: primero se piensa, luego se programa, y las reglas de seguridad viajan con el proyecto desde el primer día.

[English version](README.en.md)

## Qué es

Un repositorio con cinco piezas:

| Pieza | Para qué sirve |
|---|---|
| [`PREGUNTAS-ANTES-DE-EMPEZAR.md`](PREGUNTAS-ANTES-DE-EMPEZAR.md) | Las preguntas que se contestan antes de escribir una línea de código. |
| [`plantilla/`](plantilla/) | La carpeta que copias para arrancar: instrucciones para el asistente (`CLAUDE.md` y `AGENTS.md`), `.gitignore`, `.env.example` y configuración de ejemplo. |
| [`SEGURIDAD.md`](SEGURIDAD.md) | Reglas mínimas de seguridad para apps que corren en tu computadora, con acceso remoto opcional. |
| [`PRINCIPIOS.md`](PRINCIPIOS.md) | Principios para decidir, construir y cerrar una app, con lista rápida. |
| [`LICENSE`](LICENSE) | MIT: úsalo, cámbialo y compártelo. |

## Para quién

- Personas que empiezan una app con un asistente de código y no quieren que salga un montón de archivos sin orden.
- Quien ya programa y quiere un punto de partida con la seguridad pensada.
- Apps personales o de equipo pequeño. Para una app abierta al público hace falta además una revisión de seguridad por una persona.

## Cómo usarlo en 5 pasos

1. **Copia** la carpeta `plantilla/` a la carpeta de tu app nueva y ábrela con Claude Code o Codex.
2. **Contesta** las preguntas de `PREGUNTAS-ANTES-DE-EMPEZAR.md` (puedes pedirle al asistente que te las haga una a una).
3. **Pide al asistente que escriba la estrategia** de la app en un documento y apruébala tú antes de que programe.
4. **Prepara el entorno:** copia `.env.example` a `.env` y complétalo solo en tu computadora. El `.env` nunca se sube a git.
5. **Construye en pasos pequeños**, con una versión mínima primero, y repasa `SEGURIDAD.md` antes de dar la app por terminada.

## Login central

- La plantilla supone que existe un portal de acceso central: una sola sesión compartida por todas tus apps.
- El kit **no incluye** ese portal.
- Si no lo tienes, usa la app solo en local (`127.0.0.1`), sin acceso remoto.
- El portal se publicará como plantilla aparte.

## Principios

- Estrategia escrita y aprobada antes del código.
- Nada que pueda cambiar va fijo en el código: ajustes, textos y claves viven en archivos aparte.
- Claves solo en `.env`, fuera de git.
- La app escucha solo en `127.0.0.1`; el acceso remoto es opcional y explícito.
- "Probado" es lo que se ha visto funcionar, no lo que arrancó sin error.

## Licencia

MIT. Ver [`LICENSE`](LICENSE).
