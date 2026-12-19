<!-- {% raw %} -->
# LangGraph CLI

> FIELD CARD / AGENT SERVER

**Boots On The Ground AI** — Founder, AI Applied Software Engineer · 25 years experience building enterprise agentic AI systems

Keep this open while you wire langgraph.json, run it locally, and ship it — copy one command or key at a time, check the default, move on.

**Install > langgraph.json > langgraph dev > langgraph build > langgraph deploy > deploy logs**

## Quick commands & install

- `langgraph dev` — Lightweight local dev server, no Docker required; ideal for rapid testing.
- `langgraph build` — Builds a Docker image of your LangGraph API server for deployment.
- `langgraph deploy` — Builds and deploys a LangGraph image directly to LangSmith Deployments in a single step.
- `langgraph dockerfile` — Emits a Dockerfile derived from your config for custom builds.
- `langgraph up` — Starts the API server locally in Docker. Requires Docker running; LangSmith API key for local dev; license for production.
- `npx @langchain/langgraph-cli <command>` — For JS. Or langgraphjs if installed globally.
- `docker --version` — Step 1: ensure Docker is installed.
- `pip install langgraph-cli` — Install the CLI — Python (pip).
- `npx @langchain/langgraph-cli` — JavaScript: use latest on demand. Recommended to always use the latest version.
- `npm install -g @langchain/langgraph-cli` — JavaScript: install globally, available as langgraphjs.
- `langgraph --help` — Verify the Python install.
- `npx @langchain/langgraph-cli --help` — Verify the JavaScript install.
- `langgraph [OPTIONS] COMMAND [ARGS]` — Base command. JS base is langgraphjs; usage: npx @langchain/langgraph-cli [OPTIONS] COMMAND [ARGS].

> Defaults to the configuration file named langgraph.json in the current directory.

## langgraph.json — core keys

- `dependencies` — Required. Array: "." for local Python packages; directory path where pyproject.toml, setup.py or requirements.txt is ("./", "./local_package"); or a Python package name.
- `graphs` — Required. Graph ID → path to compiled graph or graph-making function, e.g. ./your_package/your_file.py:variable or :make_graph; JS: ./src/graph.ts:variable or :makeGraph.
- `auth` — Added in v0.0.11. path (required, e.g. ./your_package/auth.py:auth); disable_studio_auth (default false); allow_langsmith_api_keys (v0.14.0rc2+, default false); openapi security schemes.
- `base_image` — Optional. Defaults to langchain/langgraph-api or langchain/langgraphjs-api. Pin a version, e.g. "langchain/langgraph-server:0.2" (added in langgraph-cli==0.2.8).
- `image_distro` — Optional. "debian", "wolfi", "bookworm", or "bullseye"; defaults to "debian". Available in langgraph-cli>=0.2.11.
- `env` — Path to .env file or a mapping from environment variable to its value.
- `ui` — Optional. Named definitions of UI components emitted by the agent, each pointing to a JS/TS file (added in langgraph-cli==0.1.84).
- `python_version` — 3.11, 3.12, or 3.13. Defaults to 3.11.
- `node_version` — Specify node_version: 20 to use LangGraph.js.
- `pip_config_file` — Path to pip config file.
- `pip_installer` — Added in v0.3. "auto", "pip", or "uv". From 0.3 the default runs uv pip (faster, drop-in); specify "pip" if uv cannot handle your dependency graph or pyproject.toml.
- `keep_pkg_tools` — Added in v0.3.4. true keeps pip, setuptools, wheel; false/omitted uninstalls all three (default); list[str] retains named subset of “pip”, “setuptools”, “wheel”.
- `dockerfile_lines` — Array of additional lines to add to Dockerfile following the import from parent image.
- `api_version` — Added in v0.3.7. Semantic version of the API server, e.g. "0.3" (example pins "0.2"). Defaults to latest; Cloud builds use latest stable unless pinned.

```
{
"$schema": "https://langgra.ph/schema.json",
"dependencies": ["."],
"graphs": {
"chat": "chat.graph:graph"
}
}
```

> dependencies: do not specify the string "requirements.txt" itself — give its directory. allow_langsmith_api_keys: Authorization header → custom auth; all others → LangSmith (x-api-key); custom @auth.on handlers still run.

## Store, checkpointer, http, webhooks

