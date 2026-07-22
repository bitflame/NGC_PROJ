# How to Use NVIDIA NIM to Test Pretrained LLMs

Demo project showing how to deploy and query an NVIDIA NIM microservice locally using Docker, running the Llama 3.1 8B model and getting an inference response.

📺 **Watch the demo:** https://www.youtube.com/watch?v=mLgp-y1rf8U

## What this demonstrates

- Pulling and running an NVIDIA NIM Docker container for Llama 3.1 8B
- Standing up a local inference endpoint
- Sending a request to the model and receiving a generated response

## Prerequisites

- A [Brev](https://brev.dev) account and CLI installed (used here to provision a cloud GPU instance)
- An NGC (NVIDIA GPU Cloud) account and API key for pulling the NIM container
- Docker (pre-installed on the Brev instance image)

## Steps

### 1. Find a suitable GPU instance

```bash
brev search --min-vram 24 --sort price
# same, but only fast-booting ones (skip long provisioning waits)
brev search --min-vram 24 --sort price --max-boot-time 5
# see extra columns (RAM, architecture) to sanity-check the match
brev search --min-vram 24 --sort price --wide
```

### 2. Create and connect to the instance

```bash
# Create the GPU instance
brev create my-nim-instance --type "g2-standard-4:nvidia-l4:1"

# Wait for it to provision, then open a shell on it
brev shell my-nim-instance
```

### 3. Inside the instance: set up NGC and pull the NIM container

```bash
# --- everything below runs INSIDE that instance shell ---

# Set your NGC API key (paste your actual key)
export NGC_API_KEY="You_API_Key"

# Log Docker into NVIDIA's registry
echo "$NGC_API_KEY" | docker login nvcr.io --username '$oauthtoken' --password-stdin

# Create a cache directory and give it the necessary permissions
mkdir -p ~/.cache/nim
sudo chmod 777 ~/.cache/nim

# Retrieve and run the container image from NVIDIA Container Registry
docker run -it --rm --name nim-llama \
  --gpus all \
  -e NGC_API_KEY=$NGC_API_KEY \
  -e NIM_MAX_MODEL_LEN=8192 \
  -v ~/.cache/nim:/opt/nim/.cache \
  -p 8000:8000 \
  nvcr.io/nim/meta/llama-3.1-8b-instruct:latest

# (leave this running in this terminal — open a NEW terminal/tab for the next step)
```

### 4. Test that it responds

From a second shell/tab on the same instance:

```bash
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "meta/llama-3.1-8b-instruct",
    "messages": [{"role": "user", "content": "Say hello in one sentence."}],
    "max_tokens": 50
  }'
```

### 5. Shut everything down

```bash
# In the terminal running the container, stop it:
# Ctrl+C, or from another shell:
docker stop nim-llama

# Exit the instance shell
exit

# Back on your local machine — stop or delete the Brev instance
brev stop my-nim-instance
# or, to fully delete it and free up any attached storage:
brev delete my-nim-instance
```

## Notes

- This is a minimal demo — no fine-tuning or custom deployment infra involved, just provisioning a GPU instance on Brev, standing up NIM, and validating it responds correctly.
- Adjust the container tag / model name to match the exact NIM image used at the time you run this.
- **Never commit your real `NGC_API_KEY`** — the command above is illustrative; set it as an environment variable or use a secrets manager, not a hardcoded value in any script you check in.

## About

Built as part of exploring NVIDIA's inference microservices (NIM) stack.