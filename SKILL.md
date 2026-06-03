---
name: zellij-pro
description: Recetas Zellij para Claude Code y humanos. Envuelve el CLI nativo con casos listos. notify (libnotify async), broadcast (toggle-sync auto), zoom, kill-pane, record (subscribe a fichero), save/load-layout, --json. ★ screencast (v0.4): abre pane flotante con asciinema dentro y genera GIF con agg automático al exit, demos listas para embebir en posts o READMEs. Cero deps obligatorias (notify-send, jq, asciinema, agg opcionales). Usar cuando el usuario diga "lanza X en flotante", "abre Y en línea Z", "compila esto y avísame", "manda X al pane Y", "notifícame cuando termine", "broadcast a todos los panes", "graba ese pane", "grábame esta demo", "screencast", "haz un GIF de esto", o cualquier automatización en zellij.
category: terminal
version: 0.4.0
---

# /zellij-pro — recetas Zellij para Claude y humanos

Skill ligera que envuelve el CLI de Zellij con los casos de uso que
aparecen una y otra vez. Para que cualquier Claude Code (o humano)
tenga atajos predecibles sin reinventar las recetas cada vez.

## Filosofía

- **Cero dependencias nuevas**: solo bash + `zellij`. Opcionales:
  `notify-send` para `notify`, `jq` para post-procesar `--json`.
- **Recetas, no abstracciones**: cada subcomando es un wrapper directo
  sobre 1-3 comandos `zellij`.
- **Falla rápido**: si no estás dentro de una sesión, lo dice y aborta.
- **No reemplaza zellij**, lo amplifica.

## Cuándo invocar esta skill

Usar cuando el usuario diga (o el contexto indique):

- "lanza X en flotante", "ejecuta Y aparte"
- "compila esto y avísame si va bien"
- "notifícame cuando termine el build / cuando aparezca ERROR"
- "manda este comando a todos los panes" (→ `broadcast`)
- "abre el archivo X en la línea N"
- "manda este comando al pane Y" (acepta título)
- "abre el árbol de directorios" (→ `plugin filepicker`)
- "haz dump del layout", "guarda layout como prod"
- "comparte la sesión con [alguien]"
- "resetea la sesión con el layout dev"
- "zoom al pane actual" (toggle-fullscreen)
- "graba ese pane a fichero"

## Instalación

```bash
mkdir -p ~/.local/share ~/.local/bin ~/.claude/skills
tar xzf zellij-pro.tar.gz -C ~/.local/share/

ln -sf  ~/.local/share/zellij-pro/bin/zellij-pro ~/.local/bin/zellij-pro
ln -sfn ~/.local/share/zellij-pro ~/.claude/skills/zellij-pro

# Opcional: completions
zellij-pro completion bash > ~/.local/share/bash-completion/completions/zellij-pro
zellij-pro completion fish > ~/.config/fish/completions/zellij-pro.fish

# Verificación
zellij-pro --version          # → zellij-pro 0.3.0
zellij-pro self-test          # tests internos
```

Requiere `zellij` >= 0.42 (probada con 0.44.3). `notify-send` opcional
para notificaciones gráficas (sin ella, `notify` cae a stderr).

## Uso

```bash
zellij-pro <subcomando> [args]
zellij-pro help
zellij-pro --version
```

## Subcomandos

### Ejecución de comandos

| Subcomando | Comportamiento |
|---|---|
| `run-blocking <cmd>` | Flotante pinned. Autoclose si exit 0. Si falla, parsea `file:line[:col]` en stderr y muestra `edit-here` listos para copiar |
| `floating <cmd>` | Flotante simple |
| `pinned <cmd>` | Flotante pinned |
| `scratchpad <cmd>` | Flotante 50%×50% centrado pinned |
| `in-place <cmd>` | Suspende pane actual, ejecuta, vuelve |

### Editor / shell

| Subcomando | Qué hace |
|---|---|
| `edit-here <file>[:LINE]` | `$EDITOR` flotante 90% en línea exacta |
| `scratch` | `$SHELL` flotante temporal, pinned 60%×60% |
| `tail-file <path>` | `tail -f` en flotante 80%×60% |

### Tabs

