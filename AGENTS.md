# vibing

Speech to clean text on a Mac, fully local. Press Enter in the terminal to start recording, press it again to stop, and the cleaned transcript lands on the clipboard.

Data flow: [docs/architecture.md](docs/architecture.md).

## Files

- `scripts/recorder.py`: live recording and the shared steps (normalise, transcribe, clean up, name, copy).
- `scripts/process.py`: the same steps for existing audio files.
- `config.json`: models, prompts and folders. Defaults live in `_DEFAULTS` in `scripts/recorder.py`.

## Commands

```bash
make setup     # install dependencies
make run       # start the recorder
make process   # transcribe the audio files in recordings_dir
make test      # unit tests; no microphone, Whisper or Ollama needed
```

## Design principles

- **Local by default.** Audio and transcripts never leave the machine.
- **Paste is the product.** The transcript on the clipboard is the deliverable.
- **Faithful, not clever.** Clean-up fixes grammar and fillers; it does not summarise or restructure.
- **Terminal first.** One process you can see and stop with Ctrl-C.

## Cautions

- Live recordings are deleted once their transcript is saved. If a step fails, the raw audio stays.
- Ollama is required: without it a recording gets no cleaned transcript.
- Text containing Cyrillic is cleaned with `ollama_model_russian`.

## Before you finish a change

- Search for functions, files, settings and dependencies the change left unused, and delete them. Don't comment code out.
- In the same commit, correct whatever the change made wrong in `README.md`, `docs/` and this file. Fix stale lines you come across.
- If the project's purpose or audience changed, rewrite the opening of `README.md` and this file, and propose a new GitHub description.
- Run the tests. The `upkeep` workflow also fails on broken doc links, documented `make` targets that don't exist, and unused Python code.
