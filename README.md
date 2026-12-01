# BugSence — Multi-Language IDE & AI Coding Mentor

![Runtime](https://img.shields.io/badge/Runtime-Node.js%20HTTP-339933?style=flat-square)
![Languages](https://img.shields.io/badge/Languages-15%20Supported-6366f1?style=flat-square)
![Storage](https://img.shields.io/badge/Persistence-JSON%20File%20DB-0ea5e9?style=flat-square)

**BugSence** (workspace directory `premium-portfolio`) is a browser-based multi-language coding playground, student progress dashboard, and interactive AI mentor. It runs a dependency-free Node.js HTTP server (`server.js`) paired with a Monaco-backed frontend (`index.html`, `script.js`, `styles.css`) and a local JSON datastore (`db.js` -> `database.json`).

---

## What It Actually Does

- **15-Language Workspace & Starter Templates**: Built-in editor templates for `HTML`, `Python`, `TypeScript`, `JavaScript`, `SQL`, `R`, `Java`, `C++`, `C`, `C#`, `MATLAB (Octave)`, `Kotlin`, `Swift`, and `PHP` (plus client-side/server-routed modes).
- **Hybrid Code Execution Engine (`/api/compile`)**:
  - **Python** executes locally via native `python` (`child_process.spawn` with `stdin` prompt forwarding and an 8s timeout).
  - **JavaScript** executes locally via `node -e` (6s timeout).
  - **Other languages** route through the server's AI virtual compiler endpoint to simulate compilation/execution and return structured `[ERROR]` + `[HINTS]` diagnostics when syntax or runtime issues occur.
- **Bilingual AI Coding Mentor (`/api/mentor`, `/api/chat`)**: Context-aware assistant that reads your active editor code and language, supporting both **English** and **Tanglish** queries.
- **Static Code Diagnostics (`/api/diagnose`)**: Generates a JSON health report containing `codeHealthScore` (0–100), `complexityLevel`, `detectedConcepts`, `potentialBugs`, and `mentorFeedback`.
- **Student Dashboard & Local Persistence (`db.js`)**: Tracks profile metadata, compile counts, lines written, solved challenges, concept mastery (`Variables`, `Conditionals`, `Loops`, `Functions`, `Arrays/Lists`), cached editor code per language, and the last 50 mentor chat messages in `database.json`.

---

## Architecture & Directory Layout

```text
premium-portfolio/
├── index.html            # IDE & Student Dashboard UI (FontAwesome, Devicons, Monaco target)
├── script.js             # Language templates, editor logic, console, diagnostics & dashboard sync
├── styles.css            # Dark/light IDE styling & resizable split-pane layout
├── server.js             # Native Node.js HTTP server, local Python/Node runner & AI API router
├── db.js                 # Lightweight JSON file persistence layer
├── database.json         # Auto-initialized user profile, stats, chat history & code cache
├── package.json          # Project metadata and `npm start` script
├── launch.bat            # Windows launcher (prefers bundled node.exe, falls back to system Node)
├── launch.sh             # macOS/Linux launcher
├── run.bat               # Wrapper calling launch.bat
├── RUN_ON_ANY_PC.bat     # Portable launcher wrapper
└── start_silent.vbs      # Silent Windows startup script
```

---

## API Endpoints (`server.js`)

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `POST` | `/api/compile` | Executes Python/JS locally or routes other languages through the virtual compiler |
| `POST` | `/api/mentor` / `/api/chat` | Conversational AI mentor (English & Tanglish) with editor code context |
| `POST` | `/api/diagnose` | Returns structured JSON code health score, detected concepts, and bug hints |
| `GET` | `/api/db/init` | Loads full persisted state from `database.json` |
| `POST` | `/api/db/profile` | Updates student profile (`name`, `role`) |
| `POST` | `/api/db/stats` | Saves compile & challenge statistics |
| `POST` | `/api/db/concept` | Updates mastered concept percentages |
| `POST` | `/api/db/chat` | Appends a message to persisted chat history (capped at 50 entries) |
| `POST` | `/api/db/code` | Caches current editor code per language |
| `POST` | `/api/db/clear-chat` | Clears saved chat messages |
| `POST` | `/api/db/reset` | Resets stats, concept mastery, chat history, and code cache |

---

## Environment & Configuration

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `8000` | HTTP port the server binds to on `0.0.0.0` |

> **Note:** No `.env` file is required for local execution. Python detection automatically checks local Python 3.8–3.12 installations under `%LOCALAPPDATA%\Programs\Python` before falling back to `python` on `PATH`.

---

## Quick Start

### Windows (Portable or System Node.js)

```bat
launch.bat
```

Or using `npm` / `node` directly:

```bash
npm start
# or
node server.js
```

### macOS / Linux

```bash
chmod +x launch.sh
./launch.sh
```

Once running, open **`http://localhost:8000`** (or **`http://127.0.0.1:8000`**) in your browser.