| Subcomando | Qué hace |
|---|---|
| `tab-for <name> [--cmd "X"] [--cwd D] [--layout L]` | Focusea si existe, crea si no. Idempotente |

### Panes — comunicación y control

| Subcomando | Qué hace |
|---|---|
| `send-to <pane> <cmd>` | `focus + write-chars + Enter`. Pane = id o substring del título |
| `broadcast <cmd>` | `toggle-active-sync-tab` + envío + `toggle` again. Manda a TODOS los panes de la tab |
| `zoom [<pane>]` | `toggle-fullscreen` del pane (foco o id) |
| `kill-pane <pane>` | `close-pane` por id o título |

### ★ Notificaciones (novedad v0.3)

| Subcomando | Qué hace |
|---|---|
| `notify <pane> [opts]` | Watcher en background: cuando el pane termine (`--on-exit`) o aparezca un regex (`--on-output PATTERN`), dispara `notify-send`. Si no hay notify-send, cae a stderr |

Opciones: `--on-exit` (default), `--on-output REGEX`, `--title STR`, `--body STR`, `--timeout SEC`.

### Grabación / screencast

| Subcomando | Qué hace |
|---|---|
| `record <pane> <file> [--json] [--ansi]` | Vuelca `subscribe` a fichero en background, imprime PID, pidfile en `$RECORD_DIR` |
| `record stop <file>` | Detiene la grabación leyendo pidfile |
| `record list` | Lista grabaciones activas, limpia huérfanas |
| **`screencast <name>` ★ v0.4** | Abre pane flotante 90%×85% pinned con `asciinema rec` dentro. Al hacer `exit` en el pane, genera GIF con `agg` automáticamente. Default theme `monokai`, font-size `10` |
| `screencast list` | Lista screencasts en `$SCREENCAST_DIR` (default `~/screencasts/`) |

`record` = stream raw bajo nivel a fichero (para análisis).
`screencast` = grabación visual estilo demo, embebible en posts.

### Snapshot / layouts / share

| Subcomando | Qué hace |
|---|---|
| `snapshot [path]` | `dump-layout` → fichero (default `~/.config/zellij/layouts/dev.kdl`) |
| `save-layout <name>` | Atajo: `snapshot` a `$LAYOUT_DIR/<name>.kdl` |
| `load-layout <name>` | `override-layout` con el guardado en `$LAYOUT_DIR/<name>.kdl` |
| `share [--readonly]` | `zellij web` + emite token, imprime URL |

### Inspección

| Subcomando | Qué hace |
|---|---|
| `stream <pane>` | `subscribe --format json` |
| `list-panes [--json]` | Lista paneles (texto o JSON) |
| `list-tabs [--json]` | Lista tabs (texto o JSON) |
| `sessions` | Lista sesiones (vivas y EXITED) |
| `grep-panes <pattern>` | `dump-screen` de cada pane + grep |

### Plugins built-in

| Subcomando | Qué hace |
|---|---|
| `plugin <alias> [-f]` | `launch-or-focus-plugin --move-to-focused-tab` |

Aliases: `about`, `compact-bar`, `configuration`, `filepicker`,
`plugin-manager`, `session-manager`, `status-bar`, `strider`,
`tab-bar`, `welcome-screen`.

### Reset

| Subcomando | Qué hace |
|---|---|
| `reset-to-layout <name>` | kill-session + delete-session + relaunch con layout (desde FUERA de zellij) |

### Meta

| Subcomando | Qué hace |
|---|---|
| `--version`, `-v` | Versión actual |
| `help`, `--help`, `-h` | Ayuda completa |
| `completion <shell>` | Completions bash/fish/zsh |
| `self-test` | Tests internos: sintaxis + resolve_pane + table_to_json + parser file:line |

## Ejemplos clave

### Notificar al terminar un build

```bash
# Lanzas el build en un pane normal
make test &
PANE=terminal_5

# Y otro shell pide aviso cuando termine
zellij-pro notify $PANE --on-exit --title "✓ tests" --body "Tests acabados"
```

### Notificar cuando aparezca un patrón

```bash
zellij-pro notify "build" --on-output "BUILD SUCCEEDED" \
    --title "✓ build" --body "Compilación lista"
```

### Broadcast a todos los panes de la tab

