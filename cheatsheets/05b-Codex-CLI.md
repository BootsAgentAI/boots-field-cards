# Codex CLI

> FIELD CARD / CODING AGENT

**Boots On The Ground AI** — Founder, AI Applied Software Engineer · 25 years experience building enterprise agentic AI systems

Pick up a saved session, check what changed, or run the same task from a script — copy one block at a time and get back to building.

**Sign In > Start / Resume > Prompt > Permissions > Review > Exec / MCP**

## Sign In and Check Your Setup

- `codex --version` — Show the installed CLI version
- `codex login` — Open the browser to sign in with ChatGPT
- `codex login --device-auth` — Sign in with a device code on a headless machine if your account allows it
- `codex login status` — Check whether you are signed in and how
- `codex logout` — Clear stored Codex credentials

> If you need the installer, see the Codex CLI installation guide. Commands on this page match Codex CLI 0.177.1.

## Start and Resume Sessions

- `codex` — Open an interactive session
- `codex "Explain how the tests run"` — Start with an initial prompt
- `codex -C ~/projects/app` — Start in a different directory
- `codex resume` — Open the saved session picker
- `codex resume --last` — Continue the latest interactive session in this directory
- `codex resume SESSION_ID` — Reopen a specific saved session
- `codex fork --last` — Start a separate chat from the latest session in this directory

> Run these commands from your project directory or set the directory with -C.

## Slash Commands

- `/new` — Start a fresh chat in the current CLI
- `/resume` — Open a saved chat
- `/rename NAME` — Give the current chat a name
- `/plan` — Switch to plan mode
- `/model` — Choose the model and, where available, reasoning effort
- `/compact` — Summarize the conversation to free context
- `/status` — Check the model, permissions, and context usage
- `/exit` — Leave the interactive CLI

> Type these inside the Codex prompt.

## Prompt Shortcuts

- `/` — Open the slash command menu
- `@` — Find a workspace file and insert its path
- `!git status --short` — Run a shell command under the current permissions
- `Ctrl+R` — Search previous prompts
- `Ctrl+O` — Copy the latest completed response
- `Tab while Codex is working` — Queue a follow-up for the next turn

> Use these interactive shortcuts at the prompt.

## Sandbox and Approvals

- `codex -s read-only -a never` — Explore with read-only shell access and no approval prompts
- `codex -s workspace-write -a on-request` — Allow workspace edits and let Codex ask to run commands outside the sandbox
- `--add-dir ../shared` — Give workspace-write access to an additional directory
- `/permissions` — Open the permission picker during a session

> The sandbox limits shell access. The approval policy controls when Codex can ask to run a command outside those limits.

## Review Git Changes

- `/diff` — Inspect staged, unstaged, and untracked changes
- `/review` — Ask Codex for a code review and select what to review
- `codex review --uncommitted` — Review local changes
- `codex review --base main` — Review changes relative to the main branch
- `codex review --commit SHA` — Review changes introduced by one commit

> Use /diff or /review inside Codex. Run codex review from your shell.

## Non-Interactive Mode

- `codex exec "Summarize README.md"` — Run one task and exit
- `codex exec - < task.txt` — Read the prompt from a file through stdin
- `codex exec --json "Summarize README.md"` — Stream events as JSON Lines on stdout
- `codex exec -o summary.md "Summarize README.md"` — Save the final response to a file
- `codex exec --ephemeral "Summarize README.md"` — Run without saving session files
- `codex exec --skip-git-repo-check "Summarize README.md"` — Run outside a Git repository

> In non-interactive mode, Codex sends progress to stderr and the final response to stdout by default.

## MCP Servers

- `codex mcp list` — List configured servers
- `codex mcp add openai-docs --url https://developers.openai.com/mcp` — Add a remote HTTP server
- `codex mcp add NAME -- COMMAND` — Add a local server that Codex starts itself
- `codex mcp get NAME` — Show one server's settings
- `codex mcp login NAME` — Authenticate with a server that supports OAuth
- `codex mcp remove NAME` — Remove a server from the configuration
- `/mcp` — See which MCP tools are available in the current session

> Model Context Protocol (MCP) servers give Codex access to external tools. The add command shown uses the OpenAI documentation server.

## Configuration

- `~/.codex/config.toml` — Set user-wide defaults
- `.codex/config.toml` — Set defaults for a trusted project
- `codex --profile NAME` — Load ~/.codex/NAME.config.toml on top of the user config
- `codex --model MODEL` — Choose a model for this invocation
- `codex --search` — Enable live web search

> Set defaults in TOML or use a flag for a single run.

## Project Instructions

- `~/.codex/AGENTS.md` — Give Codex instructions across your projects
- `AGENTS.md` — Set instructions at the project root or in a subdirectory
- `AGENTS.override.md` — Take precedence over AGENTS.md in the same directory
- `/init` — Generate a starter AGENTS.md in the current directory

> Use AGENTS.md files for instructions such as test commands and editing conventions.

_Coverage: All 57 command, shortcut, and file entries from the source are included in source order; no entries were trimmed. Only introductory prose and outbound guide references were condensed into section callouts, and descriptions were tightened without changing meaning._

---

**Damara Carlentine, Founder of Boots On The Ground AI, LLC** · [bootsagentai.com](https://bootsagentai.com)

Pick up a saved session, check what changed, or run the same task from a script — copy one block at a time and get back to building.

v1.0 · Dec 17, 2026