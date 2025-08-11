# Flexible AI Image Authenticity Tool

This repository contains the source code for an MCP server designed for the Puch AI hackathon. The server exposes a single tool that analyzes an image from a URL or a direct upload to determine if it is real or AI-generated.

## Quick Start

1.  **Create and activate a virtual environment:**
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Configure the server:**
    Open `app.py` and set your unique `VALID_BEARER_TOKEN` and `OWNER_PHONE_NUMBER`.

4.  **Run the server:**
    ```bash
    python app.py
    ```

5.  **Expose the server (in a new terminal):**
    ```bash
    ngrok http 5000
    ```

