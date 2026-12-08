# <Feature name>

Version: <app vX.Y / api vX.Y> · Jira epic: <KEY> · Owner: <project lead> · **Status: Draft**

> **How this draft was made:** AI read the design frames listed below, and the lead's brief if there is one (`brief.md`), and wrote down only what they say. It invented no business rules. Anything the screens imply but don't define is in **Open questions**.

## Goal

One paragraph: what the user can do after this ships, and why. From the brief if there is one; otherwise *(assumed)* from the screens.

## Figma

- Design (Ready for dev): <file → page/section> (`<node-id>`)
  - <Screen> `<node-id>` · <Screen> `<node-id>` · …
  <!-- List every frame link explicitly: the Figma connector can't search by "Ready for dev" status. -->
- Dev-flow boards affected: <links>

## Scope

**In scope (from the designs)**

1. **<Screen>.** What it shows and does. *(assumed)* where inferred.

**Out of scope (assumed):** …

## Stated on the designs (to confirm)

Rule-like statements from Figma dev annotations, visible copy, or the lead's brief. The lead confirms, corrects or rejects them in pass 2.

- "<quote>" *(annotation, frame `<node-id>`)*
- "<quote>" *(brief)*

## Business rules

_Empty in pass 1. Filled in pass 2 from the project lead's answers. Each rule names the question it came from._

- BR1: …

### ⚙️ Manual-intervention points

Third-party behaviour the designs can't define. The flows draw these steps and flag them for a developer to finalise.

- … *(candidate: what pointed to it)*

## Reused design-library components

Existing components (design library / `@carefirst/library`) or endpoints this feature uses, so AI doesn't rebuild them.

- … *(candidate)*

## Data (expected, to confirm against code in phase 2)

- New or changed entities and fields
- Interfaces affected

## Integrations

External services (Ambassador calls), comms (email/SMS), Auth0, kiosk mode… Mark third-party behaviour ⚙️ MANUAL.

## Open questions

### 🔴 Blocking: needed before dev flows

| # | Question | Why it blocks |
|---|----------|---------------|
| Q1 | Topic: a) … b) … | … |

### 🟡 Needed before tasks or implementation

| # | Question |
|---|----------|
| Qn | … |

### ⚪ Design inconsistencies to send back to design

- …

**Minor polish:** …  <!-- cosmetic nits on one line: spacing, sizes, punctuation, frame-name typos -->

### Categories checked, nothing to ask

- …

## Sign-off

- [ ] Blocking questions answered
- [ ] Approved by the project lead on <date>
