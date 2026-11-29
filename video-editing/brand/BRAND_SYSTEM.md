# Brand Design System

> Status: **Locked** (established via 3-round interactive Grill Me session, referencing [ref3 — ChatGPT for SNES](https://www.bxfoundry.com/chatgpt_snes/) adapted to a **SNES plugged into a CRT TV** vertical video identity with hybrid Mint & Gold highlights).

---

## 1. Format, Resolution & Safe Zones

- **Primary Aspect Ratio:** `9:16` Vertical (`720 × 1280px`)
- **Targets:** Mobile phones — instagram Reels, youtube Shorts, tiktok
- **Frame Rate:** `24fps` (authentic retro CRT setup & fast renders)
- **Production Mode:** **Pure Faceless Motion Graphics** — 100% HTML / CSS / SVG / deterministic timeline JS compiled via headless browser frame capture + FFmpeg.

### 9:16 Safe-Zone Margins (Platform UI Clearance — `2/3` Scale)
All visual cards, CRT hardware, pills, and captions must stay inside these inner bounds to avoid tiktok / Reels / Shorts UI overlays on mobile:
- **Top Safe Margin:** `147px` clear (`y >= 147px`)
- **Bottom Safe Margin:** `280px` clear (`y <= 1000px`)
- **Right Safe Margin:** `80px` clear (`x <= 640px`)
- **Left Safe Margin:** `43px` clear (`x >= 43px`)
- **Usable Safe Stage:** `597 × 853px` (`x: 43..640`, `y: 147..1000`)

### Vertical Stage Zoning (`y: 147..1000`)
- **Top Context Zone (`y: 147..240`):** Corner context pill (`• til // <topic>`) on the left + mini 4-dot SNES badge on the right.
- **Centered 4:3 CRT TV Stage (`y: 268..743`):**
  - Outer retro plastic CRT TV shell: `597 × 475px` (with subtle bevel, `AV-1` chin mark, and glowing Mint power LED).
  - Inner `4:3` CRT glass screen: `555 × 416px` (`21px` side / `17px` top bezel margin), framed by the cool-grey emulator border from `ref3`.
- **Bottom / Outro Zone (`y: 775..1000`):** Above the `280px` bottom dead zone; hosts the outer `follow @vulgofoobar` CTA pill after the CRT power-off collapse (and optional `ModeSeven` captions only when voiceover is present).

---

## 2. Visual Identity & Color Palette

### Core Tokens
| Token | Hex | Role |
|---|---|---|
| `--bg-room` | `#090A0D` | Dark room outer backdrop behind the CRT TV |
| `--tv-shell` | `#23252B` | Retro CRT TV molded plastic casing |
| `--tv-shell-edge` | `#343740` | Plastic bezel highlight / inner lip |
| `--emu-bezel` | `#9CA0AC` | Thin cool-grey emulator frame around the CRT glass (`ref3`) |
| `--crt-glass` | `#202024` | Primary dark CRT screen background |
| `--crt-surface` | `#2C2C32` | Input pill, keycaps, and user prompt bubble |
| `--crt-surface-border` | `#3E3E46` | Keycap top bevel / subtle divider |
| `--text-crt-primary` | `#ECECF0` | Primary CRT titles, prompts, and streamed LLM text |
| `--text-crt-muted` | `#8E8E96` | Secondary labels, disclaimers, and footers |
| `--accent-gold` | `#FFD303` | Active D-pad key highlight, blinking cursor, `press start` flash, active caption word |
| `--accent-mint` | `#3FFF8C` | Context pills, TV power LED, LLM streaming dot, outro CTA accent |

### 4 SNES Super Famicom Dot Accents
Used exclusively as the signature 4-dot emblem on the Title Screen and mini top badge:
- **Red:** `#D83B3B`
- **Yellow:** `#E5B82E`
- **Green:** `#38A852`
- **Blue:** `#4572D6`

### CRT TV & Screen Treatment
- **Hardware Shell:** Molded dark plastic CRT TV casing (`border-radius: 26px`) with subtle room vignette behind it, tiny `AV-1` corner mark on the TV chin, and a steady `#3FFF8C` power LED.
- **Subtle Authentic CRT Effect:**
  - Faint horizontal scanlines (`1px` dark line every `3px` at `~22%` opacity).
  - Light phosphor glow on bright glyphs (`text-shadow: 0 0 6px rgba(236, 236, 240, 0.16)`).
  - Soft inner glass corner vignette (`inset 0 0 46px rgba(0, 0, 0, 0.65)`) — **never** blur or curve the screen enough to hurt mobile readability.

---

## 3. Typography & Voice

### Font Pairing
1. **Inside CRT UI (`Silkscreen`):** `assets/fonts/Silkscreen-Regular.ttf` & `assets/fonts/Silkscreen-Bold.ttf`
   - Used for all Title Screen and Chat Screen UI, on-screen keyboard, and streamed LLM text (faithful to `ref3`'s crisp bitmap look).
2. **Outside CRT (`ModeSeven`):** `assets/fonts/modeseven.ttf`
   - Used for corner context pills, `ModeSeven` code/terminal metadata outside the TV, spoken-word captions, and outro CTA pill.
   - Fallback stack: `'ModeSeven', 'JetBrains Mono', monospace`.

### Hybrid Text Casing & Voice
- **All lowercase TIL voice** matching `@vulgofoobar` posts across titles, prompts, streamed answers, context pills, and captions (`til for snes`, `what can i help with?`, `press start`, `by @vulgofoobar`).
- Crisp, scannable retro UI labels (`select: about`, `til for snes ▾`, `AV-1`).

### Type Scale (`720 × 1280` Canvas / `555 × 416` CRT)
- **Title Screen Main (`ChatGPT` / `til`):** `60px` `Silkscreen`, `#ECECF0`.
- **Title Screen Sub (`for SNES`):** `26px` `Silkscreen`, `#C8C8D0`.
- **Title Screen Tagline / Prompt:** `13px–15px` `Silkscreen`.
- **Chat Header & Prompt:** `14px–17px` `Silkscreen`.
- **LLM Streamed Text (inside CRT):** `14px` `Silkscreen`, `line-height: 1.6`, `#ECECF0`.
- **On-Screen Keyboard Keys:** `12px` `Silkscreen`, lowercase.
- **Corner Context Pill:** `15px` `ModeSeven`, `#ECECF0` with `#3FFF8C` dot.
- **Outro CTA Pill:** `18px` `ModeSeven`.
- **Optional Spoken Captions (when VO is present):** `26px–28px` `ModeSeven`, `line-height: 1.3`, centered, active word `#FFD303`.

---

## 4. Screen Architecture & Component Grammar

1. **Top Context Pill (`top-left`, inside safe zone):**
   - `• til // <topic>` (`ModeSeven`, `#3FFF8C` indicator dot) paired with a compact 4-dot SNES badge (`top-right` inside `x <= 640`).
2. **Screen 1 — Title Screen (`0.0s–1.5s`, inside 4:3 CRT):**
   - Matches `crt_screen1.png` layout & centered stack: main title -> `for SNES` -> 4 SNES dots (Red, Yellow, Green, Blue) -> experiment subtitle -> `Press Start` -> footer (`By ...` / `Select: About`).
3. **Title -> Chat Transition (`~1.5s`):**
   - `Press Start` flashes `#FFD303` Gold -> quick CRT flicker/wipe straight into the Chat Screen (`crt_screen2.png`).
4. **Screen 2 — Chat Screen (inside 4:3 CRT):**
   - **Top Bar:** Model/app label (`▾`) on the left + pixel compose icon on the right.
   - **Idle + Typing State (`crt_screen2.png` -> `crt_screen3.png`):**
     - Center idle state: `What can I help with?` + disclaimer.
     - Input pill (`#2C2C32`) with `#FFD303` Gold cursor `|`, typed prompt text, and circular `↑` send button.
     - Docked SNES QWERTY keyboard (`1..0`, `q..p`, `a..l '`, `z..m , . ?`, `! - [space] [bksp] [↑]`). Active D-pad selected key lights up solid **`#FFD303` Gold** with `#141418` dark text as each character is typed, then highlights `↑` on submit.
   - **Submitted / Streaming State (`crt_screen4.png`):**
     - **On-screen keyboard dismisses after submit**, expanding the chat viewport above the bottom `Ask anything` input pill.
     - Right-aligned prompt bubble (`#2C2C32`) followed by **text-only slow LLM streaming** with a blinking `#3FFF8C` Mint block cursor and authentic SNES graphics step delay.
5. **Outro — CRT Power-Off Collapse (`8.5s–10.0s`):**
   - Screen collapses vertically into a bright horizontal line, shrinks to a center phosphor dot, and goes dark (`#101013`), revealing/highlighting the outer **`follow @vulgofoobar`** CTA pill (`ModeSeven`, `#3FFF8C` dot & border, `#FFD303` handle) in the bottom safe zone.

---

## 5. Motion & Pacing (`24fps`)

- **Title Hook (`0.0s–1.5s`):** Instant CRT display, `Press Start` blinks `#FFD303` Gold before transition.
- **Idle -> Prompt Typing (`1.5s–4.2s`):** Brief idle chat state (`crt_screen2`), then D-pad key hops across the docked QWERTY keyboard lighting each key `#FFD303` Gold as the prompt types into the input pill, followed by `↑` submit.
- **Slow Console-Era LLM Streaming (`4.2s–8.5s`):**
  - Keyboard hides (`crt_screen4`). Brief blinking-cursor think pause, then stepped, chunky SNES-cadence text blitting (`~8Hz` console redraw ticks with micro-pauses on punctuation) so it feels like a 16-bit console rendering an LLM response.
- **Outro (`8.5s–10.0s`):** Snappy `0.28s` CRT vertical power-off collapse + outer CTA pill pop.

---

## 6. Captions, Voiceover & Sound Design

### Captions
- **Music-only shorts (no VO):** Leave the bottom caption zone clean during the body so viewers read inside the CRT; show only the `follow @vulgofoobar` CTA pill at the outro.
- **Voiceover shorts (when VO is present):** Word-by-word active highlight, all lowercase, `ModeSeven`, centered above the `280px` bottom safe margin (`rgba(236, 236, 240, 0.58)` upcoming, `#FFD303` active word, `3–5` words per block).

### Audio & SFX
- **Music Bed:** `assets/audio/6-9-2015 - 2.mp3` (Skye Ash, `SKYETUNES 2015`) mixed at **`-6dB`** (`data-volume="0.50"`) for standalone music-only shorts (or **`-22dB`** when voiceover is present), with `0.25s` fade-in and `1.2s` fade-out across the outro.
- **Optional SNES SFX Palette (when VO/SFX edit is chosen):** CRT power-on click, Press Start confirm chime, D-pad typing ticks, console text-stream blips, CRT power-off zap.
