# Build local AI apps with a few clicks

This Docker Compose setup runs the [Dashjoin platform](https://github.com/dashjoin/platform) together with an AI
backend, an MCP proxy and PostgreSQL on your own machine. Apps are built with verifiable agentic engineering: AI
writes only the essential logic (queries, rules and integrations), small enough for a person to review. The AI can
run on local models with ollama, so your data stays on your machine.

What you get:

* Local models with ollama, or an external AI service of your choice
* Multimodal chat
* Retrieval Augmented Generation, including automated document import
* MCP tools such as web search, file access and Microsoft 365
* Custom tools built on the Dashjoin platform with JSONata

Watch the tutorial:

<a href="https://www.youtube.com/watch?v=MvhzcPOY3HM"><img src="https://img.youtube.com/vi/MvhzcPOY3HM/mqdefault.jpg" alt="Video: build local AI apps with Dashjoin"></a>

## Containers

The setup runs these containers:

* [Platform](https://github.com/dashjoin/platform): the open-source Dashjoin platform
* AIA: the AI backend
* MCP proxy: installs MCP tools for AIA to use
* Postgres: the database for both the platform and AIA

## Getting Started

First, clone the GitHub repository to get access to the environment:

```
git clone https://github.com/dashjoin/docker-compose
cd docker-compose
```

## Configuring your Settings

If you are running ollama (http://host.docker.internal:11434) locally, you are good to go.
To use RAG, make sure the embedding model is available:

```
ollama pull nomic-embed-text
```

If you want to use an external AI service, please enter your API key in the .env file.

The files mcp-proxy-config.json and settings.yml contain the default setup for your AI models and MCP servers.
Usually, there is no need to make changes here. 
Please refer to the [documentation](https://dashjoin.github.io/platform/latest/ai-ml-integration) for instructions
regarding configuring custom models.

## Starting

To start, stop, and delete the setup, run these commands:

```
# start containers
docker compose up

# stop containers
docker compose stop

# delete containers
docker compose down
```

Point your browser to [http://localhost:8080/](http://localhost:8080/) and login with admin:djdjdj. Then navigate to
[http://localhost:8080/#/config/dj-function](http://localhost:8080/#/config/dj-function) to explore the functionalities.

## Volumes

In your working directory, you will find a folder called "volumes". It contains the persistent volumes for the dashjoin and aia containers. The named volume "postgres" is used for the postgres database container (docker volume ls).

Note that the data is retained even after "docker compose down" is run. 

## Running Your Own App

The setup can also be included from an app repository, e.g. as git submodule in `vendor/docker-compose`.
The app's `docker-compose.yml` includes this file and sets the parameters in a committed env file:

```yaml
name: my-app
include:
  - path: vendor/docker-compose/docker-compose.yml
    env_file: [vendor/docker-compose/.env, dashjoin.env]
```

```
# dashjoin.env
# mount the app folder (relative to vendor/docker-compose)
DJ_APP_DIR=../..
# empty: no git clone / pull on startup
DASHJOIN_APPURL=
DJ_PORT=8081
POSTGRES_PORT=5433
```

Put comments on their own line: Docker Compose takes a comment after an empty value as the value.

Secrets (`POSTGRES_PASSWORD`, `DJ_ADMIN_PASS`) go into the app's `.env`, which overrides both files.
The AI services aia and mcp-proxy only start with `docker compose --profile ai up`.

| Variable | Default | |
|----------|---------|-|
| `DJ_IMAGE`, `DJ_VERSION` | `dashjoin/platform`, `7.2.1` | platform image |
| `DJ_APP_DIR` | `./volumes/dashjoin/app` | app folder (`DASHJOIN_HOME`) |
| `DASHJOIN_APPURL` | from `.env` | git URL of the app, empty = use the folder as is |
| `DJ_PORT` | `8080` | platform port |
| `POSTGRES_IMAGE`, `POSTGRES_PORT` | `pgvector/pgvector:pg16`, `5432` | database |
| `AIA_PORT`, `AIA_JUPYTER_PORT`, `AIA_UI_PORT`, `MCP_PROXY_PORT` | `8001`, `8002`, `8501`, `9090` | AI services |

## Open Knowledge Format

AI Assistant supports the Open Knowledge Format (OKF). It is an open, vendor-neutral standard to formalize how metadata, context, 
and curated knowledge are structured for AI agents and humans. To run the OKF samples, clone this CRM knowledge base into
the platform's upload folder:

```
cd volumes/dashjoin/app/upload
git clone https://github.com/jacquescorbytuech/crm-open-knowledge-wiki
```

## Docker MCP

You can run MCP servers installed in the MCP toolkit in docker desktop. To expose them to clients, run this command:

```
source .env
export MCP_GATEWAY_AUTH_TOKEN=${MCP_GATEWAY_AUTH_TOKEN}
docker mcp gateway run --transport=http
```

## License

This software is licensed under the [PolyForm Free Trial License 1.0.0](https://polyformproject.org/licenses/free-trial/1.0.0).
Please [contact us](https://dashjoin.com/#contact) to obtain an enterprise license.
