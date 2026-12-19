# Boots Field Cards

Public content repo: cheatsheets, playbooks and an architecture PDF. No application code. Everything committed here is public.

## Layout
- `cheatsheets/NNa-Name-cheatsheet.pdf` and `cheatsheets/NNb-Name.md`: the same card, same two-digit number.
- `playbooks/NN-name.pdf`: full documents. Numbers are not reused.
- `architecture/`: architecture references.

## Rules
- Commands are carried over verbatim from their sources. Flag outdated ones; never silently rewrite.
- No secrets, client names, "confidential" footers, or local paths (`/Users/<name>/`). Use `$HOME`.
- Do not mention what a private source file contains, including that it holds a key.
- A change to a `.md` card means its PDF must be regenerated too.
- Adding, renaming or removing a file means updating the README table. GitHub paths are case-sensitive.
- Check model names and prices against Anthropic's docs before publishing them.
- A `.md` card containing `{{` or `{%` needs `<!-- {% raw %} -->` on its first line and `<!-- {% endraw %} -->` on its last, or GitHub Pages blanks it.
- `index.html` is the site homepage. Adding, renaming or removing a card or playbook means updating its `CARDS`/`PLAYBOOKS` list too.
