# Changelog

All notable changes to this project are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.4.0] - 2026-06-04

### Added
- **`screencast <name>`** — abre pane flotante 90%×85% pinned con
  `asciinema rec` dentro. Cuando haces `exit` en el pane, cierra el
  cast y genera GIF con `agg` automáticamente. Pensado para grabar
  demos rápidas embebibles en posts/READMEs.
  - `--theme T` — default `monokai`. Acepta presets de `agg`:
    `dracula`, `nord`, `gruvbox-dark`, etc.
  - `--font-size N` — default `10`. Ajusta legibilidad vs tamaño del
    GIF resultante.
  - `--no-gif` — solo `.cast`, sin pasar `agg`.
- **`screencast stop <name>`** — limpia el pidfile (la grabación se
  para haciendo `exit` dentro del pane).
- **`screencast list`** — lista screencasts en `$SCREENCAST_DIR`
  (default `~/screencasts/`).
- **`$ZELLIJ_PRO_SCREENCAST_DIR`** — override del directorio.

### Dependencies
- `asciinema` y `agg` son **opcionales** (solo necesarias para
  `screencast`). El subcomando avisa claro si faltan.

## [0.3.1] - 2026-05-24

### Added
- `record stop <file>` — detiene la grabación leyendo un pidfile sidecar.
- `record list` — lista grabaciones activas (PID, estado, pane, fichero, inicio).
  Limpia pasivamente pidfiles huérfanos.

### Changed
- `record <pane> <file>` ahora escribe un pidfile en
  `$ZELLIJ_PRO_RECORD_DIR` (default `/tmp/zellij-pro-records/`).

## [0.3.0] - 2026-05-24

### Added
- **`notify <pane>`** con `--on-exit` (default) y `--on-output REGEX`.
  Usa `notify-send` si está disponible; si no, fallback a stderr.
  Opciones: `--title`, `--body`, `--timeout`.
- **`broadcast <cmd>`** — toggle-active-sync + envío + toggle off automático.
- **`zoom [<pane>]`** — toggle-fullscreen.
- **`kill-pane <pane>`** — cierre por id o título.
- **`record <pane> <file> [--json --ansi]`** — subscribe a fichero en background.
- **`save-layout <name>`** / **`load-layout <name>`** — atajos para layouts
  nombrados en `$ZELLIJ_LAYOUT_DIR`.
- **`--json`** en `list-panes` y `list-tabs` (parser awk → JSON).
- **`self-test`** — 6 chequeos internos sin dependencias de sesión.
- **EXIT trap** que limpia tmpfiles aunque mates con Ctrl-C.
- **`ZELLIJ_PRO_DEBUG=1`** activa `set -x`.

### Changed
- Help reorganizada por categorías.
- Shellcheck `-S warning` clean (cero warnings).

## [0.2.0] - 2026-05-21

### Added
- `send-to` por substring case-insensitive del título de pane
  (además de `terminal_N` / `plugin_N`).
- `tab-for` con `--cmd`, `--cwd`, `--layout`.
- `run-blocking` parsea stderr al fallar y muestra `edit-here file:line[:col]`
  listos para copiar.
- `scratch` — `$SHELL` flotante temporal.
- `tail-file <path>` — `tail -f` en flotante.
- `grep-panes <pattern>` — busca patrón en el viewport de TODOS los panes.
- `completion bash|fish|zsh`.
- `--version`.

## [0.1.0] - 2026-05-21

### Added
- Primera versión pública con 14 subcomandos básicos:
  `run-blocking`, `floating`, `pinned`, `scratchpad`, `in-place`,
  `edit-here`, `tab-for`, `send-to`, `snapshot`, `share`, `stream`,
  `list-panes`, `list-tabs`, `sessions`, `plugin`, `reset-to-layout`.

[0.4.0]: https://github.com/pascualmg/zellij-pro/releases/tag/v0.4.0
[0.3.1]: https://github.com/pascualmg/zellij-pro/releases/tag/v0.3.1
[0.3.0]: https://github.com/pascualmg/zellij-pro/releases/tag/v0.3.0
[0.2.0]: https://github.com/pascualmg/zellij-pro/releases/tag/v0.2.0
[0.1.0]: https://github.com/pascualmg/zellij-pro/releases/tag/v0.1.0
