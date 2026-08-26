# AI Research Agent

An interactive research assistant built with LangChain and Ollama. It accepts a research question, searches the web for relevant information, and returns a structured response with a summary, sources, and tools used.

## Requirements

- Python 3.10+
- Ollama with the `llama3.1` model installed
- Internet access for web search

## Setup

1. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Make sure Ollama is running and install the model:

   ```bash
   ollama pull llama3.1
   ```

## Run

```bash
python agent.py
```

Enter a research question when prompted. The agent uses a web-search tool and formats its response as a structured research result.
