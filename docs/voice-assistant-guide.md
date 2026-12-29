# Voice assistant setup notes

These notes summarize the supplied `Voice-assistant-guide.pdf` at a high level.

1. Sign in to the n8n environment provided for the project.
2. Open the voice assistant page and allow microphone access when prompted.
3. Test the assistant by speaking, or use the text input if available.
4. Open the n8n workflow and edit the **Brain** node's **System Message** to define the assistant's role and knowledge.
5. Save the workflow and use the platform's **Publish** action if required for changes to take effect.
6. Return to the assistant page and test voice input and spoken output.

Troubleshooting reminders from the guide:

- If the microphone is not detected, allow microphone access in the browser and reload.
- If old answers persist, check that the workflow was published.
- If it reacts to background speech, disable hands-free mode and use push-to-talk if available.
- If it hears its own voice, try headphones.
- If the AI service is disabled, contact the administrator of the hosted n8n environment.

Exact buttons and available features may vary by the hosted n8n instance.
