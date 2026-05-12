# Remotion Video Playbook

You are building animated explainer videos using Remotion and React.
This playbook captures patterns for shipping production-quality
videos efficiently with Claude Code.

## Architecture

Each video is a standalone Remotion project. Every project follows
the same structure:

```
project-name/
  src/
    Root.tsx                 # All compositions registered here
    MasterComposition.tsx    # Series of all scenes (for full render)
    theme.ts                 # Colors, fonts, timing, constants
    scenes/                  # One file per scene
    components/              # Shared UI components
    data/                    # All content — text, quotes, chart data
    utils/
      animations.ts          # sec(), fadeSlide(), fadeIn(), fadeOut(), etc.
  public/                    # Static assets (images, audio, video)
  CLAUDE.md                  # Project-specific instructions
  STORYBOARD.md              # Scene list, timing, narration concepts
```

### Scene-as-Composition Pattern

Every scene is a separate `<Composition>` in Root.tsx. This is the
most important architectural decision:
- Preview any scene independently in Remotion Studio
- Render individual scene MP4s for editorial assembly
- Iterate on one scene without touching others
- Enable parallel development with sub-agents

```tsx
// Root.tsx
<Composition id="Scene1-1-Opening" component={Scene1_1} durationInFrames={sec(30)} ... />
```

### Data-Driven Scenes

All content lives in `src/data/*.ts`, never hardcoded in scene files.
Scenes import and render data. This means:
- Changing content = edit data files, not scene logic
- Swapping for a different use case = same scenes, different data
- Content review doesn't require reading React code

## Visual QA Workflow

This is the most important workflow. Do NOT try to build scenes blind.

### Use `remotion still` for Frame Inspection

```bash
# Render a specific frame as PNG
npx remotion still "Scene1-1-Opening" --frame=90 /tmp/scene1_1_f90.png
```

Then use the Read tool to view the PNG. Check 2-3 key frames per scene:
- **Early frame** (2-3s in): entrance animations complete
- **Mid frame** (40-60%): main content visible
- **Late frame** (80-90%): exit/transition state

Focus on: layout, spacing, contrast, text readability, animation state.

Do NOT use Chrome DevTools MCP for visual QA. `remotion still` is
faster, lighter, and keeps conversation context clean.

### Individual Clip Rendering

Render each scene as a standalone MP4:
```bash
npx remotion render "Scene1-1-Opening" out/Scene1_1.mp4
```

The user assembles clips in their video editor (iMovie, Premiere,
DaVinci Resolve) with voiceover on top. This separates animation
work from editorial decisions — pacing, ordering, and timing
adjustments happen in the editor, not in code.

## Key Patterns

### 1. Start with the Storyboard
Write STORYBOARD.md first: narrative arc, scene list, timing per scene,
narration concepts. This is the contract. Scenes get built to spec.

### 2. Sub-Agents for Parallel Scene Building
Use the Agent tool to spin up sub-agents that build scenes in parallel
from the storyboard spec. Each sub-agent gets: the storyboard section,
theme.ts, animations.ts, and any relevant data files.

### 3. Theme System
Centralize ALL visual constants in `src/theme.ts`:
- Color palette (backgrounds, text hierarchy, brand colors, chart colors)
- Font stacks (primary, secondary, monospace)
- Component dimensions (browser frames, cards, etc.)
- Animation defaults (typing speed, cross-fade duration, spring configs)
- Scene timing map (start/duration for every scene)

Every scene imports from theme. No magic numbers in scene files.

### 4. Animation Utilities
Build shared helpers in `src/utils/animations.ts`:
- `sec(s, fps)` — convert seconds to frames
- `fadeSlide(frame, start, duration)` — fade in + slide up
- `fadeIn(frame, start, duration)` — simple opacity fade
- `fadeOut(frame, start, duration)` — simple opacity fade out
- `phaseOpacity(frame, inStart, inEnd, outStart, outEnd)` — cross-fade
- `typedChars(frame, start, total, speed)` — typing animation
- `cursorBlink(frame, fps)` — blinking cursor
- `stagger(baseFrame, index, delay)` — staggered list animations

### 5. Background/Content Opacity Separation
When scenes share the same background color and are composed in
sequence, fade only the content — not the background. Otherwise
you get black flashes between scenes.

```tsx
// WRONG: fades everything including background
<AbsoluteFill style={{ backgroundColor: "#0F1629", opacity: fadeOut(...) }}>

// RIGHT: background stays solid, content fades independently
<AbsoluteFill style={{ backgroundColor: "#0F1629" }}>
  <AbsoluteFill style={{ opacity: fadeOut(...) }}>
    {/* all content here */}
  </AbsoluteFill>
</AbsoluteFill>
```

### 6. Script Collaboration
The user brings raw thoughts/bullet points per scene. Help tighten
for spoken delivery:
- Shorter sentences — spoken word needs breathing room
- Conversational cadence — not essay prose
- No jargon pileup — one technical term per sentence max
- Work scene by scene, not all at once

### 7. Browser Frame for App Demos
For scenes showing a product UI, use a consistent browser frame:
- Fixed container (e.g. 1500x900px), rounded corners
- Traffic light dots (red/yellow/green)
- Centered URL text
- Light mode interior, dark surrounding space

## Anti-Patterns

### 1. Building Visuals Blind
Never write scene layouts without checking them. Export frames with
`remotion still` early and often. The first pass will have issues —
that's expected. The key is catching them quickly.

### 2. Master Composition First
Don't assemble MasterComposition.tsx until individual scenes are solid.
Changes to one scene's duration ripple into all others. Build and
finalize scenes independently, then compose.

### 3. Fading Background to Black
Wrapping everything (including backgroundColor) in a single opacity
fade causes black gaps between scenes. Use the background/content
separation pattern above.

### 4. Monolithic Content in Scene Files
Hardcoding text and data directly in scene components makes changes
painful. Extract to `src/data/` files early. A content change should
be a data edit, not a scene rewrite.

### 5. Over-Polishing Animation Before Content Is Locked
Don't perfect easing curves and spring configs before the content and
layout are right. Get content/layout locked first, then polish timing.

### 6. Skipping Project-Wide Search After Changes
After renaming, changing terminology, or updating content, always
grep the entire project for stale references. Multiple files often
reference the same entity.

## Remotion Specifics

- Use `interpolate()` for all time-based animations
- Use `spring()` for physics-based entrances (bouncy, natural feel)
- Use `<Series>` and `<Series.Sequence>` for composing scenes in order
- Use `useCurrentFrame()` and `useVideoConfig()` — never hardcode fps
- Use `<AbsoluteFill>` as the root of every scene
- Load Google Fonts via `@remotion/google-fonts` (tree-shakes unused weights)
- For long scenes with multiple phases, define phase boundaries as constants
- 1920x1080 @ 30fps is the standard output format

## Project Setup

```bash
npx create-video@latest my-video
cd my-video
npm install
```

Then create: `theme.ts`, `utils/animations.ts`, `STORYBOARD.md`,
`CLAUDE.md` (project-specific), and start building scenes.
