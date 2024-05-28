## Stack description and technologies/libraries used
The stack of MirAI is built on top of [Danswer](https://docs.danswer.dev). The system consists of [Vespa AI](https://docs.vespa.ai/) vector database, [PostgreSQL](https://www.postgresql.org/docs/) for various service functions such as storing the settings, keeping track of indexing jobs, and session management. The system is also running two embedding model server instances - currently set to use [intfloat/multilingual-e5-base](https://huggingface.co/intfloat/multilingual-e5-base). The LLM functions are provided by [Mistral API](https://docs.mistral.ai/) hooked up using [LiteLLM](https://litellm.vercel.app/docs/providers/mistral). The admin back-end is running on [Next](https://nextjs.org/)/[Tailwind](https://tailwindcss.com/), hosted using [nginx](https://nginx.org/en/docs/). The system overview is posted on [danswer docs](https://docs.danswer.dev/system_overview).

## Deployment
In order to deploy the system, you can follow the danswer [quickstart guide](https://docs.danswer.dev/quickstart). Locally, you can just git clone the repository `git clone https://github.com/svoi-fr/mirai`

Specific settings are stored in .env file in [mirai/deployment/docker_compose](https://github.com/svoi-fr/mirai/tree/main/deployment/docker_compose) directory. It's mostly based on [env.multilingual.template](https://github.com/svoi-fr/mirai/blob/main/deployment/docker_compose/env.multilingual.template) to enable multilingual support. Other settings include selecting Mistral API as default LLM provider, and adding necessary authentication details for the Telegram bot. Authentication is switched to basic - to allow running the web admin panel locally.

```
# Embedder settings
DOCUMENT_ENCODER_MODEL="intfloat/multilingual-e5-base"
DOC_EMBEDDING_DIM=768

# e5 model is trained with these prefixes - check the docs on huggingface
ASYM_QUERY_PREFIX="query: "
ASYM_PASSAGE_PREFIX="passage: "

NORMALIZE_EMBEDDINGS="True"
DISABLE_LLM_CHUNK_FILTER="False"

# Reranking currently disabled since not great for multilingual docs
ENABLE_RERANKING_ASYNC_FLOW="False"
ENABLE_RERANKING_REAL_TIME_FLOW="False"

# Mini-chunking 
ENABLE_MINI_CHUNK="True"

# LLM settings
GEN_AI_MODEL_PROVIDER=mistral
GEN_AI_MODEL_VERSION=open-mixtral-8x22b
GEN_AI_API_KEY=<Mistral API Key>

# Telegram bot settings
TELEGRAM_BOT_NAME=<bot name>
TELEGRAM_BOT_TOKEN=<bot token>
TELEGRAM_API_ID=<MTProto api id>
TELEGRAM_API_HASH=<MTProto api hash>

# Basic authentication is used to allow launching the front-end locally
AUTH_TYPE=basic
```

## Docker compositor set-up
The stack can be brought up running the following command from mirai/deployment/docker_compose.
```
docker compositor -f docker-compose.dev.yml -p mirai up --build --force-recrate
```
This launches the following containers
```
CONTAINER ID   IMAGE                                 COMMAND                   CREATED        STATUS        PORTS                                                                                      NAMES
edca5487582a   nginx:1.23.4-alpine                   "/docker-entrypoint.…"    25 hours ago   Up 25 hours   0.0.0.0:80->80/tcp, :::80->80/tcp, 0.0.0.0:3000->80/tcp, :::3000->80/tcp                   mirai-nginx-1
fd8a5ec4e2ec   danswer/danswer-web-server:latest     "docker-entrypoint.s…"    25 hours ago   Up 25 hours                                                                                              mirai-web_server-1
8ea9fdbbd5ba   mirai-backend:latest                  "/bin/sh -c 'alembic…"    25 hours ago   Up 25 hours   0.0.0.0:8080->8080/tcp, :::8080->8080/tcp                                                  mirai-api_server-1
1377acd94750   mirai-backend:latest                  "/usr/bin/supervisord"    25 hours ago   Up 25 hours                                                                                              mirai-background-1
6adbc0d318f5   dpage/pgadmin4                        "/entrypoint.sh"          25 hours ago   Up 25 hours   443/tcp, 0.0.0.0:5050->80/tcp, :::5050->80/tcp                                             mirai-pgadmin-1
1b0b2b6cbd13   danswer/danswer-model-server:latest   "/bin/sh -c 'if [ \"f…"   25 hours ago   Up 25 hours                                                                                              mirai-indexing_model_server-1
6601ba5860ba   postgres:15.2-alpine                  "docker-entrypoint.s…"    25 hours ago   Up 25 hours   0.0.0.0:5432->5432/tcp, :::5432->5432/tcp                                                  mirai-relational_db-1
83f81e0fcf7b   danswer/danswer-model-server:latest   "/bin/sh -c 'if [ \"f…"   25 hours ago   Up 25 hours   0.0.0.0:9000->9000/tcp, :::9000->9000/tcp                                                  mirai-inference_model_server-1
cff82e4154b2   vespaengine/vespa:8.277.17            "/usr/local/bin/star…"    25 hours ago   Up 25 hours   0.0.0.0:8081->8081/tcp, :::8081->8081/tcp, 0.0.0.0:19071->19071/tcp, :::19071->19071/tcp   mirai-index-1
```
### Back-end
[backend/Dockerfile](https://github.com/svoi-fr/mirai/blob/main/backend/Dockerfile)
These run the backend functions, including any background applications such as - including any background modules such as the [Telegram bot application]()
#### **API Server**

- **Image:** `mirai-backend:latest`
- **Role:** Runs database migrations with Alembic and starts the Uvicorn server hosting the main API.

#### **Background Service**
- **Image:** `mirai-backend:latest`
- **Role:** Manages background tasks under supervision, using settings similar to the API server for generative AI features.

#### **Relational Database (PostgreSQL)**
- **Image:** `postgres:15.2-alpine`
- **Role:** Hosts the PostgreSQL database.

#### **PGAdmin**
- **Image:** `dpage/pgadmin4`
- **Role:** Provides a web-based administration interface for PostgreSQL.

### Web front-end
[web/Dockerfile](https://github.com/svoi-fr/mirai/blob/main/web/Dockerfile)
These are responsible for serving the [front-end]().
#### **Web Server**
- **Image:** `danswer/danswer-web-server:latest`
- **Role:** Hosts the web server front end.

#### **Nginx**
- **Image:** `nginx:1.23.4-alpine`
- **Role:** Serves as a reverse proxy and handles static content delivery.

### Embeddings generation
[backend/Dockerfile.model_server](https://github.com/svoi-fr/mirai/blob/main/backend/Dockerfile.model_server)
These run the embedder models.
#### **Inference Model Server**
- **Image:** `danswer/danswer-model-server:latest`
- **Role:** Provides AI model inference capabilities.

#### **Indexing Model Server**
[backend/Dockerfile.model_server](https://github.com/svoi-fr/mirai/blob/main/backend/Dockerfile.model_server)
- **Image:** `danswer/danswer-model-server:latest`
- **Role:** Dedicated to indexing operations with AI models.

### Vespa AI indexer

#### **Index Service (Vespa)**
- **Image:** `vespaengine/vespa:8.277.17`
- **Role:** Handles indexing and search operations.

## Local development tools
The full stack is very resource-hungry, requiring minimum 16 gig of RAM - and hanging the CPU if any indexing jobs are run. So it is not advised to attempt to launch the entire thing locally. Instead, you can set up an SSH tunnel to the server that the stack is running on, and launch most components locally.

### Installing the requirements
Setting up the environment for local development is described in file [CONTRIBUTING.md](https://github.com/svoi-fr/mirai/blob/main/CONTRIBUTING.md).

### Plugging into running MirAI instance using SSH tunnel
A convenience script is set-up for launching the web front-end locally in [web/local_launch.sh](https://github.com/svoi-fr/mirai/blob/main/web/local_launch.sh) - you can launch it, and if you have SSH access it should tunnel the 8080 backend port to your localhost. Then you can access the web front-end from your browser on http://localhost:3000.

### Developing LLM/RAG modules
A CLI client with access to MirAI chat system is in [backend/chattest.py](https://github.com/svoi-fr/mirai/blob/main/backend/chattest.py). Currently it can be executed on the same machine as the stack is running on - but could probably be launched through an SSH tunnel, similarly to the web front-end. It needs to access the 8080 port of a running backend instance - and model server on port 9000. It's function is to launch a chat session in the terminal - and it could be used to to query various LLM and RAG functions.

#### LLM flow
Chat session is initiated by calling [backend/danswer/db/chat.py:create_chat_session](https://github.com/svoi-fr/mirai/blob/main/backend/danswer/db/chat.py). 

#### Vespa AI flow

