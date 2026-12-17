# ai based micro blog posts generator

I need a skill named `/blog-post-generator` where I can mention an obsidian tangent discovery note file and from that the bot read its content then it create 3 separated and concise TIL micro blog posts. one for mastodon, one for bluesky and one for linkedin format. show me each output before anything. after that by using mcp servers post it on each social media (mastodon, bluesky and linkedin).

### 2.1 hashtags

for a blog post, read the content and include the most suitable tags. consider those in characters count as the tags also counts as characters. tags include (but not limited to):

`#ai`, `#mcp`, `#devlife`, `#learninginpublic`, `#fedhire`, `#database`, `#performance`, `#ruby`, `#softwareengineer`, `#git`, `#linux`, `#privacy`, `#memorymanagement` and `#softwarearchitecture`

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

for reference, I've exported my outbox data from mastodon at `data/`. you can look at it and see what my "TIL" writing style looks like.