```bash
zellij-pro broadcast "git pull --ff-only"
# Manda el comando + Enter a TODOS los panes de la tab activa,
# luego desactiva sync automáticamente.
```

### Compilar y avisar si OK (con autoabrir errores)

```bash
zellij-pro run-blocking "cargo build"
# Si exit 0: flotante se cierra solo.
# Si exit != 0: queda visible y muestra:
#   abrir: zellij-pro edit-here src/main.rs:42
```

### Grabar pane a fichero

```bash
zellij-pro record terminal_3 /tmp/build.log --ansi
# devuelve PID del watcher; mátalo con `kill <pid>` cuando acabes.
```

### Layouts guardados

```bash
zellij-pro save-layout prod         # snapshot a $LAYOUT_DIR/prod.kdl
zellij-pro load-layout prod         # aplica a la tab activa
```

### list-panes a JSON para parseo

```bash
zellij-pro list-panes --json | jq '.[] | select(.title | test("emacs")) | .pane_id'
```

## Notas para Claude Code

- **`run-blocking` es el subcomando favorito**: úsalo para cualquier
  build, test o deploy que el usuario quiera "en aparte". La detección
  de errores le ahorra buscar el fichero a mano.
- **`tab-for` es idempotente**: invocar varias veces solo focusea.
- **`notify` es asíncrono**: lanza un watcher en background. El usuario
  puede seguir trabajando.
- **`broadcast` toggle-on/toggle-off automático**: no deja la sync
  activa al terminar.
- **`reset-to-layout` es destructivo**: matar sesión cierra TODOS los
  procesos vivos. Confirmar con el usuario antes.
- **`self-test` no requiere zellij activo**: 6 chequeos de funciones
  puras. Útil tras instalación.
- **Variables**: `ZELLIJ_LAYOUT_DIR`, `ZELLIJ_LAYOUT_FILE`,
  `ZELLIJ_PRO_DEBUG=1` (verbose).

## Por qué esta skill y no un MCP

He evaluado los MCP/plugins existentes (GitJuhb/zellij-mcp-server,
jheyduk/zellij-claude, dapi/zellij-workflow + zellij-tab-status) y
ninguno me convence sin solapamiento o riesgo de mantenimiento.

Resumen: el 90% de lo que ofrecen está en el CLI nativo de Zellij.
Esta skill es la cocina, no un nuevo electrodoméstico.

## Changelog

### v0.3.0 (2026-05-24)

- **`notify <pane>`** — watcher en background con `--on-exit` y
  `--on-output REGEX`. Usa `notify-send` si existe, si no stderr.
- **`broadcast <cmd>`** — toggle-sync + envío + toggle automático.
- **`zoom [<pane>]`** — toggle-fullscreen.
- **`kill-pane <pane>`** — cierre por id o título.
- **`record <pane> <file>`** — `subscribe` a fichero en background.
- **`save-layout`** / **`load-layout`** — atajos para layouts nombrados.
- **`--json`** en `list-panes` / `list-tabs` (parser awk → JSON).
- **`self-test`** — 6 chequeos internos (sintaxis, resolve_pane,
  table_to_json, parser file:line, notify-send presence, zellij).
- **EXIT trap** — limpieza automática de tmpfiles aunque mates con
  Ctrl-C o el script peta.
- **`ZELLIJ_PRO_DEBUG=1`** — activa `set -x`.
- **Shellcheck clean** — cero warnings.

### v0.2.0

- `send-to` por título (substring case-insensitive).
- `tab-for` con `--cmd`, `--cwd`, `--layout`.
- `run-blocking` con detección de `file:line[:col]` al fallar.
- `scratch`, `tail-file`, `grep-panes`.
- Completions bash/fish/zsh, `--version`.

### v0.1.0

- 14 subcomandos básicos.

## Roadmap

- [ ] v0.4: `--upgrade-check` contra release URL.
- [ ] v0.4: `screencast <pane>` con conversión a SVG/asciinema.

## Licencia

MIT.

## Referencias

- Docs zellij: https://zellij.dev/documentation/
- Plugins built-in: `zellij list-aliases`
- Discusión zellij ↔ Claude Code: https://github.com/anthropics/claude-code/issues/31901
