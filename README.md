# Claude Code in Action



## Prerequisites

- Node.js 18+
- npm
- Docker
- vs code
- Github

## Setup

1. **Optional** Edit `.env` and replace `your-api-key-here` with your Anthropic API key from [console.anthropic.com](https://console.anthropic.com/settings/keys):

```
ANTHROPIC_API_KEY=sk-ant-...
```

The project runs without an API key — it falls back to a mock provider that returns canned components instead of calling Claude. If you leave the placeholder unchanged, you'll get the mock.

2. Install dependencies and initialize the database:

 Docker has specific installation instructions for each operating system.
# Please refer to the official documentation at https://docker.com/get-started/
# Pull the Node.js Docker image:
docker pull node:24-slim
# Create a Node.js container and start a Shell session:
docker run -it --rm --entrypoint sh node:24-slim
# Verify the Node.js version:
node -v # Should print "v24.16.0".
# Verify npm version:
npm -v # Should print "11.13.0".

This command will:

- Install all dependencies


## Running the Application

### Development


## Usage

1. Sign up 
2. docker run -it --rm -v replace_path\uigen:/app -w /app node:24-slim sh    
3.npm run dev


## Features

- AI-powered component generation using Claude


## Tech Stack

- node Js

