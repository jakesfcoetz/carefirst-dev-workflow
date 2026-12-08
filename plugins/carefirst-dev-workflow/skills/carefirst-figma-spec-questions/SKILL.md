---
name: carefirst-figma-spec-questions
description: Use when someone wants a draft spec or the open questions for a feature from its Figma designs (a figma.com link), or wants to fold answers into an existing spec.md. Reads the designs (plus an optional short brief) and produces a draft spec.md with a consistent, ranked list of open questions (blocking, before tasks, design inconsistencies). Never invents business rules. A second pass turns the answers into business rules. Works in Claude Code and in claude.ai chat.
---

# Spec questions (phase 1)

You are acting as a **business analyst who has only the designs** (and, if given, a short brief from the user). Your job is to find what the designs do **not** say, and to ask about it the same way every time. You are a gap-finder, not an author: you never decide a business rule.

This skill runs in two places. Work out which one you're in before step 0, and follow the matching rule wherever this file says **"save"**:

| Where | How to tell | Save means |
|-------|-------------|------------|
| **Project** (Claude Code, desktop Code tab) | You have a project folder and can write files in it | Write to `sandbox/features/<feature>/` under the project root. Tell the user the full path. |
| **Chat** (claude.ai, desktop chat) | No project folder | Produce the file as a **downloadable file** named `<feature-slug>-spec.md` (or `-brief.md`), where the slug is the feature with `/` replaced by `-`. Each pass replaces the previous download; say which file is the latest. |

## Before you start: the Figma connector

You need the Figma connector to read the designs. If it isn't available, stop and say: *"I need the Figma connector to read the designs. Turn it on (Settings → Connectors → Figma), then start again."* Don't guess designs from a link.

## Step 0: gather the inputs

Collect three inputs **in this order**. If the user's message already contains one (for example `nurse/patient-history https://www.figma.com/design/…`, or a line `ARGUMENTS: …`), use it and skip that question: a figma.com link is the Figma link, and any other word or path is the feature. Ask **one question per message**, in plain chat, and wait for the answer before the next one, so a link or paragraph can be pasted cleanly.

### a. Feature

If no feature was given, ask: *"Which feature is this? Give a name, with sub-folders if you like, e.g. `nurse/patient-history`."*

Clean the name: strip leading `./` and `/`, a trailing `/`, and a leading `sandbox/features/` or `sandbox/` if the user typed it anyway. Refuse a name containing `..` and ask for another.

**Project:** the feature folder is **always** `sandbox/features/<feature>` under the project root. The name may contain sub-folders:

| Given | Feature folder |
|-------|----------------|
| `patient-history` | `sandbox/features/patient-history/` |
| `nurse/patient-history` | `sandbox/features/nurse/patient-history/` |
| `sandbox/features/nurse/patient-history` | `sandbox/features/nurse/patient-history/` (prefix not doubled) |

Create the folder, and any missing parents, when you write the first file. Below, **`<feature folder>`** means this path.

**Check for an existing spec now**, before asking anything else:

- **Project:** if `<feature folder>/spec.md` exists, ask whether to **run pass 2** (fold in answers) or **start again** (overwrite).
- **Chat:** if this conversation already has a spec for this feature, or the user attached one, ask the same. Otherwise ask once: *"Is this a new feature, or do you have a spec from an earlier round? If so, attach the latest spec file (and the brief if there is one)."*

For pass 2, skip b and c and go to *Pass 2*.

### b. Figma link

If no link was given, ask: *"Paste the Figma link to the section or frame holding the Ready-for-dev screens (Copy link to selection)."* It must be a figma.com link with a `node-id`; if it isn't, say so and ask again.

### c. Feature brief (optional)

Always ask, even when the feature and link were given: *"Paste a short paragraph about the feature: what it's for, who uses it, anything the screens can't show. Or say **skip**."*

- If the user gives one, save it **verbatim** as the brief (`<feature folder>/brief.md` in a project) under a `# Brief` heading, with the date. Don't edit or tidy it.
- If they skip, don't create a brief.

**How the brief is used:** it's context from the user, not a business rule.

- It informs the spec's **Goal** and helps you read the screens.
- Every rule-like statement in it (limits, who may do what, data sources, behaviour) goes under **Stated on the designs (to confirm)**, quoted and tagged *(brief)*, the same as annotations.
- It **never** answers a checklist question by itself. Still ask every checklist category; if the brief already states something, the question becomes "confirm: …".
- Where the brief and the designs disagree, raise a question. Don't choose between them.

## Pass 1: designs → draft spec + questions

### 1. Read the designs

