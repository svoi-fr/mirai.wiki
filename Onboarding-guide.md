# Stack description and technologies/libraries used
The stack of MirAI is built on top of [Danswer](https://docs.danswer.dev). The system consists of [Vespa AI](https://docs.vespa.ai/) vector database, [PostgreSQL](https://www.postgresql.org/docs/) for various service functions such as storing the settings, keeping track of indexing jobs, and session management. The system is also running two embedding model server instances - currently set to use [intfloat/multilingual-e5-base](https://huggingface.co/intfloat/multilingual-e5-base). The LLM functions are provided by [Mistral API](https://docs.mistral.ai/) hooked up using [LiteLLM](https://litellm.vercel.app/docs/providers/mistral). The admin back-end is running on [Next](https://nextjs.org/)/[Tailwind](https://tailwindcss.com/), hosted using [nginx](https://nginx.org/en/docs/). The system overview is posted on [danswer docs](https://docs.danswer.dev/system_overview).

# Deployment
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

Note that the stack is very resource-hungry, requiring minimum 16 gig of RAM - and hanging the CPU if any indexing jobs are run. So it is not advised to attempt to launch the entire thing locally. Instead, you can set up an SSH tunnel to the server that the stack is running on, and launch most components locally.

# Docker compositor set-up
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
## Back-end
[Docker file](https://github.com/svoi-fr/mirai/blob/main/backend/Dockerfile)
These run the backend functions, including any background applications such as - including any background modules such as the [Telegram bot application]()
### **API Server**

- **Image:** `mirai-backend:latest`
- **Role:** Runs database migrations with Alembic and starts the Uvicorn server hosting the main API.
- **Dependencies:** Relational database, indexing service, and inference model server.
- **Key Features:** Configurable authentication, session management, generative AI features, and logging.
- **Ports:** Exposes port 8080 for API access.

### **Background Service**
- **Image:** `mirai-backend:latest`
- **Role:** Manages background tasks under supervision, using settings similar to the API server for generative AI features.
- **Dependencies:** Relational database, indexing service, inference model server, and indexing model server.

### **Relational Database (PostgreSQL)**
- **Image:** `postgres:15.2-alpine`
- **Role:** Hosts the PostgreSQL database.
- **Ports:** Exposes port 5432.
- **Storage:** Uses a named volume for persistent data storage.

### **PGAdmin**
- **Image:** `dpage/pgadmin4`
- **Role:** Provides a web-based administration interface for PostgreSQL.
- **Dependencies:** Relational database.
- **Storage:** Uses its own named volume for user settings and data.


## Web front-end
[Docker file](https://github.com/svoi-fr/mirai/blob/main/web/Dockerfile)
These are responsible for serving the [front-end]().
### **Web Server**
- **Image:** `danswer/danswer-web-server:latest`
- **Role:** Hosts the web server front end.
- **Dependencies:** API server.
- **Environment Variables:** Manages internal URL and domain configurations for web interactions.

### **Nginx**
- **Image:** `nginx:1.23.4-alpine`
- **Role:** Serves as a reverse proxy and handles static content delivery.
- **Dependencies:** API server, web server.
- **Ports:** Exposes ports 80 and 3000.
- **Configuration:** Uses a custom startup script to ensure operational compatibility across platforms.

## Embeddings generation
[Docker file](https://github.com/svoi-fr/mirai/blob/main/backend/Dockerfile.model_server)
These run the embedder models.
### **Inference Model Server**
- **Image:** `danswer/danswer-model-server:latest`
- **Role:** Provides AI model inference capabilities.
- **Ports:** Exposes port 9000 for model server access.
- **Configuration:** Includes settings for log levels and operational parameters for machine learning models.

### **Indexing Model Server**
[Docker file](https://github.com/svoi-fr/mirai/blob/main/backend/Dockerfile.model_server)
- **Image:** `danswer/danswer-model-server:latest`
- **Role:** Dedicated to indexing operations with AI models.
- **Ports:** Also exposes port 9000 and is specifically configured for indexing tasks.

## Vespa AI indexer

### **Index Service (Vespa)**
- **Image:** `vespaengine/vespa:8.277.17`
- **Role:** Handles indexing and search operations.
- **Ports:** Exposes ports 19071 and 8081.
- **Storage:** Utilizes a named volume for persistent storage of index data.
