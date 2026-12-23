# vibing

[![tests](https://github.com/evgeniyarbatov/vibing/actions/workflows/tests.yml/badge.svg)](https://github.com/evgeniyarbatov/vibing/actions/workflows/tests.yml)

Speak, and get clean text on your Mac clipboard. Transcription and clean-up run locally with Whisper and Ollama, so nothing leaves your machine.

Press **Enter** in the terminal to start recording and again to stop. The text is ready to paste when the terminal shows `Done.`

Inspired by [Vibing](https://vibingjustspeakit.github.io/Vibing/).

## Quick start

Needs macOS and [uv](https://docs.astral.sh/uv/).

```bash
brew install ffmpeg ollama
ollama serve                # leave running in another terminal
ollama pull mistral-nemo
make run
```

`make run` installs the Python packages. The first transcription also downloads the Whisper `small` model.

Already have audio files? Set `recordings_dir` in `config.json` and run `make process`.

## How it works

```
mic → raw WAV → ffmpeg loudnorm → Whisper → Ollama → clipboard + saved .txt
```

Files, folders and failure behaviour: [docs/architecture.md](docs/architecture.md).

## Configuration

Edit `config.json`; changes apply on the next start.

| Key | Set to | Meaning |
|---|---|---|
| `whisper_model` | `small` | faster-whisper model |
| `ollama_model` | `mistral-nemo` | Model that cleans up the text |
| `ollama_model_russian` | `qwen3` (default) | Model used when the text contains Cyrillic |
| `ollama_prompt` | built in | Clean-up prompt; must contain `{transcription}` |
| `output_dir` | `~/Documents/voice-notes` | Where transcripts and temporary audio go |
| `recordings_dir` | `~/Documents/voice-notes/raw-audio` | Folder that `make process` reads |

## Troubleshooting

- **Nothing is recorded:** allow your terminal under System Settings → Privacy & Security → Microphone.
- **Connection refused:** start Ollama with `ollama serve`.
- **Anything else:** see `logs/recorder.log`.

## License

[MIT](LICENSE)
