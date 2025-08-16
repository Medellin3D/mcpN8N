# n8n-mcp with Docker Compose

This repository provides a `docker-compose.yml` configuration to easily deploy an instance of `n8n-mcp` (Multi-Credential Proxy).

`n8n-mcp` acts as a proxy to an n8n instance, allowing for dynamic credential handling.

## Prerequisites

*   [Docker](https://docs.docker.com/get-docker/)
*   [Docker Compose](https://docs.docker.com/compose/install/)

## Setup

1.  **Clone the repository:**
    ```sh
    git clone <URL_DEL_REPOSITORIO_DE_GITHUB>
    cd mcpN8N
    ```

2.  **Create an environment file:**
    Copy the example file `.env.example` to a new file named `.env`.
    ```sh
    cp .env.example .env
    ```

3.  **Edit the `.env` file:**
    Open the `.env` file and fill in the required values:
    *   `N8N_API_URL`: The URL to your n8n instance's API (e.g., `http://localhost:5678/api/v1`).
    *   `N8N_API_KEY`: An API key from your n8n instance.
    *   `AUTH_TOKEN`: A secret token of your choice to protect access to the MCP.

## Usage

1.  **Start the service:**
    ```sh
    docker-compose up -d
    ```

2.  The `n8n-mcp` service will be available at `http://localhost:3001`.

## Configuration

The following environment variables can be configured in the `.env` file:

| Variable        | Description                                  |
| --------------- | -------------------------------------------- |
| `N8N_API_URL`   | The URL of your n8n instance API.            |
| `N8N_API_KEY`   | Your n8n API key.                            |
| `AUTH_TOKEN`    | A secret token for securing the MCP endpoint.|
