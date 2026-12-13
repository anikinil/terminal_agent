# Terminal Agent

A lightweight Linux terminal agent powered by a local LLM through Ollama.
The user describes a task in natural language, reviews the proposed bash command, and approves its execution.

The agent uses command output as feedback to choose its next step and correct failed commands.

## Demo

Exploring a project:


![Project overview](screenshots/overview.png)

Finding unfinished work:

![Search for TODOs](screenshots/search.png)

## Setup

Requires Linux, Python 3.10+, and [Ollama](https://ollama.com/download) installed
and running.

```bash
git clone https://github.com/anikinil/terminal_agent.git
cd terminal_agent

python3 -m venv .venv
source .venv/bin/activate
python -m pip install ollama termcolor

ollama pull deepseek-r1:14b
python assist_full.py
```

To use another model, download it and update `model` in `assist_full.py`.

## Usage

1. Start the agent and describe your task.
2. Review the proposed command. Enter `y` to run it, or `n`/`Enter` to decline.
3. Enter `q` to quit.

## How it works

1. The model generates a Bash command inside `<command>` tags.
2. After your approval, Python runs the command.
3. The command output is sent back to the model.
4. The model reviews the output and can correct a failed command, propose the next step, or respond in natural language.
