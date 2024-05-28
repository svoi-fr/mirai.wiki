# Stack description and technologies/libraries used
The stack of MirAI is built on top of [Danswer](https://docs.danswer.dev). The system consists of [Vespa AI](https://docs.vespa.ai/) vector database, [PostgreSQL](https://www.postgresql.org/docs/) for various service functions such as storing the settings, keeping track of indexing jobs, and session management. The system is also running two embedding model server instances - currently set to use [intfloat/multilingual-e5-base](https://huggingface.co/intfloat/multilingual-e5-base). The LLM functions are provided by [Mistral API](https://docs.mistral.ai/) hooked up using [LiteLLM](https://litellm.vercel.app/docs/providers/mistral). The admin back-end is running on [Next](https://nextjs.org/)/[Tailwind](https://tailwindcss.com/), hosted using [nginx](https://nginx.org/en/docs/). The system overview is posted on [danswer docs](https://docs.danswer.dev/system_overview).

# Deployment
In order to deploy the system, you can follow the danswer [quickstart guide](https://docs.danswer.dev/quickstart). Specific settings are stored in .env file. It's mostly based on [env.multilingual.template](https://github.com/svoi-fr/mirai/blob/main/deployment/docker_compose/env.multilingual.template) to enable multilingual support. Other settings include selecting Mistral API as default LLM provider, and adding necessary authentication details for the Telegram bot. Authentication is switched to basic - to allow running the web admin panel locally.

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

# Setting up an SSH tunnel

