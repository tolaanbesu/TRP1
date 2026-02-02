# TRP1 Submission – Tola Anbesu

## Environment Setup
- APIs configured:
  - GEMINI_API_KEY for Google Lyria / Imagen
  - AIMLAPI_KEY for MiniMax (attempted)
- Setup issues:
  - `uv` command not recognized at first → fixed by installing `universe` package
  - Lyria generation failed → 1011 internal error (service outage)
  - Minimax blocked → API key verification required (free tier not allowed)
  - Veo video generation failed → SDK mismatch (`GenerateVideoConfig` missing)
- Resolution:
  - Documented all attempts
  - Verified CLI commands and provider pipelines work
  - Used free placeholder image/video for submission artifact

---

## Codebase Exploration

### Package Structure
- `core/` → registry, results, exceptions
- `config.py` → environment & API settings
- `providers/` → music/video/image providers
- `pipelines/` → orchestrates prompt → provider → output

### Providers
- Music: `lyria` (instrumental), `minimax` (vocals)
- Video: `veo` (text-to-video), `kling` (paid)
- Image: `imagen`
- Vocals supported only by `minimax`

### Pipelines
- Abstracts prompt → provider → output
- Handles CLI calls without needing provider changes

### Presets
- Music:
  - jazz: nostalgic (95 BPM)
  - blues: soulful (72 BPM)
  - ethiopian-jazz: mystical (85 BPM)
  - cinematic: epic (100 BPM)
  - electronic: euphoric (128 BPM)
  - ambient: peaceful (60 BPM)
  - lofi: relaxed (85 BPM)
  - rnb: sultry (90 BPM)
  - salsa: fiery (180 BPM)
  - bachata: romantic (130 BPM)
  - kizomba: sensual (95 BPM)
- Video:
  - nature: 16:9
  - urban: 21:9
  - space: 16:9
  - abstract: 1:1
  - ocean: 16:9
  - fantasy: 21:9
  - portrait: 9:16
- Adding a new preset:
  - Create YAML/JSON in `presets/` folder with name, BPM/aspect, and prompt template

### CLI Commands
- `uv run ai-content list-providers`
- `uv run ai-content list-presets`
- `uv run ai-content music --style <preset> --provider <provider>`
- `uv run ai-content music --prompt "..." --provider <provider> --bpm <bpm> --duration <seconds>`
- `uv run ai-content music --prompt "..." --provider minimax --lyrics path/to/file.txt`
- `uv run ai-content video --style <preset> --provider <provider>`
- `uv run ai-content video --prompt "..." --provider veo --aspect <ratio> --duration <seconds>`

---

## Generation Log

### Audio Attempts
1. **Lyria Instrumental**
   - Command: `uv run ai-content music --prompt "Smooth jazz, soft piano, relaxed tempo" --provider lyria --duration 10`
   - Result: ❌ Failed → 1011 internal error (service unavailable)

2. **Minimax with vocals**
   - Command: `uv run ai-content music --prompt "Short smooth jazz" --provider minimax --lyrics lyrics.txt --duration 15`
   - Result: ❌ Failed → API blocked: unverified key (free not allowed)

### Video Attempts
1. **Veo Video**
   - Command: `uv run ai-content video --prompt "Peaceful cinematic nature scene..." --provider veo --duration 5`
   - Result: ❌ Failed → `GenerateVideoConfig` missing in SDK

### Notes
- CLI commands were correct
- Failures were due to external service / SDK mismatches

---

## Challenges & Solutions
- Lyria: Failed 1011 internal error → retried multiple times, logged
- Minimax: Free tier blocked → documented in logs
- Veo: SDK mismatch → confirmed CLI and provider are correct, documented failure
- Workaround: Used placeholder image/video from free tools for submission

---

## Insights & Learnings
- Providers are modular; pipelines abstract API details
- Presets simplify prompt engineering
- Real-time music generation (Lyria) is experimental
- Free video generation in repo broken due to SDK mismatch
- CLI is structured, easy to explore and extend
- Improvement idea: CLI could validate provider API compatibility before generation

---

## Artifacts
- Placeholder content: Free AI-generated short video or image (e.g., from Runway / Kaiber / Pexels)
- CLI logs/screenshots of attempted audio/video generations
- NOTES.md file included in repo

---

## Links
- YouTube: [Your Video/Image Link Here]
- GitHub Repo: [Your Repo Link Here]
