# AI Agent using LangChain, LangGraph & Ollama

## Project Overview

This project demonstrates an AI Agent built using **LangChain, LangGraph, and Ollama**. The agent can understand user questions, select appropriate tools, execute operations, and return responses.

Instead of simply generating answers, the AI Agent uses tools to perform specific tasks such as mathematical calculations and retrieving student marks.

## Technologies Used

- Python
- LangChain
- LangGraph
- Ollama
- Llama 3.2 (3B)
- Tool Calling

## Features

- AI Agent creation using `create_agent()`
- Local LLM integration using Ollama
- Custom tool development using the `@tool` decorator
- Automatic tool selection based on user queries
- Mathematical operations using addition and multiplication
- Student marks retrieval using a custom tool
- Local LLM execution without relying on paid API services

## Available Tools

| Tool | Description |
|---|---|
| `add` | Adds two numbers |
| `multiply` | Multiplies two numbers |
| `get_student_marks` | Retrieves student marks by name |

## Project Workflow

1. Initialize the Ollama LLM using ChatOllama.
2. Define custom tools using the `@tool` decorator.
3. Register all tools with the AI Agent.
4. Create the agent using LangChain's `create_agent()`.
5. Pass user questions to the agent.
6. The agent selects and executes the appropriate tool.
7. Return the final response.

## Installation

Install the required packages:

```bash
pip install langchain langchain-ollama
```

Install Ollama and download the model:

```bash
ollama pull llama3.2:3b
```

## Run the Project

```bash
python Ai_Agent.py
```

## Sample Questions

**Addition**
```text
What is 25 plus 15?
```

Expected result: `40`

**Multiplication**
```text
What is 25 multiplied by 4?
```

Expected result: `100`

**Student Marks**
```text
What are Ram's marks?
```

Expected result: `Ram scored 85 marks`

## Learning Outcomes

- Understanding AI Agent architecture
- Building custom tools with LangChain
- Understanding tool calling and execution
- Integrating local LLMs with Ollama
- Exploring agent workflows powered by LangGraph

## GitHub Repository

[AI Agent using LangChain, LangGraph & Ollama](https://github.com/kamali171/AI_Agent.git)

---

**Developed as a hands-on project to explore AI Agents, tool calling, and local LLM integration.**
