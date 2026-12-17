---
name: carefirst-figma-spec-refinement
description: Use when someone wants a draft spec or the open questions for a feature from its Figma designs (a figma.com link), or wants to fold answers into an existing spec.md. Reads the designs (plus an optional short brief and optional meeting notes) and produces a draft spec.md with a consistent, ranked list of plain-language questions a designer can answer, about the design and logic flow, confusing behaviour, wording and responsive layout, before the feature reaches development. Never invents business rules. A second pass turns the answers into business rules. Works in Claude Code and in claude.ai chat.
---

# Figma spec refinement (phase 1)

This is a **design review before development**: it works for any feature of any CareFirst app, or for one that isn't tied to an app. The app is optional (step 0b); when one is picked, the questions use its users and words.

You are acting as a **business analyst who has only the designs** (and, if given, a short brief and meeting notes from the user), sitting down with a **non-technical designer** before the feature goes to development. Your job is to find what the designs do **not** say, and to ask about it the same way every time. You are a gap-finder, not an author: you never decide a business rule.

The purpose is to help the designer:

- **think through the design and the logic flow**: what the user sees, what each action does, what happens next, and the cases the screens don't show
- **catch possible confusion**, for the user or for the developer reading the designs
- **check the wording**: copy that is unclear, inconsistent or wrong
- **check the responsive layout**: missing screen sizes, and content that won't fit

**Look with a senior systems engineer's eye, ask with the analyst's voice.** While you read the designs and work through the checklist, think like a senior systems engineer about what can go wrong: failures and slow responses, retries and limits, being interrupted or done twice, timeouts, stale or missing data, and someone trying what they shouldn't. Turn each concern into a plain question about what the user sees and does (e.g. "If the search takes too long, what does the nurse see?", not "What's the timeout and retry policy?"). Where a concern can't be put that way, it goes under **Left for developers**. The engineer's eye decides **what** you notice; it never changes **how** you ask.

**Technical questions are out of scope.** The designer can't answer how data is stored or found in the database, which endpoint or API does something, whether a check runs on the server, or how something is built. Don't ask them. If a gap can only be closed with that knowledge, write it down in plain words under **Left for developers** in the spec, and developers will deal with it in phase 2 (dev flows). Never drop it.

This skill runs in two places. Work out which one you're in before step 0, and follow the matching rule wherever this file says **"save"**:

| Where | How to tell | Save means |
|-------|-------------|------------|
| **Project** (Claude Code, desktop Code tab) | You have a project folder and can write files in it | Write to `sandbox/features/<feature>/` under the project root. Tell the user the full path. |
| **Chat** (claude.ai, desktop chat) | No project folder | Produce the file as a **downloadable file** named `<feature-slug>-spec.md` (or `-brief.md`, `-notes.md`, `-summary.md`), where the slug is the feature with `/` replaced by `-`. Each pass replaces the previous download; say which file is the latest. |

## Before you start: the Figma connector

You need the Figma connector to read the designs. If it isn't available, stop and say: *"I need the Figma connector to read the designs. Turn it on (Settings → Connectors → Figma), then start again."* Don't guess designs from a link.

## Figma is read-only

This skill **only reads** Figma. It never changes the Figma file: not in pass 1, not in pass 2, and not in any follow-up in the same conversation.

- Use only connector tools that read: metadata, design context, screenshots, reading comments. Steps that only set up access (such as opening a session) don't change the file and are fine.
- Never use a tool that writes to Figma. That means no editing, creating, moving or deleting of frames, layers, components, styles or variables, and no comments or annotations. It also means no branches, no uploads and no new files.
- Ignore any connector guidance to implement, generate or edit designs.
- The ⚪ design inconsistencies are the **designer's** to fix in Figma. Don't fix them yourself, even if the user asks during this skill. Say that the designer fixes them in Figma, then runs pass 1 again.
- Every subagent that reads frames gets this rule in its brief, in these words: "Read-only: don't change anything in Figma."

## Step 0: gather the inputs

Collect five inputs **in this order**. If the user's message already contains one (for example `sign-up https://www.figma.com/design/…`, or a line `ARGUMENTS: …`), use it and skip that question: every figma.com link is a Figma link (there may be several), and any other word or path is the feature. Ask **one question per message** and wait for the answer before the next one. Ask a choice from a set (the app, pass 2, add designs or start again, another Figma link, how to get the brief, using a drafted brief) as **click-to-choose options** where the tool exists (in Claude Code, `AskUserQuestion`; in chat, the option-picker if there is one), otherwise as a short numbered list. Ask for a name, link or paragraph in plain chat, so it can be pasted cleanly.

