English | [繁體中文](README.zh-TW.md)

# 🐾 ren-agent

> An in-vehicle AI agent — a local TUI assistant built on Ollama + Textual

```
██████╗ ███████╗███╗   ██╗      █████╗  ██████╗ ███████╗███╗   ██╗████████╗
██╔══██╗██╔════╝████╗  ██║     ██╔══██╗██╔════╝ ██╔════╝████╗  ██║╚══██╔══╝
██████╔╝█████╗  ██╔██╗ ██║     ███████║██║  ███╗█████╗  ██╔██╗ ██║   ██║
██╔══██╗██╔══╝  ██║╚██╗██║     ██╔══██║██║   ██║██╔══╝  ██║╚██╗██║   ██║
██║  ██║███████╗██║ ╚████║     ██║  ██║╚██████╔╝███████╗██║ ╚████║   ██║
╚═╝  ╚═╝╚══════╝╚═╝  ╚═══╝     ╚═╝  ╚═╝ ╚═════╝ ╚══════╝╚═╝  ╚═══╝   ╚═╝
```

***

## ✨ Features

- 🤖 **Local LLM**: connects through Ollama — no cloud, privacy-preserving (default `qwen3.6:35b`)
- 🖥️ **Claude Code-style TUI**: rounded borders, orange focus, spinner, auto-centered welcome panel
- 🛡️ **Safety layer**: arm/disarm safety latch (locked by default), `Ctrl+X` emergency stop, speed clamping, drive-time watchdog, fail-safe on close, human approval gate for generic publishing
- 🚗 **Vehicle control**: `/drive forward|back|left|right|stop` publishes `geometry_msgs/Twist` directly to `/cmd_vel`
- 📍 **Coordinate navigation**: `/goto 應科大樓` (a campus building name) looks up `{x, y}` in `locations.yaml` and sends it to Isaac Sim as JSON
- 📡 **ROS 2 integration (rclpy)**: singleton node + executor; `/ros topics|echo|type|pub` with automatic message-type inference
- 🛠️ **Ollama tool calling**: the LLM understands natural language such as "move forward" or "take me to the Mechanical Engineering building" and calls tools itself
- 🔌 **Skills / Commands architecture**: the TUI handles only the UI; capability logic lives in the registry and skill modules
- 🚀 **One-command start**: `renagent connect` loads the ROS 2 environment and opens the TUI

***

## 📋 Requirements

| Requirement | Version |
|---|---|
| Python | 3.12+ |
| uv | Latest |
| Ollama | Latest |
| OS | Linux / macOS (recommended) |
| ROS 2 | Jazzy or compatible (for ROS 2 features) |

***

## 🚀 Installation

### 1. Install uv

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.cargo/env   # or reopen the terminal
```

### 2. Install Ollama and pull a model

```bash
curl -fsSL https://ollama.com/install.sh | sh

# Start the Ollama service
ollama serve &

# Pull the model you want (pick one)
ollama pull qwen2.5:7b
ollama pull llama3.2
ollama pull qwen3:8b
```

### 3. Clone the project

```bash
git clone https://github.com/rennn0223/ren-agent.git
cd ren-agent
```

### 4. Install dependencies

```bash
uv sync --dev
```

uv creates `.venv` and installs the dependencies automatically; no manual `pip install` is needed.

### 5. Start the TUI

#### Option A: start directly

```bash
uv run python -m ren_agent.tui.main
```

#### Option B: start through the CLI

```bash
uv run ren-agent tui
```

Or specify the model and Ollama address:

```bash
uv run ren-agent tui --model qwen3:8b --host http://localhost:11434
```

#### Option C: one-command start (recommended)

Create the `renagent` launcher script and add it to your PATH, then simply run:

```bash
renagent connect
```

This command:

- sources the ROS 2 environment
- enters the `ren-agent` project directory
- starts the TUI with uv

***

## 🎮 Usage

After launch, type in the input box and press `Enter` to chat with the model.

### Slash commands

| Command | Description |
|---|---|
| `/help` | Show all available commands |
| `/clear` | Clear the chat log and AI history |
| `/model <name>` | Switch model, e.g. `/model qwen3:8b` |
| `/ros topics` | List current ROS 2 topics |
| `/ros echo <topic>` | Read one message from a topic |
| `/ros type <topic>` | Show a topic's message type and fields |
| `/ros pub <topic> <json>` | Generic publish: sent directly when typed by hand (type inferred); **requires `/approve` first when triggered by the LLM** |
| `/approve` / `/reject` | Approve / cancel a pending high-risk action (such as an LLM-triggered generic publish) |
| `/arm` / `/disarm` | Unlock / lock the vehicle (motion commands require `/arm` first) |
| `/estop` (alias `/stop`) | Emergency stop: immediately sends zero velocity and locks |
| `/drive forward\|back\|left\|right\|stop [speed] [duration]` | Drive the car (speed clamped, time-limited, requires `/arm`) |
| `/goto <place>` / `/goto list` | Look up coordinates in `locations.yaml` and send JSON to Isaac Sim (requires `/arm`) |
| `/route <start> <end>` | Plan a route, send `go_agent_route` and print the coordinates (requires `/arm`) |
| `/domain <id> [rmw]` | Switch `ROS_DOMAIN_ID` / RMW at runtime |
| `/agent [cmd]` | Send a command to `/ai_agent/command`; defaults to `go_agent_route` (requires `/arm`) |
| `/bye` | Quit ren-agent |

### Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Enter` | Send message |
| `Tab` | Complete the current slash command |
| `↑ / ↓` | Select in the slash menu / input history |
| `Ctrl+X` | 🛑 Emergency stop (stop immediately and lock) |
| `Ctrl+L` | Clear chat |
| `Ctrl+N` | New chat |
| `Ctrl+C` | Force quit |

