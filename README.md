# 1. My First AI Assistant

This is my first step into AI Agent Development. I started by connecting Python to a Large Language Model (LLM) using Ollama and the OpenAI Python SDK.

During this project, I developed a basic AI program and upgraded it into an interactive command-line AI assistant.

## What I Built

### 1. First Program – `hello_ai.py`

I created a simple Python program that sends a predefined question to an AI model and displays its response.

**What I learned**

- Connecting Python to a local LLM using Ollama.
- Sending prompts and receiving AI-generated responses through the OpenAI Python SDK.
- Loading model configuration using environment variables.

**Limitations**

- The program accepts only a predefined question.
- Asking a different question requires modifying the code.
- It processes one request per execution.

### 2. Upgraded Version – `assistant.py`

To overcome these limitations, I upgraded my first program into an interactive AI assistant that allows users to ask questions directly through the terminal.

**What I improved**

- Added dynamic user input using `input()`.
- Enabled multiple questions in a single execution.
- Used a `while` loop for continuous interaction.
- Added an exit condition using `quit`.

**Current limitation**

The assistant sends each question independently without including previous messages. As a result, it cannot remember earlier interactions or maintain conversation context.

## Technologies Used

- Python
- Ollama
- Qwen 3.5 4B
- OpenAI Python SDK
- python-dotenv

## Project Setup

Install [Python](https://www.python.org/downloads/), [Git](https://git-scm.com/downloads), and [Ollama](https://ollama.com/download) before proceeding.

### 1. Clone the Repository

Replace `YOUR_REPOSITORY_URL` with the GitHub repository's HTTPS URL.

```powershell
git clone https://github.com/Prathamesh-777/AI-Agent-Development.git
```

```powershell
cd AI-Agent-Development
```

### 2. Create a Virtual Environment

```powershell
python -m venv .venv
```

### 3. Activate the Virtual Environment (Windows PowerShell)

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install Required Packages

```powershell
python -m pip install openai python-dotenv
```

### 5. Download the Ollama Model

```powershell
ollama pull qwen3.5:4b
```

Make sure Ollama is running before executing the programs.

### 6. Configure the Environment

Create a `.env` file in the project folder with the following local configuration.

```dotenv
BASE_URL=http://localhost:11434/v1
API_KEY=ollama
MODEL=qwen3.5:4b
```

Keep the actual `.env` file and virtual environment out of version control.

### 7. Run the Programs

**First Program**

```powershell
python hello_ai.py
```

**Upgraded AI Assistant**

```powershell
python assistant.py
```

Type `quit` to exit the interactive assistant.

## What's Next?

My next goal is to implement conversation history so the assistant can understand follow-up questions and maintain context within a session.

I also plan to explore memory, tool integration, and more advanced AI agent concepts.

---

**Prathamesh Thakare**

Computer Engineering Student

*Day 1 – Learning by building.*
