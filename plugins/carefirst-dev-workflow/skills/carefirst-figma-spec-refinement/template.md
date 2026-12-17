# <Feature name>

App: <app> · Owner: <name> · **Status: Draft**
<!-- Leave out "App: <app> · " when no app was picked. -->

> **How this draft was made:** AI read the design frames listed below, and the brief and meeting notes if there are any, and wrote down only what they say about these designs. It glanced at the rest of the page for context only (see *Context read*). It invented no business rules. Anything the screens imply but don't define is in **Open questions**, or, if it's technical, in **Left for developers**.

## Goal

One paragraph: what the user can do after this ships, and why. From the brief if there is one; otherwise *(assumed)* from the screens.

## Figma

- Design (Ready for dev): [<file → page/section>](<figma link>) ([`<node-id>`](<figma link>))
  - [<Screen>](<frame link>) [`<node-id>`](<frame link>) · [<Screen>](<frame link>) [`<node-id>`](<frame link>) · …
  <!-- List every frame link explicitly: the Figma connector can't search by "Ready for dev" status.
       <figma link> is the link the user gave, without extra parameters such as `t=`.
       <frame link> is the same link with `node-id=` set to that frame's id, `:` written as `-`.
       Every node id in this file is written as a link to its node: [`<node-id>`](<frame link>), never bare.
       With several foci (links), repeat the Design line and its frames once per focus, in the order given. -->
- Dev-flow boards affected: <links>

### Context read (not in scope)

Page: [<page name>](<page link>) ([`<page-id>`](<page link>)). Looked at for context only: none of it is in this change.
<!-- One Page line and table per page; foci on the same page share them. -->

| Section | Role | What it informed |
|---------|------|------------------|
| [<Section>](<section link>) [`<node-id>`](<section link>) | **focus** | This spec |
| [<Section>](<section link>) [`<node-id>`](<section link>) | context: where the user comes from | e.g. how the user reaches the first screen |
| [<Section>](<section link>) [`<node-id>`](<section link>) | context: where it leads | e.g. the screen after a success |
| <Section> [`<node-id>`](<section link>) | not looked at | |

## Scope

**In scope (from the designs)**
<!-- With several foci, put a `**Focus: <section>**` line before each focus's screens; keep numbering the screens across them. -->

1. **<Screen>** (drawn for: <desktop 1440 / tablet / mobile 375>). What it shows and does. *(assumed)* where inferred.
   - **Variant: <state>** ([`<node-id>`](<frame link>))

**Out of scope (assumed):** …
<!-- Topics in the notes that aren't in these designs: "<topic> (in the notes; not in these designs)". -->

## Stated on the designs (to confirm)

Rule-like statements from Figma dev annotations, visible copy, the brief, or the meeting notes. Whoever answers the questions confirms, corrects or rejects them in pass 2.

- "<quote>" *(annotation, frame [`<node-id>`](<frame link>))*
- "<quote>" *(brief)*
- "<quote>" *(notes <timestamp>)*

## Business rules

_Empty in pass 1. Filled in pass 2 from the answers to the open questions. Each rule names the question it came from._

- BR1: …

### ⚙️ Manual-intervention points

Third-party behaviour the designs can't define. The flows draw these steps and flag them for a developer to finalise.

- … *(candidate: what pointed to it)*

## Reused design-library components

Existing components (design library / shared component library) or endpoints this feature uses, so AI doesn't rebuild them.

- … *(candidate)*

## Data (expected, to confirm against code in phase 2)

- New or changed entities and fields
- Interfaces affected

## Integrations

External services and APIs, comms (email/SMS), identity provider, special device modes… Mark third-party behaviour ⚙️ MANUAL.

## Open questions

### 🔴 Blocking: needed before dev flows

| # | Question | Why it blocks |
|---|----------|---------------|
| Q1 | Topic, in plain language: a) … b) … | What it decides, in plain words |

### 🟡 Needed before tasks or implementation

| # | Question |
|---|----------|
| Qn | … |

### ⚪ Design inconsistencies to send back to design

<!-- Numbered on from the last 🟡 question, so each can be answered by number. -->

- **Qn** · <frame> ([`<node-id>`](<frame link>)): what differs, and what a user or developer would wrongly conclude.

**Minor polish:** …  <!-- cosmetic nits on one line: spacing, sizes, punctuation, frame-name typos -->

### Categories checked, nothing to ask

- …

## Left for developers

Technical gaps the designs leave open that a designer can't answer (how data is stored or found, endpoints, server checks, security). Not asked in this spec; developers settle them in phase 2 (dev flows).

- …
- Technical points in the notes, for phase 2: <topic> (<timestamp>), <topic> (<timestamp>), …  <!-- only when there are notes -->