- `store` — Semantic search and/or TTL for the BaseStore. All deployments come with a DB-backed BaseStore; adding "index" enables semantic search.
- `index` — Store semantic-search indexing: embed, dims, and optional fields.
- `ttl` — Store item expiration object: refresh_on_read, default_ttl, sweep_interval_minutes. Defaults can be overwritten per call in get, search, etc.
- `refresh_on_read` — Boolean, defaults to true: get/search resets expiration. False refreshes only on writes (put).
- `default_ttl` — Float, lifespan in minutes. Newly created items only; existing items unchanged. Defaults to no expiration.
- `sweep_interval_minutes` — Integer, how often to check for / delete expired items. Defaults to no sweeping.
- `checkpointer` — backend, path, ttl (strategy, sweep_interval_minutes, default_ttl, sweep_limit — Agent server v0.8+), serde (v0.5+).
- `backend` — "default", "mongo", or "custom"; defaults to "default" (PostgreSQL). path is the custom checkpointer factory when backend is "custom".
- `serde` — Agent server v0.5+. Object with allowed_json_modules and pickle_fallback to tune deserialization.
- `allowed_json_modules` — Allow list for custom Python objects from “json” mode: list of [path, to, module, file, symbol]. Omitted = only LangChain-safe defaults.
- `pickle_fallback` — Whether to fall back to pickle deserialization when JSON decoding fails.
- `http` — app, cors, configurable_headers, logging_headers, middleware_order, enable_custom_route_auth, route disable flags, mount_prefix (e.g. “/my-deployment/api”).
- `app` — Path to custom Starlette/FastAPI app, e.g. "./src/agent/webapp.py:app".
- `cors` — allow_origins, allow_methods, allow_headers, allow_credentials, allow_origin_regex, expose_headers, max_age.
- `middleware_order` — "auth_first" runs auth before custom middleware; "middleware_first" (default) runs middleware first. enable_custom_route_auth applies auth to app routes.
- `webhooks` — Added in v0.5.36. env_prefix (defaults to LG_WEBHOOK_), headers (templates like ${{ env.VAR }}), url policy: allowed_domains, allowed_ports, require_https, disable_loopback, max_url_length.

> configurable_headers / logging_headers: includes/excludes arrays, wildcards supported, exclusions run before inclusions. Custom CORS overrides CORS_ALLOW_ORIGINS. allowed_json_modules: true unsafely allows any module.

## Examples — search, TTL, disabling routes

