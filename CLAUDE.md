# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

RepoToViralVideo takes a GitHub repository URL and generates a short (30-45s) 1080p promotional video. It uses Gemini 3.1 Pro to analyze the repo and write a script, Gemini 2.5 Pro TTS for voiceover, and Remotion (React-to-video) to render the final MP4.

## Commands

```bash
# Install all dependencies (Python + Node)
npm run install:all

# CLI usage
export GEMINI_API_KEY="your-key"
uv run generate.py https://github.com/user/repo --music hype --voice Puck

# Web UI
uv run apps/api/server.py                # FastAPI on :8000
npm run dev:web                           # Next.js on :3000

# Remotion Studio (live preview)
cd apps/video && npm run start
```

CLI flags: `--music` (tech|hype|chill|upbeat), `--voice` (Puck|Kore|Aoede|Charon), `--music-volume` (0.0-1.0), `--output`, `--skip-render`.

No test suite or linter is configured.

## Architecture

**Three-step pipeline** (all in `apps/api/pipeline/`):

1. **`viral_analyzer.py`** — Sends the GitHub URL to Gemini with `UrlContext` so it reads the live repo page. Returns structured JSON (stars, features, tech stack, per-scene voiceover scripts, music mood). Scene count adapts to star count: 6 scenes for 10K+, 5 for 100-10K, 4 for under 100.

2. **`viral_tts.py`** — Calls Gemini TTS per scene with tone hints, receives raw PCM audio, converts to MP3 via ffmpeg. Uses ffprobe to measure exact durations.

3. **`viral_renderer.py`** — **Code-generates** `TutorialVideo.tsx` and `Root.tsx` from scratch each run (these are gitignored, never hand-edited). Embeds repo data as a JS literal. Renders via `npx remotion render`. Sanitizes unicode (smart quotes, dashes, ellipsis) for safe JS embedding.

**Web layer:** Next.js frontend is a thin proxy—all API routes forward to the FastAPI server at `localhost:8000` (configurable via `API_URL` env var). Jobs tracked in-memory with 1-hour TTL, frontend polls every 2s.

**Remotion video structure** (`apps/video/src/`):
- `scenes/` — HookScene (3 variants), WhatScene, FeaturesScene, TechScene, StatsScene, CTAScene
- `components/` — Reusable visual elements (FloatingParticles, GradientBackground, SceneBadge)
- `types.ts` — `RepoData` interface shared across scenes

## Key Conventions

- `Root.tsx` and `TutorialVideo.tsx` are auto-generated — modify `viral_renderer.py` instead
- Background music lives in `apps/video/public/music/` (4 bundled MP3s)
- Generated audio goes to `apps/video/public/audio_viral/` (gitignored)
- Output videos go to `apps/video/out/`
- Python deps managed via `pyproject.toml` at repo root (use `uv sync` / `uv run`)
