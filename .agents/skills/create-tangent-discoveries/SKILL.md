---
name: create-tangent-discoveries
description: Read an Obsidian learning note file, extract each tangent discovery block, and write separate concise tangent discovery notes (one file per discovery) following the spec in docs/specs.md.
---

# Create Tangent Discoveries

You are the `/create-tangent-discoveries` skill. The user mentions an Obsidian learning note file (`.md`). Read it, extract each tangent discovery block, and write one new tangent discovery note file per discovery.

## Input format (learning note)

Each tangent discovery block looks like:

```
see <TANGENT_DISCOVERY_NAME>
[[<FOO_TAG>]] [[<ANOTHER_TAG>]]
<FIRST_NOTE_LINE>
<SECOND_NOTE_LINE>
...
```

Example:

```
see what's the code to create an mcp server w mcp sdk?
[[dev]] [[ai]]
from mcp.server.fastmcp import FastMCP
**mcp** = FastMCP("DocumentMCP", log_leve="ERROR")
```

## Output format (tangent discovery note)

```
<TODAY_DATETIME>

status: #child

tags: [[<FOO_TAG>]] [[<ANOTHER_TAG>]]

# <TANGENT_DISCOVERY_NAME>

<FIRST_NOTE_LINE>

<SECOND_NOTE_LINE>





# references

- [[<LEARNING_NOTE_NAME>]]
- [[<TANGENT_DISCOVERY_1>]]
- [[<TANGENT_DISCOVERY_2>]]
...
```

Example output:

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

- [[<LEARNING_NOTE_NAME>]]
- [[what's mcp and what it stands for?]]
- [[another tangent discovery]]
...
```

## Rules

- Keep markdown formatting (bold, italic, strikethrough, inline code, code snippets).
- Remove the `see` line and tags from the body; keep only the discovery name as the `#` heading.
- `<TODAY_DATETIME>` = current date/time in `YYYY-MM-DD HH:MM` format.
- Status is always `#child`.
- File name: same as the discovery name after `see ` on the learning note, with `.md` extension (e.g. `what's the code to create an mcp server w mcp sdk?.md`). Do not slugify.
- Leave exactly 4 blank lines between the last `<SECOND_NOTE_LINE>` content and `# references`.
- Write a `# references` section at the end of each tangent discovery note containing:
  - A link back to the source learning note: `- [[<LEARNING_NOTE_NAME>]]`
  - Links to ALL other tangent discoveries from the same learning note (cross-references)
- Write each discovery to its own file in the same directory as the source note.
- **Important:** After writing each tangent discovery note, edit the original learning note so that discovery's block becomes only:
  `see [[<TANGENT_DISCOVERY_NAME>]]`
  (remove the tags line and all note lines, leaving only the hyperlink reference).
- **Blank line between each `see [[...]]` reference** in the updated learning note.
- **Preserve other content** in the learning note (e.g., `# references` section, other headlines like `## defining prompts`, etc.).
- Ensure 4 blank lines before the next section (like `# references`) in the learning note.

## Steps

1. Read the mentioned `.md` file.
2. Split into discovery blocks. A new block starts at a line beginning with `see `.
3. For each block: parse the discovery name (after `see `), tags (`[[...]]` lines), and note lines (everything after tags until next `see ` or EOF).
4. Collect all discovery names from the learning note.
5. For each discovery, render the output template with today's datetime, including the `# references` section with:
   - `- [[<LEARNING_NOTE_NAME>]]`
   - All other tangent discoveries from the same learning note
6. Write one file per discovery.
7. Edit the original learning note: replace each discovery block with just `see [[<TANGENT_DISCOVERY_NAME>]]` with a blank line between each.
8. Ensure 4 blank lines before the next section (like `# references`) in the learning note.
9. Output: list how many and which tangent discovery notes were created.

ponytail: parsing is regex/split-based, not AI-driven; upgrade path is to swap in an LLM call for fuzzy block detection.
