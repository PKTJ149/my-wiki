

**Owner:** PK  
**Last updated:** 12-06-2026  
**Status:** Designed — pending full automation setup

---

## What This Flow Does

Every time PK types `session end` in any Claude desktop AI (Claude, Cowork, Claude Code), the AI must automatically save the conversation as a markdown file into a specific folder on the local machine.

---

## Trigger

```
session end
```

Typed by PK in any Claude desktop AI — no confirmation needed, execute immediately.

---

## Save Location

```
/Users/martinfranck/Documents/My-vault/PK-Wiki/00_inbox/
```

---

## Filename Format

```
session_[topic]_dd-mm-yyyy_[1].md
```

**Rules:**

- `[topic]` = identified from conversation content
- `dd-mm-yyyy` = date of the **latest update** (not creation date)
- `[1]` = file version number, increments when file exceeds size limit
- Use `-` not `/` in date (macOS does not allow `/` in filenames)

**Example:**

```
session_cowork-fundamental_12-06-2026_[1].md
session_cowork-fundamental_12-06-2026_[2].md
```

---

## Decision Logic

```
"session end" typed
│
├── Does a file with this topic exist in 00_inbox?
│   │
│   ├── NO → Create new file [1]
│   │
│   └── YES → Check character count of existing file
│               │
│               ├── Under 150,000 chars → Append new content only
│               │                         (from last "session end" until now)
│               │                         Update date in filename
│               │
│               └── Over 150,000 chars → Create new file [2], [3]...
│
└── Save to /Users/martinfranck/Documents/My-vault/PK-Wiki/00_inbox/
```

---

## File Structure (inside each .md file)

```markdown
# Session: [topic]
**Last updated:** dd-mm-yyyy

## Summary
- Bullet 1
- Bullet 2
- Bullet 3
- Bullet 4
- Bullet 5

## Full Transcript
[Complete conversation from beginning — or only the new part if appending]
```

---

## Key Rules

|Rule|Detail|
|---|---|
|Never save from scratch if file exists|Append only the new part since last `session end`|
|Never create new file if under limit|Only split at 150,000 characters|
|Always use Filesystem extension to write|Never just display content in chat|
|Every AI follows this|Claude, Cowork, Claude Code — all the same logic|
|New chat = new topic|If PK starts a new chat, it is always a different topic|
|Confirmation reply|After saving, reply only: `✅ Session saved: [filename]`|

---

## Size Limit

**150,000 characters per file**  
Safe threshold for AI reading without hallucination or memory loss.  
When a file reaches this limit, continue in a new file with incremented version number.

---

## Current Status

|Step|Status|
|---|---|
|Flow designed|✅ Done|
|System prompt written|✅ Done|
|System prompt added to Cowork|✅ Done|
|Filesystem extension connected|✅ Done|
|Automation fully working|⏳ In progress — being tested|

---

## Known Issue

System prompt alone is not enough to trigger automatic file saving in Cowork.  
Full automation may require a dedicated Workflow or Automation setup inside Cowork.  
**Next step:** Investigate Cowork Workflows/Automations panel.