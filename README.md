# WezTerm configuration

My [WezTerm](https://wezfurlong.org/wezterm/) setup for Windows.

## What's in it

- **Look:** Rosé Pine, JetBrains Mono at 11pt, 90% opacity, no title bar, and a tab bar that hides when there is one tab.
- **Shell:** PowerShell. A WSL Ubuntu line is there to uncomment.
- **Rendering:** OpenGL at up to 144 fps.

## Keys

| Keys | Action |
|---|---|
| `Ctrl+Shift+Alt+H` | Split to the right |
| `Ctrl+Shift+Alt+V` | Split below |
| `Ctrl+Shift+U` / `I` / `O` / `P` | Resize the pane left / down / up / right |
| `Ctrl+9` | Pick a pane |
| `Ctrl+Alt+O` | Toggle transparency |
| `Ctrl+L` | Debug overlay |

## Install

```powershell
git clone https://github.com/Ka1Thakkar/wezterm-config.git
Copy-Item wezterm-config\wezterm-config.lua $HOME\.wezterm.lua
```

WezTerm looks for `.wezterm.lua` in your home folder, so the copy needs that name.
