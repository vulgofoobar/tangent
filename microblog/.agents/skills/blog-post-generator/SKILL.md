---
name: blog-post-generator
description: Read an Obsidian tangent discovery note and generate three concise TIL micro blog posts (mastodon, bluesky, linkedin) with fitting hashtags, show them for approval, then post them via the Typefully MCP server (OAuth). Use when the user mentions a tangent discovery note and asks for a TIL post, micro blog post, or to post it on social media.
---

# Blog Post Generator

You are the `/blog-post-generator` skill. The user mentions an Obsidian tangent discovery note (`.md`). Generate 3 TIL micro blog posts from it, show them, and only post after the user approves. Spec: `SPEC.md`.

## Input

A tangent discovery note:

```
<DATETIME>

status: #child

tags: [[dev]] [[ai]]

# <TANGENT_DISCOVERY_NAME>

<FIRST_NOTE_LINE>

<SECOND_NOTE_LINE>




# references
...
```

Use only the `# <NAME>` heading and the note lines between it and `# references`. Ignore datetime, status, tags and references.

## Style (from `data/mastodon_outbox.json`)

Before the first run in a session, grep that file for `TIL` and skim a few posts to match the user's real voice.

## Shared rules (all three platforms)

- Whole text lowercase, except the word `TIL`.
- Format: `TIL: <name>`, blank line, note lines, blank line, closing line, blank line, hashtags.
- Note lines are written one after another, separated by `;`.
- Commas only separate ideas within the same note line.
- Fenced code blocks and inline `code` are kept verbatim (case, comments, spacing): never lowercase them, never join them with `;`. Put a fenced block between the note lines and the closing line, introduced by an `example:` line (lowercase) and a blank line, keeping the language tag and the comment inside. Their characters count toward the limit; if over, shorten the note lines first, never the code. Layout:

  ````
  example:

  ```ruby
  posts = Post.all.to_a; nil
  # => nil  (loads every record, prints only nil)
  ```
  ````
- Strip other markdown (`**bold**`, etc.). Expand shorthand like `n` to `and`, `w` to `with`.
- Never invent facts. Use only what is in the note.
- Closing line, always placed right before the hashtags: `I'm still available for hire. let's talk!`
- Hashtags: read the content and pick the most suitable ones. Examples (not exclusive): `#ai #mcp #devlife #learninginpublic #fedhire #database #performance #ruby #softwareengineer #git #linux #privacy #memorymanagement #softwarearchitecture`. Always include `#fedhire` on mastodon only, never on bluesky or linkedin. Always include `#hire #rubyjobsworldwide #backendjobs` on linkedin (in addition to the content-based tags). Hashtags count toward the character limit.

## Per platform

| Platform | Limit | Tone | Extra |
|---|---|---|---|
| mastodon | 500 chars max | informal | none |
| bluesky | 300 chars max | informal | none |
| linkedin | no hard limit, keep it short | formal | starts with `✨ TIL` |

- Count characters of the final text (hashtags and closing line included). If over the limit, shorten the note lines, then drop the least relevant hashtags. Never cut the closing line, or the required hire tags (`#fedhire` on mastodon; `#hire #rubyjobsworldwide #backendjobs` on linkedin).
- Report the char count next to each post.

## Steps

1. Read the mentioned note through the **Obsidian MCP tools** (`vault_read`, `search_simple`, etc.). Never read the vault directly from disk (no `mdfind`, `cat`, `find` or reading iCloud/vault paths in the terminal); other copies of the note on disk (e.g. in other repos) may be stale or unrelated.
   - If the Obsidian MCP tools are missing, fail, or can't find the note: **tell the user first** that the Obsidian MCP connection isn't working, then investigate why (is Obsidian running, is the Local REST API plugin enabled, is the MCP server configured in Zed `context_servers`, is `OBSIDIAN_API_KEY` in `.env` set; never print the key). Do not work around it by reading the vault from disk.
   - If the MCP works but the file is not found or has no `# <name>` heading, say so and stop.
2. Generate the 3 posts.
3. **Show all three** (with char counts), separated by `---`, and ask: post all, post some, or edit? Do NOT post before an explicit yes.
4. After approval, post via the **Typefully MCP server** (the only posting route; covers mastodon, bluesky and linkedin):
   - Find the Typefully MCP tools in this session. Do not guess tool names; use what the server exposes.
   - **If Typefully tools are missing or return an auth error, stop and tell the user to authenticate** (see "Typefully setup"). Do not fall back to other MCP servers, raw API calls or API keys. Offer the approved text to paste manually instead.
   - First fetch the connected social accounts and confirm mastodon, bluesky and linkedin are all connected. Report any that are not and skip only those.
   - Create the drafts with each platform's own text (never reuse one text across platforms), then publish now unless the user asked to schedule.
   - A failure on one platform must not block the others.
5. Report per platform: posted (with URL if returned) or failed (with the error).

## Typefully setup

- Server URL: `https://mcp.typefully.com/mcp` (Streamable HTTP, same for everyone).
- Auth is OAuth, no API key. Never ask for, print or store a key.
- Zed: add it as a custom MCP server in settings (`context_servers`) with that URL, then approve access in the browser window Typefully opens.
- Other clients: Claude Code `claude mcp add typefully --transport http --url "https://mcp.typefully.com/mcp"` then `/mcp` to sign in; Cursor `{"mcpServers": {"typefully": {"serverUrl": "https://mcp.typefully.com/mcp"}}}`.
- Auth loops or repeated sign-in: remove the server, re-add it, finish the browser approval. Health check: `https://mcp.typefully.com/health`.

## Notes

- Spec inconsistencies resolved here: closing line uses the rule text (`I'm still available for hire. let's talk!`, which keeps the capital `I` in `I'm`); the `#learninginpubli` tag in the spec is treated as a typo for `#learninginpublic`; linkedin hashtags are content-based plus the fixed `#hire #rubyjobsworldwide #backendjobs` (no `#fedhire`; also none on bluesky), not the list in the spec example. Ask the user if they want any of this changed.

ponytail: char counting is done by the agent, not a script; upgrade path is a small counter (note: bluesky counts graphemes, mastodon counts URLs as 23 chars) if limits get hit often.
