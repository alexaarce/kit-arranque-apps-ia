# kit-arranque-apps-ia

[Versión en español](README.md)

## The problem it solves

When you ask a coding assistant (Claude Code or Codex) to build you an app, it usually starts coding right away. The result: files with no order, decisions nobody wrote down, keys put in the code, and an app that listens on the whole network without you knowing.

This kit makes the assistant **think before it codes**, and it makes the **security rules travel with the project from day one**.

## What it does, in 4 steps

1. **It asks you** what it needs before starting: who the app is for, what problem it solves, what data it touches and where it will live.
2. **It writes the app's strategy** in a document that you approve. Without your OK, no code gets written.
3. **It gives the assistant fixed rules** (`CLAUDE.md` and `AGENTS.md`): work in small steps, no keys in the code, the app only reachable from your computer, and nothing gets deleted without asking you.
4. **It leaves you a security and quality checklist** to go through before calling the app done.

## Requirements

- A coding assistant: [Claude Code](https://claude.com/claude-code) or [Codex](https://openai.com/codex).
- [Git](https://git-scm.com) installed (to download the kit and keep your app).
- Nothing else. The kit installs no programs and has no code: it is documents and sample files.
- Optional, only if you want to open your apps from your phone or another computer:
  - a private network such as [Tailscale](https://tailscale.com);
  - a central login portal (a single session for all your apps). The kit **does not include** it; without one, use the app only on your computer.

## Installation

1. Download the kit:

   ```
   git clone https://github.com/alexaarce/kit-arranque-apps-ia.git
   ```

   Or, without git: green **Code** button → **Download ZIP** on GitHub, and unzip it.

2. Create an empty folder for your new app.
3. Copy **the contents** of the kit's `plantilla/` folder into it.
4. Open that folder with Claude Code or Codex.

## How to use it (no engineering background needed)

Think of the kit as the brief you leave someone before they start a building job: what you want, what must not be touched, and how it gets checked at the end.

1. **Open your app's folder with the assistant and write:**
   > Read CLAUDE.md and ask me the questions in PREGUNTAS-ANTES-DE-EMPEZAR.md, one at a time.

   (The questions file is in the kit; you can copy it into your folder too.)
2. **Answer in your own words.** You don't need to know about technology: if you don't know something, say so and the assistant will suggest options.
3. **Read the strategy it writes for you** (`docs/estrategia.md`). If something isn't what you wanted, ask it to change it. When it's right, tell it "I approve the strategy".
4. **Let it build in small steps.** After each step it shows you what it did. Try it yourself: "tested" is what you saw working, not what the assistant says started up.
5. **Keys and passwords are yours alone.** Copy `.env.example` as `.env` and fill it in on your computer. That file never goes to the internet and is never pasted into the chat.
6. **Before calling it done**, ask it to go through the checklists in [`SEGURIDAD.md`](SEGURIDAD.md) and [`PRINCIPIOS.md`](PRINCIPIOS.md) with you.

What's in the kit:

| File | What it's for |
|---|---|
| [`PREGUNTAS-ANTES-DE-EMPEZAR.md`](PREGUNTAS-ANTES-DE-EMPEZAR.md) | The questions answered before writing code (in Spanish). |
| [`plantilla/`](plantilla/) | The folder you copy: instructions for the assistant, `.gitignore`, `.env.example` and sample configuration. |
| [`SEGURIDAD.md`](SEGURIDAD.md) | Minimum security rules for apps that run on your computer (in Spanish). |
| [`PRINCIPIOS.md`](PRINCIPIOS.md) | Principles for deciding, building and closing an app, with a quick checklist (in Spanish). |

Designed for personal or small-team apps. An app open to the public also needs a security review done by a person.

## License

MIT: you can use it, change it and share it. See [`LICENSE`](LICENSE).
