# Cobalt Neon iTerm VS Code Theme

A local VS Code theme derived from `vazquez/cobalt-neon-iterm`.

## Install

This is a local VS Code color theme extension. Since it's not published to the marketplace, you install it by sideloading the folder directly.

Two ways to install:

### Option 1 — Symlink (easiest for development)

```bash
ln -s /Users/booty/code/cobalt-neon-vscode ~/.vscode/extensions/cobalt-neon-iterm
```

Then restart VS Code. The extension will appear in your theme picker permanently, and edits to the theme file take effect on reload.

###  Option 2 — Package and install a .vsix

```bash
# Install the packaging tool (one-time)
npm install -g @vscode/vsce

# Package it
cd /Users/booty/code/cobalt-neon-vscode
vsce package

# Install the resulting .vsix
code --install-extension cobalt-neon-iterm-vscode-0.0.1.vsix
```
