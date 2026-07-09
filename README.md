# Agentic LangGraph Chatbot

A simple notebook-powered chatbot built with `langgraph`, `langchain-groq`, and `langsmith`. This project demonstrates how to compose a state graph around an LLM chat model and invoke it from a Jupyter notebook.

## Features

- Graph-based chatbot flow using `langgraph`
- `ChatGroq` LLM integration with `langchain-groq`
- Notebook-friendly development in `BasicChatBot/Basicchatbot.ipynb`
- Supports both `messages` and legacy `message` payload shapes in the node function

## Requirements

- Python 3.12+
- `pip` or `uv` package manager
- A valid Groq API key in `.env` or environment variables

## Installation

From the project root:

```bash
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

If you use `uv`:

```bash
uv install
uv add -r requirements.txt
```

## Environment

Create a `.env` file at the repository root with your Groq credentials, for example:

```env
GROQ_API_KEY=your_api_key_here
GROQ_API_URL=https://api.groq.example.com
```

> Adjust the variable names to match your actual Groq environment setup.

## Usage

Open the notebook:

```bash
code BasicChatBot/Basicchatbot.ipynb
```

Then run the cells in order:

1. Import libraries and define the state schema
2. Load environment variables with `dotenv`
3. Initialize `ChatGroq`
4. Define the `chatbot()` callback node
5. Build and compile the `StateGraph`
6. Invoke the graph with sample input

Example invocation:

```python
graph.invoke({"messages": ["Hi"]})
```

## Notebook flow

The notebook builds a graph with:

- `START` → `llmchatbot` → `END`
- `chatbot()` node returning a response from `llm.invoke(...)`

The state schema is declared as:

```python
class State(TypedDict):
    messages: Annotated[list, add_messages]
```

## Notes

- The project is centered around `BasicChatBot/Basicchatbot.ipynb`.
- If the notebook kernel is restarted, rerun the notebook cells from the top.
- The current notebook uses a minimal graph architecture suitable for experimentation.

## License

This repository does not include a license file. Add one if you want to open-source the chatbot.
