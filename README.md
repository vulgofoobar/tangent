# tangent

![til](./til.png)

*tangent* is a collection of code‑driven tools for (1) extracting and organizing tangent discoveries from my own notes, (2) turning those discoveries into short, platform‑specific micro‑blog posts, and (3) programmatically creating vertical short videos with a retro SNES‑style aesthetic.

## projects within this repo

- **tangent organizer** – the `/create‑tangent‑discoveries` skill reads an Obsidian learning note, extracts each *see …* blocks and writes a separate markdown file for every discovery.
- **micro‑blog generator** – the `/blog‑post‑generator` skill turns a discovery note into three ready‑to‑post drafts (mastodon, bluesky, linkedin) following the style guidelines in the specs.
- **video-editing** – a code‑as‑video workflow that builds vertical shorts (9:16, 24 fps) using HTML/CSS/GSAP and renders them with ffmpeg. the output resides at `video-editing/assets/output/til-snes-peers.mp4` and the design system can be found in `video-editing/brand/BRAND_SYSTEM.md`.

## about this project

this project is an experiment get to know how to work with ai.

`tangent organizer` and `micro‑blog generator` were created using the zed agent, with both open and closed source ai models.

`video-editing` was created using antigravity cli with the `grill-me` skill.

## repository structure

each project is self-contained: open its folder on its own so only its skills and rules are loaded.

```
tangent/
├── organizer/        # SPEC.md, AGENTS.md, .agents/skills/create-tangent-discoveries
├── microblog/        # SPEC.md, AGENTS.md, .agents/skills/blog-post-generator, data/
└── video-editing/    # SPEC.md, CLAUDE.md, .agents/skills/*, brand/, research/, tools/, assets/, compositions/
```

## specification documents

- [organizer/SPEC.md](./organizer/SPEC.md)
- [microblog/SPEC.md](./microblog/SPEC.md)
- [video-editing/SPEC.md](./video-editing/SPEC.md)

## workflows

### ia based bot organizer

1. initial prompt request
```text
/create-tangent-discoveries for `what's selection sort?.md` file
```

### ia based micro blog posts generator

1. initial prompt request
```text
/blog-post-generator "what ; nil do? give an example.md"
```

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
