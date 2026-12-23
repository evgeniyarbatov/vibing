# Architecture

```
Enter ─► microphone ─► raw WAV ─► ffmpeg loudnorm ─► Whisper ─► raw transcript
                                                                    │
                       clipboard ◄─ clean transcript ◄─ Ollama ◄────┘
```

| Step | Tool | Output in `output_dir` |
|---|---|---|
| Record | sounddevice, 16 kHz mono | `raw-audio/` (deleted on success) |
| Normalise | ffmpeg `loudnorm` | `normalized-audio/` (deleted on success) |
| Transcribe | faster-whisper | `raw-transcript/` |
| Clean up | Ollama, in chunks for long text | `clean-transcript/` |
| Name the file | Ollama suggests a short name | the file name above |
| Deliver | `pbcopy` | clipboard |

`scripts/recorder.py` runs the whole chain on a background thread, so a new recording can start while the last one is processed. `scripts/process.py` reuses the same steps for the audio files in `recordings_dir`; it keeps the originals and does not touch the clipboard.

## When something fails

- Recordings under half a second are ignored.
- An error is logged and the recorder keeps running. Audio is deleted only after the clean transcript is saved and copied.
