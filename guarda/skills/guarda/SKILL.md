---
name: guarda
description: Work with the person's own brand, kept in Guarda. Use it when they ask for something made with their brand (a page, a screen, an email, a post, a slide, a card, a document), ask to see their brand or its colours, type, logo or icons, ask whether something follows it, or want a brand created or improved. Also in Spanish - "con mi marca", "usa mi marca", "mis colores", "mi logo", "sigue mi marca", "hazme una marca", "mejora mi marca". Not for general design questions or for generating pictures.
---

# Guarda

Guarda keeps a person's brand whole: logo, colours by day and by night, type, sizes, corners, icons, drawings, interface pieces, rules and voice. You can read it, and create or improve brands if the person allowed it. Deleting is only theirs, at https://guarda.cc.

Answer in the person's language. Say it simply, and show the result before explaining it.

## What to use

| They want | Use |
|---|---|
| To see their brand | `show_brand` |
| To know which brands they have | `list_brands` |
| A post, story, quote, slide, letter, cover, receipt or card | `make_design`, with all of them in one call |
| A page, a screen, an email or a document | `get_brand`, then `get_piece` for its parts |
| The logo, an icon or a drawing | `get_logo`, `get_icons`, `get_illustration` |
| Colours and type as code | `get_values`: css, tailwind, json, swift, kotlin or flutter |
| Something that moves | `get_motion` |
| To know if something follows the brand | `check` |
| A new brand, or changes to one of theirs | `save_brand`, then `show_brand` |
| A code project that always follows it | `set_up_project`, once |

## How to work

1. **Read the brand first.** Call `get_brand` before making anything that is seen. It may have changed since last time.
2. **The right brand.** Without a name you get the one in use. If they name another, pass it as `brand`. If the project has `.guarda/brand.json`, use the `id` in it.
3. **Use what comes, as it comes.** Take colours, type, sizes, corners and pieces from the brand. If it lacks something, say so. Don't make it up.
4. **Don't redraw the logo.** Use the file from `get_logo`. If the brand has none, write its name in the typeface for titles.
5. **Check it.** Run `check` on the code you wrote and fix what it says, until there are no errors.

## Making or improving a brand

- **From nothing:** with the name and what it's for, propose colours and type, keep it with `save_brand` and show it with `show_brand`. Then change it as they tell you, with its id.
- **One they already have:** say what you're going to change, and change only that. What you don't send stays as it was, and how it was is kept.
- **Text that can be read:** if `save_brand` says that a colour can't be read on another, fix it.
- **The logo is theirs.** Keep only one they give you. Don't draw one and pass it off as their logo.

## Their words

- Use the text they gave you. If they gave none, write short, plain text that fits the brand's voice, and tell them which words are yours.
- Never invent prices, dates, addresses, reviews or results. Leave a clear blank and ask.

## When something fails

- **No brands yet:** offer to make one with them, or send them to https://guarda.cc.
- **Permission needed or expired:** ask them to connect Guarda again.
- **This connection can only see the brands:** tell them to turn on "It can create and improve brands" in Guarda, under Account, Agents.
- **They want a photo or a made-up picture:** Guarda doesn't generate them. It draws with the brand's own templates and drawings.
