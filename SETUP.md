# Video production setup

Remotion project at repo root, plus a local whisperX Python 3.12 venv for word-level transcription.

## Remotion

```bash
npm install
npm run dev          # Remotion Studio
npx remotion render  # export a video
```

Agent skills (Claude Code / Cursor / etc.) live in `.agents/skills/` with `.claude/skills` symlinked for Claude Code. Reinstall/update with:

```bash
npx remotion skills add
# or
npx remotion skills update
```

## ffmpeg

Required for Remotion renders and whisperX audio prep. Confirm:

```bash
ffmpeg -version
```

## whisperX (Python 3.12)

Virtualenv is local to this repo (not committed). Create once:

```bash
python3.12 -m venv .venv-whisperx
source .venv-whisperx/bin/activate
pip install -U pip
pip install whisperx
```

Activate and run (CPU-friendly smoke test uses a small model):

```bash
source .venv-whisperx/bin/activate
whisperx path/to/audio.wav \
  --model tiny \
  --compute_type int8 \
  --language en \
  --output_dir samples/whisperx-test \
  --output_format json
```

Word-level timestamps are in the JSON under each segment’s `words` array.

Sample smoke-test outputs (after running the test): `samples/whisperx-test/`.

## Notes

- Do not commit `.venv-whisperx/`, Hugging Face / torch caches, or large model weights.
- Prefer CPU (`int8`) unless a GPU is available and configured.
