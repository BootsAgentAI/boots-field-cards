# pip

> FIELD CARD / PYTHON PACKAGES

**Boots On The Ground AI** — Founder, AI Applied Software Engineer · 25 years experience building enterprise agentic AI systems

Install, pin, inspect, and remove Python packages without digging through docs. Peek, copy one command, get back to building.

**venv > Install > Pin > Freeze > Inspect > Upgrade > Remove**

## Install Packages

- `pip install package` — Install the latest version
- `pip install pkg1 pkg2` — Install several packages
- `pip install --user package` — Install into the user site
- `pip install -e .` — Install local project in editable mode
- `pip install 'package[extra]'` — Install with optional extras
- `pip install ./dist/pkg.whl` — Install from a wheel file
- `python -m pip install package` — Install through the python launcher

> Add packages from PyPI and other sources.

## Versions and Sources

- `pip install package==1.2.3` — Install an exact version
- `pip install 'package>=1.0,<2.0'` — Install within a version range
- `pip install --upgrade package` — Upgrade to the latest version
- `pip install --pre package` — Allow pre-release versions
- `pip install 'git+https://host/repo.git'` — Install from a Git repository
- `pip install -i https://mirror/simple package` — Use an alternate index URL
- `pip index versions package` — List available versions

> Pin versions and install from other indexes.

## Requirements Files

- `pip install -r requirements.txt` — Install from a requirements file
- `pip freeze` — Print installed packages with versions
- `pip freeze > requirements.txt` — Write current packages to a file
- `pip download -r requirements.txt -d ./pkgs` — Download packages without installing
- `pip install --no-deps -r requirements.txt` — Install without dependencies
- `pip uninstall -r requirements.txt` — Remove packages listed in a file

> Record and reproduce a project environment.

## Remove Packages

- `pip uninstall package` — Remove a package
- `pip uninstall -y package` — Remove without confirmation
- `pip uninstall pkg1 pkg2` — Remove several packages
- `pip check` — Verify installed dependencies

> Uninstall packages and verify the tree.

## Inspect Packages

- `pip list` — List installed packages
- `pip list --outdated` — Show packages with newer versions
- `pip list --not-required` — List packages no other package needs
- `pip show package` — Show package details
- `pip show -f package` — List files installed by a package
- `pip --version` — Show the pip and Python version

> List installed packages and read metadata.

## Virtual Environments

- `python -m venv myenv` — Create a virtual environment
- `source myenv/bin/activate` — Activate the environment (Linux/macOS)
- `deactivate` — Leave the active environment
- `pip install --upgrade pip` — Upgrade pip inside the environment
- `pip install --break-system-packages package` — Override PEP 668 (use sparingly)

> Isolate project dependencies with venv.

## Configuration and Cache

- `pip config list` — Show the current configuration
- `pip config set global.index-url URL` — Set a default index URL
- `pip install --no-cache-dir package` — Install without using the cache
- `pip cache dir` — Show the cache location
- `pip cache info` — Show cache size and counts
- `pip cache purge` — Clear the wheel cache

> Adjust pip settings and manage the cache.

## Related Guides

- `Install pip on Debian` — Install pip3 on Debian 11, 12, and 13
- `Install pip on Ubuntu` — Install pip3 on Ubuntu
- `Python Virtual Environments` — Create and use isolated environments
- `pip vs apt` — When to use pip or the system package manager

> Use these references for pip and Python workflows.

_Coverage: All 45 listed entries retained across the source's eight groupings, in source order; only the introductory prose was condensed. Nothing else was trimmed._

---

**Damara Carlentine, Founder of Boots On The Ground AI, LLC** · [bootsagentai.com](https://bootsagentai.com)

A one-page pip reference for installing, pinning, inspecting, and removing Python packages, managing requirements and virtual environments, and configuring pip.

v1.0 · Dec 17, 2026