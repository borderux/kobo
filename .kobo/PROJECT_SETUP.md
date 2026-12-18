# Kobo — Project Setup

This document describes what Kobo is, the decisions made so far, and how a Kobo gets set up. It is written for both humans and AI agents, and lives in `.kobo/`. An AI agent setting up a Kobo should read this file first, then `.kobo/DESIGNER_WORKFLOW.md`.

> **Name.** *Kōbō* (工房) is Japanese for a workshop or studio where craftspeople make things. We write it **Kobo**. The platform is "Kobo". The shared starting point is `kobo-template`, and each product's copy is `<product>-kobo` (for example `billing-kobo`).

---

## 1. What Kobo is

Kobo is the **primary place where designers work**. It **replaces Figma**. It is a set of tools with three parts:

1. **A realistic environment:** real code built on the product's **ui-kit** (ideally shared with the product), with the same stack, coding style and rules, tokens, themes, fonts and icons.
2. **Guided workflows:** a clear set of things the designer and the AI designer can do next, such as "start a goal", "start a prototype", "add states", "make a component", "publish" and "hand off".
3. **Consistent storage:** every goal, prototype, component, page, requirement and decision is saved in the same structure every time, in every product's Kobo.

A **human designer** directs and an **AI designer agent** does the production work. The designer **does not need to understand the code**. Kobo's workflows carry it out.

The fuller story, including why we're building Kobo, is in **`BACKGROUND.md`**. This document focuses on decisions and setup.

How designers work in Kobo is described in **`DESIGNER_WORKFLOW.md`**. The generic version lives in `.kobo/`, and setup copies it to `docs/` as the product's own.

## 2. Goals and non-goals

### Goals
- Make it quick for a designer to produce good-looking, interactive UI using real component code.
- Build on the product's own ui-kit, ideally shared with the product, so designs use the same building blocks developers ship.
- Match the main project's look and coding style and rules.
- Keep Kobo simple. A designer never has to understand the code or the main project's architecture.
- Keep requirements and design knowledge next to the designs.

### Non-goals
- **No back end.** No APIs, servers, databases, auth or business logic.
- **No real data.** Mock data only defines data shapes and drives the UI.
- **No copying of product pages' code.** Current-product pages are rebuilt, not copied.
- **No Figma.** Ignore Figma plugins, Figma token exports or Figma links found in the main project, except to note them.

## 3. Decisions so far

| # | Topic | Decision |
|---|-------|----------|
| 1 | ui-kit | **Everything is built on the ui-kit.** Ideally Kobo uses the **product's own ui-kit, shared with the product** (the same package at the same version). Where that isn't possible, Kobo builds its own ui-kit from descriptions in the analysis. Designers can **contribute** to the ui-kit, and contributions go to the product's ui-kit, reviewed by the product team, not only into Kobo. |
| 2 | Stack and code style | Kobo **mimics the main project's front-end build stack and coding style and rules**. Only the front end is analyzed. **No technology is assumed.** Only the **initial, simple environment** needed to build and mimic the UI comes over. If the main project uses Storybook, bring it over to match. |
| 3 | Engineering hand-off | **Images, prototype builds (possibly with published shared code), and documentation.** One hand-off package per goal, from the chosen prototype (proposed). |
| 4 | Figma | **Not used. Kobo replaces it.** |
| 5 | Users | A **human designer** guides the **AI designer agent**. Assume the human is a designer, not a front-end engineer. |
| 6 | Sharing | Prototypes will be shared with everyone, but the **sharing mechanism is deferred**. For now, a designer must be able to run Kobo locally and view everything in a browser. |
| 7 | Mock data | Called **mock-data**, so it isn't confused with real data. Shared mock-data in `library/mock-data/` has reusable **types** and **sample data** (realistic, well-formed). **Edge-case data** is made per prototype and isn't shared for now. Initial setup includes only the mock-data the current-product pages need. |
| 8 | Themes and brands | Determined by the initial analysis. |
| 9 | Assets and packages | **As little IP as possible comes over**: describe by default, and copy only what's needed to build and look identical (build and style config, token/theme values, base styles, self-hosted fonts, custom icons and logos). Installable packages, including the ui-kit, are installed, not copied. Secrets are never copied. |
| 10 | Where Kobo lives | **Preferred: a separate repository.** Alternatively, a **self-contained folder** in an existing repository. |
| 11 | Design levels | **Foundations → ui-kit → layouts → components → pages** (with **states**), assembled into **prototypes**, grouped in **goals**. |
| 12 | Unit of work | A **goal**: one purpose, often a Jira ticket but not always. A goal holds one or more **prototypes**, each a different idea or outcome to present and compare. Layouts, components and pages start **local to a goal** and are **published** to the Library when the goal is finished. |
| 13 | App shells | The main project may have **several app shells**. Each becomes a starting **layout**. Designers can create new layouts. |
| 14 | Current-product pages | A starter set of the main product's **existing pages** is **rebuilt** in Kobo (not copied), checked against screenshots, and published to the Library labeled **Current product**. They are the starting points for new designs. |
| 15 | Shared starting point | Every Kobo starts from **`kobo-template`** (structure, workflows, rules, templates), plus product-specific parts from the analysis. Kobos are **copies**: they **do not update automatically** when the template changes. The template's parts are kept separate from product work (in `src/kobo/`), and each Kobo records the template version it came from, so updates can be applied later if wanted. |
| 16 | Repository shape | Like a software project: `package.json` at the root and machinery in `src/`. Designer-facing folders at the top: `goals/`, `library/`, `knowledge/`. Generic Kobo documents in `.kobo/`, kept in sync with the template; everything outside `.kobo/` is owned by the project. Each goal has a `research/` folder for everything collected. See section 5. |

