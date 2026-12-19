# Zsh Terminal Playbook

> FIELD CARD / TERMINAL PLAYBOOK

**Boots On The Ground AI** — Founder, AI Applied Software Engineer · 25 years experience building enterprise agentic AI systems

Your terminal shortcuts on one page — find the alias, check its expansion, type it, and keep moving. Copy one block at a time.

**Navigate > Guides > Dev Shortcuts > n8n > Homebrew & Gemini > Credentials**

## Zsh Init & npm PATH

- `fpath=(/usr/share/zsh/functions /usr/share/zsh/vendor-functions $fpath)` — Add default Zsh function paths
- `autoload -U compinit` — Initialize Zsh completion system — followed by compinit
- `compinit` — Initialize Zsh completion system — after autoload -U compinit
- `export PATH="$PATH:$(npm config get prefix)/bin"` — Appends $(npm config get prefix)/bin to PATH

## Navigation & Guides

- `projects` — = cd ~/Projects — quick navigation to Projects folder
- `guide` — = cat ~/terminal-playbook.md | less
- `playbook` — = cat ~/terminal-playbook.md | less
- `dockerguide` — = cat ~/docker-quickstart.md | less
- `autoguide` — = cat ~/automation-guide.md | less
- `socialguide` — = cat ~/social-media-automation.md | less
- `starthere` — = cat ~/START-HERE.md | less
- `quickstart` — = cat ~/START-HERE.md | less

> Duplicates in source: guide = playbook (~/terminal-playbook.md); starthere = quickstart (~/START-HERE.md).

## Git Shortcuts

- `gs` — = git status
- `ga` — = git add .
- `gc` — = git commit -m
- `gp` — = git push
- `gl` — = git log --oneline --graph --decorate --all -10
- `gd` — = git diff

> As written, gc ends at git commit -m — no message is included in the alias.

## Docker Shortcuts

- `dps` — = docker ps
- `dpsa` — = docker ps -a
- `di` — = docker images
- `dstop` — = docker stop
- `drm` — = docker rm
- `dlogs` — = docker logs

> As written, dstop, drm, and dlogs end at the subcommand — no container is named in the alias.

## NPM Shortcuts

- `ni` — = npm install
- `nid` — = npm install --save-dev
- `nr` — = npm run
- `ns` — = npm start
- `nb` — = npm run build
- `nt` — = npm test

> As written, nr ends at npm run — no script is named in the alias.

## System & Safety

- `ll` — = ls -lah
- `..` — = cd ..
- `...` — = cd ../..
- `home` — = cd ~
- `cls` — = clear
- `h` — = history
- `rm` — = rm -i
- `cp` — = cp -i
- `mv` — = mv -i

> Safety aliases (source heading): rm, cp, and mv ask before destructive operations via -i.

## Automation — n8n

- `n8n-start` — = docker run -d --name n8n -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n && echo 'n8n started! Open http://localhost:5678' && sleep 3 && open http://localhost:5678
- `n8n-stop` — = docker stop n8n && echo 'n8n stopped'
- `n8n-restart` — = n8n-stop && docker start n8n && echo 'n8n restarted! Open http://localhost:5678'
- `n8n-logs` — = docker logs -f n8n
- `n8n-remove` — = docker stop n8n && docker rm n8n && echo 'n8n container removed'
- `n8n-update` — = docker pull n8nio/n8n && n8n-remove && n8n-start
- `n8n-open` — = open http://localhost:5678

> Source labels this n8n workflow automation (Docker-based); n8n-start and n8n-open use http://localhost:5678.

## NVM, Python & Cloud SDK

