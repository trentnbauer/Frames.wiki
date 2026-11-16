# AI (optional)

Off by default; everything else works without it. Settings, AI is one list of the AIs you have set up. Add as many as you like, open one to change it, and choose which one is in use:

- **On your network** (photos never leave it): [Ollama](https://ollama.com) (a vision model such as `llava` and an embedding model such as `nomic-embed-text`), or any local OpenAI-compatible server (LM Studio, llama.cpp, vLLM, LocalAI).
- **Cloud**: Claude, Gemini, ChatGPT, OpenRouter, or any other OpenAI-compatible service. Previews (at most 1024 px) are sent to that third party, so you must tick a confirmation on each one before it can be used.
- Claude and OpenRouter have no embeddings, so with one of those in use, search by meaning is unavailable (colour and shape still drive similar photos).
- API keys are write-only: never shown again and left out of backups. Testing a connection sends one short text message, never a photograph.
- Removing the confirmation, or deleting the AI in use, switches AI off rather than sending photos anywhere unconfirmed.

It suggests descriptions, subjects and tags (nothing counts until you accept it), enables search by meaning and natural-language searches, and improves "similar" suggestions. Without AI, colour, shape and light still drive similarity, near-duplicate detection and recommendations.

## Automatic analysis

Under **Settings → Your library → AI**, **Automatically analyse new photos** controls background photo analysis after imports, on startup and when settings trigger pending work. It defaults to on, preserving existing behaviour when a provider is configured. Turn it off to import and organise without automatically sending previews to AI. Search and other explicitly requested AI actions remain available.

Turning it off lets the current photo finish, then stops the automatic queue. **Analyze with AI** and manual batch analysis still work while it is off. Turning it back on processes waiting photos, including ones imported while disabled. The setting is saved separately for each person.

## Header activity indicator

The **✦** beside the theme toggle pulses amber while AI is working, and returns to muted grey when idle. Hover or focus it for the current task. Background photo batches show processed/total progress and any failed count; a single-photo analysis, search or composition-idea request shows its task without a misleading batch percentage. Activity belongs to the signed-in person’s library. Status refreshes approximately every two seconds while the tab is visible; a short request can finish between refreshes.

If status cannot be loaded, the indicator reads **AI status unavailable** rather than continuing to claim work is active. Reduced-motion preferences disable pulsing.
