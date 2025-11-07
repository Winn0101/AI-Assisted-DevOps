# 🤖 Local & Host LLM-Powered Dockerfile Generator

This project demonstrates how to leverage both **local** and **cloud-hosted** Large Language Models (LLMs) to automatically generate optimal `Dockerfile` templates for any specified programming language. It serves as a practical demonstation of the different ways AI can assist DevOps tasks.

---

## ✨ Project Overview

The project is divided into two distinct parts, each using a different LLM strategy to achieve the same goal: generating a functional `Dockerfile`.

| Feature | Part 1: Local LLM (Ollama) | Part 2: Host LLM (Gemini API) |
| :--- | :--- | :--- |
| **LLM Platform** | **Ollama** (Running locally on the machine) | **Google AI Gemini API** (Cloud-hosted) |
| **Model Used** | `tinyllama:latest` | `gemini-2.5-flash` |
| **Connection** | HTTP request to local Ollama service. | API key authentication. |

---

## 🚀 Setup and Installation

### Prerequisites

Before running either part of the project, ensure you have the following installed:

* **Python 3.9+**
* **pip** (Python package installer)

### Part 1: Local LLM (Ollama & TinyLlama) Setup

1.  **Install Ollama:**
    Follow the official documentation to install the Ollama runtime on your machine (e.g., Linux/macOS).
    ```bash
    # Example installation command (may vary based on OS)
    #linux
    curl -fsSL [https://ollama.com/install.sh](https://ollama.com/install.sh) | sh
    #mac
    brew install ollama
    ```
2.  **Start Ollama Service:**
    olllama serve


3.  **Pull the Model:**
    Once Ollama is running, pull your model of choice from https://ollama.com/library/ 
    I used tinlyllama because I ran did the whole project in an AWS EC2 Instance:
    ```bash
    ollama pull tinyllama:latest
    ```

4.   **Install Dependencies:**    
    pip3 install -r requirements.txt


4.  **Create Script:**
    Place the generation logic into a file named `anynameyouchoose.py`.

### Part 2: Host LLM (Gemini API) Setup

1.  **Get an API Key:**
    Obtain a **Gemini API Key** from Google AI Studio.

2.  **Set Environment Variable:**
    For security, it is highly recommended to set your API key as an environment variable.
    ```bash
    export GEMINI_API_KEY="YOUR_API_KEY_HERE"
    ```

3.  **Install Python Dependencies:**
    Install the Google GenAI SDK:
    ```bash
    pip install google-genai
    ```

4.  **Create Script:**
    Place the generation logic into a file (e.g., `anynameyouchoose.py`).

---

## 🛠️ Usage

Both scripts operate identically, prompting the user for the target programming language.

### Running the Script

Execute your Python file using the interpreter:

```bash
python3 anynameyouchoose.py