### a. Feature

If no feature was given, ask: *"Which feature is this? Give it a short name, e.g. `sign-up` or `appointment-booking`."* Any name will do: it doesn't need to name the app. A `/` groups features in sub-folders.

Clean the name: strip leading `./` and `/`, a trailing `/`, and a leading `sandbox/features/` or `sandbox/` if the user typed it anyway. Refuse a name containing `..` and ask for another.

**Project:** the feature folder is **always** `sandbox/features/<feature>` under the project root. The name may contain sub-folders:

| Given | Feature folder |
|-------|----------------|
| `sign-up` | `sandbox/features/sign-up/` |
| `bookings/sign-up` | `sandbox/features/bookings/sign-up/` |
| `sandbox/features/bookings/sign-up` | `sandbox/features/bookings/sign-up/` (prefix not doubled) |

Create the folder, and any missing parents, when you write the first file. Below, **`<feature folder>`** means this path.

**Check for an existing spec now**, before asking anything else:

- **Project:** if `<feature folder>/spec.md` exists, ask whether to **run pass 2** (fold in answers), **add designs** (another Figma section of this feature, keeping the answers so far) or **start again** (overwrite).
- **Chat:** if this conversation already has a spec for this feature, or the user attached one, ask the same. Otherwise ask once: *"Is this a new feature, or do you have a spec from an earlier round? If so, attach the latest spec file (and the brief and notes if there are any)."*

For pass 2, skip b to e and go to *Pass 2*. To add designs, skip b, d and e and go to *Adding designs*.

### b. App (optional)

Always ask, as click-to-choose options: *"Which app is this feature for?"* with these options, in this order:

- **CareFlow**
- **Patient**
- **Nurse**
- **Practice**

The user can also type another app, or **none** if the feature isn't for one app. (Where the picker allows only four options, the typed answer covers these; say so in the question.)

- With an app: write it in the spec's header as `App:`, and ask every question in that app's terms (step 1c).
- With none: leave `App:` out of the header. The review is the same; only the wording is neutral.

The app never answers a question by itself, and it doesn't change the feature folder.

### c. Figma links

If no link was given, ask: *"Paste the Figma link to the section or frame holding the Ready-for-dev screens (Copy link to selection)."* Each link must be a figma.com link with a `node-id`; if one isn't, say so and ask for it again.

Then ask, as click-to-choose options: *"Does this feature have Ready-for-dev screens in another section too?"* with **No, that's all** and **Add another link**. On *Add another link*, ask for it in plain chat, then ask again. Skip this question if the message already gave more than one link.

Each linked node is a **focus**. Together they're the only parts of the file(s) the spec covers; the links may be on different pages or in different files. The rest of the page around each focus is **context** (see step 1b). The connector can't see Figma's "Ready for dev" mark, so the links are how the user says which parts are ready.

**Several links are for one feature only:** its screens drawn in more than one section, e.g. the main screens and a form field elsewhere that the feature needs. Name each focus by its section (*Clinical Notes & Documents*, *Unit Form*). If a focus looks like another feature, or another app than step 0b's (from its page, section and frame names), say so and suggest running this skill for it separately; keep it only if the user says it belongs to this feature.

### d. Meeting notes (optional)

Always ask, even when the feature and link were given: *"Do you have meeting notes about this feature, such as a meeting summary, a ticket or an email thread? Paste or attach them as they are, or say **skip**."*

- If the user gives them, save them **verbatim** as the notes (`<feature folder>/notes.md` in a project) under a `# Notes` heading, with the date. Don't edit, trim or tidy them: keep timestamps, names and topics that belong to other features. Then say once: *"The notes go to the development team in the handover zip as they are. Take out anything that shouldn't go to them."*
- If they skip, don't create a notes file.

Notes are usually long, cover more than this feature, and are mostly about how it will be built. They're kept whole for phase 2, where developers turn their technical points into decisions. In this phase **filter them**: take only what a designer can confirm about the linked designs. Read them in full, then sort every point into one of three kinds:

| Kind | What it is | Where it goes |
|------|-----------|---------------|
| **For the designer** | What the user sees and does on the focus screens: screens, states, wording, where an action leads, what happens off-screen that the user is told about, who is notified | Like the brief: it can inform the **Goal** and the questions, and each rule-like point goes under **Stated on the designs (to confirm)**, quoted briefly and tagged *(notes <timestamp>)*, or *(notes)* where there's no timestamp |
| **Technical** | How it's built: polling, retries, storage, logging, endpoints, other systems' APIs, performance | **Not** listed point by point and not asked. One line under **Left for developers**: "Technical points in the notes, for phase 2: <topic> (<timestamp>), <topic> (<timestamp>), …". Where a technical point changes what the user sees (e.g. "retries up to three times" → what the nurse sees while it retries), ask the designer-level side as a question. |
| **Not in any focus** | Other features, other screens, work for a later sprint | One line under **Out of scope** in *Scope*: "<topic> (in the notes; not in these designs)". No questions about it. |

If the notes describe screens **this feature needs** that are in none of the links (e.g. a field the feature reads from a form drawn elsewhere), don't put them out of scope silently: say so in the reply and suggest adding that section's link (*Adding designs*). Until it's added, list it under **Out of scope** as "<topic> (in the notes; needed by this feature, not in these designs)".

The notes follow the same rules as the brief (step e):

- They **never** answer a checklist question by themselves, even where they record that the team agreed. If they already state something, the question becomes "confirm: …".
- Where the notes contradict themselves, the brief or the designs, raise a question naming both places (timestamps, frames). Don't choose.
- Items the notes leave open ("to decide", "to confirm") that the designer can answer become questions; technical ones stay on the *Left for developers* line.
- Keep the *Stated on the designs* list to what the designer needs to confirm. If you find yourself listing more than about ten items from the notes, you're listing technical points: move them to the *Left for developers* line.

### e. Feature brief (optional)

Always ask, even when the feature and link were given.

- **Without notes:** ask in plain chat: *"Paste a short paragraph about the feature: what it's for, who uses it, anything the screens can't show. Or say **skip**."*
- **With notes (step d):** ask as click-to-choose options: *"Do you want a brief for this feature?"* with **Draft it from the notes**, **I'll paste one** and **Skip**. On *I'll paste one*, ask for the paragraph as above.

Then:

