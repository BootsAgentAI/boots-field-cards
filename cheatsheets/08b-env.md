# env

> FIELD CARD / LINUX ENVIRONMENT VARIABLES

**Boots On The Ground AI** — Founder, AI Applied Software Engineer · 25 years experience building enterprise agentic AI systems

List, clear, and override environment variables for one command at a time. Copy one block, run it, and leave your current shell session unchanged.

**List > Inspect > Override > Clean or Remove > Troubleshoot**

## Basic Syntax

- `env` — Print the current environment
- `env --help` — Show available options
- `env --version` — Show the installed env version
- `env -0` — Print variables separated with NUL bytes

> The env command prints the current environment or runs another command with a modified environment.

## Inspect Environment Variables

- `env | sort` — Sort variables alphabetically
- `env | grep '^PATH='` — Show the current PATH value
- `env | grep '^HOME='` — Show the current HOME value
- `env | grep '^LANG='` — Show the current locale setting

> Use env with filters to inspect specific variables.

## Run Commands with Temporary Variables

- `VAR=value env command` — Run one command with a temporary variable
- `VAR1=dev VAR2=1 env command` — Set multiple temporary variables
- `env PATH=/custom/bin:$PATH command` — Override PATH for one command
- `env LANG=C command` — Run a command with the C locale
- `env HOME=/tmp bash` — Start a shell with a temporary home directory

> Set variables for one command without changing the current shell session.

## Clean or Remove Variables

- `env -i command` — Run a command with an empty environment
- `env -i PATH=/usr/bin:/bin bash --noprofile --norc` — Start a mostly clean shell with a minimal PATH
- `env -u VAR command` — Run a command without one variable
- `env -u http_proxy command` — Remove a proxy variable for one command
- `env -i VAR=value command` — Run a command with only the variables you set explicitly

> Start with a minimal environment or remove selected variables. A command is not found after env -i: add a minimal PATH, such as /usr/bin:/bin.

## Common Variables

- `PATH` — Directories searched for commands
- `HOME` — Current user’s home directory
- `USER` — Current user name
- `SHELL` — Default login shell
- `LANG` — Locale and language setting
- `TZ` — System timezone (e.g. America/New_York)
- `EDITOR` — Default text editor
- `TERM` — Terminal type (e.g. xterm-256color)
- `TMPDIR` — Directory for temporary files
- `PWD` — Current working directory

> These variables are often inspected or overridden with env.

## Troubleshooting

- `A temporary variable does not persist` — env VAR=value command affects only that command and its children
- `A command is not found after env -i` — Add a minimal PATH, such as /usr/bin:/bin
- `Output is hard to parse safely` — Use env -0 with tools that support NUL-delimited input
- `A variable is still visible in the shell` — env does not modify the parent shell; use export or unset the variable in the shell itself
- `A locale-sensitive command behaves differently` — Check whether LANG or related locale variables were overridden

> Quick checks for common env issues. env does not modify the parent shell.

## Related Guides

- `How to Set and List Environment Variables in Linux` — Full guide to listing and setting environment variables
- `export Command in Linux` — Export shell variables to child processes
- `Bashrc vs Bash Profile` — Understand shell startup files
- `Bash cheatsheet` — Quick reference for Bash syntax and variables

> Use these guides for broader environment-variable workflows.

_Coverage: All 37 source entries retained: basic forms, inspection, temporary variables, clean/remove, common variables, troubleshooting, and related guides. Nothing trimmed; section intro lines were shortened into callouts. The source is smaller than the usual density target, so no material was added to pad it._

---

**Damara Carlentine, Founder of Boots On The Ground AI, LLC** · [bootsagentai.com](https://bootsagentai.com)

List, clear, and override environment variables for one command at a time. Copy one block, run it, and leave your current shell session unchanged.

v1.0 · Dec 17, 2026