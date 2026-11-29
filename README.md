# tangent

```
██████ ██ ██     
  ██   ██ ██     
  ██   ██ ██████
```

*tangent* is a collection of lightweight, code‑driven tools for (1) extracting and organizing tangent discoveries from your notes, (2) turning those discoveries into short, platform‑specific micro‑blog posts, and (3) programmatically creating vertical short videos with a retro SNES‑style aesthetic.

## projects within this repo

- **tangent organizer** – the `/create‑tangent‑discoveries` skill reads an Obsidian learning note, extracts each *see …* block and writes a separate markdown file for every discovery. 
- **micro‑blog generator** – the `/blog‑post‑generator` skill turns a discovery note into three ready‑to‑post drafts (mastodon, bluesky, linkedin) following the style guidelines in the specs.
- **video‑editing** – a code‑as‑video workflow that builds vertical shorts (9:16, 24 fps) using HTML/CSS/GSAP and renders them with ffmpeg.  the output of the example "til for snes – what's peers?" can be previewed at `video‑editing/output/til‑snes‑peers.mp4` and the design system is documented in `video‑editing/brand/BRAND_SYSTEM.md`.

## repository structure (full tree)

```
.tangent/
├── .agents/
│   └── skills/
│       ├── about‑me/
│       ├── analyse/
│       └── create‑tangent‑discoveries/
├── brand/
│   └── about_me/
├── docs/
│   ├── specs.md
│   └── rough‑notes‑index.md
├── research/
├── tools/
├── video‑editing/
│   ├── STORYBOARD.md
│   ├── assets/
│   │   ├── audio/
│   │   ├── graphics/
│   │   ├── fonts/
│   │   └── references/
│   ├── brand/
│   │   └── BRAND_SYSTEM.md
│   ├── compositions/
│   └── output/
└── README.md
```

## specification document

see [docs/specs.md](file:///Users/ritalee/Documents/desenv/tangent/docs/specs.md).

## workflows

### ia based bot organizer
### ia based micro blog posts generator
### ia short video editing

## references

- [chatgpt for snes](https://www.bxfoundry.com/chatgpt_snes/)
- [(youtube) how I edit videos for free with google antigravity](https://youtu.be/dfGifpSSCfM)
- [(itch.io) astonishingly free-to-use tracks](https://skyeash.itch.io/skyetunes)

## want to help me?

beyond my formal work and freelancing, I've never made a penny from my content. but hey, anything I've shared ever helped you out or wanna keep me excited on sharing cool stuffs? consider [buying me a coffee](https://buymeacoffee.com/vulgofoobar) or supporting me on [kofi](https://ko-fi.com/vulgofoobar).

## contact

[Website](https://vulgofoobar.tech/) •
[LinkedIn](https://www.linkedin.com/in/lsfernandes92/) •
[Codeberg](https://codeberg.org/vulgofoobar) •
[Mastodon](https://ruby.social/@jaggiesweekly)
