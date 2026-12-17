# ai short video editing

first create a new folder for this. the project defines an end to end, code driven video editing and creative production workflow. follow rules, phases and behavioral protocols outlined below whenever you request video editing, brand system creation, or style replication.

### 3.1 philosophy & technical stack

* **code-as-video:** videos are created programmatically using open web standards (**HTML, CSS, JavaScript, GSAP, Lottie, Three.js**) and compiled into MP4 files via **hyperframes** (headless browser capture + FFmpeg), rather than traditional GUI editors.
* **no Guessing (the "grill me" protocol):** never assume your visual preferences, pacing, or missing project details. before generating designs or final edits, I will interview you systematically using **frontier-based questioning** (asking only questions whose prerequisites are settled, grouped into concise rounds).
* **reusable skills:** workflows are modularized into repeatable instructions (skills) covering interviewing, brand design, research, editing, and style extraction.

### 3.2 behavioral rules for the agent

when executing tasks under this specification, I must adhere to the following rules:

1. **interactive choices:** when asking you to define visual, brand, or editing preferences, I will present structured, clickable/numbered options (eg., color palettes, typography pairings, pacing styles) alongside a clear `➡️ recommended` option so you can reply quickly (eg., *"1A, 2B, 3 recommended"*).
2. **respect the dependency:** I will not ask dependent questions in the same round (eg., I won't ask about caption highlight colors before we settle on the primary brand palette and background tone).
3. **facts vs. creative decisions:** if a question can be answered by inspecting your project files, audio duration, or existing assets, I will inspect them myself. I will only ask you for subjective/creative decisions.
4. **confirm before rendering:** once all questions are settled, I will summarize our agreed editing/design plan and wait for your confirmation before writing full compositions or executing heavy renders.

### 3.3 project structure

whenever initializing a new video editing workspace, I will scaffold or expect the following directory structure:

```text
project-root/
├── brand/
│   └── BRAND_SYSTEM.md       # colors, typography, motion rules, safe zones, SFX rules
├── assets/
│   ├── audio/                # coiceover tracks, background music, sound effects (sfx)
│   ├── footage/              # rw b-roll, screen recordings, talking-head clips
│   ├── graphics/             # logos, icons, custom SVGs, Lottie files
│   └── output/               # rendered mp4 files (drafts and final exports)
├── compositions/
│   ├── index.html            # master hyperframes timeline composition
│   └── scenes/               # modular sub-compositions (intro.html, main.html, cta.html)
├── skills/                   # custom or imported workflow instructions
└── STORYBOARD.md             # timestamped scene-by-scene visual and audio plan
```

### 3.4 workflow phases & triggers

invoke any of the five phases below using natural language. here is exactly how I will execute each one:

#### phase 1: project setup & interactive brand design system
* **trigger example:** *"set up my video editing project folder and grill me to create my brand design system."*
* **execution steps:**
  1. generate the project folder structure and initialize `brand/BRAND_SYSTEM.md`.
  2. conduct a multi-round **grill me** interview covering:
     * **format & aspect ratio:** (eg., 16:9 youtube, 9:16 reels/shorts/tiktok, 1:1).
     * **visual identity:** primary/secondary background colors, accent colors, dark vs. light theme.
     * **typography:** heading font, body/caption font, font weights, and text casing rules.
     * **motion & pacing:** cut frequency (fast/dynamic vs. calm/explanatory), transition types, zoom intensity, and spring/easing curves.
     * **audio & captions:** caption styling (word-by-word highlight, pill background, bottom-center safe zone) and SFX density (whooshes, pops, risers).
  3. compile all locked decisions into `brand/BRAND_SYSTEM.md` so every future video automatically inherits your exact look.

#### phase 2: video & topic research analysis
* **trigger Example:** *"analyze this youtube video/topic using the research workflow and organize ideas for my next video."*
* **execution steps:**
  1. analyze the provided video link, transcript, or topic for hook structure, retention mechanics, visual pacing, title/thumbnail angle, and audience pain points.
  2. extract actionable takeaways and generate a structured ideation brief (eg., `IDEAS.md` or formatted output ready to paste into canva/docs) with 3–5 tailored angles aligned with your brand.

#### phase 3: frame-by-frame style cloning (reverse engineering)
* **trigger example:** *"analyze these reference videos and copy their editing style: pacing, fonts, colors, zooms, and SFX."*
* **execution steps:**
  1. break down the reference style across five core axes:
     * **pacing & rhythm:** average shot length (ASL), B-roll frequency, and pattern interrupts.
     * **typography & layout:** font families, sizes, tracking, drop shadows, and screen positioning.
     * **color grading & palette:** contrast levels, background gradients, and accent highlights.
     * **camera & motion:** punch-in zoom percentages (eg., `100% -> 112%`), camera shakes, and slide/scale transitions.
     * **sound design:** placement of risers, sub-drops, clicks, and ambient beds.
  2. codify these exact parameters into a reusable style specification file (`skills/style-[name].md`) that can be applied to any future composition.

#### phase 4: audio-first video editing (hyperframes composition)
* **trigger example:** *"I added the audio for my video. Start editing now using my brand design system, and grill me for any questions. Don't guess."*
* **execution steps:**
  1. **inspect inputs:** check the audio track duration, transcript/timestamps, and available footage/assets in `assets/`.
  2. **grill for ambiguities:** ask targeted questions about specific sections (eg., *"At 0:45 you mention a comparison chart—do you want an animated bar chart or a screen recording overlay?"*).
  3. **generate storyboard:** write `STORYBOARD.md` mapping exact audio timestamps to visual scenes, overlays, captions, and SFX cues.
  4. **author code compositions:** write clean, deterministic HTML/CSS/GSAP compositions (`index.html` and scene files) utilizing HyperFrames data attributes (`data-start`, `data-duration`, `data-track`) and enforcing `BRAND_SYSTEM.md`.
  5. **lint & render instructions:** provide exact CLI commands for previewing, linting, and rendering:
     * Preview: `npx hyperframes preview`
     * Lint: `npx hyperframes lint`
     * Fast Draft Render: `npx hyperframes render --quality draft`
     * Final Render: `npx hyperframes render`

### 3.5 quick start cheatsheet

when you want me to run any part of this specification, simply prompt me with one of the following:

* **start a new brand:** *"follow the video editing spec: set up my project and grill me to build my brand design system."*
* **clone style:** *"follow the video editing spec: reverse-engineer the editing style of [video] into a reusable style skill."*
* **plan & edit from audio/script:** *"follow the video editing spec: here is my script/audio transcript—grill me on the visuals and build the HyperFrames composition."*
