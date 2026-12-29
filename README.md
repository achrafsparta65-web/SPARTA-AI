# SPARTA AI

A Moroccan Darija-first personal AI assistant designed to run with an n8n AI Agent and a voice-enabled interface.

## What's included

- `prompts/system-message.md` — the consolidated SPARTA AI system message. Paste it into the **Brain** node's **System Message** field in n8n.
- `n8n/README.md` — setup notes for connecting the Brain, chat model, memory, and tools.
- `docs/voice-assistant-guide.md` — project setup notes based on the supplied voice-assistant guide.
- `.env.example` — names of configuration values you may need. Never commit real secrets.

## Quick start

1. Open your n8n project and open the **Brain** node (or AI Agent node).
2. Copy the full contents of `prompts/system-message.md` into **System Message**.
3. Connect your chat model.
4. Connect a memory node if you want the assistant to remember context across messages.
5. Connect only the tools you actually want it to use (for example, calendar or email).
6. Test with Darija written in Latin characters, Arabic script, French, and English.
7. Publish/activate the workflow if your n8n environment requires it.

## Important

This repository contains the assistant's prompt and setup documentation. It does **not** contain your private n8n workflow export, API keys, credentials, or a configured voice service. Those must be connected in your own n8n account.

## Example test prompts

- `Salam SPARTA, chno t9der dir lia?`
- `Fesser lia had l'idée b darija w b step by step.`
- `Can you summarize what we decided earlier?`
- `Jawbni b français, 3afak.`

## Security

- Never commit API keys, passwords, tokens, webhook secrets, or private customer data.
- Keep `.env` files out of Git.
- Give tools only the permissions they need.
