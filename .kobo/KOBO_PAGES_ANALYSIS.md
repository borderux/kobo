# Kobo Pages Analysis — Instructions for the AI Agent in the Source Project

You are running inside the **source project**, an existing software product, working with a **person who may not know this project well**.

This file is **standalone**: the person copied it into the source project from a Kobo, and you won't have the other Kobo documents. Everything you need is here.

## Why you're doing this

**Kobo** (工房, Japanese for a craftsperson's workshop) is a design workspace where designers work with AI in real product code. It **replaces Figma** as the main place designers work. Each product gets its own Kobo: a simple, front-end-only copy of the product's look, built from the product's own tokens, themes, fonts, icons and ui-kit, where a human designer and an AI designer build pages and link them into clickable prototypes.

This product's Kobo already exists and works. It was set up with the product's **main page** rebuilt in it. Your job is to capture **more of the product's existing pages**, so they can be rebuilt in the Kobo too. Designers start new work from these "current-product pages" instead of a blank screen, and developers see today's page next to the proposed change.

After you finish, the person copies `kobo-pages-analysis.zip` into the Kobo, and a different AI agent rebuilds each page from your capture. That agent **cannot see the source project**, only what you write. So describe each page completely enough to rebuild it without the source code.

## 1. Ground rules

1. **Read-only.** Do not modify anything in the source project. The only place you write is `_setup-handoff/pages/` (section 2).
2. **Describe, never copy.** Never copy page source code. Describe what each page is made of and how it behaves.
3. **Made-up data only.** Use invented example values, never real customer data.
4. **No secrets, ever.** Never copy credentials, tokens, keys or `.env` values.
5. **Don't run the back end.** Only run front-end commands if they work without back-end services or secrets.
6. **Ask, don't guess.** Ask the person in plain language, offer options you found, and propose a best guess they can confirm.
7. **Cite sources.** Name the file path(s) each statement comes from, or "per user".
8. **Say when you don't know.** Write `UNKNOWN` and add an open question.

## 2. Deliverables

Write everything to **`_setup-handoff/pages/`** at the root of the source project. Do not commit it.

```
_setup-handoff/pages/
├── PAGES_FINDINGS.md            # Snapshot, scope, page inventory, the pages chosen, a capture of each, gaps
├── <area>-<page>/               # Screenshots of each page, one per state
└── kobo-pages-analysis.zip      # Zip of everything above
```

## 3. Steps

1. **Confirm the user interface.** Ask the person which user interface the Kobo was set up for. If they have the earlier `TECHNOLOGY_FINDINGS.md`, use its scope statement. Get an explicit "yes".
2. **Page inventory.** List that interface's pages or screens in plain language, from its routes, navigation or screen definitions. For each: name, area of the product, route or menu path, which app shell it uses (header, navigation and sidebar frame), and who sees it (roles).
3. **Choose with the person.** Ask which pages are already in the Kobo (at least the main page) and leave those out. Suggest the **5–15 pages that new designs are most likely to change**, and record the choice.
4. **Capture each chosen page:**
   - **Screenshots** of each important **state** (normal, empty, loading, error, different roles, mobile if relevant), in `<area>-<page>/`. If you can't capture them without the back end, ask the person. If they can't provide them now, **don't wait**: note the gap and carry on.
   - **Composition:** app shell → sections → components and basic building blocks, top to bottom. Note anything custom or one-off.
   - **States:** what changes in each state.
   - **Data shown:** simple field lists per entity, with a made-up example value for each (for example *order: number "10234", customer "Acme Co", status "Shipped", total "$1,240.00", date "Dec 3"*). This becomes the page's mock data.
   - **Interactions:** what the main buttons, links and controls do, and which pages they lead to.
   - Source route and today's date.
5. **Zip it.** Create `kobo-pages-analysis.zip` with `PAGES_FINDINGS.md` and the screenshot folders.

## 4. Finish checklist

- [ ] The person confirmed the user interface and chose the pages.
- [ ] Each chosen page has its composition, states, data fields (made-up values only), interactions, and screenshots or a noted gap.
- [ ] No page source code, real data or secrets were copied.
- [ ] Nothing outside `_setup-handoff/pages/` changed.

When finished, tell the person where `kobo-pages-analysis.zip` is, which pages you captured, and which screenshots are missing.
