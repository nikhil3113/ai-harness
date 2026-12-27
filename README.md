# AI Coding Harness

**A minimal AI coding-agent CLI in Go — bring your own key, any OpenAI-compatible provider, three file tools, no black box.**

[![Go](https://img.shields.io/badge/Go-1.24+-00ADD8?logo=go&logoColor=white)](#)
[![license](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![BYOK](https://img.shields.io/badge/LLM-any%20OpenAI--compatible%20provider-blueviolet)](#)

> **Quick start**
> ```bash
> go build -o aiharness . && ./aiharness run --api-key $OPENROUTER_KEY
> ```
> Works with OpenRouter, OpenAI, Gemini, Groq, Mistral, Together AI, and local Ollama.

Minimal AI coding agent CLI built with Go and Cobra.

Implements the agentic loop described in [The Emperor Has No Clothes](https://www.mihaileric.com/The-Emperor-Has-No-Clothes/) by Mihail Eric.

## Features

- Interactive REPL for natural-language coding tasks
- Reads, lists, and edits files via LLM tool calls
- Works with any OpenAI-compatible provider
- Built-in tool support: `read_file`, `list_files`, `edit_file`

## Build

### Linux / macOS

```bash
go build -o aiharness .
./aiharness run --api-key $OPENROUTER_KEY
```

### Windows

Open a command prompt or PowerShell and run:

```powershell
go build -o aiharness.exe .
.\aiharness.exe --help
```

Or simply use `cmd`:

```
go build -o aiharness.exe .
aiharness.exe --help
```

The `.exe` extension is required on Windows.

## Install

```bash
go install github.com/nikhil3113/ai-harness@latest
```

Or clone and build:

```bash
git clone https://github.com/nikhil3113/ai-harness.git
cd ai-harness

# Linux/macOS
go build -o aiharness .

# Windows
go build -o aiharness.exe .
```

## Usage

> **Note for Windows:** If built on Windows, use `aiharness.exe` (with .exe extension).

```bash
# OpenRouter (default, free tier)
aiharness run --api-key $OPENROUTER_KEY

# OpenAI
aiharness run --base-url https://api.openai.com/v1 --model gpt-4o --api-key $OPENAI_KEY

# Google Gemini
aiharness run --base-url https://generativelanguage.googleapis.com/v1beta/openai --model gemini-2.0-flash --api-key $GEMINI_KEY

# Local Ollama (no key needed)
aiharness run --base-url http://localhost:11434/v1 --model llama3.2
```

### Available Commands

| Command      | Description                              |
|--------------|------------------------------------------|
| `run`        | Start the interactive coding agent       |
| `tools`      | List available tools and signatures      |
| `providers`  | Show example provider URLs and models    |
| `models`     | List example model IDs per provider      |
| `version`    | Show version info                        |

### Flags

| Flag            | Default                                         | Description                          |
|-----------------|-------------------------------------------------|--------------------------------------|
| `--api-key, -k` | `$API_KEY`                                      | API key for the provider             |
| `--base-url, -u`| `https://openrouter.ai/api/v1`                  | OpenAI-compatible base URL           |
| `--model, -m`   | `meta-llama/llama-3.3-8b-instruct:free`         | Model name                           |
| `--max-tokens, -t`| `2000`                                        | Max tokens per LLM response          |
| `--verbose, -v` | `false`                                         | Show raw tool results and HTTP details|

## Architecture

```
ai-harness/
├── main.go      // Entry point and CLI setup
├── types.go     // Shared structs (Message, ChatRequest, ToolCall, etc.)
├── llm.go       // LLM client and API calls
├── tools.go     // File system tools implementation
├── agent.go     // Agent loop and tool call parsing
└── system-prompt.go // System prompt for the agent
```

## Supported Providers

- [OpenAI](https://openai.com)
- [Anthropic](https://anthropic.com)
- [OpenRouter](https://openrouter.ai)
- [Google Gemini](https://ai.google.dev)
- [Groq](https://groq.com)
- [Mistral](https://mistral.ai)
- [Together AI](https://together.ai)
- [Ollama](https://ollama.com) (local)

## License

MIT
