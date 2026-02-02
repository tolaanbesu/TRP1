## Provider System
- Providers implement a shared base interface
- Switching providers requires no CLI changes

## Pipelines
- Pipelines orchestrate prompt → provider → output
- Providers only handle external API calls

## Presets
- Presets define optimized defaults
- Reduce prompt engineering effort

## Audio Generation – Google Lyria

- Implemented Google Lyria realtime music provider using WebSocket streaming
- Correctly initializes v1alpha Gemini API client
- Sets weighted prompts and music generation config (BPM, temperature)
- Handles streamed audio chunks and persists output
- Lyria is experimental; generation may fail with internal service errors (1011)
- CLI execution and provider pipeline verified


