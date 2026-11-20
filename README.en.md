# kit-arranque-apps-ia

*Starter kit for AI apps.* A template to start an app with **Claude Code** or **Codex** in an orderly, safe way: think first, code second, and carry the security rules in the project from day one.

[Versión en español](README.md)

## What it is

| Piece | Purpose |
|---|---|
| [`PREGUNTAS-ANTES-DE-EMPEZAR.md`](PREGUNTAS-ANTES-DE-EMPEZAR.md) | Questions to answer before writing any code (in Spanish). |
| [`plantilla/`](plantilla/) | The folder you copy to start: assistant instructions (`CLAUDE.md` and `AGENTS.md`), `.gitignore`, `.env.example` and sample config. |
| [`SEGURIDAD.md`](SEGURIDAD.md) | Minimum security rules for apps that run on your own machine, with optional remote access. |
| [`PRINCIPIOS.md`](PRINCIPIOS.md) | Principles for deciding, building and closing an app, with a quick checklist (in Spanish). |
| [`LICENSE`](LICENSE) | MIT. |

## Who it is for

- People starting an app with a coding assistant who don't want an unordered pile of files.
- Developers who want a starting point with security already thought through.
- Personal or small-team apps. A public-facing app also needs a human security review.

## Use it in 5 steps

1. **Copy** `plantilla/` into your new app's folder and open it with Claude Code or Codex.
2. **Answer** the questions in `PREGUNTAS-ANTES-DE-EMPEZAR.md` (ask the assistant to go through them one by one).
3. **Have the assistant write the strategy** as a document, and approve it yourself before any code is written.
4. **Set up the environment:** copy `.env.example` to `.env` and fill it in on your machine only. `.env` never goes to git.
5. **Build in small steps**, minimal version first, and review `SEGURIDAD.md` before calling the app done.

## Central login

- The template assumes a central access portal exists: a single session shared by all your apps.
- The kit **does not include** that portal.
- If you don't have one, use the app only locally (`127.0.0.1`), with no remote access.
- The portal will be published as a separate template.

## Principles

- A written, approved strategy before code.
- Anything that can change lives outside the code: settings, texts and keys in separate files.
- Keys only in `.env`, outside git.
- The app listens on `127.0.0.1` only; remote access is optional and explicit.
- "Tested" means seen working, not "it started without errors".

## License

MIT. See [`LICENSE`](LICENSE).