## 4. How a Kobo gets set up

```
 MAIN PROJECT                                    KOBO
 ─────────────                                   ────
 Phase 1: Technical analysis                     Phase 2: Set up
   input:  INITIAL_ANALYSIS_INSTRUCTIONS.md ──►    input:  kobo-template (if available)
   output: INITIAL_ANALYSIS_FINDINGS.md                    PROJECT_SETUP.md
           initial-analysis-bundle.zip                     DESIGNER_WORKFLOW.md
                                                           INITIAL_ANALYSIS_FINDINGS.md
 Phase 1b: Project context (separate run)                  initial-analysis-bundle.zip
   input:  INITIAL_PROJECT_INSTRUCTIONS.md  ──►            project-context.zip (optional)
   output: project-context.zip                     output: a running Kobo with the ui-kit,
                                                           starting layouts, current-product
                                                           pages and the designer workflows
```

### Phase 1: Technical analysis (runs in the main project)

An AI agent in the main project follows **`INITIAL_ANALYSIS_INSTRUCTIONS.md`**, working with a person who may not know the main project well. It confirms the **one** user interface being designed for, then produces:

- **`INITIAL_ANALYSIS_FINDINGS.md`**: the stack, coding style and rules, how Kobo can use the product's ui-kit, descriptions of the ui-kit components and **every app shell**, and a **page inventory** with detailed captures of the pages chosen to bring over.
- **`initial-analysis-bundle.zip`**: a **small** set of files needed exactly (build and style config, token and theme values, base styles, self-hosted fonts, custom icons and logos), plus **screenshots** of the chosen pages. A manifest gives each file's source and justification.

A human reviews the findings and answers any **blocking questions** before Phase 2.

### Phase 1b: Project context (runs in the main project, separately)

A separate run follows **`INITIAL_PROJECT_INSTRUCTIONS.md`** and produces `project-context.zip` with `GLOSSARY.md`, `PRODUCT.md`, `PEOPLE.md`, `PERSONAS.md` (preliminary) and `CONTEXT_NOTES.md`. It is optional for Phase 2. A human should review `PEOPLE.md` before it is shared.

### Phase 2: Set up the Kobo

An AI agent in the new Kobo does the following, in order:

1. **Start from the template.** If `kobo-template` exists, start from a copy of it and record its version in `src/kobo/VERSION`. Its shared parts (templates and scripts in `src/kobo/`, and the `.kobo/` docs) are not edited for this product. If there is no template yet, create the structure in section 5 from this document and `.kobo/DESIGNER_WORKFLOW.md`. Then **copy `.kobo/DESIGNER_WORKFLOW.md` to `docs/DESIGNER_WORKFLOW.md`**. The `docs/` copy belongs to the product and can be adapted to it.
2. **Read** this file, `docs/DESIGNER_WORKFLOW.md` and `INITIAL_ANALYSIS_FINDINGS.md` in full. Put the setup output in `docs/setup/`: `INITIAL_ANALYSIS_FINDINGS.md` and the extracted bundle in `docs/setup/analysis/` (read-only reference). If `project-context.zip` is available, put `CONTEXT_NOTES.md` in `docs/setup/project-context/` and the four knowledge documents in `knowledge/`.
3. **Stop on blocking questions.** If the findings list unresolved blocking questions, ask the human before continuing.
4. **Where Kobo lives.**
   - **Separate repository (preferred):** set up the full toolchain as below.
   - **Folder in an existing repository:** keep Kobo **self-contained** in one folder, so it can be moved to its own repository later. Reuse the host repository's toolchain and ui-kit package where that's straightforward. Do not import the host's application code.
