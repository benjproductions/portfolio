# portfolio

YouTube video production workspace for Benjamin: **Remotion** (motion graphics) + **whisperX** (word-level transcription).

## Quick start

```bash
npm install
npm run dev
```

Full setup (Remotion skills, ffmpeg, whisperX venv, smoke test): see [SETUP.md](./SETUP.md).

## Layout

| Path | Purpose |
|------|---------|
| `src/` | Remotion compositions |
| `public/` | Static assets for Remotion |
| `.agents/skills/` | Official Remotion agent skills |
| `.claude/skills` | Symlink → `.agents/skills` (Claude Code) |
| `.venv-whisperx/` | Local Python 3.12 whisperX venv (gitignored) |
| `samples/whisperx-test/` | Smoke-test transcription outputs |
