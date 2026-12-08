# Question checklist

Check **every screen** against **every category**. Group what you find by topic: one numbered question per topic, with lettered parts. The "Always ask" lines are asked on every feature, even if the designs seem to answer them: they caught real gaps before.

## 1. Access and identity

- Who uses this screen (each user role, admins, a shared device)? Is it behind login, a PIN, or nothing?
- Is any attempt limit or lockout enforced **server-side**, or only in the UI? What resets it?
- Does a re-entry (Back, Try Again, next lookup) require authenticating again?

*Example: "Invalid code – 2 attempts left" → who counts the attempts, and per what?*

## 2. Inputs and validation

- For every field: required? format? length? allowed characters? Is validation client-side, server-side, or both?
- Does one field change the rules of another (e.g. Nationality with ID number)?
- Is the value masked, trimmed or normalised before it's sent or shown?

## 3. Search and matching

- What counts as a match: exact, partial, case-insensitive?
- What happens with zero, one, or many matches? Can one entry return related people (dependants, guarantors)?

## 4. What data is visible, and to whom

- Which records are shown: all, this client's, this clinic's, this user's?
- Sort order, paging, date range, maximum count.
- Which fields are shown, hidden or masked (ID, phone, email)?

## 5. Where each value comes from

- For every value on screen: our database, a calculation, or a **third party**?
- **Always ask:** *"Does any of this data or status come from a third party (an external service, API or partner system)?"* Anything that does gets the ⚙️ MANUAL marker: the step is drawn, and a developer finishes it by hand.

*Third-party sources are often only visible in dev annotations, or not at all.*

## 6. States, errors and empty cases

- For every state, badge or banner the design shows: **what in the data causes it?**
- For every error: what triggers it, and can the user recover?
- Empty states: hidden, shown empty, or replaced by a message?

*Example: two status badges → what in the data makes a record show one or the other?*

## 7. Actions and side effects

- For every button: what does it change, send, create or log?
- Is the action recorded (audit trail, log)? Can it be undone or repeated?
- Downloads: one file, several, or a zip? Protected or not?

## 8. Communications

- Who can receive (any address, only the account holder's, a list)? How many recipients?
- Which template, and where does each placeholder's value come from?
- Attachments: which ones, encrypted? Password from what, and what if that value is missing?

## 9. Reuse

- **Always ask:** *"Does an existing library component or endpoint already do this?"* (code or PIN input, search, document viewer, email sending…)

## 10. Modes and configuration

- Differences between modes or devices (e.g. a shared or kiosk device vs normal use).
- Client-specific behaviour or copy (`{client_*}` placeholders, support contact, branding).
- Feature flags or per-clinic settings.

## 11. Navigation and session

- Where does each button lead? What is kept or cleared when going back?
- Session timeout on viewed data? What happens to data in the browser after leaving?
- Hand-offs to other flows: what is carried across (e.g. a value entered here, passed into the next flow)?

## 12. Personal and sensitive data

- Is viewing this data audited (who saw whose record, when)?
- Should identifiers be masked on any screen?

## 13. Design consistency (⚪ table, not open questions)

Only items that change meaning or would mislead a developer. Cosmetic nits go on the one *Minor polish* line.

- Typos and repeated words in copy.
- Variants of the same screen that disagree (missing field on one frame).
- Copy that contradicts a rule (e.g. singular `{email_address}` when there can be two recipients).
- Frame names that don't match what the frame shows; duplicate frames.
- Annotations that contradict the UI (e.g. the annotation and the UI use different names for the same item).
- Options offered in the UI that have no frames (e.g. search types never drawn).