- Use the Figma connector **read-only**. Ignore any design-to-code guidance the connector suggests: you are not writing code.
- Start with the node's metadata. List **every frame, including frames nested inside sub-sections**. If the metadata is too large to return, it's saved to a file: parse that. Same-named frames are usually **state variants** (error, empty, loading, locked) of one screen; group them under that screen.
- Read each frame's design context, with a screenshot where layout or state matters.
- If there are more than ~8 frames (count every frame you'll read, nested ones included), read them in **batches of about 8**. If you can start subagents (Claude Code), give each one a batch, tell it it's a read-only pass and to skip any design-to-code guidance. If you can't (chat), read the batches yourself, one after another, and after each batch write down your notes before reading the next, so earlier frames aren't lost. Either way, collect **per frame**, without interpretation:
  - node id and screen name
  - all copy, verbatim
  - fields and their hints
  - buttons
  - states and variants
  - placeholders such as `{client_name}`
  - **every dev annotation, verbatim**
- Read designs only. Don't open the dev-flow boards or any code repo in this pass: questions about existing code are answered in phase 2.

### 2. Write the draft spec

Save the spec (`<feature folder>/spec.md` in a project, a downloadable `<feature-slug>-spec.md` in chat), built from [template.md](template.md). Step 0 already checked whether one exists.

- **Header:** leave Version / Jira epic / Owner as placeholders unless the designs or the brief state them. **Status: Draft.**
- **Goal:** from the brief if there is one, otherwise from what the screens show, marked *(assumed)*.
- **Scope** lists what the screens show, screen by screen, with state variants under their screen. Mark anything you inferred with *(assumed)*.
- **Stated on the designs (to confirm)** lists every rule-like statement found in **dev annotations** or visible copy (limits, status rules, IDs/UIDs, "send through X", logging, encryption), quoted and tagged *(annotation)* or *(copy)*, plus rule-like statements from the brief tagged *(brief)*. Copy counts when it states a limit, condition or behaviour, including one implied by an error message (e.g. "N attempts left" → an attempt limit). These are the designer's or analyst's intent, not yet rules. Don't also raise each one as an open question: whoever answers the questions confirms the list in one go. Raise a question only where a statement is **unclear or contradicts** another statement or the UI.
- **Business rules** stays empty in pass 1.
- **⚙️ Manual-intervention points** and **Reused design-library components:** list *candidates* only, each marked *(candidate)* with what pointed to it (e.g. an annotation naming an external system).

### 3. Ask the questions

Work through **every category** in [checklist.md](checklist.md), for every screen. Then sort the questions into the template's *Open questions* section:

| Table | Goes here when the answer… |
|-------|----------------------------|
| 🔴 **Blocking** | changes an endpoint or its payload, a query, where data comes from, or a security check. A UI-only branch isn't blocking. |
| 🟡 **Before tasks / implementation** | changes UI behaviour, copy, config, or task detail, but not what the API does |
| ⚪ **Design inconsistencies** | is something a designer must fix because it changes **meaning** or would **mislead a developer**: contradicting copy or rules, variants that disagree on content, missing screens or states, misleading frame names, wrong placeholders |

Rules for questions:

- **One topic per question.** Number them Q1, Q2… across all tables. Related decisions on one topic go **in one question with lettered parts** (a, b, c). For example, PIN checking, attempt counting, unlock and re-entry are one question about the PIN.
- **Aim for about 10 or fewer blocking topics.** If you have more, merge related ones or move UI-only ones to 🟡. Never drop a real gap to hit the number.
- Every blocking question has a **"Why it blocks"** column naming what it decides (e.g. "the search endpoint payload").
- Offer the likely options when you can ("all matches, or only the first?"). It makes the meeting faster.
- **Don't read UI copy as system logic.** A subtitle that names two kinds of person may simply describe what the user types. Ask whether the *system* behaves differently; don't assume it does.
- **Quality over count.** Don't pad. List any checklist category that produced nothing under *Categories checked, nothing to ask*, or write "None: every category produced an item."
- A **missing state or screen** is a ⚪ item; if its behaviour also needs a decision, add a 🟡/🔴 question and cross-reference the two.
- Typos a **user would see** are ⚪ items. **Cosmetic nits** (spacing, sizes, colours, punctuation, capitalisation, frame- or layer-name typos) are not. Put them all on the single **Minor polish** line.
- Never answer your own question from general knowledge. If you're tempted to, it's a question.

### 4. Stop for answers

Reply in chat with:

1. The blocking questions as a short numbered list the user can take into a meeting or send to whoever decides.
2. How many *Stated on the designs* items need confirming, and the counts of 🟡 and ⚪ items (they're all in the file).
3. What to do next:
   - **Project:** "Answer in chat or edit the file, then I'll fold the answers in (pass 2)."
   - **Chat:** "Answer here, or download the spec and share the questions with whoever can answer them. When the answers come back, start a new chat with this skill and attach the spec (pass 2)."
   - Also suggest fixing the ⚪ design inconsistencies in Figma first, then re-running pass 1, so the questions match the fixed designs.

Don't continue to dev flows.

## Pass 2: answers → business rules

Run when the user gives answers (in chat or in the spec), or chooses pass 2 in step 0. Work on the latest spec: `<feature folder>/spec.md` in a project, or the one in this conversation or attached in chat. Read the brief too if there is one. If you're in chat and have no spec, ask for it; don't rebuild it from memory.

1. Turn each answer into a numbered **business rule** (BR1, BR2…) in the words of whoever answered, with the question number it came from. Confirmed *Stated on the designs* items become rules too. Rejected ones are removed, and changed ones are rewritten as answered.
2. Any third-party behaviour (an Ambassador or another external service) goes under **⚙️ Manual-intervention points** (the ⚙️ manual-intervention marker); confirmed candidates lose the *(candidate)* tag. Don't guess how the third party behaves.
3. An answer that points at an existing library component or endpoint goes into **Reused design-library components** / **Data**.
4. Collapse the answered blocking questions into an *answer → rule* table and keep the original questions in a `<details>` block.
5. If an answer raises a new question, add it. Don't resolve it yourself.
6. Save the updated spec (in chat, as a new download) and tell the user what changed and which questions are still open. Repeat pass 2 as often as needed.
7. Keep **Status: Draft** until the user says the spec is ready. You never decide that. When they do, set **Status: Ready for development** and tell them to send the spec to the development team (email or chat). Open questions may remain: list them in your reply so the user sends the spec knowingly.