- `export NVM_DIR="$HOME/.nvm"` — Sets NVM_DIR to $HOME/.nvm
- `[ -s "/opt/homebrew/opt/nvm/nvm.sh" ] && \. "/opt/homebrew/opt/nvm/nvm.sh"` — Loads /opt/homebrew/opt/nvm/nvm.sh when the [ -s ... ] test passes
- `[ -s "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm" ] && \. "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm"` — Loads the nvm bash_completion file when the [ -s ... ] test passes
- `export PATH="$HOME/Library/Python/3.9/bin:$PATH"` — Prepends $HOME/Library/Python/3.9/bin to PATH
- `source '/opt/homebrew/share/google-cloud-sdk/path.zsh.inc'` — Google Cloud SDK path line
- `source '/opt/homebrew/share/google-cloud-sdk/completion.zsh.inc'` — Google Cloud SDK completion line

## Homebrew Shortcuts

- `brewup` — = brew update && brew upgrade
- `brewinst` — = brew install
- `brewun` — = brew uninstall
- `brewlist` — = brew list
- `brewsearch` — = brew search

> As written, brewinst, brewun, and brewsearch name no package in the alias.

## Gemini CLI Shortcuts

- `g` — = gemini
- `glogin` — = gemini auth login
- `glogout` — = gemini auth logout
- `gstatus` — = gemini auth status
- `gchat` — = gemini chat
- `gcode` — = gemini code
- `gquery` — = gemini query
- `ghelp` — = gemini --help

## PATH & SDK Additions

- `export PATH="$HOME/.antigravity/antigravity/bin:$PATH"` — Added by Antigravity
- `if [ -f "$HOME/google-cloud-sdk/path.zsh.inc" ]; then . "$HOME/google-cloud-sdk/path.zsh.inc"; fi` — Updates PATH for the Google Cloud SDK
- `if [ -f "$HOME/google-cloud-sdk/completion.zsh.inc" ]; then . "$HOME/google-cloud-sdk/completion.zsh.inc"; fi` — Enables shell command completion for gcloud
- `. "$HOME/.local/bin/env"` — Source line as written
- `export PATH="$HOME/.local/bin:$PATH"` — Prepends $HOME/.local/bin to PATH


## Credentials Functions

- `CREDENTIALS_FILE="$HOME/Credentials/credentials"` — Path to your centralized credentials file
- `keys` — View all credentials: less "$CREDENTIALS_FILE" if the file exists
- `editkeys` — Edit credentials file: ${EDITOR:-nano} "$CREDENTIALS_FILE" if the file exists
- `showkey <key_name>` — Show a specific key (searches for the key name): grep -i "$1" "$CREDENTIALS_FILE" | grep -v "^#"
- `showkey ANTHROPIC_API_KEY` — Example given in the source usage message
- `copykey <key_name>` — Copy a specific key value to clipboard
- `copykey ANTHROPIC_API_KEY` — Example given in the source usage message
- `local value=$(grep -i "^$1=" "$CREDENTIALS_FILE" | head -n 1 | cut -d'=' -f2-)` — copykey extraction: just the value, everything after the =
- `echo "$value" | pbcopy` — Then: echo "✓ Copied value of '$1' to clipboard"
- `echo "Error: Key '$1' not found in credentials file"` — copykey prints this and returns 1 if the extracted value is empty

> Without an argument, showkey/copykey print their Usage and Example lines and return 1. If $CREDENTIALS_FILE is absent, keys/editkeys print 'Error: Credentials file not found at $CREDENTIALS_FILE' and return 1; showkey/copykey do the same after the argument check.

_Coverage: All 55 aliases and the other init/PATH lines are included. Trimmed: credentials function bodies are condensed to usage, core commands, and error behavior rather than reproduced line by line; exported secret values are not reproduced on this card._

---

**Damara Carlentine, Founder of Boots On The Ground AI, LLC** · [bootsagentai.com](https://bootsagentai.com)

A one-page reference to this setup's Zsh init, navigation and guide aliases, Git/Docker/NPM/system shortcuts, n8n, Homebrew and Gemini aliases, PATH additions, and credentials functions for quick lookup mid-work.

v1.0 · Dec 17, 2026