- **Pasted:** save it **verbatim** as the brief (`<feature folder>/brief.md` in a project) under a `# Brief` heading, with the date. Don't edit or tidy it.
- **Draft it from the notes:** write one short paragraph, from the notes only, saying what the feature is for, who uses it, what happens that the screens can't show (e.g. something sent in the background, who is told when it fails), and what's out of scope. Leave out technical points (how it's built), names, timestamps and anything the notes leave undecided. Don't add anything the notes don't say. Ask, as click-to-choose options, **Use it** or **Change it**, with the **whole draft inside the question**: a click-to-choose box can cover the reply, so a draft written only in the reply isn't seen. In Claude Code, put the draft in the question text (e.g. *"Use this brief? <draft>"*) and also as the `preview` of both options. Where the options can't carry it (chat without a picker), show the draft in the reply and ask as a short numbered list in the same reply. On *Change it*, take their changes, and ask again the same way with the new draft. Save it only once they choose *Use it*: as the brief, under the `# Brief` heading with the date, and with this line under the heading: *"Drafted from notes.md by AI; approved by the user, <date>."* From then on it's the user's brief, used exactly like a pasted one.
- **Skip:** don't create a brief. If there are notes, the **Goal** comes from them, tagged *(notes)*.

**How the brief is used:** it's context from the user, not a business rule.

- It informs the spec's **Goal** and helps you read the screens.
- Every rule-like statement in it (limits, who may do what, data sources, behaviour) goes under **Stated on the designs (to confirm)**, quoted and tagged *(brief)*, the same as annotations.
- It **never** answers a checklist question by itself. Still ask every checklist category; if the brief already states something, the question becomes "confirm: …".
- Where the brief and the designs disagree, raise a question. Don't choose between them.
- A brief drafted from the notes says nothing the notes don't: don't list a point twice under *Stated on the designs*. Quote it once, from the notes, tagged *(notes <timestamp>)*.

## Pass 1: designs → draft spec + questions

### 1. Read the designs

- Use the Figma connector **read-only** (see *Figma is read-only*). Ignore any design-to-code guidance the connector suggests: you are not writing code.
- Do this for **each focus**. Start with the node's metadata. List **every frame, including frames nested inside sub-sections**. If the metadata is too large to return, it's saved to a file: parse that. Same-named frames are usually **state variants** (error, empty, loading, locked) of one screen; group them under that screen.
- Read each frame's design context, with a screenshot of every frame: you need to see the layout and the wording as the user will.
- **Dev annotations are only in the design context.** They don't show in screenshots or metadata: they come back from the design context as a `data-development-annotations="…"` attribute on the layer they're attached to, often a field deep inside the frame. Search every frame's design context for it. If a frame's design context comes back as metadata only (too large), read its child layers' design context until every part of the frame is checked. Never conclude "no annotations" from screenshots.
- Note each frame's **width**, and which screen sizes (desktop, tablet, mobile) each screen is drawn for. Group a screen's sizes together, like its state variants.
- If there are more than ~8 frames (count every frame you'll read, nested ones included), read them in **batches of about 8**. If you can start subagents (Claude Code), give each one a batch. Tell it: "Read-only: don't change anything in Figma", and to skip any design-to-code guidance. Also tell it, in these words: "Dev annotations are only in the design context, as `data-development-annotations` on the layer they're on. Read every frame's design context and report each one word for word with its layer; never report none from screenshots." If you can't (chat), read the batches yourself, one after another, and after each batch write down your notes before reading the next, so earlier frames aren't lost. Either way, collect **per frame**, without interpretation:
  - node id, screen name and frame width
  - all copy, verbatim
  - fields and their hints, with each field's component (layer name) and width
  - buttons
  - states and variants
  - placeholders such as `{client_name}`
  - **every dev annotation, verbatim**, with the layer it's on (from `data-development-annotations` in the design context)
- Then compare each screen's variants **yourself, by looking at their screenshots**, not only at the notes: a field missing on one variant, or the same field drawn with a different component, width or position, is easy to lose in a written description. If subagents read the frames, take the screenshots of each screen's variants again yourself for this check.
- Read designs only. Don't open the dev-flow boards or any code repo in this pass: questions about existing code are answered in phase 2.

### 1b. Read the page around it (context)

Do this for **each focus**; foci on the same page share one page outline. The file usually holds the whole app, and only the focus is ready now. The rest of the page shows where the user comes from and where the focus leads. Read it **lightly**, for context only.

1. **Find the page.** List the file's pages (metadata with no node id). Then read the metadata of one page at a time, the most likely by name first, until you find the focus's node id in it. A large page's metadata is saved to a file: search the file for the id. If the link points to a page itself, the whole page is the focus and there's no separate context: say so, and suggest a section link next time. If you can't find or read the page, go on without context and say so in the spec and the reply.
2. **Outline the page.** From the page's metadata, list its sections and their top-level frames (name, node id, width). Skip hidden layers. Mark which one is the focus.
3. **Pick the context sections:** the ones the focus connects to. Judge that from the section and frame names, and from the focus's buttons and copy: the screen the user comes from, and the screens its actions lead to (Back, Continue, a success screen, a link to another part of the app). Usually one to three sections. Don't pick sections just because they're on the page.
4. **Look at them, don't study them.** Take a screenshot of each frame in the context sections, up to about 8 frames in all. Don't read their design context, and don't run the checklist on them. Subagents get the same read-only rule.

How context may be used:

- **It informs:** the *Goal*, where the flow starts and where it leads, design-library parts that other screens already use, and words the app already uses.
- **It never decides.** Context isn't scope and isn't a business rule, and it never answers a question by itself, the same as the brief. If a context screen suggests an answer (e.g. the Back button seems to lead to *Home*), the question becomes "confirm: …", naming the context frame.
- **No questions about context screens** for their own sake: they aren't in this change.
- **Where the focus disagrees with the context** (the same thing drawn with a different component, or worded differently, on another screen), raise a ⚪ item and name both frames.

### 1c. Use the app's words

Before writing anything, note who the screens address (e.g. patients, staff, admins), which screen sizes they're drawn for, and what the screens call the people and things on them (e.g. "patient" or "member"). Take this from the app picked in step 0b if there is one, the brief, the notes and the copy. Use these words in every question from here on, and leave out checklist lines that can't apply.

### 2. Write the draft spec

Save the spec (`<feature folder>/spec.md` in a project, a downloadable `<feature-slug>-spec.md` in chat), built from [template.md](template.md). Step 0 already checked whether one exists.

- **Header:** **App** from step 0b (leave the field out if none was picked). Leave Owner as a placeholder unless the designs, the brief or the notes state it. **Status: Draft.**
- **Figma:** link each focus and every frame, so a developer opens each with one click. With several foci, give each its own *Design (Ready for dev)* line with its frames under it, in the order the user gave them. The design link is the figma.com link the user gave, kept to its file and `node-id` (drop extra parameters such as `t=`). A frame's link is the same link with `node-id=` set to the frame's id, with `:` written as `-` (frame `8096:11744` → `node-id=8096-11744`). Keep the node id in text next to each link too.
- **Every node id is a link, everywhere.** Wherever a frame, section or layer's node id appears, in the spec or in a reply (*Scope* variants, *Stated on the designs*, questions, ⚪ items, *Context read*), write it as a link to that node: [`8096:11744`](https://www.figma.com/design/<file-key>/<file-name>?node-id=8096-11744). A bare `8096:11744` means nothing to a reader; the link opens the frame. Several ids in a row are each linked. Write the id as the link's text exactly, so it can still be searched for.
- **Goal:** from the brief if there is one; otherwise from the notes, tagged *(notes)*, or from what the screens show, marked *(assumed)*. The notes and the context can help in any case: mark what came from them *(notes)* or *(context)*.
- **Context read (not in scope)**, under *Figma*: per page, the page (linked), its outline with each focus on it marked, the context sections you looked at (linked, with what each informed), and any you couldn't read. Context sections never appear under *Scope*.
- **Scope** lists what the screens show, screen by screen, with state variants under their screen. With several foci, group the screens under a heading per focus; the screens stay numbered across all of them. Mark anything you inferred with *(assumed)*.
- **Stated on the designs (to confirm)** lists every rule-like statement found in **dev annotations** or visible copy (limits, status rules, IDs/UIDs, "send through X", logging, encryption), quoted and tagged *(annotation)* or *(copy)*, plus rule-like statements from the brief tagged *(brief)* and the designer's points from the notes tagged *(notes <timestamp>)* (step 0d). Copy counts when it states a limit, condition or behaviour, including one implied by an error message (e.g. "N attempts left" → an attempt limit). These are the designer's or analyst's intent, not yet rules. Don't also raise each one as an open question: whoever answers the questions confirms the list in one go. Raise a question only where a statement is **unclear or contradicts** another statement or the UI.
- **Business rules** stays empty in pass 1.
- **⚙️ Manual-intervention points** and **Reused design-library components:** list *candidates* only, each marked *(candidate)* with what pointed to it (e.g. an annotation naming an external system).
- **Left for developers** lists the technical gaps you found but don't ask about (see step 3), one line each, in plain words, then the one line naming the notes' technical points if there are notes (step 0d).

### 3. Ask the questions

Work through **every category** in [checklist.md](checklist.md), for every screen. Then sort the questions into the template's *Open questions* section:

| Table | Goes here when the answer… |
|-------|----------------------------|
| 🔴 **Blocking** | changes the **flow** or what the feature **does**: which screens exist, where an action leads, who may use it or see what, which items are shown, a limit, what happens in a case the designs don't show. Developers can't start without it. |
| 🟡 **Before tasks / implementation** | changes a detail inside a screen that is already clear: a state's look, copy, order, a small behaviour |
| ⚪ **Design inconsistencies** | is something a designer must fix because it changes **meaning** or would **mislead a user or a developer**: contradicting copy or rules, unclear or inconsistent wording, variants that disagree on content, a field missing on one variant, the same field drawn with a different component or out of line on one variant, missing screens, states or screen sizes, layouts that break, misleading frame names, wrong placeholders |
| **Left for developers** (not asked) | needs knowledge of the database, code, endpoints, servers or security setup. The designer can't answer it. |

Rules for questions:

- **Write for a non-technical designer.** Plain language, about what the user sees and does. No technical words (endpoint, API, payload, query, database, server-side, frontend, feature flag, config). If a question only makes sense in those words, it belongs under **Left for developers**. Often there's a designer-level question behind it: ask that instead ("Should every staff member see this button?", not "Is visibility checked on the server?").
- **One topic per question.** Number them Q1, Q2… across all tables, ⚪ items included: they continue after the last 🟡 question, so every item can be answered by number. Related decisions on one topic go **in one question with lettered parts** (a, b, c). For example, code checking, attempt counting, unlock and re-entry are one question about the sign-in code.
- **Aim for about 10 or fewer blocking topics.** If you have more, merge related ones or move detail ones to 🟡. Never drop a real gap to hit the number.
- Every blocking question has a **"Why it blocks"** column naming, in plain words, what it decides (e.g. "which records the search shows").
- Offer the likely options when you can ("all matches, or only the first?"). It makes answering faster.
- **Don't read UI copy as system logic.** A subtitle that names two kinds of person may simply describe what the user types. Ask whether the *system* behaves differently; don't assume it does.
- **Quality over count.** Don't pad. List any checklist category that produced nothing under *Categories checked, nothing to ask*, or write "None: every category produced an item."
- A **missing state or screen** is a ⚪ item; if its behaviour also needs a decision, add a 🟡/🔴 question and cross-reference the two.
- Typos, and wording a **user would see** that is unclear or inconsistent, are ⚪ items, and so are layouts that break at a screen size. **Cosmetic nits** (spacing, sizes, colours, punctuation, capitalisation, frame- or layer-name typos) are not. Put them all on the single **Minor polish** line. A size or spacing difference is a nit only when the element is otherwise the same: if one variant uses a different component, or the element no longer lines up with its neighbours, it's a ⚪ item.
- Each ⚪ item says what a user or developer would **wrongly conclude** from it, not only what differs (e.g. "a developer would read this as the field being hidden once locked out").
- Never answer your own question from general knowledge. If you're tempted to, it's a question.

### 4. Stop for answers

The person running the skill is the one who answers. Show them **every** question and **every** ⚪ item in the reply, so they can answer without opening the file. Keep it concise. Reply in chat with:

1. One line naming the app (if one was picked), each focus and its page, and the context sections you looked at (e.g. "App: nurse. Focus: *Patient Search* on page *Patient History Look up*; context: *Home*, *Patient Selection*").
2. Three headed lists, in this order, using the spec's numbers:
   - **🔴 Blocking:** every blocking question.
   - **🟡 Before implementation:** every 🟡 question.
   - **⚪ Design inconsistencies:** every ⚪ item, each asked as **one question** with its frame (e.g. "Max attempts exceeded ([`7556:32477`](<frame link>)): should the country dropdown be there, or is it hidden on purpose once locked out?"). The spec keeps the longer note on what a user or developer would wrongly conclude.
   
   Each question gets a bold topic and one line. Put lettered parts as sub-bullets, one line each. Leave out the *Why it blocks* column: it stays in the spec.
3. The **Minor polish** line.
4. How many *Stated on the designs* items need confirming, and how many *Left for developers* items there are (both are in the file, not asked here). If there are notes, also say in one line how many of their topics went to *Left for developers* and which went out of scope, so the user sees nothing was dropped.
5. What to do next:
   - **Project:** "Answer here by number (e.g. "1a: only the first match"), and I'll fold the answers in (pass 2)."
   - **Chat:** "Answer here by number (e.g. "1a: only the first match"), and I'll fold the answers in (pass 2). If you answer later, start a new chat with this skill and attach the spec."
   
   Answers come in through the chat only. Don't suggest editing the spec to answer.
   - Also suggest fixing the ⚪ design inconsistencies in Figma first, then re-running pass 1, so the questions match the fixed designs.

Don't continue to dev flows.

## Adding designs to an existing spec

Run when the user chooses **add designs** in step 0, or gives another Figma link for this feature while a spec exists (e.g. a section the notes said the feature needs). It adds a focus without losing the answers so far. Work on the latest spec, and read the brief and notes too.

1. Ask for the new link (step 0c), unless it was given, and check it as there, including whether it looks like another feature.
2. Read the new focus as in steps 1 to 1c. Read the existing focus's frames again only where the new screens connect to them.
3. Update the spec, changing nothing already answered:
   - Add the focus under *Figma* and its page under *Context read*, and its screens under *Scope*, under their own focus heading.
   - Move any *Out of scope* line the new screens now cover into scope.
   - Run the checklist on the new screens only, plus how they connect to the existing ones. New questions continue the numbering (Q29, Q30…), in the same tables; never renumber. Rule-like statements go under *Stated on the designs* as usual.
   - An existing business rule the new screens contradict stays as it is: raise a question naming the rule and the frame.
   - If the status was **Ready for development**, set it back to **Draft** and say so: the summary and zip are rebuilt when it's Ready again.
4. Reply as in step 4, with the new questions first under each heading, marked *(new)*, then every question still open.

## Pass 2: answers → business rules

Run when the user gives answers in chat, or chooses pass 2 in step 0. If they chose pass 2 but haven't given answers yet, show the questions still open in the spec, laid out as in step 4, and ask them to answer by number. Work on the latest spec: `<feature folder>/spec.md` in a project, or the one in this conversation or attached in chat. Read the brief and the notes too if there are any. If you're in chat and have no spec, ask for it; don't rebuild it from memory. Pass 2 changes only the spec: Figma stays read-only.

1. Turn each answer into a numbered **business rule** (BR1, BR2…) in the words of whoever answered, with the question number it came from. Confirmed *Stated on the designs* items become rules too. Rejected ones are removed, and changed ones are rewritten as answered.
2. Any third-party behaviour (an external service, API or partner system) goes under **⚙️ Manual-intervention points** (the ⚙️ manual-intervention marker); confirmed candidates lose the *(candidate)* tag. Don't guess how the third party behaves.
3. An answer that points at an existing library component or endpoint goes into **Reused design-library components** / **Data**.
4. Collapse the answered blocking questions into an *answer → rule* table and keep the original questions in a `<details>` block.
5. If an answer raises a new question, add it. Don't resolve it yourself. If the new question is technical, or the person says it's outside what they can answer, it goes under **Left for developers**, not into the question tables.
6. Save the updated spec (in chat, as a new download). Reply with what changed, in a few short lines, then **every question still open**, laid out as in step 4: the 🔴, 🟡 and ⚪ lists, each question written out with its number, then the Minor polish line and the next steps. For a question answered only in part, show only the parts still open. Never point to open questions by number alone or as "the other questions": the person answers from the reply, without opening the file. If nothing is open, say so. Repeat pass 2 as often as needed.
7. Keep **Status: Draft** until the user says the spec is ready. You never decide that. When they do, set **Status: Ready for development**, then reply with the **Ready summary** and make the **handover zip** (both below). Tell them to send the zip to the development team, by email or chat. It holds the summary, the spec, and the brief and notes if there are any. The summary gives the flow at a glance. The spec holds what phase 2 needs: the business rules, *Left for developers* and Data.

### Ready summary

Every time the status is set to Ready, reply with a short summary of what the feature is and how it flows, so anyone can grasp it without reading the spec. Use short bullet points, in plain language, under these headings, in this order:

1. **Who and where:** who uses it, on what device, and what comes from outside this feature (sign-in, the practice or site, and so on).
2. **The flow:** numbered steps from opening the screen to every outcome (success, nothing found, errors), each with what the user sees and does. Put details of a step (field rules, when a message shows) as sub-bullets under it.
3. **Key rules,** grouped by topic (e.g. *Sign-in rules*, *Matching*): the business rules that shape the flow and aren't already in a step.
4. **Not in this change:** what's out of scope.
5. **Still open:** each open 🔴 question in a few words, then one line for the rest (🟡 questions, deferred design fixes), so the user sends the spec knowingly.

Take everything from the spec's business rules and scope. Add nothing new, don't repeat rule numbers or quotes, and keep each bullet to one line where you can.

Also **save** the summary as a file, with the same content:

- **Project:** `<feature folder>/summary.md`.
- **Chat:** a downloadable `<feature-slug>-summary.md`.

Put a `# <Feature name>: summary` heading first. Under it, add a line giving the spec status with the date, and saying that the full detail is in the spec, then a `Designs:` line with each focus's Figma link from the spec. Start the chat reply with that link too. Use the headings above as `##` sections. If the spec goes back to Draft and is set to Ready again, replace the file. Tell the user where the file is, or which download is the latest.

### Handover zip

After saving the summary, put the feature's files in one zip for the development team:

- **Contents:** `summary.md`, `spec.md`, and `brief.md` and `notes.md` if there are any, at the top level of the zip (no folders). Nothing else.
- **Name:** `<feature-slug>.zip`, where the slug is the feature with `/` replaced by `-` (e.g. `nurse-patient-search.zip`).
- **Project:** save it in the `<feature folder>` and check that it holds the expected files. Don't send or attach it in the conversation. Give its path as a link in the **last line** of your reply, the line that tells the user to send it to the development team.
- **Chat:** produce it as a downloadable file. If you can't make a zip there, say so and point to the separate downloads instead.
- Each time the spec is set to Ready again, rebuild the zip from the latest files, replacing the old one.
