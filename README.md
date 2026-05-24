# zellij-pro

[![release](https://img.shields.io/github/v/release/pascualmg/zellij-pro?display_name=tag)](https://github.com/pascualmg/zellij-pro/releases)
[![license](https://img.shields.io/github/license/pascualmg/zellij-pro)](LICENSE)

Recetas Zellij para Claude Code y humanos. Envoltorio delgado sobre el
CLI nativo de Zellij. **Cero dependencias nuevas** (solo bash + `zellij`).

> Mientras Anthropic no soporte Zellij oficialmente en Claude Code
> ([issue #31901](https://github.com/anthropics/claude-code/issues/31901)),
> esto es lo que uso encima. Un script bash auditable de ~700 líneas con
> 25 subcomandos.

## Features

- **Ejecución**: `run-blocking` (autoclose-OK + autoabre errores `file:line`),
  `floating`, `pinned`, `scratchpad`, `in-place`
- **Editor / shell**: `edit-here file:LINE`, `scratch`, `tail-file`
- **Tabs**: `tab-for <name> [--cmd --cwd --layout]` idempotente
- **Panes**: `send-to` (por id o título), `broadcast` (a todos), `zoom`, `kill-pane`
- **★ Notificaciones**: `notify <pane> [--on-exit | --on-output REGEX]`
  con libnotify si hay, si no stderr
- **Grabación**: `record / record stop / record list` con pidfile sidecar
- **Layouts**: `snapshot`, `save-layout`, `load-layout`
- **Share**: `share [--readonly]` (zellij web + token)
- **Inspección**: `stream`, `list-panes [--json]`, `list-tabs [--json]`,
  `sessions`, `grep-panes`
- **Plugins built-in**: `plugin filepicker|strider|session-manager|...`
- **Meta**: `--version`, `completion bash|fish|zsh`, `self-test`

## Instalación

### Desde la última release (recomendado)

```bash
VERSION=$(curl -s https://api.github.com/repos/pascualmg/zellij-pro/releases/latest \
  | grep '"tag_name"' | cut -d'"' -f4 | sed 's/^v//')

mkdir -p ~/.local/share ~/.local/bin ~/.claude/skills
curl -L "https://github.com/pascualmg/zellij-pro/releases/download/v${VERSION}/zellij-pro-v${VERSION}.tar.gz" \
  | tar xz -C ~/.local/share/

ln -sf  ~/.local/share/zellij-pro/bin/zellij-pro ~/.local/bin/zellij-pro
ln -sfn ~/.local/share/zellij-pro ~/.claude/skills/zellij-pro

zellij-pro --version
zellij-pro self-test
```

### Verificar la integridad

Cada release publica también un `.sha256`:

```bash
curl -LO "https://github.com/pascualmg/zellij-pro/releases/download/v${VERSION}/zellij-pro-v${VERSION}.tar.gz"
curl -LO "https://github.com/pascualmg/zellij-pro/releases/download/v${VERSION}/zellij-pro-v${VERSION}.tar.gz.sha256"
sha256sum -c "zellij-pro-v${VERSION}.tar.gz.sha256"
```

### Desde el repo (HEAD)

```bash
git clone https://github.com/pascualmg/zellij-pro.git
ln -sf "$PWD/zellij-pro/bin/zellij-pro" ~/.local/bin/zellij-pro
ln -sfn "$PWD/zellij-pro" ~/.claude/skills/zellij-pro
```

### Completions (opcional)

```bash
zellij-pro completion bash > ~/.local/share/bash-completion/completions/zellij-pro
zellij-pro completion fish > ~/.config/fish/completions/zellij-pro.fish
zellij-pro completion zsh  > "${fpath[1]}/_zellij-pro"
```

## Uso

```bash
zellij-pro help
zellij-pro --version

# Ejemplos
zellij-pro run-blocking cargo build           # autoabre errores si falla
zellij-pro edit-here src/main.rs:42
zellij-pro tab-for logs --cwd /var/log --cmd "journalctl -f"
zellij-pro send-to "build" "make test"        # busca pane por título
zellij-pro broadcast "git pull --ff-only"     # a todos los panes
zellij-pro notify "build" --on-output "PASS"  # libnotify cuando aparezca
zellij-pro notify terminal_5 --on-exit        # cuando termine el pane
zellij-pro record terminal_3 /tmp/log.json --json
zellij-pro record list
zellij-pro record stop /tmp/log.json
zellij-pro save-layout prod
zellij-pro plugin filepicker -f
zellij-pro list-panes --json | jq
```

Ver [`SKILL.md`](SKILL.md) para la documentación completa orientada a Claude Code.

## Requisitos

- `zellij` >= 0.42 (probado con 0.44.3)
- `bash` >= 4
- (opcional) `notify-send` para feedback visual de `notify`
- (opcional) `jq` para post-procesar `--json`

## Filosofía

- **Cero dependencias nuevas**: solo bash + `zellij`. Opcionales: `notify-send`, `jq`.
- **Recetas, no abstracciones**: cada subcomando es un wrapper directo sobre 1-3 comandos `zellij`.
- **Falla rápido**: si no estás dentro de una sesión, lo dice y aborta.
- **No reemplaza zellij**, lo amplifica.

## Comparativa con otros proyectos del ecosistema

| Proyecto | Tipo | Estado | Mi take |
|---|---|---|---|
| [GitJuhb/zellij-mcp-server](https://github.com/GitJuhb/zellij-mcp-server) | MCP, npm | 2 commits | 60+ tools pero muy fresh |
| [jheyduk/zellij-claude](https://github.com/jheyduk/zellij-claude) | MCP + Telegram | sin releases | Solapa con notificaciones propias |
| [dapi/zellij-workflow](https://github.com/dapi/claude-code-marketplace) | Claude Code plugin | activo | Muy atado a "GitHub issue → tab" |
| **zellij-pro (este)** | **Skill + CLI bash** | **estable** | **Cero deps, 25 subcomandos, auditable** |

Discusión oficial sobre soporte Zellij en Claude Code:
[anthropics/claude-code#31901](https://github.com/anthropics/claude-code/issues/31901).

## Contribuir

PRs bienvenidos. Reglas mínimas:

- `shellcheck -S warning bin/zellij-pro` debe pasar (lo verifica CI).
- `bin/zellij-pro self-test` debe pasar.
- Si añades subcomando, actualiza `SKILL.md` y la sección correspondiente del `help`.
- Cero dependencias nuevas (puedes proponer opcionales con fallback).

## Licencia

[MIT](LICENSE).

## Créditos

Mantenido por [@pascualmg](https://github.com/pascualmg). Inspirado por el
hueco que dejan los plugins/MCPs existentes en el ecosistema
Zellij ↔ Claude Code.

Post largo con motivación y arquitectura:
https://pascualmg.dev/post/531a505e-6616-46e5-8d6f-e2b905fe47d8
