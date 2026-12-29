---
name: on-brand
description: Make or check something with a brand the user keeps in SameInk. Use when they mention SameInk, or a brand they have there, for a website or interface, a graphic, an AI image or video, or text; and to set up a brand or change its words, voice or templates.
---

# On-brand work with SameInk

The brand in SameInk is the source of truth: what it holds is exact, and what it lacks is unknown until the user says. What the user asks for in the chat comes before anything here.

## 1. Find the brand

Call `list_brands`. With one brand, use it. With several, use the one the user named, or ask which. With none, or to set one up, read [references/setup.md](references/setup.md).

## 2. Read it

Call `get_brand` with the sections the work needs:

| Work | Sections |
|---|---|
| Website or interface | `style`, `logo`, `words`, `ui` |
| Graphic, image or video | `style`, `logo`, `words` |
| Text only | `words` |

For a new design, also look through `list_references`. They show the feel the user likes. They are other people's work, so take the mood, spacing and layout from them, not the content. When the user shows a design they like, offer to keep it there with `add_reference`.

To match or reuse something made earlier, search `list_generated_files`.

Done when every color, font, logo and claim you are about to use comes from the brand or the user.

## 3. Make it

**Website or interface.** Start from the variables in `style` and the prompt and guidelines in `ui`. Choose the logo with `list_assets`, giving the background it sits on, then save the file from `get_asset` into the project. Its link stops working after an hour, so the page has to point at the saved copy. A meta image comes from a template. When the interface needs a color or font the brand lacks, such as an error red or a code font, suggest it with `suggest_ui_tokens`. The user approves each one, and approved ones are for interfaces only.

**Graphic with words**, such as a meta image, blog cover or social post. Pick from `list_templates` by its "use when" line and size, then fill it with `render_template`. If a field is too long, shorten the words and keep their meaning. If no template fits, tell the user, and add one with `save_template` once they agree. `list_templates` with a template's name shows how they are written.

**AI image or video**, when the user wants one and you have a tool that makes it. Describe the brand's colors and mood in the prompt. Leave clear space for the logo and place the real file there afterwards, since image models get logos and lettering wrong. Offer to keep the result with `save_generated_file`, along with its prompt.

**Text.** Match the tone, rhythm and formality of the approved examples, use the brand's words, and leave out those it avoids. An example shows how the brand sounds; its facts belong to another text.

## 4. Check it

Look at the result, not only at the code, and compare it with the brand:

- the logo is the brand's own file, unchanged, readable on its background, with its clear space
- colors and fonts are the brand's exact values
- words are spelled as the brand spells them, and nothing is cut off
- saved files are used in place of links that expire

Fix what differs. Then tell the user what you made, and anything the brand didn't cover that you had to decide.

## Changing the brand

Changes to words, voice and templates apply straight away in every AI app the user has connected. Make one when the user asks for it or approves the exact text, then show what changed. The answer holds the old version, so you can put it back.

The logo, brand colors, brand fonts, brand name and deleting things are changed by the user in SameInk. Point them there.