***

## 🛠️ Development commands

```bash
# Lint
uv run ruff check src tests

# Type check
uv run mypy src

# Run tests
uv run pytest -q

# Run everything (recommended before every commit)
uv run ruff check src tests && uv run mypy src && uv run pytest -q
```

***

## 📁 Project structure

```text
ren-agent/
├── src/ren_agent/
│   ├── __main__.py              # CLI entry point (typer)
│   ├── core/
│   │   ├── commands.py          # Slash command registry
│   │   ├── config.py            # Pydantic settings (incl. ROS 2 topic names)
│   │   ├── logger.py            # Loguru structured logging
│   │   ├── ollama_client.py     # Async Ollama streaming + tool-calling loop
│   │   └── skills.py            # Skill registry (incl. tool_schema)
│   ├── tools/
│   │   ├── ros2_node.py         # rclpy singleton node + executor thread
│   │   ├── ros2_skills.py       # topic list / echo / type / publish
│   │   ├── drive.py             # /drive: publish Twist to /cmd_vel
│   │   └── goto.py              # /goto: place name → JSON for Isaac Sim
│   ├── data/
│   │   └── locations.yaml       # Campus location coordinates
│   └── tui/
│       ├── app.py               # Textual TUI main interface
│       └── main.py              # python -m entry point
├── scripts/
│   └── renagent                 # One-command connect launcher
├── tests/                       # commands / config / ollama agent
├── ROADMAP.md                   # Roadmap (safety first → v1.0.0)
├── MATURITY.md                  # Project maturity self-assessment (checklist)
├── CHANGELOG.md
├── README.md
└── pyproject.toml
```

***

## 🗺️ Roadmap

See [ROADMAP.md](./ROADMAP.md); the maturity self-assessment is in [MATURITY.md](./MATURITY.md) (both in Traditional Chinese).
Since v0.4.0, work follows a **safety-first** order (safety > reliability > testability > modularity > maintainability > usability).

| Version | Status | Highlights |
|---|---|---|
| v0.1.0 | ✅ Done | TUI foundation + Ollama chat |
| v0.2.0 | ✅ Done | ROS 2 topic integration + error hints |
| v0.3.0 | ✅ Done | Skills / Commands architecture, one-command start |
| v0.3.1 | ✅ Done | Move to rclpy, `/drive` `/goto`, Ollama tool calling, Claude Code-style TUI |
| v0.3.2 | ✅ Done | `/route` planning, `/domain` switching, `/agent` command, Markdown rendering, centered welcome |
| v0.3.3 | ✅ Done | Maturity self-assessment (MATURITY.md), safety-first ROADMAP re-plan, safety notice |
| v0.4.0 | ✅ Done | **Safety layer**: arm/disarm latch, E-stop, speed clamping, drive-time watchdog, fail-safe on close |
| v0.4.1 | ✅ Done | TUI: redesigned welcome panel (Claude Code style), scrollable slash menu |
| v0.4.2 | ✅ Done | Human approval gate for generic publishing (approval card buttons + `/approve`, `/reject`), frequently used slash commands pinned, `/drive` auto-stop protected from GC and cancellable |
| v0.5.0 | 📡 Planned | Reliability + observability + Isaac Sim SIL (state machine, action feedback, audit trail, `/odom`) |
| v0.6.0 | 🔐 Planned | Security, deployment, CI/CD (access control, network isolation, GitHub Actions) |
| v0.7.0 | 🚗 Planned | Multi-vehicle coordination, SLAM hook, telemetry |
| v1.0.0 | 🏁 Goal | Production-ready: all safety items green + SIL/real-vehicle validation + security + CI/CD + complete docs |

> ⚠️ **Safety notice**: v0.4.0 added the safety layer (arm/disarm latch, E-stop, speed clamping,
> drive-time watchdog, fail-safe on close). The vehicle is **locked by default** and needs `/arm` to move;
> `Ctrl+X` is the emergency stop. However, it has not been validated on a physical vehicle and has no geofence / localization yet,
> so **please use it in a simulator or a safe, unoccupied environment first.** See [MATURITY.md](./MATURITY.md).

***

## 🤝 Contributing

`master` is the main line. Features are developed on feature branches and merged by PR once mature.

```text
feature/xxx  ->  master
```

Suggested flow:

1. Branch `feature/your-feature` from `master`
2. Develop and self-test on the feature branch
3. When the feature is mature, open a Pull Request → `master`
4. Merge after CI passes
5. Tag / release at milestones

***

## 📜 License

MIT License — see [LICENSE](./LICENSE)

***

Made with ❤️ and a very long dachshund 🐾
