# Question checklist

Check **every screen** against **every category**. Group what you find by topic: one numbered question per topic, with lettered parts. The "Always ask" lines are asked on every feature, even if the designs seem to answer them: they caught real gaps before.

Ask in plain language, as you would ask a designer, **in the app's own terms**: use the kinds of user, places and things this app has (from the app picked, the brief, the notes, the copy and the frame names), not the words of another app. The examples below come from different apps; they show the kind of question, not the words to use. A line that doesn't fit this app (e.g. no shared device, no messages sent) produces nothing; a category where nothing fits goes under *Categories checked, nothing to ask*.

Each category ends with what it **doesn't** ask: those technical points go under **Left for developers** in the spec, if the designs leave them open.

## 1. Who uses it

- Who uses this screen: which kinds of user (e.g. patients, nurses, practice staff, admins), and on whose device (their own, or one shared at a practice or site)? Do they have to sign in, enter a PIN or code, or nothing?
- Does everyone see the same thing, or do some people see more, less or nothing?
- After too many wrong tries, what does the user see, and how do they get going again?
- Going Back, pressing Try Again, or starting a new lookup: does the user have to sign in or confirm who they are again?

*Example: "Invalid code – 2 attempts left" → how many tries, and what happens after the last one?*

*Not asked (developers):* where the check runs, how attempts are counted or stored.

## 2. What the user enters

- For every field: required? What does a valid entry look like (format, length, allowed characters)? What message shows when it's wrong, and when (while typing, or on submit)?
- Does one field change what another accepts (e.g. a country or document type changing which ID number is valid)?
- Is what the user typed shown back to them as typed, or tidied up or partly hidden?

*Not asked (developers):* where the validation runs.

## 3. Searching and finding

- What should count as a match: the exact text, part of it, upper or lower case?
- What does the user see with no matches, one match, or many? Can one search bring back related records (e.g. family members, linked accounts)?

*Not asked (developers):* how the search runs against the stored data.

## 4. What is shown, and to whom

- Which items does the user see: all of them, only this client's, practice's or site's, only their own?
- In what order? Is there a limit, paging, or a date range?
- Are any details partly hidden (ID number, phone, email)?

## 5. Where information comes from

- **Always ask:** *"Does any of this information or status come from another company or system outside CareFirst?"* Anything that does gets the ⚙️ MANUAL marker: the step is drawn, and a developer finishes it by hand.
- Is any value worked out from other values (a total, an age, a status)? What's the rule, in the user's terms?

*Outside sources are often only visible in dev annotations, or not at all.*

*Not asked (developers):* which tables, fields or services hold the data.

## 6. States, errors and empty cases

- For every state, badge or banner the design shows: **when does the user see it?**
- For every error: what causes it, what does the message tell the user to do, and can they recover?
- When there's nothing to show: is the area hidden, shown empty, or replaced by a message?
- Is a loading or waiting state drawn where the user has to wait?

*Example: two status badges → what makes an item show one or the other?*

## 7. Actions and what they do

- For every button and link: what happens when it's pressed? Which screen comes next?
- Can the action be undone or repeated? Does the user get a confirmation first, or a message after?
- Should anyone be able to see later that this was done (a history or record the business needs)?
- Downloads: one file, several, or a zip? Protected with a password or not?

## 8. Messages sent (email, SMS)

- Who can receive them (any address, only the account holder, a list)? How many people?
- What does the message say? Where does each placeholder's value come from, in the user's terms?
- Attachments: which ones? Protected with a password, and which password? What if that value is missing?

## 9. Reuse

- **Always ask:** *"Does an existing design-library component already do this?"* (code or PIN input, search, date picker, document viewer, cards, lists…)

*Not asked (developers):* whether existing code or an existing endpoint already does it.

## 10. Different devices, clients and sites

- Does the screen behave differently on a shared device (e.g. at a practice or site) than on a person's own device, or in the app versus a browser?
- Does copy, branding or behaviour change per client (`{client_*}` placeholders, support contact, logo)?
- Does anything change per practice, clinic or site, or switch on later?

## 11. Getting around

- Where does each button lead, including Back and Cancel? Is what the user entered kept or cleared when they go back?
- If the user leaves the screen open, does it time out? What do they see then?
- Moving into another flow: what is carried across (e.g. a value entered here, shown in the next flow)?

## 12. Personal and sensitive information

- Should the business be able to see who viewed whose record, and when?
- Should ID numbers or other details be partly hidden on any screen?

*Not asked (developers):* how it's logged, stored or encrypted.

## 13. Wording (⚪ table, unless the answer changes behaviour)

- Is the same thing called by the same name on every screen and in every message (e.g. "patient" vs "client", "PIN" vs "code")?
- Would the intended user understand every word? Flag jargon and internal names.
- Does each button say what it does ("Search", not "OK")? Do headings match what the screen does?
- Does every error message say what went wrong and what to do next?
- Typos, repeated words, and placeholders shown to the user that look wrong or are never filled.
- Copy that contradicts the design or a rule (e.g. singular `{email_address}` when there can be two recipients).

## 14. Responsive layout (⚪ table, unless the answer changes behaviour)

- Which screen sizes is each screen drawn for (desktop, tablet, mobile)? Which size do the users actually use? A size that's needed but not drawn is a ⚪ item.
- Do a screen's sizes show the same content and actions, or is something missing or moved on one?
- Long content: long names, practice or site names, email addresses, many items in a list or table. Will it wrap, cut off with "…", or push the layout? Which does the designer want?
- Hover-only states or tooltips: what happens on a touch screen, where there's no hover?
- Wide content (tables, side-by-side cards, long button rows): how does it fit on a narrow screen?
- Is anything fixed in place (header, footer, buttons) that would cover content on a small screen?

If it's a design choice the designer hasn't made, ask it as a 🟡 question. If the frames are missing or disagree, it's a ⚪ item.

## 15. Design consistency (⚪ table, not open questions)

Only items that change meaning or would mislead a user or a developer. Cosmetic nits go on the one *Minor polish* line. For each item, say what a user or developer would wrongly conclude from it, not only what differs.

- Variants of the same screen that disagree (missing field on one frame).
- A field that is there on some variants and gone on one (e.g. a dropdown missing on the locked state): a developer reads it as "hidden in this state". Ask the designer to put it back or say why it's gone.
- The same field, button or block drawn differently on one variant: a different component, or a different width, shape or position so that it no longer lines up with the fields around it. A developer would build a second version of it. This is a ⚪ item, not polish, even when the only number that differs is a size.
- Frame names that don't match what the frame shows; duplicate frames.
- Annotations that contradict the UI (e.g. the annotation and the UI use different names for the same item).
- Options offered in the UI that have no frames (e.g. search types never drawn).
