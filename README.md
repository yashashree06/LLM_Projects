# Day 1 — Getting Started with LLM APIs

First notebook in my LLM engineering learning journey. Covers the basics of talking to language models programmatically — both hosted (OpenAI) and local (Ollama) — and getting hands-on with prompt engineering.

## What's inside

- **Environment setup** — loading API keys with `dotenv` and validating them before use
- **OpenAI API basics** — constructing a `messages` list with roles (`system` / `user`) in the format the Chat Completions API expects
- **Running a local LLM with Ollama** — connecting to a locally-served `llama3.2` model through the OpenAI-compatible endpoint (`http://localhost:11434/v1`), so the same openai Python client works for both cloud and local models
- **System vs. user prompts** — experimenting with how the system prompt shapes tone and behavior (e.g. a "snarky assistant" persona) independent of what's asked in the user prompt
- **Prompt engineering practice** — several small exercises summarizing emails, articles, and passages in different tones (snarky vs. neutral) to see how prompt wording changes the output
- **Reusable prompt function** — a `messages_for(website)` helper that assembles the system + user prompt pair for summarizing website content

## Requirements

- Python 3.x
- openAI Python SDK
- python-dotenv
- Ollama installed locally, with the `llama3.2` model pulled (ollama pull llama3.2`)

## Notes

- The Ollama server must be running locally (ollama serve) before executing the local-inference cells.
- This notebook is exploratory / learning-focused — prompts and outputs are experimental rather than production code.
