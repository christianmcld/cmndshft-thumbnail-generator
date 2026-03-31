# CMNDSHFT Thumbnail Generator

A Claude Code skill that generates professional YouTube thumbnails using Gemini Nano Banana Pro. Produces 4 entirely different thumbnail variations at once, saves them individually, and creates a 2x2 comparison grid so you can quickly pick the best direction.

## Features

- **4 unique concepts** per generation with varied compositions, colors, and visual approaches
- **YouTube competitor research** — searches for high-performing thumbnails in your niche as style inspiration
- **Reference image support** — pass logos, screenshots, and other assets for accurate compositing
- **Iterative refinement** — pick a direction and refine with feedback
- **2x2 comparison grid** — see all concepts side-by-side

## Setup

1. Copy the skill to your project's `.claude/skills/youtube-thumbnail/` directory
2. Copy `.env.example` to `.env` and add your API keys:
   - `GEMINI_API_KEY` — required for thumbnail generation
   - `SCRAPECREATORS_API_KEY` — optional, for YouTube competitor thumbnail search
3. Add headshot photos to `assets/headshots/`
4. Install Python dependencies: `pip install google-genai Pillow pillow-avif-plugin`

## Usage

Invoke the skill in Claude Code:

```
Create a YouTube thumbnail for my video about building AI agents with Claude Code
```

The skill will:
1. Search YouTube for high-performing thumbnails on the topic
2. Design 4 unique thumbnail concepts based on viewer psychology
3. Generate all 4 in parallel using Gemini
4. Present a comparison grid for your review
5. Iterate based on your feedback

## Requirements

- Python 3.10+
- `google-genai` — Gemini API client
- `Pillow` — Image processing
- `pillow-avif-plugin` — AVIF support (YouTube thumbnails)

## License

MIT