5. **Toolchain and code style.** Set up the same runtime, package manager, language, UI framework, build tool and styling toolchain at the **same versions** as the main project, using only the minimum dependency list from the findings. Apply the main project's **lint, format, file-structure and naming rules**. Leave out everything that exists only for the back end, data fetching, routing logic, testing, CI or deployment.
6. **Foundations.** Use the token, theme, base-style, font, icon and asset files from the bundle as they are. Do not retype token values. Install public font and icon packages named in the findings.
7. **Theming.** Reproduce the main project's theming mechanism. Every theme and brand must be selectable.
8. **ui-kit.**
   - **Preferred:** use the **product's own ui-kit** as a shared package, at the same version, as described in the findings. Recreate the main project's base-level wrappers on top of it if needed.
   - **Otherwise:** recreate the in-scope components (tiers T1 and T2) from the descriptions in the findings, using the foundations, and check them against the screenshots. Use source from `approved/` only if it is there. Record this as a gap to close later.
   - Remove or stub any dependency on app state, data fetching, routing, i18n or auth.
   - Make sure goals can hold **ui-kit proposals** (each goal's `ui-kit-proposals/` folder), where designers' contributions are built and used until the product team adds them to the product's ui-kit (see `docs/DESIGNER_WORKFLOW.md` 4.13).
9. **Starting layouts.** Create one **shared layout** for **each app shell** described in the findings, built from the ui-kit.
10. **Design root.** Create one root wrapper (for example `DesignRoot`) that sets up every provider the UI needs to render, with stubs where the real ones depend on the back end.
11. **Current-product pages.** For each page captured in the findings:
    - add **types** and **sample data** for its entities to `library/mock-data/`, from its field lists;
    - **rebuild** the page from the ui-kit, starting layouts and components, with each captured **state**. Turn pieces that repeat across pages into shared **components**;
    - store its **screenshots** in its `screenshots/` folder and a README with its source route and capture date;
    - **compare** it against the screenshots and list any differences;
    - publish it to the Library labeled **Current product**.
12. **Viewer.** Make Kobo runnable with **one command** (for example `npm run dev`) that opens a browser app with:
    - a **Library** showing the ui-kit, layouts, components and pages (current-product pages labeled), each in every theme;
    - **Goals**, each with its brief and prototypes. Each prototype is clickable, with a **state switcher** per page;
    - a theme switcher.

    If the main project uses Storybook, also set up Storybook with matching config. If the findings say the target is **not** web technology, follow the human's answer to that blocking question instead.
13. **Workflows.** Make the workflows in `docs/DESIGNER_WORKFLOW.md` available to the AI designer: as instructions in `AGENTS.md` and as templates and scripts in `src/kobo/` (goal, prototype, page, component and layout templates; an image-export script for hand-off). Nothing day to day may depend on `.kobo/`.
14. **Verify.** Kobo installs and builds cleanly and passes the main project's lint and format rules. The Library renders every ui-kit component, layout and current-product page in every theme with the correct fonts and icons. Create a small **example goal** with two prototypes using the workflows, to prove they work end to end.
15. **Document.** Write `README.md` (for the designer: install, run, view, and the workflows in plain language) and `AGENTS.md` (rules and workflows for the AI designer, see section 6). Report the differences found in step 11 to the human.

### Later (deferred)
- A shared requirements folder, if one turns out to be needed (for now requirements live in each goal's README).
- Fuller shared mock data.
- Sharing and hosting of prototypes.
- Publishing shared code to developers.
- The process for ui-kit contributions reaching the product team.
- Refreshing current-product pages and applying template updates to existing Kobos.

## 5. Repository layout

The top level reads like design work. A designer only needs `goals/`, `library/` and `knowledge/`. The machinery that makes Kobo run lives in `src/`, like a software project. Folder names may be adjusted to the main project's conventions, but the shape stays the same.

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
├── knowledge/               GLOSSARY, PRODUCT, PEOPLE, PERSONAS (from Phase 1b, kept up to date)
├── docs/                    Owned by the project: day-to-day docs and setup output
│   ├── DESIGNER_WORKFLOW.md Copied from .kobo/ during setup, adapted to the product
│   └── setup/
│       ├── analysis/        INITIAL_ANALYSIS_FINDINGS.md + bundle (read-only reference)
│       └── project-context/ CONTEXT_NOTES.md
├── src/                     The machinery
│   ├── foundations/         Tokens, themes, base styles, fonts, icons
│   ├── ui-kit/              The product's ui-kit (installed) and its wrappers
│   ├── design-root/         Providers and stubs needed to render
│   ├── viewer/              Library, goals, state and theme switchers
│   └── kobo/                Parts from kobo-template, not edited per product
│       ├── VERSION          Template version this Kobo came from
│       ├── templates/       Goal, prototype, page, component, layout templates
│       └── scripts/         e.g. hand-off image export
└── .kobo/                   Generic Kobo documents, synced with the template, not edited per product
    ├── README.md            What Kobo is and why
    ├── PROJECT_SETUP.md     This file
    ├── DESIGNER_WORKFLOW.md Generic designer workflow (copied to docs/ during setup)
    ├── INITIAL_ANALYSIS_INSTRUCTIONS.md
    └── INITIAL_PROJECT_INSTRUCTIONS.md
```

**`.kobo/` vs everything else.** `.kobo/` holds the **generic Kobo documents**: what Kobo is, how to set one up, the analysis instructions and the generic designer workflow. They are the same in every Kobo, are **not edited per product**, and can be **synced** from the template when it changes. **Everything outside `.kobo/` is owned by the project.** Setup copies what the project needs from `.kobo/` (such as `DESIGNER_WORKFLOW.md`) into `docs/`, where it can be adapted. The output of the setup documents is stored in `docs/setup/`, and the knowledge documents from the project-context run go in `knowledge/`. Nothing day to day reads from `.kobo/` directly.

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

Rules:
- **Pages live in a prototype. Layouts and components live in the goal**, so all its prototypes can use them.
- **Copy a Library page only when it changes.** A prototype's flow points to Library pages it uses unchanged. A page is copied into the prototype only when it's modified, so hand-off shows exactly what changed.
- **Research** for a goal always goes in its `research/` folder.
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

`library/mock-data/` is organized by **entity** (orders, customers, users). Each entity has:
- **types**: the shape of the entity, reused by every page;
- **sample data**: realistic, well-formed examples.

**Edge-case data** (very long names, missing optional fields, zero and very large numbers, empty lists, unusual characters) is made **per prototype**, in the prototype's `mock-data/` folder, using the shared types. It isn't shared for now.

## 6. Initial rules for the AI designer agent (seed for AGENTS.md)

- The designer works in **workflows**, not code. Never require the designer to read or edit code. Explain results in design terms.
- Everything is built on the **ui-kit**. Build only from foundations, the ui-kit, the Library, and the current goal's own local items.
- **The ui-kit is shared with the product.** Don't change it directly. If something is missing or needs to change, help the designer make a **ui-kit proposal** (`docs/DESIGNER_WORKFLOW.md` 4.13).
- Start new pages from **current-product pages** in the Library where one fits.
- Never hard-code colors, spacing, font sizes or shadows. Use tokens.
- Follow the main project's coding style and rules.
- Never add a back end, network calls or real business logic. Use local state and mock data.
- Keep a goal's work inside its own folder until it's **published**. Follow the folder rules in section 5: pages in prototypes, layouts and components in the goal, copy a Library page only when it changes.
- Save everything the designer collects for a goal in its `research/` folder.
- Use shared types and sample data from `library/mock-data/`. Make edge-case data in the prototype's own `mock-data/` folder.
- Give every item a `README.md` and keep it up to date.
- Every page must work in every supported theme.
- When a goal is finished, help the designer choose what to publish: flag possible duplicates of Library items and suggest candidates.
- The designer is the decision-maker on design questions. Ask when unsure.

## 7. Glossary

| Term | Meaning |
|------|---------|
| Kobo | The design platform: a repository (or folder) where designers and the AI designer work. Replaces Figma. |
| kobo-template | The shared starting point every Kobo is copied from. |
| Main project | The existing production software that the designs are for. |
| Foundations | Tokens, themes, typography, fonts, icons, base styles. |
| ui-kit | The building blocks everything is built on, ideally shared with the main product. |
| ui-kit proposal | A designer's addition or change to the ui-kit, used in Kobo until the product team adds it to the product's ui-kit. |
| Layout | A page frame: app shell and content areas. |
| Component | A reusable piece of UI built from ui-kit pieces. |
| Page | A full screen built from components and ui-kit pieces, placed in a layout. |
| State | A named version of a page: a condition (empty, loading, error, by role) or a small alternative. |
| Current-product page | A rebuilt copy of an existing product page, kept in the Library as a starting point. |
| Prototype | One idea or outcome: pages and their states linked into a clickable flow. |
| Goal | The unit of work: one purpose, often a Jira ticket, holding one or more prototypes with the brief, decisions, review notes and hand-off. |
| Local | Belongs to one goal only. |
| Research | Everything a designer collects for a goal, stored in the goal's `research/` folder. |
| Mock-data | Made-up data for designs: shared types and sample data in the Library, edge-case data per prototype. |
| Library | The shared, published layouts, components and pages. |
| Publish | Make a local layout, component or page shared, usually when finishing a goal. |
| Hand-off | What developers receive: images, prototype builds (possibly with shared code) and documentation. |
| AI designer | The AI agent that carries out the workflows under the designer's direction. |
