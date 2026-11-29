# tangent (codename tangent discoveries)

I'm software engineer with 5+ years of experience specializing in ruby on rails, api development, saas products and microservices architecture. proven ability to deliver clean, maintainable, scalable code in collaborative and fast-paced environments. skilled in optimizing subscription platforms, integrating apis, improving product performance with strong ownership and pragmatic approach.

I'm also very active in mastodon and bluesky as @jaggiesweekly and @vulgofoobar respectively.

now, I want to try a new project: TIL bot. this needs to be divided into multiple sub-projects here.

## 1. ai based bot organizer

I need a skill named `/create-tangent-discoveries` where I can mention an obsidian note file and from that the bot read its content then it create new separated concise files for each tangent discovery found on that note file.

in my learning routine I'm used to use obsidian and create `.md` files to take notes on my new learnings (for reference let's call this "learning note") and within note that the tangent discoveries (for reference let's call this "tangent discovery notes"). every time I take note on some tangent discovery they have the following structure:

```
see <TANGENT_DISCOVERY_NAME>
[[<FOO_TAG>]] [[<ANOTHER_TAG>]]
<FIRST_NOTE_LINE>
<SECOND_NOTE_LINE>
...
```

for example:

```
see what's the code to create an mcp server w mcp sdk?
[[dev]] [[ai]]
from mcp.server.fastmcp import FastMCP
**mcp** = FastMCP("DocumentMCP", log_leve="ERROR")
```

from that, later I create separate files for each one of those tangent discoveries. the new tangent discovery note would have <TODAY_DATETIME>, a `#child` status, tags, <TANGENT_DISOCOVERY_NAME> and the <N_NOTE_LINES> contents as the following structure:

```
<TODAY_DATETIME>

status: #child

tags: [[<FOO_TAG>]] [[<ANOTHER_TAG>]]

# <TANGENT_DISCOVERY_NAME>

<FIRST_NOTE_LINE>

<SECOND_NOTE_LINE>




# references
```

for example:

```
2026-09-06 17:07

status: #child 

tags: [[dev]] [[ai]]

# what's mcp and what it stands for?

stands for **model context protocol**

open source

connect ai w **external systems**

act on **user behalf**




# references

- [[introduction to model context protocol]]
- [[why does mcp matters?]]
```

### 1.1 important!

when extracting the contents of the learning note to separated tangent discovery notes is important to:

- keep their format like **bold**, *italic*, ~~strikethrough~~, `code`, ```code snippet```, etc..
- remove tags and note lines and only leave the hyperlink reference from learning note.

for example, this:

```
see what's the code to create an mcp server w mcp sdk?
[[dev]] [[ai]]
from mcp.server.fastmcp import FastMCP
**mcp** = FastMCP("DocumentMCP", log_leve="ERROR"
```

results in:

```
see [[what's the code to create an mcp server w mcp sdk?]]
```

### 1.2 new rules

**Cross-references in tangent discovery notes:**
- Each tangent discovery note's `# references` section MUST include:
  - A link back to the source learning note: `- [[<LEARNING_NOTE_NAME>]]`
  - Links to ALL other tangent discoveries from the same learning note (cross-references)

**Spacing in learning note output:**
- Blank line between each `see [[...]]` reference in the updated learning note
- Ensure 4 blank lines before the next section (like `# references`) in the learning note

**Preserve other content:**
- Keep other content in the learning note as-is (eg., `# references` section, other headlines like `## defining prompts`, etc.)

**Spacing in tangent discovery notes:**
- Leave exactly 4 blank lines between the last note content line and `# references`
- Preserve blank lines within note content (between NOTE_LINES)

**File naming:**
- File name: same as the discovery name after `see ` on the learning note, with `.md` extension. Do not slugify.

### 1.3 final step

reference the new tagent discoveries notes on my `06. main notes / space repetition` note by adding to the end of the `## 24h` list

## 2. ai based micro blog posts generator

I need a skill named `/blog-post-generator` where I can mention an obsidian tangent discovery note file and from that the bot read its content then it create 3 separated and concise TIL micro blog posts. one for mastodon, one for bluesky and one for linkedin format. show me the each file output before anything. after that by using mcp servers post it on each social media (mastodon, bluesky and linkedin).

### 2.1 hashtags

for a blog post, read the content and include the most suitable tags. consider those in characters count as the tags also counts as characters. tags include (but not limited to):

`#ai`, `#mcp`, `#devlife`, `#learninginpubli`, `#fedhire`, `#database`, `#performance`, `#ruby`, `#softwareengineer`, `#git`, `#linux`, `#privacy`, `#memorymanagement` and `#softwarearchitecture`

for each social media format consider the following rules:

### 2.3 mastodon/bluesky/linkedin

- text should be downcase, except "TIL" word
- each <N_NOTE_LINE> should be written one after another separated by `;`
- commas are only used to separate ideas within the same <N_NOTE_LINE>
- I'm looking for my new gig, so before insert the hashtags, include the finish line `additionally, I'm still available for hire. let's talk!`

### 2.4 mastodon

- character count: 500 chars max.
- tone: informal

### 2.4 bluesky

- character count: 300 chars max.
- tone: informal

### 2.4 linkedin

- tone: formal
- starts with: "✨ TIL"

### examples

given the following tangent discovery note:

```
2026-09-06 17:30

status: #child 

tags: [[dev]] [[ai]]

# what problem mcp solves?

save dev **write**, **test** n **maintain time**

**enhance ai capabilities**




# references

- [[introduction to model context protocol]]
- [[what's mcp server?]]
```

this would generate those three micro blog posts for mastodon, bluesky and linkedin respectively:

```
TIL: what problem mcp solves?

save dev write, test and maintain time; enhance ai capabilities

I'm still available for hire. let's talk!

#ai #devlife #fedhire
```

---

```
TIL: what problem mcp solves?

save dev write, test and maintain time; enhance ai capabilities

I'm still available for hire. let's talk!

#ai #devlife #fedhire
```

---

```
✨ TIL: what problem mcp solves?

save dev write, test and maintain time; enhance ai capabilities

I'm still available for hire. let's talk!

#ai #devlife #fediHire #ruby #rails #rubyonrails #rorjobs #rordeveloper #railsdevs #rubyjobs
```

### outbox export references

for reference, I've exported my outbox data from mastodon and bluesky. you can look at it and see what my "TIL" writing style looks like.

## 3. ai short video editing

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
│   └── graphics/             # logos, icons, custom SVGs, Lottie files
├── compositions/
│   ├── index.html            # master hyperframes timeline composition
│   └── scenes/               # modular sub-compositions (intro.html, main.html, cta.html)
├── skills/                   # custom or imported workflow instructions
├── STORYBOARD.md             # timestamped scene-by-scene visual and audio plan
└── output/                   # rendered mp4 files (drafts and final exports)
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
