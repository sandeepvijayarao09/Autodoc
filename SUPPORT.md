# Support — Autodoc for Mac

## Before you file

1. Confirm Ollama is running and the model is pulled:
   ```sh
   ollama serve
   ollama pull gemma4:e4b
   ```
2. Confirm **Screen Recording** is granted in System Settings → Privacy & Security.
   Autodoc reports a denied permission explicitly rather than capturing a blank desktop —
   if you see that message, this is why.
3. Check `~/Library/Application Support/Autodoc/` exists and is writable.

## Getting help

Open an issue at <https://github.com/sandeepvijayarao09/Autodoc/issues> with:

- What you expected in the log and what appeared instead
- Your macOS version and whether the Mac is Apple silicon or Intel
- Your Ollama version (`ollama --version`) and the model name
- The app version
- Whether the project was in Activity mode or capturing continuously

**Do not paste raw log contents** — they may contain screen text from your own work.

## Common problems

| Symptom | Likely cause |
|---|---|
| "Screen Recording denied" | Permission not granted, or granted to a previous build — remove and re-add Autodoc in System Settings |
| Nothing is logged | Activity mode only captures while you are actually working; an idle machine logs nothing, by design |
| Very slow, fans spinning | Expected: 10–20 s of model inference per capture on an M-series Mac. The vision model is the cost |
| "Cannot reach the model" | `ollama serve` is not running, or it is not on the default localhost port |
| Model errors on pull | Ollama must be **0.20.0 or later** for `gemma4:e4b` |
| Gatekeeper refuses first launch | The build is not yet notarized — right-click → **Open**, or build from source |
| Summaries duplicate in the log | Should not happen: summaries are keyed by session id and replace their block. Report it with the log structure |
| Secrets appear in a log | A `Redactor` gap — report it privately, see [SECURITY.md](SECURITY.md) |

## Reducing what is captured

- Exclude apps from capture entirely (password managers, personal messaging): Autodoc
  uses `SCContentFilter` to leave them out before anything is recorded.
- Pixels are off by default; only text is kept.

## Security issues

Do not open a public issue. Follow [SECURITY.md](SECURITY.md).
