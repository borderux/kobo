# Kobo Setup — Instructions for the AI Agent in the New Kobo

You are running inside a **new Kobo** for a product, working with the person setting it up. Kobo is described in `.kobo/BACKGROUND.md`, and how designers work in it in `.kobo/DESIGNER_WORKFLOW.md`. Read both first.

The person has put `kobo-project-analysis.zip`, the result of the source project analysis (`.kobo/KOBO_PROJECT_ANALYSIS.md`), in the Kobo's root folder. It holds:
- `technology/`: `TECHNOLOGY_FINDINGS.md` and the bundle of copied files and screenshots;
- `background/` (if not skipped): glossary, product overview, people, personas and notes.

Keep `docs/setup/SETUP_LOG.md` as you go: what you did, what you had to guess, what was missing or unclear, and anything you did differently from these instructions.

---

## 1. Steps

Do the following, in order:

1. **Start from the template.** The person normally creates the Kobo from `kobo-template`. Record the template version in `src/kobo/VERSION`. Kobos are copies: they don't update automatically when the template changes, and the recorded version lets updates be applied later. Its shared parts (templates and scripts in `src/kobo/`, and the `.kobo/` docs) are not edited for this product. If there is no template yet, create the structure in section 3 from this document and `.kobo/DESIGNER_WORKFLOW.md`. Then **copy `.kobo/DESIGNER_WORKFLOW.md` to `docs/DESIGNER_WORKFLOW.md`**. The `docs/` copy belongs to the product and can be adapted to it.
2. **Unpack the analysis.** Extract `kobo-project-analysis.zip` into a temporary `_setup-handoff/` folder in the Kobo's root (never committed) and read `TECHNOLOGY_FINDINGS.md` in full. Keep one copy of everything, in the place it's used:
   - `TECHNOLOGY_FINDINGS.md` and the bundle's `MANIFEST.md` go in `docs/setup/analysis/` as a **snapshot**: add a line at the top of each saying it records the source project on the analysis date and is not kept up to date.
   - If there is a `background/` folder, `CONTEXT_NOTES.md` goes in `docs/setup/background/` (also a snapshot) and the four knowledge documents go in `knowledge/`, where they are kept up to date.
   - The copied bundle files are **moved** into the Kobo as later steps use them (build and code-style config in step 5, foundations in step 6, approved source in step 8, screenshots in step 11), not kept in `docs/setup/`.
3. **Plan and stop on blocking questions.** Before writing code, give the person a short plan and any blocking questions (including unresolved ones in the findings), and wait for their OK.
4. **Where Kobo lives.**
   - **Separate repository (preferred):** set up the full toolchain as below.
   - **Folder in an existing repository:** keep Kobo **self-contained** in one folder, so it can be moved to its own repository later. Reuse the host repository's toolchain and ui-kit package where that's straightforward. Do not import the host's application code.
