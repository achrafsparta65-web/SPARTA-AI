# n8n configuration

This folder documents how to connect SPARTA AI inside an existing n8n workflow.

## Brain / AI Agent

1. Open the workflow in n8n.
2. Open the node named **Brain** (or the AI Agent node used by your workflow).
3. Paste `../prompts/system-message.md` into its **System Message** field (paste the text, without the Markdown filename or outer code fences).
4. Save the node.

## Chat model

Connect the chat-model node supported by your n8n setup. Select a model available to your account and configure its credentials securely in n8n's credential manager.

## Memory

For conversation continuity, connect a memory node to the AI Agent's memory input. Choose a session identifier that stays consistent for the same user/conversation. For durable memory across sessions, use a persistent memory backend supported by your n8n version and configure retention/privacy appropriately.

A system message does not create memory by itself. Memory requires a connected memory node and correct session handling.

## Tools

Connect only the tools the assistant needs. Examples include calendar, email, search, or business-specific APIs. Configure credentials in n8n; do not paste secrets into the system message or commit them to this repository.

## Voice input and output

Voice requires the voice interface/services and workflow nodes configured by your n8n environment. The system message controls assistant behavior; it does not itself enable microphone access, speech-to-text, or text-to-speech.

## Exporting your real workflow

When your workflow is ready, use n8n's workflow export/download feature and save the exported JSON here as `workflow.json` if you want to version it. Review the export first and remove credentials, tokens, private webhook URLs, and personal data. The current repository intentionally does not include a made-up workflow export because node types, versions, credentials, and connections depend on your actual n8n instance.
