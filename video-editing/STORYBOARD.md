# Storyboard

> Timestamped scene-by-scene visual and audio plan following [BRAND_SYSTEM.md](brand/BRAND_SYSTEM.md) (`9:16`, `720×1280`, `24fps`, `10.0s`, SNES CRT emulator style).

| Time | Scene | Visual / Motion (Inside 4:3 CRT + Outer Stage) | Audio / VO | Captions | SFX / Music |
|------|-------|-----------------------------------------------|------------|----------|-------------|
| `0:00–0:01.5` | **Title Screen (`crt_screen1`)** | `ChatGPT / for SNES` title screen with 4 SNES dots, `An unofficial experiment`, `Not made or endorsed by OpenAI`, `Press Start` flashes `#FFD303` Gold before cut, `By Benj Edwards, 2026` / `Select: About` | Music only (no VO) | None (Q7 = B) | `assets/audio/6-9-2015 - 2.mp3` (`0:00`, `-6dB` / `0.50` gain, `0.25s` fade-in) |
| `0:01.5–0:02.0` | **Idle Chat (`crt_screen2`)** | Chat Screen (`ChatGPT for SNES ▾`), `What can I help with?`, `ChatGPT for SNES can make mistakes.`, docked SNES QWERTY keyboard visible | Music only | None | Continues (`-6dB`) |
| `0:02.0–0:04.2` | **Prompt Typing (`crt_screen3`)** | SNES keyboard hops `#FFD303` Gold key-by-key typing `whats peers?` into input pill, send button (`↑`) lights up and highlights on submit | Music only | None | Continues (`-6dB`) |
| `0:04.2–0:08.5` | **Slow LLM Stream (`crt_screen4`)** | Keyboard dismisses; user bubble `whats peers?` appears; bottom `Ask anything` pill drops to base; slow choppy SNES-delay LLM stream prints `people connected to the same torrent. peers = leech + seed. leech: downloading. seed: uploading.` | Music only | None | Continues (`-6dB`) |
| `0:08.5–0:10.0` | **CRT Power-Off Outro** | Horizontal white beam collapse -> center dot vanishes -> outer `follow @vulgofoobar` CTA pill pops in | Music only | Outro CTA pill only | `1.2s` music fade-out across outro |