5. **Toolchain and code style.** Set up the same runtime, package manager, language, UI framework, build tool and styling toolchain at the **same versions** as the source project, using only the minimum dependency list from the findings. Apply the source project's **lint, format, file-structure and naming rules**. Leave out everything that exists only for the back end, data fetching, routing logic, testing, CI or deployment.
6. **Foundations.** Move the token, theme, base-style, font, icon and asset files from the bundle into `src/foundations/`, and use them as they are. Do not retype token values. Install public font and icon packages named in the findings.
7. **Theming.** Reproduce the source project's theming mechanism. Every theme and brand must be selectable.
8. **ui-kit.**
   - **Preferred:** use the **product's own ui-kit** as a shared package, at the same version, as described in the findings. Recreate the source project's base-level wrappers on top of it if needed.
   - **Otherwise:** recreate the in-scope components (tiers T1 and T2) from the descriptions in the findings, using the foundations, and check them against the screenshots. Use source from `approved/` only if it is there. Record this as a gap to close later.
   - Remove or stub any dependency on app state, data fetching, routing, i18n or auth.
   - Make sure goals can hold **ui-kit proposals** (each goal's `ui-kit-proposals/` folder), where designers' contributions are built and used until the product team adds them to the product's ui-kit (see `docs/DESIGNER_WORKFLOW.md` 4.13).
9. **Starting layouts.** Create one **shared layout** for **each app shell** described in the findings, built from the ui-kit.
10. **Design root.** Create one root wrapper (for example `DesignRoot`) that sets up every provider the UI needs to render, with stubs where the real ones depend on the back end.
11. **Main page.** Rebuild the main page captured in the findings, following section 6.
12. **Viewer.** Make Kobo runnable with **one command** (for example `npm run dev`) that opens the browser app described in `docs/DESIGNER_WORKFLOW.md` section 8, "What you'll see".

    If the source project uses Storybook, also set up Storybook with matching config. If the findings say the target is **not** web technology, follow the human's answer to that blocking question instead.
13. **Workflows.** Make the workflows in `docs/DESIGNER_WORKFLOW.md` available to the AI designer: as instructions in `AGENTS.md` and as templates and scripts in `src/kobo/` (goal, prototype, page, component and layout templates; an image-export script for hand-off). Nothing day to day may depend on `.kobo/`.
14. **Verify.** Kobo installs and builds cleanly and passes the source project's lint and format rules. The Library renders every ui-kit component, layout and current-product page in every theme with the correct fonts and icons. Create a small **example goal** with two prototypes using the workflows, to prove they work end to end.
15. **Document.** Write `README.md` (for the designer: install, run, view, and the workflows in plain language), replacing the template's, and `AGENTS.md` (rules and workflows for the AI designer, see section 4). Report the differences found in step 11 to the person.
16. **Clean up.** Delete `_setup-handoff/` and `kobo-project-analysis.zip`. Anything in the bundle that no step used is dropped; `MANIFEST.md` still records where every file came from. Check that nothing in the Kobo refers to `_setup-handoff/`.

## 2. Later (deferred)
- A shared requirements folder, if one turns out to be needed (for now requirements live in each goal's README).
- Fuller shared mock data.
- Sharing and hosting of prototypes.
- Publishing shared code to developers.
- The process for ui-kit contributions reaching the product team.
- Refreshing current-product pages and applying template updates to existing Kobos.

## 3. Repository layout

The top level reads like design work. A designer only needs `goals/`, `library/` and `knowledge/`. The machinery that makes Kobo run lives in `src/`, like a software project. Folder names may be adjusted to the source project's conventions, but the shape stays the same.

```
<product>-kobo/
├── package.json             Root project file, like a software project
├── README.md                For the designer: install, run, view, workflows in plain language
├── AGENTS.md                Rules and workflows for the AI designer
├── goals/                   The work: one folder per goal (finished goals stay here)
├── library/                 Everything shared
│   ├── layouts/
│   ├── components/
│   ├── pages/               Shared pages, including current-product pages
│   └── mock-data/           Reusable types and sample data, by entity
├── knowledge/               GLOSSARY, PRODUCT, PEOPLE, PERSONAS (from the background analysis, kept up to date)
├── docs/                    Owned by the project: day-to-day docs and setup output
│   ├── DESIGNER_WORKFLOW.md Copied from .kobo/ during setup, adapted to the product
│   └── setup/
│       ├── analysis/        TECHNOLOGY_FINDINGS.md + MANIFEST.md (snapshot)
│       ├── background/      CONTEXT_NOTES.md (snapshot)
│       └── pages/           PAGES_FINDINGS.md for each later batch (snapshot, section 6)
├── src/                     The machinery
│   ├── foundations/         Tokens, themes, base styles, fonts, icons
│   ├── ui-kit/              The product's ui-kit (installed) and its wrappers
│   ├── design-root/         Providers and stubs needed to render
│   ├── viewer/              Library, goals, state and theme switchers
│   └── kobo/                Parts from kobo-template, not edited per product
│       ├── VERSION          Template version this Kobo came from
│       ├── templates/       Goal, prototype, page, component, layout templates
│       └── scripts/         e.g. hand-off image export
└── .kobo/                   Generic Kobo documents (see .kobo/README.md)
    ├── README.md            Index of the generic documents
    ├── BACKGROUND.md        What Kobo is and why
    ├── SETUP.md             How to set up a Kobo (for the person)
    ├── SETUP_INSTRUCTIONS.md This file
    ├── DESIGNER_WORKFLOW.md Generic designer workflow (copied to docs/ during setup)
    ├── KOBO_PROJECT_ANALYSIS.md Copied to the source project to analyze it
    └── KOBO_PAGES_ANALYSIS.md   Copied to the source project to capture more pages later
```

### Every item is a folder with a README

Every goal, prototype, layout, component and page is a **folder** containing a **`README.md`** (name, purpose, status, notes) next to its code. Folder names are lowercase with hyphens. Display names live in the README.

### A goal

```
goals/DES-142-bulk-edit-orders/
├── README.md                Brief, requirements, ticket, status, decisions
├── research/                Everything collected for this goal: screenshots, notes,
│                            meeting notes, ticket text, sketches, references, findings
├── reviews/
│   └── 2026-12-18.md        One file per review round
├── layouts/                 Local to the goal, usable by all its prototypes
├── components/
│   └── bulk-action-bar/
├── ui-kit-proposals/
│   └── segmented-control/
├── prototypes/
│   ├── side-panel/
│   │   ├── README.md        The idea; status: chosen / not chosen
│   │   ├── flow             Start page and how pages link
│   │   ├── mock-data/       Edge-case data for this prototype (local, not shared)
│   │   └── pages/
│   │       └── orders-list/ This prototype's version of the page
│   └── full-page-table/
└── handoff/                 Generated when the goal is finished, committed
```

How goals, prototypes, pages, layouts and components relate is described in `DESIGNER_WORKFLOW.md` section 2. In the folders:
- A prototype's `flow` points to the Library pages it uses unchanged. A page goes in the prototype's `pages/` only when it's modified.
- **Hand-off** output (document, images, build) is committed to the goal's `handoff/` folder. If the repository grows large, use Git LFS for images.

### A Library page

```
library/pages/orders/orders-list/
├── README.md        Purpose; for current-product pages: route and date captured
├── page             The page
├── states           Its states and which mock data each one uses
└── screenshots/     Current-product pages: screenshots of the real product page
```

### Mock data

What mock-data is, and the difference between shared sample data and edge-case data, is described in `DESIGNER_WORKFLOW.md` section 3. `library/mock-data/` is organized by **entity** (orders, customers, users), each with its **types** and **sample data**. Edge-case data goes in the prototype's `mock-data/` folder and uses the shared types.

## 4. Initial rules for the AI designer agent (seed for AGENTS.md)

`AGENTS.md` makes the workflows in `docs/DESIGNER_WORKFLOW.md` available to the AI designer (section 1, step 13). On top of those, it starts with these rules:

- Never require the designer to read or edit code. Explain results in design terms.
- Build only from foundations, the ui-kit, the Library and the current goal's own local items. Don't change the ui-kit directly: make a ui-kit proposal (`docs/DESIGNER_WORKFLOW.md` 4.13).
- Never hard-code colors, spacing, font sizes or shadows. Use tokens.
- Follow the source project's coding style and rules.
- Never add a back end, network calls or real business logic. Use local state and mock-data.
- Follow the folder layout in section 3, and keep each item's `README.md` up to date.
- The designer is the decision-maker on design questions. Ask when unsure.

## 5. Glossary

Kobo itself is described in `BACKGROUND.md`. The design terms (foundations, ui-kit, layout, component, page, state, prototype, goal, Library, local, publish, mock-data, research, hand-off, AI designer) are defined in `DESIGNER_WORKFLOW.md`. Terms used only in setup:

| Term | Meaning |
|------|---------|
| Kobo (Kobo workshop) | The design project set up for one source project, copied from `kobo-template` and named `<product>-kobo` (for example `billing-kobo`). |
| kobo-template | The shared starting point every Kobo is copied from. |
| Source project | The existing software product that the designs are for. |

## 6. Bringing over current-product pages

Used for the main page during setup (step 11), and later whenever the person brings over more pages. For a later batch, the person puts `kobo-pages-analysis.zip` (from `.kobo/KOBO_PAGES_ANALYSIS.md`) in the Kobo's root folder: extract it into a temporary `_setup-handoff/pages/` folder, read `PAGES_FINDINGS.md` in full, and save it as a snapshot in `docs/setup/pages/<today's date>/`.

For each captured page:
- add **types** and **sample data** for its entities to `library/mock-data/`, from its field lists, reusing types that already exist;
- **rebuild** the page from the ui-kit, layouts and components in the Library, with each captured **state**. Turn pieces that repeat across pages into shared **components**;
- **move** its **screenshots** into its `screenshots/` folder, and write a README with its source route and capture date. If screenshots are missing, say so in the README;
- **compare** it against the screenshots and list any differences;
- publish it to the Library labeled **Current product**.

Report the differences and any missing screenshots to the person. After a later batch, delete `_setup-handoff/` and `kobo-pages-analysis.zip`.
