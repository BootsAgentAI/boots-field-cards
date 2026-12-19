# pnpm

> FIELD CARD / NODE.JS PACKAGES

**Boots On The Ground AI** — Founder, AI Applied Software Engineer · 25 years experience building enterprise agentic AI systems

Install, add, run, filter, and clean — copy one command at a time and keep building. Dependencies, lockfiles, scripts, workspaces, the store, and runtimes on one page.

**Setup > Init > Add > Install > Scripts > Workspaces > Store**

## Install and Update pnpm

- `curl -fsSL https://get.pnpm.io/install.sh | sh -` — Install with the standalone script
- `wget -qO- https://get.pnpm.io/install.sh | sh -` — Install without curl
- `npx get-pnpm` — Install through npm
- `pnpm self-update` — Update pnpm to the current release
- `pnpm self-update 12.3.4` — Move to a specific pnpm version
- `pnpm setup` — Create PNPM_HOME and update the shell profile
- `pnpm --version` — Print the installed pnpm version

> pnpm keeps package files in a shared content-addressable store and links them into each project.

## Node.js Runtimes

- `pnpm runtime set node lts -g` — Install the Node.js LTS release
- `pnpm runtime set node 22 -g` — Install a Node.js major version
- `pnpm runtime set node latest -g` — Install the newest Node.js release
- `pnpm runtime set node 22.23.2 -g` — Install an exact Node.js version
- `pnpm runtime set deno 2 -g` — Install Deno
- `pnpm runtime set bun latest -g` — Install Bun

## Project Setup

- `pnpm init` — Create package.json
- `pnpm init --init-package-manager` — Create package.json and pin pnpm
- `pnpm init --bare` — Create package.json with required fields only
- `pnpm import` — Build pnpm-lock.yaml from another lockfile
- `pnpm pkg get name` — Print a package.json field
- `pnpm pkg set scripts.start="node index.js"` — Add or update a field
- `pnpm pkg delete scripts.old` — Remove a package.json field

## Add Dependencies

- `pnpm add express` — Add a runtime dependency
- `pnpm add -D eslint` — Add a development dependency
- `pnpm add -O sharp` — Add an optional dependency
- `pnpm add -E express` — Add without a version range
- `pnpm add express@5.1.0` — Add a specific version
- `pnpm add -g http-server` — Add a global package
- `pnpm add -w typescript` — Add to the workspace root

## Install Dependencies

- `pnpm install` — Install everything package.json declares
- `pnpm install --frozen-lockfile` — Install without changing the lockfile
- `pnpm ci` — Clean install for CI pipelines
- `pnpm install --prod` — Skip development dependencies
- `pnpm install --offline` — Install from the store only
- `pnpm install --ignore-scripts` — Install without lifecycle scripts
- `pnpm fetch` — Fetch the lockfile contents into the store

## Update and Inspect

- `pnpm outdated` — Show packages with newer versions
- `pnpm update` — Update within package.json ranges
- `pnpm update express --latest` — Update one package and its range
- `pnpm update -i` — Choose updates interactively
- `pnpm list --depth 0` — List direct dependencies
- `pnpm why express` — Explain why a package is installed
- `pnpm licenses list` — List dependency licenses

## Remove and Clean

- `pnpm remove express` — Remove a dependency
- `pnpm remove -g http-server` — Remove a global package
- `pnpm prune` — Remove extraneous packages
- `pnpm prune --prod` — Remove development dependencies
- `pnpm dedupe` — Collapse duplicate versions in the lockfile
- `pnpm dedupe --check` — Report duplicates without writing
- `pnpm pm clean` — Remove node_modules from every workspace project

## Scripts and Execution

- `pnpm run build` — Run a named script
- `pnpm start` — Run the start script
- `pnpm test` — Run the test script
- `pnpm run build -- --watch` — Pass arguments to a script
- `pnpm exec eslint .` — Run a local package binary
- `pnpm dlx create-vite@latest app` — Run a package without installing it
- `pnpm pm <command>` — Force a built-in command over a same-named script

## Workspaces and Filtering

- `pnpm -r run build` — Run a script in every workspace package
- `pnpm --filter web-app add zod` — Add a dependency to one package
- `pnpm --filter web-app run test` — Run a script in one package
- `pnpm --filter "@scope/*" test` — Select packages by pattern
- `pnpm --filter web-app... build` — Select a package and its dependencies
- `pnpm --filter ...web-app build` — Select a package and its dependents
- `pnpm --filter "...[origin/main]" build` — Select packages changed since a branch

## Store and Cache

- `pnpm store path` — Print the store location
- `pnpm store status` — Check the store for modified packages
- `pnpm store prune` — Remove orphaned packages from the store
- `pnpm store add express@5.1.0` — Add a package to the store
- `pnpm cache path` — Print the metadata cache directory
- `pnpm root -g` — Print the global node_modules path
- `pnpm bin -g` — Print the global binary directory

## Security and Diagnostics

- `pnpm audit` — Scan dependencies for advisories
- `pnpm audit --prod` — Audit production dependencies only
- `pnpm audit --fix` — Add overrides for non-vulnerable versions
- `pnpm doctor` — Run diagnostics on the pnpm environment
- `pnpm sbom --sbom-format spdx` — Generate a software bill of materials
- `pnpm approve-builds` — Approve dependency build scripts
- `pnpm ignored-builds` — List packages with blocked build scripts

_Coverage: Included all 76 commands from the 11 main sections. Left off the Related Guides list (pnpm Command, npm Command, Install Node.js on Ubuntu 26.04) and condensed the intro and section subtitles to fit one page._

---

**Damara Carlentine, Founder of Boots On The Ground AI, LLC** · [bootsagentai.com](https://bootsagentai.com)

Install, add, run, filter, and clean — copy one command at a time and keep building. Dependencies, lockfiles, scripts, workspaces, the store, and runtimes on one page.

v1.0 · Dec 17, 2026