- `"image_distro": "wolfi"` — Wolfi is recommended: smaller and more secure images. Valid: debian, wolfi, bookworm, bullseye (langgraph-cli>=0.2.11).
- `"fields": ["$"]` — Omitted or ["$"] embeds the entire document. Missing fields are still stored, without embeddings for those fields. Override per item at put time via index.
- `["metadata.title", "content.text"]` — Embed specific fields using JSON path notation in index.fields.
- `openai:text-embedding-3-small : 1536` — Dims: openai:text-embedding-3-large 3072; text-embedding-ada-002 1536; cohere:embed-english-v3.0 1024; embed-english-light-v3.0 384; embed-multilingual-v3.0 1024; embed-multilingual-light-v3.0 384.
- `"embed": "./embeddings.py:embed_texts"` — Custom embedding function: takes list[str], returns list[list[float]] (example dims 768, fields ["text", "summary"]).
- `"default_ttl": 10080` — Store TTL example: 7 days, "refresh_on_read": true, "sweep_interval_minutes": 60.
- `"strategy": "delete"` — Checkpointer TTL example: "default_ttl": 43200 (30 days), "sweep_interval_minutes": 10 — older checkpoints deleted, checked every 10 minutes.
- `disable_meta` — Disables / (root), /info, /metrics, /docs, /openapi.json system routes.
- `disable_assistants` — Disables all /assistants/* routes.
- `disable_runs` — Disables all /runs/* routes.
- `disable_threads` — Disables all /threads/* routes.
- `disable_store / disable_ui` — Disable all /store/* routes / all /ui/* routes.
- `disable_mcp` — Disables the /mcp endpoint.
- `disable_a2a` — Disables the /a2a/* endpoint.
- `disable_webhooks` — Disables webhook delivery on run completion (not a route toggle).

```
{
"dependencies": ["."],
"graphs": {
"memory_agent": "./agent/graph.py:graph"
},
"store": {
"index": {
"embed": "openai:text-embedding-3-small",
"dims": 1536,
"fields": ["$"]
}
}
}
```

> Route flags live in http and minimize exposed surface in production. The /ok health check remains available even with disable_meta, for Kubernetes liveness/readiness probes.

## langgraph dev [OPTIONS]

- `pip install -U "langgraph-cli[inmem]"` — Required: this command needs the “inmem” extra installed.
- `-c, --config FILE` — Default langgraph.json. Config declaring dependencies, graphs and environment variables.
- `--host TEXT` — Default 127.0.0.1. Host to bind the server to.
- `--port INTEGER` — Default 2024. Port to bind the server to.
- `--no-reload` — Disable auto-reload.
- `--n-jobs-per-worker INTEGER` — Number of jobs per worker. Default is 10.
- `--debug-port INTEGER` — Port for debugger to listen on.
- `--wait-for-client` — Default False. Wait for a debugger client to connect to the debug port before starting.
- `--no-browser` — Skip automatically opening the browser when the server starts.
- `--studio-url TEXT` — Studio instance URL. Defaults to https://smith.langchain.com.
- `--allow-blocking` — Default False. Do not raise errors for synchronous I/O blocking operations (added in 0.2.6).
- `--tunnel` — Default False. Expose via public tunnel (Cloudflare) for remote frontend access; avoids Safari / localhost-blocking networks.
- `--help` — Display command documentation. JS: npx @langchain/langgraph-cli dev [OPTIONS], same options.

> Hot reloading and debugging, no Docker, for development/testing; state persisted to a local directory. Currently the CLI only supports Python 3.11 or later.

## langgraph build [OPTIONS]

- `--platform TEXT` — Target platform(s). Example: langgraph build --platform linux/amd64,linux/arm64.
- `-t, --tag TEXT` — Required. Tag for the Docker image. Example: langgraph build -t my-image.
- `--pull / --no-pull` — Default --pull: build with latest remote image. --no-pull uses locally built images (JS: --no-pull defaults to false).
- `-c, --config FILE` — Default langgraph.json. Config declaring dependencies, graphs and environment variables.
- `--build-command TEXT` — Runs from the directory where langgraph.json lives. Example: langgraph build --build-command "yarn run turbo build".
- `--install-command TEXT` — Runs from the directory where you call langgraph build. Example: langgraph build --install-command "yarn install".
- `--help` — Display command documentation.
- `npx @langchain/langgraph-cli build [OPTIONS]` — JS usage. Builds the LangSmith API server Docker image.

> * --build-command / --install-command only supported for JS deployments; no impact on Python deployments.

## langgraph deploy

- `--api-key TEXT` — LangSmith Deployments key, or LANGGRAPH_HOST_API_KEY, LANGSMITH_API_KEY, or LANGCHAIN_API_KEY env var or .env file.
- `--name TEXT` — Default: current directory name. Or LANGSMITH_DEPLOYMENT_NAME env var or .env file.
- `--deployment-id TEXT` — Existing deployment to update. If omitted, --name finds or creates it. Deployments made via UI/GitHub can also be updated.
- `--deployment-type TEXT` — Default serverless. New usage-based pricing: serverless or dedicated; previous pricing: dev or prod.
- `--remote / --no-remote` — Force remote or local build. By default builds remotely if Docker is not available locally.
- `--push-to TEXT` — Push to a registry you manage (e.g. 123456789.dkr.ecr.us-east-1.amazonaws.com/agents/my-agent), then deploy. Required self-hosted/listener; existing Docker credentials; tag in value or -t.
- `--image TEXT` — Existing local image (e.g. my-agent:dev) instead of building; must target linux/amd64. With --push-to it is retagged and pushed.
- `-t, --tag TEXT` — Default latest. Tag for the pushed image. Also accepts all build flags: --platform, -t, --pull, --no-pull, -c.
- `--listener-id TEXT` — Listener for your-cluster workspaces; only when creating with --push-to. On Cloud defaults to the workspace’s only listener.
- `--k8s-namespace TEXT` — Namespace the listener deploys into; only when creating with --push-to. Defaults to the listener’s only namespace.
- `--no-wait` — Default False. Skip waiting for deployment status after pushing.
- `--verbose` — Default False. Detailed output including Docker build and push logs.
- `--help` — Display command documentation. Usage: langgraph deploy [OPTIONS] [DOCKER_BUILD_ARGS].

```
# Deploy with API key from .env file
langgraph deploy
# Deploy with inline API key
LANGSMITH_API_KEY=lsv2_... langgraph deploy
# Update an existing deployment
langgraph deploy --deployment-id abc123
# Deploy with inline deployment name
LANGSMITH_DEPLOYMENT_NAME=my-agent langgraph deploy
# Deploy to EU region
LANGGRAPH_HOST_URL=https://eu.api.host.langchain.com langgraph deploy
```

> Beta, under active development. Needs a LangSmith API key with Deployments access; Docker daemon only for local builds. --push-to cannot combine with --remote. Listener/namespace are fixed at creation and refused on existing deployments. --push-to uses external_docker; a deployment without it cannot switch — use a new --name. Previous-pricing orgs until October 1, 2026 use dev/prod.

## deploy list / revisions / delete / logs

- `langgraph deploy list [OPTIONS]` — List LangSmith Deployments.
- `--name-contains TEXT` — Only show deployments whose names contain this value.
- `langgraph deploy revisions list [OPTIONS] DEPLOYMENT_ID` — [Beta] List revisions for a deployment. Use deploy list to list deployment IDs.
- `--limit INTEGER` — Revisions: default 10, maximum number of revisions to return.
- `langgraph deploy delete [OPTIONS] DEPLOYMENT_ID` — Delete a LangSmith Deployment. Use deploy list to find the ID.
- `--force` — Delete without prompting for confirmation.
- `langgraph deploy logs [OPTIONS]` — Fetch deployment logs: deploy = agent runtime logs, build = remote build logs.
- `-f, --follow` — Default False. Continuously poll for new logs.
- `--start-time TEXT / --end-time TEXT` — ISO8601 start/end time. Example: 2026-03-08T00:00:00Z.
- `-q, --query TEXT` — Search string filter.
- `--limit INTEGER` — Logs: default 100, max log entries to fetch.
- `--level [DEBUG|INFO|WARNING|ERROR|CRITICAL]` — Filter by log level.
- `--revision-id TEXT` — Specific revision ID. For build logs, defaults to the latest revision.
- `--type [deploy|build]` — Default deploy. deploy shows agent server runtime logs; build shows remote build logs.
- `--deployment-id TEXT / --name TEXT` — If --deployment-id omitted, --name finds it; name defaults to current directory name or LANGSMITH_DEPLOYMENT_NAME.
- `--api-key TEXT` — Or LANGGRAPH_HOST_API_KEY, LANGSMITH_API_KEY, or LANGCHAIN_API_KEY env var or .env file. --help shows help on each subcommand.

> deploy revisions is [Beta]: langgraph deploy revisions [OPTIONS] COMMAND [ARGS]... manages deployment revisions.

## langgraph up [OPTIONS]

- `--wait` — Wait for services to start before returning. Implies --detach.
- `--base-image TEXT` — Default langchain/langgraph-api. Pin to specific versions using version tags.
- `--image TEXT` — Docker image for the langgraph-api service; if specified, skips building and uses it directly.
- `--postgres-uri TEXT` — Local database Postgres URI to use for the database.
- `--watch` — Restart on file changes.
- `--debugger-base-url TEXT / --debugger-port INTEGER` — Base URL default http://127.0.0.1:[PORT]. Port: pull the debugger image locally and serve the UI on it.
- `--verbose` — Show more output from the server logs.
- `-c, --config FILE` — Default langgraph.json. Config declaring dependencies, graphs and environment variables.
- `-d, --docker-compose FILE` — Path to docker-compose.yml with additional services to launch.
- `-p, --port INTEGER` — Default 8123. Port to expose. Example: langgraph up --port 8000.
- `--pull / --no-pull` — Default pull: pull latest images. --no-pull for locally-built images, e.g. langgraph up --no-pull (JS: --no-pull defaults to false).
- `--recreate / --no-recreate` — Default no-recreate. Recreate containers even if configuration and image haven’t changed (JS: --recreate). --help for docs.

> Start the API server in Docker. Local testing requires a LangSmith API key with access to LangSmith; production requires a license key. JS: npx @langchain/langgraph-cli up [OPTIONS].

## langgraph dockerfile

- `langgraph dockerfile [OPTIONS] SAVE_PATH` — Generate a Dockerfile for building a LangSmith API server Docker image.
- `-c, --config FILE` — Default langgraph.json. Config declaring dependencies, graphs and environment variables.
- `langgraph dockerfile -c langgraph.json Dockerfile` — Python example. Generated file starts FROM langchain/langgraph-api:3.11.
- `npx @langchain/langgraph-cli dockerfile [OPTIONS] SAVE_PATH` — JS usage.
- `npx @langchain/langgraph-cli dockerfile -c langgraph.json Dockerfile` — JS example. Generated file starts FROM langchain/langgraphjs-api:20.
- `--help` — Show this message and exit.

> Translates langgraph.json into Dockerfile commands — re-run it whenever you update langgraph.json, otherwise your changes will not be reflected when you build or run the dockerfile.

_Coverage: Trimmed to fit one page: Python/JS duplicate tables merged (JS differences noted inline); long generated Dockerfile examples, full CORS/auth/webhook JSON, and the deploy registry/listener walkthroughs shortened; http sub-fields and embedding dimensions compressed into descriptions/callouts; some repeated JS config examples left off._

---

**Damara Carlentine, Founder of Boots On The Ground AI, LLC** · [bootsagentai.com](https://bootsagentai.com)

Keep this open while you wire langgraph.json, run it locally, and ship it — copy one command or key at a time, check the default, move on.

v1.0 · Dec 17, 2026

<!-- {% endraw %} -->
