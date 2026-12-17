# ai based bot organizer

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

