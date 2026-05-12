# Vibe Videos

A playbook for building animated explainer videos with [Remotion](https://www.remotion.dev/) and [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

Turn any narrative — product demos, technical explainers, onboarding walkthroughs — into polished motion graphics without touching After Effects or Premiere. Write React components, preview in the browser, render to MP4.

## What's in Here

- **[`CLAUDE.md`](./CLAUDE.md)** — The full playbook: architecture, workflow, patterns, anti-patterns, and Remotion-specific guidance. Drop this into any Remotion project and Claude Code knows how to build scenes, run visual QA, and render clips.
- **[`STORYBOARD_TEMPLATE.md`](./STORYBOARD_TEMPLATE.md)** — Template for planning a video before writing any code.

## Quick Start

```bash
# Create a new Remotion project
npx create-video@latest my-video
cd my-video

# Copy the playbook into your project
cp /path/to/vibe-videos/CLAUDE.md .

# Start building with Claude Code
claude
```

Then tell Claude what your video is about. The `CLAUDE.md` playbook will guide scene architecture, visual QA, and rendering workflow automatically.

## Workflow Overview

1. **Storyboard** — Write `STORYBOARD.md`: narrative arc, scene list, timing, narration concepts
2. **Data layer** — Centralize all content in `src/data/` files (text, quotes, chart data)
3. **Theme system** — Define colors, fonts, animation constants in `src/theme.ts`
4. **Parallel scene build** — Claude Code sub-agents build scenes simultaneously from the storyboard
5. **Visual QA** — `remotion still` exports frames as PNG for fast visual inspection
6. **Script collaboration** — Bring raw talking points per scene, tighten for spoken delivery
7. **Individual renders** — Each scene to MP4 (`remotion render`)
8. **Editorial assembly** — Import clips into iMovie/Premiere/DaVinci, add voiceover, adjust pacing

## Tech Stack

- **[Remotion](https://www.remotion.dev/)** — React-based programmatic video
- **React + TypeScript** — Component model for scenes
- **[Claude Code](https://docs.anthropic.com/en/docs/claude-code)** — AI pair-programmer for scene development, visual QA, and script writing
- **1920x1080 @ 30fps** — Standard output

## Sample Project Structure

```
my-video/
  src/
    Root.tsx                 # Compositions registered here
    MasterComposition.tsx    # All scenes in sequence
    theme.ts                 # Colors, fonts, timing constants
    scenes/                  # One file per scene
    components/              # Shared UI (BrowserFrame, ChatBubble, etc.)
    data/                    # All content centralized here
    utils/
      animations.ts          # sec(), fadeSlide(), fadeIn(), etc.
  public/                    # Static assets
  CLAUDE.md                  # Project-specific instructions
  STORYBOARD.md              # Scene list and narration
```

## License

MIT
