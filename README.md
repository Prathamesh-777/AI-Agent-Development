# 2. Context-Aware AI Assistant

I upgraded my previous command-line AI assistant by implementing temporary conversation memory. This allows the assistant to use earlier messages and understand follow-up questions within the same session.

## Previous Project – Basic AI Assistant

My first assistant could generate responses to user prompts, but each request contained only the latest question. It could not remember earlier interactions or maintain conversation context.

## What I Improved

- Initialized a `messages` list before the interaction loop.
- Stored each user prompt and AI response with its respective role.
- Passed the complete message history to the model with every request.
- Enabled context-aware responses during continuous interaction.

## How Conversation Memory Works

The `messages` list stores each message as a dictionary containing its `role` and `content`.

```python
messages = [
    {"role": "user", "content": "My name is Prathamesh."},
    {"role": "assistant", "content": "Hello, Prathamesh!"}
]
```

When I ask another question, it is appended to the list. The complete list is sent to the model, and the generated response is added with the `assistant` role. This gives the model access to the earlier conversation.

**Temporary memory:** The list is stored in RAM while the program is running. When the program exits, the conversation history is lost.

### Example Interaction

```text
You: My name is Prathamesh.
AI: Hello, Prathamesh!

You: What is my name?
AI: Your name is Prathamesh.
```

*Illustrative output. Actual responses may vary.*

### Optional – Display Conversation History

Add the following code after the main `while` loop in `Context_aware_ai.py` to display the stored messages when the session ends.

```python
for message in messages:
    print(f"{message['role'].title()}: {message['content']}")
```

This is optional and does not affect conversation memory. The current code also stores `quit` before checking the exit condition, so it appears in the displayed history.

## What I Learned

- Managing conversation history using Python lists and dictionaries.
- Understanding message roles and multi-turn LLM requests.
- Maintaining context and understanding session-based memory.

## Current Limitations

- Conversation history is lost when the program exits.
- The growing message list increases token usage and may reach the model's context limit.
- Empty responses may occur. Automatic validation and retries are not implemented.
- No system prompt defines the assistant's role or behaviour.

## Technologies Used

Python, Ollama, Qwen 3.5 4B, OpenAI Python SDK and python-dotenv.

## Quick Start

Install [Python](https://www.python.org/downloads/) and [Ollama](https://ollama.com/download). Open PowerShell in the project folder.

**1. Create and activate a virtual environment**

```powershell
python -m venv .venv
```

```powershell
.\.venv\Scripts\Activate.ps1
```

**2. Install dependencies**

```powershell
python -m pip install openai python-dotenv
```

**3. Download the model**

```powershell
ollama pull qwen3.5:4b
```

**4. Create a local `.env` file**

```dotenv
BASE_URL=http://localhost:11434/v1
API_KEY=ollama
MODEL=qwen3.5:4b
```

Keep `.env`, `.venv/` and `__pycache__/` excluded from Git.

**5. Run the assistant**

Make sure Ollama is running.

```powershell
python Context_aware_ai.py
```

Type `quit` to exit.

## What's Next? – Prompt Engineering

Now that my assistant can maintain conversation context, my next goal is to guide how it responds. I will introduce system prompts through prompt engineering to define its role, tone and response format while preserving conversation memory.

---

**Prathamesh Thakare**

Computer Engineering Student
