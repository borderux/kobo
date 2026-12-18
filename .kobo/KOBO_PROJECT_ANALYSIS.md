# Kobo Project Analysis — Instructions for the AI Agent in the Source Project

You are running inside the **source project**, an existing software product. You are working with a **person who may not know this project well**. The project may be large and complex: a monorepo, many apps, several front ends, legacy and new code side by side.

This file is **standalone**: the person copied it into the source project from a Kobo, and you won't have the other Kobo documents. Everything you need is here. Read this section first so you understand the point of the work.

## Why you're doing this

### What Kobo is

**Kobo** (工房, Japanese for a craftsperson's workshop) is a design workspace where designers work with AI in real product code. It **replaces Figma** as the main place designers work. Each product gets its own Kobo: a lightweight repository (or a self-contained folder) set up for one source project.

In a Kobo, a human designer directs and an **AI designer** agent does the production work. Together they build layouts, components and pages from the product's own **ui-kit** (its basic building blocks, ideally the same package the product uses), and link them into clickable **prototypes**, grouped into **goals** (units of work, often a ticket). Developers receive images, prototype builds and documentation. The designer never needs to read the code.

### Why it matters

Static design files drift from the real product: colors, spacing, components and states are redrawn by hand and slowly stop matching what's built, and developers rebuild from pictures and guess at the details. Designs made in code, from the product's own tokens, themes, fonts, icons and ui-kit, look and behave like the real product. But the real product's code carries back ends, data and architecture a designer shouldn't have to deal with. A Kobo is a **simple, front-end-only copy of the product's look**, without its back end or complexity.

### What your analysis is for

A Kobo can only look like the product if someone captures how the product is built and what it's about. That's your job. After you finish, the person copies `kobo-project-analysis.zip` into a new Kobo, and a different AI agent uses it to set the Kobo up. That agent **cannot see the source project**, only what you write and copy. It will:

- **From Part 1 (technology):** set up the same toolchain and coding style, use the token, theme, font and icon files you copied, install or recreate the ui-kit, create a starting layout for each app shell, and **rebuild** the product's main page from your description and screenshots. The goal is a Kobo that works; more existing pages are brought over later, with separate instructions.
- **From Part 2 (background):** give the designer and the AI designer a glossary, product overview, people list and preliminary personas, so designs use the product's real terms and fit its users.

So write for a reader who has never seen this codebase. Be complete about what affects the look, and leave out everything else. Kobo must **look like the source project**, **follow its coding style and rules**, stay **simple**, and carry **as little of the source project's code and IP as possible**.

### What you'll do

Together with the person you will:

1. **Find the one user interface** they want to design for (section 3).
2. **Part 1, Technology:** capture **just enough** about how that UI is built and styled for a Kobo to set up a **simple environment that builds and looks like it** (section 4).
3. **Part 2, Background:** capture **what the product is, the language it uses, who works on it and who uses it**, so a designer can understand the product and its requirements without reading the code (section 5). Do this part unless the person declines.

---

## 1. Ground rules

**For both parts:**
1. **Don't assume anything about the technology.** Most projects will be web apps, and many will use React, but you must not assume either. The target could be a web app, a desktop app (Electron, Tauri, WPF, WinUI, Qt, GTK, Swing, JavaFX), a mobile app (SwiftUI, UIKit, Jetpack Compose, Android Views, React Native, Flutter), an embedded web view, or something else. Find the evidence, then **confirm with the person**.
2. **One system only.** The analysis covers exactly **one** target UI. If there are several candidates, the person chooses one. If they need another, the analysis is run again separately.
3. **Ask, don't guess.** The person may not know the technical answers, but may know things the repository doesn't: what the product is called, who the customers are, who owns it. Ask in plain language, offer options you found, and propose a best guess they can confirm. Record every answer.
4. **Read-only.** Do not modify anything in the source project. The only place you write is `_setup-handoff/` (section 2).
5. **No secrets, ever.** Never copy `.env` files, tokens, keys, certificates or registry credentials, even if you find them in docs or history. Record only the *fact* that access is needed (for example "private npm registry at X requires an auth token").
6. **Cite sources.** Every statement names the file path(s) or commit history it comes from, or "per user" if the person told you.
7. **Say when you don't know.** Write `UNKNOWN`, explain what you checked, and add an open question.
8. **Ignore Figma.** Kobo replaces Figma. If Figma references exist, note them in one line.

**Part 1, Technology:**
9. **Describe by default, copy only when necessary,** following the copy policy in section 4.1.
10. **Initial and simple.** Capture what's needed for a **starting environment that works**: the build toolchain, the styling foundations (tokens, themes, fonts, icons), **descriptions** of the base building-block components and app shells, and the main page. Leave out everything else.
11. **Front end only.** Ignore back end, APIs, data, auth, business logic, state management, tests, CI/CD, infrastructure and analytics, except to note that a UI component *depends on* one of them.
12. **Don't run the back end.** Only run front-end commands if they're needed to confirm something, and only if they work without back-end services or secrets.

**Part 2, Background:**
13. **Summarize, don't copy.** Write your own plain-language summaries for a **designer**, not an engineer. Do not paste documents, specs, code or long passages. Short quotes (a UI label, a term's exact spelling) are fine.
14. **Separate fact from inference.** Mark anything you inferred rather than read directly as *(inferred)*. Personas are entirely inference and must be labeled **preliminary**.
15. **Back end is in scope as *knowledge*, not code.** You may read back-end code, data models, APIs and docs to understand terms, features and roles. Describe what you learn. Don't copy the code.
16. **Repository and person only.** Use only the source project repository and the person's answers. Documents outside the repository (external wikis, requirement docs, help centers, marketing sites) are **out of scope**. If the person mentions them, list them in `CONTEXT_NOTES.md` for later, but don't use them.

## 2. Deliverables

Write everything to **`_setup-handoff/`** at the root of the source project. Do not commit it.

```
_setup-handoff/
├── technology/                  # Part 1
│   ├── TECHNOLOGY_FINDINGS.md   # Your answers, using the template in section 4.4
│   └── bundle/                  # The small set of copied files (section 4.3)
├── background/                  # Part 2 (unless the person declined)
│   ├── GLOSSARY.md              # Terms a designer needs to understand the product and its requirements
│   ├── PRODUCT.md               # What the product is, its purpose, how people interact with it, major features
│   ├── PEOPLE.md                # People involved: name, work email if found, role, relation to the project
│   ├── PERSONAS.md              # PRELIMINARY personas: hypotheses, not research
│   └── CONTEXT_NOTES.md         # Snapshot and sources consulted
└── kobo-project-analysis.zip    # Zip of technology/ and background/
```

The background documents go into the Kobo's `knowledge/` folder, where the AI designer uses them as reference, for example to use the right terms in designs.

---

## 3. Discovery conversation (do this first)

Do **not** start either part until the scope is confirmed.

### A1. Shallow scan (a few minutes, no deep reading)
Look at the top-level structure, READMEs, workspace or solution files and dependency manifests. Build a **plain-language map of every user interface** you can find. For each candidate:
- A name and the path where it lives.
- What it seems to be, in plain words ("customer-facing web portal", "internal admin console", "iOS app", "desktop installer UI", "marketing site", "component library", "Storybook").
- The technology you **think** it uses and the **evidence** for it (file types, manifest entries, config files).
- Signs of activity or status: recent changes, "legacy" or "v2" naming, deprecation notes.

Also note any **shared UI library** or design-system package that several UIs use.

### A2. Interview the person
Explain briefly what you're doing and that they don't need technical knowledge. Ask a few questions at a time, in plain language, offering choices from your scan where you can. Adapt as you go. Suggested questions:

1. **What will you be designing?** A product, feature, area or set of screens, in your own words.
2. **What is the product called**, and how would you describe it in one sentence?
3. **Who uses it?** Customers, internal staff, partners, admins? Are there different kinds of users?
4. **How do people use it?** In a web browser, a desktop app, a phone or tablet app, or inside another product?
5. **Can you show me?** A URL, a screenshot, an app name, a menu path or a team name helps me match it to the code.
6. **Here are the user interfaces I found:** *(your list from A1, in plain words)*. Which one is it? Or is it none of these?
7. **Is there an old and a new version** of this UI? Which one should new designs match?
8. **Do you know of different looks?** Dark mode, multiple brands, customer-specific colors? ("I don't know" is fine.)
9. **Can you get screenshots** of the main page? *(Optional, and very helpful.)*
10. **Who do you know is involved?** Product owner, designers, engineering leads, stakeholders.
11. **Are there words or acronyms** you've heard on this project and didn't understand?

Tell the person you'll also do Part 2, the background (glossary, product overview, people, preliminary personas), unless they'd rather skip it.

If the person doesn't know an answer, use the evidence to **propose your best answer and ask them to confirm**. If they want more than one system, ask them to **pick one for now**. The others can be analyzed in separate runs.

### A3. Confirm the scope
Write back a short **scope statement** and get an explicit "yes":

> **Target system:** *name* at *path*
> **What it is:** *plain-language description*
> **Platform:** *web browser / desktop / mobile / other*
> **UI technology:** *framework or toolkit, with version if known*
> **Shared UI library it uses:** *name and path, or none*
> **Explicitly out of scope:** *the other UIs you found*

### A4. Platform check
Kobo is expected to run on a **web-style UI stack** that a designer can open locally.
- If the target is built with web technology (including Electron, Tauri, web views, and React Native or Flutter with a web target), continue with Part 1 in full.
- If it is **not** (for example SwiftUI, Jetpack Compose, WPF, Qt), **don't stop**. Continue Part 1 for the **foundations** (tokens, themes, fonts, icons, component descriptions), which are useful either way. Skip the toolchain copy, and add a **blocking question** to the findings: *"The target UI is built with X, not web technology. How should Kobo mimic it?"*

---

## 4. Part 1: Technology

### 4.1 Copy policy: what may come over

**Rule of thumb:** if Kobo could recreate something from a good description, **describe it**. Copy a file only when its **exact contents** are needed for Kobo to **build** or to **look identical**.

| Policy | What | Notes |
|--------|------|-------|
| **Copy (necessary)** | Build and toolchain config for the target UI: dependency manifest, lockfile, compiler/bundler config, styling-pipeline config | Copy, then note which parts are back-end, test or deploy-only so Kobo can trim them. Redact credentials. |
| **Copy (necessary)** | Code-style config: lint, format and editor config files for the target UI | So Kobo follows the same rules. Note which rules only apply to back-end or test code. |
| **Copy (necessary)** | Design-token and theme **value** files: colors, typography, spacing, radius, shadows, theme definitions | Exact values are needed to look identical. Don't retype them. |
| **Copy (necessary)** | Global/base styles and resets that every screen depends on | Only the base layer, not feature or page styles. |
| **Copy (necessary)** | Font files and font-loading declarations, **only if self-hosted** | If fonts come from a public package or hosted service, record the package or URL instead. |
| **Copy (necessary)** | Custom icons and logos used by the base components | If icons come from a public package, record the package and version instead of copying files. |
| **Ask the person first** | Any **component source code**, Storybook config, or any file not listed above | Explain why it's needed and what the alternative is. Copy only with a yes, and record the approval in the findings. |
| **Never** | Screens and feature code, business logic, API/data code, tests, docs and product content, secrets, the full component library | Describe what's needed instead. |

Everything else is **described in the findings**: component APIs and variants, layout patterns, provider setup, conventions, and so on.

Every copied file must appear in the bundle's `MANIFEST.md` with a **justification**.

### 4.2 Analysis

Answer each section in the findings. Every section says what to **describe** and what may be **copied** under section 4.1. Use terms that fit the platform you found. Not every question will apply. Mark those `N/A` with a reason.

#### B1. Toolchain and build (for the target system only)
**Describe:**
- Language(s) and versions.
- UI framework or toolkit and exact version, plus any meta-framework or app framework.
- Build tool, bundler or compiler, and dev server or preview tool, with versions.
- Runtime and SDK versions (for example Node version, .NET SDK, Xcode or Android SDK level).
- Package manager and version. Monorepo or workspace tooling, and how the target system is built inside it.
- Build config that affects how UI renders: path aliases, asset and SVG handling, style processing, global imports.
- Private registries or internal packages needed to build. Record locations, **never credentials**.
- **Minimum dependency list:** only the packages needed to build and render the UI foundations and base components (framework, styling, UI library, icons, fonts, class/variant helpers), with exact versions.
- **Explicitly excluded dependencies:** notable packages that should **not** come over (data, state, routing, auth, analytics, testing, etc.).
- **Coding style and rules:** lint and format tools and their key rules, editor config, file and folder structure for UI code, naming conventions (files, components, props, styles, tests), import conventions, and any written contribution or style guides. Kobo follows these rules, so describe them clearly.

**May copy:** the target system's dependency manifest, lockfile, compiler/bundler config, styling-pipeline config, and lint/format/editor config. Note which parts Kobo should trim.

#### B2. Styling approach
**Describe:**
- How UI is styled (for example CSS files, CSS Modules, Sass, utility classes like Tailwind, CSS-in-JS, a component library's theming system, platform style/resource files). Which approach is dominant and which is legacy?
- Base/global styles and resets, and where they apply.
- How variants and states are expressed (helpers, conventions).
- Responsive breakpoints or adaptive layout rules.
- Focus, hover, pressed and disabled conventions; accessibility styling; motion and animation approach.

**May copy:** base/global styles and resets, and styling-framework config (for example a Tailwind config) if the exact values are needed.

#### B3. Design tokens
**Describe:**
- Where tokens are defined and in what format. Is there a token build step?
- Which categories exist (color, typography, spacing, sizing, radius, border, shadow/elevation, z-index, opacity, motion, breakpoints)?
- Layers (raw palette → semantic → component). Which layer do components use?
- How often components bypass tokens with hard-coded values, with an estimate and examples.

**May copy:** token value files. If there's a build step, copy the **built output** (and the source only if the build output alone isn't usable).

#### B4. Themes and brands
Answer each one explicitly, even if the answer is "no":
- How many themes are there, and which is the default?
- Is there dark mode? How is it switched?
- Are there multiple brands, products or white-label/customer themes? Are they built in, or loaded at runtime? If at runtime, describe the shape and capture **one representative example** as a static file (with the person's OK if it contains customer data).
- Are there density or size modes?
- Is right-to-left supported?
- How do components receive the theme?

**May copy:** theme definition files (values only).

#### B5. Typography and fonts
**Describe:** font families and weights, where they come from (self-hosted, public package, hosted service, platform system font), how they're loaded, and where the type scale is defined. Note any licensing information.

**May copy:** self-hosted font files and their loading declarations only. For anything else, record the package name, URL or kit ID.

#### B6. Icons and brand assets
**Describe:** the icon system (public package and version, custom set, sprite, font, platform icons), how icons are used in code, and which logos and brand images the base UI uses.

**May copy:** custom icons and logos needed by the base components and app shells. For public icon packages, record the package and version only.

#### B7. Shared UI library and base components
Find where the target system's building-block components come from:
1. An internal shared UI package in this repo.
2. An internal package from a private registry.
3. A third-party library (themed or not).
4. A folder of shared components inside the app.
5. A mix of the above, including app-level wrappers around a base library.

**Describe:**
- The library's name, location, version and how the app consumes it.
- Whether the app wraps or extends it, and how.
- Whether there's component documentation (Storybook or similar, docs site, READMEs).
- General component conventions (file structure, how variants, sizes and states are expressed, composition patterns).

**Sharing the ui-kit with Kobo.** Kobo is built on the product's ui-kit and should ideally **use it directly, shared with the product**, and designers may **contribute** changes back to it. Find out and describe:
- Can Kobo **install** the ui-kit as a package (published, or from a workspace/registry)? Name, version, registry, and any access needed.
- If it's only a folder inside the app, could it be **extracted or published** as a package? What would block that (coupling to app code, build setup)?
- Who **owns** the ui-kit (team or people, from `CODEOWNERS` or docs), where its source lives, and how changes are made and released (review process, versioning, changelog).
- How a **contribution from a designer** could reach it (for example a pull request to its repository).
- Your **recommendation**: share the package as-is, extract it first, or recreate it in Kobo from descriptions (the fallback).

**May copy:** nothing by default. If the base library is a **package Kobo can install**, record the exact name, version and registry. That way it's used, not copied. Any source copy requires the person's approval.

#### B8. Component inventory and descriptions
Inventory the base library's components and the app's widely shared components. Classify each:

| Tier | Definition | Examples | Initial action |
|------|------------|----------|----------------|
| **T0 Foundations** | Tokens, themes, fonts, icons, base styles | — | Covered in B2–B6 |
| **T1 Primitives** | Single-purpose, no domain knowledge, no data | Button, Text input, Checkbox, Radio, Switch, Select, Label, Text/Heading, Link, Badge, Avatar, Icon, Spinner, Divider, Tooltip | **Describe in detail** |
| **T2 Composites** | Built from T1, still domain-free | Form field, Card, Dialog, Popover, Menu, Tabs, Accordion, Toast, Alert, Pagination, simple Table, Empty state | **Describe** (mark decoupled vs coupled) |
| **T3 App/domain** | Knows business entities, fetches data, uses app state, auth or routing | User menu with session, data tables bound to APIs | **List only** |
| **Layout / App shell** | Page frame: header, navigation, sidebar, page layout, grid/stack | App shell, Side nav, Page layout | **Describe each app shell** separately (structure, dimensions, tokens used). Each becomes a starting layout in Kobo. |

**App shells.** The target system may have **more than one app shell** (for example a customer area and an admin area, or a signed-out shell and a signed-in shell). Find and list **every** app shell, say where each is used, and describe each one in the findings.

For each **T1 and T2** component, and **each app shell**, describe enough for Kobo to **recreate its own version without the source**:
- Purpose and when it's used.
- Props or inputs (name, type, default) at a summary level.
- Variants, sizes and states (default, hover, focus, active, disabled, error, loading, selected).
- Which tokens it uses for color, spacing, type, radius and shadow.
- Anatomy (its parts and how they're arranged).
- Whether it depends on the base library (and which part) or is custom.
- **Coupling:** anything it uses beyond framework, styling, tokens, icons and pure utilities (data, state, routing, i18n, auth, feature flags, analytics), and what a design version would replace it with.

Present it as a table first, then a short description per component:
`Name | Tier | Source path | Built on (base lib / custom) | Coupled to | Variants/sizes | Documented? | Recommend for initial ui-kit (yes/later/no)`

#### B9. Runtime setup needed to render
**Describe** everything around the app root that the UI needs in order to **look right**: theme providers, base style injection, font loading, icon setup, portal or overlay roots, locale/direction settings, root document or window attributes. For each one, say whether it's needed for **visuals** or only for app behavior, and what a simple stand-in would be.

**May copy:** nothing by default.

#### B10. Other things that affect the look
**Describe**, briefly: whether text goes through an i18n system and its visible conventions (capitalization, date, number and currency formats; Kobo will use plain strings); whether Storybook or a similar preview tool exists and whether it runs without the back end; and anything else that changes how the UI looks, such as browser or OS support targets, third-party injected styles, legacy styling still in use or feature-flagged visual variants.

**May copy:** with the person's approval, only the **minimal preview-tool configuration** needed for Kobo to match how components are previewed. Never stories or docs content.

#### B11. The main page
The Kobo starts with **one** of the product's existing pages, rebuilt (not copied), so designers can start new work from it and the setup can be checked against the real product. More pages are brought over later, with separate instructions.

1. **Pick the page with the person.** Suggest the page new designs are most likely to start from, usually the main screen after signing in. Record the choice.
2. **Capture it:**
   - **Screenshots** of each important **state** (normal, empty, loading, error, different roles, mobile if relevant), in `pages/<area>-<page>/`. If you can't capture them without the back end, ask the person. If they can't provide them now, **don't wait**: note it as a non-blocking gap and carry on.
   - **Composition:** layout or app shell → sections → components and ui-kit pieces, top to bottom. Note anything custom or one-off.
   - **States:** what changes in each state.
   - **Data shown:** simple field lists per entity, with an example value for each (for example *order: number "10234", customer "Acme Co", status "Shipped", total "$1,240.00", date "Dec 3"*). Use **made-up example values**, never real customer data. This becomes the page's mock data.
   - **Interactions:** what the main buttons, links and controls do (in words).
   - Source route and today's date.
3. **Describe, don't copy.** Never copy page source code.

### 4.3 Bundle layout

Keep the bundle **small**. Leave empty folders out.

```
technology/bundle/
├── MANIFEST.md        # Every file: bundle path | original path | policy (necessary / approved) | justification
├── config/            # B1: dependency manifest, lockfile, build/styling config (credentials redacted)
├── tokens/            # B3: token value files
├── themes/            # B4: theme definitions (values only)
├── styles/            # B2: base/global styles and resets
├── fonts/             # B5: self-hosted fonts only
├── icons/             # B6: custom icons only
├── assets/            # B6: logos and brand images used by base UI
├── pages/             # B11: screenshots of the main page, one per state
├── screenshots/       # B10: component screenshots from the preview tool, if it runs without the back end (optional)
└── approved/          # Anything copied with the person's approval, with the reason in MANIFEST.md
```

### 4.4 Findings document template

Write `technology/TECHNOLOGY_FINDINGS.md` with exactly these headings. Every section must be present. Use `N/A` or `UNKNOWN` with a reason where needed.

```markdown
# Technology Findings

## 0. Snapshot
- Repository:
- Branch / commit SHA:
- Date of analysis:
- Analyzed by: (agent/model) with (person's name/role)

## 1. Confirmed scope
The scope statement from step A3, exactly as confirmed by the person.

## 2. Discovery
### 2.1 User interfaces found (A1 map)
### 2.2 Interview log (question → answer → source: person / code evidence)
### 2.3 Platform check result (A4)

## 3. Executive summary
5–10 bullets: platform and stack, styling approach, base UI library, themes/brands,
fonts and icons, recommended initial kit size, biggest risks.

## 4. Quick facts
| Item | Value | Source |
|------|-------|--------|
| Platform | | |
| Language(s) + versions | | |
| UI framework / toolkit + version | | |
| Build tool / bundler + version | | |
| Runtime / SDK version | | |
| Package manager + version | | |
| Styling approach | | |
| Token format | | |
| Base UI library (+ version, installable?) | | |
| Icon source | | |
| Fonts | | |
| Themes / dark mode | | |
| Brands / white-label | | |
| Component preview tool (e.g. Storybook) | | |

## B1–B11
One section per analysis area in section 4.2, in order, with the same titles.
B4: answer every question explicitly. B7: include how Kobo can share the ui-kit and how contributions could reach it.
B8: the inventory table, then a description of each T1/T2 component and every app shell.

## 5. Recommendations for Kobo
Ordered steps for setting up the initial environment: what to install, which copied files go where,
which components to recreate first, and what to leave for later.

## 6. Risks and gotchas
## 7. Open questions (from Part 1 and Part 2)
### 7.1 Blocking (must be answered before setting up Kobo)
### 7.2 Non-blocking (including missing screenshots)

## 8. Files copied
Summary of the bundle and the approvals given. Full list in MANIFEST.md.
```

---

## 5. Part 2: Background

Do this part unless the person declined it. The documents should **focus on the confirmed target**, but include product-wide context a designer needs to understand it (for example the overall product's purpose, or shared terms). Record any new questions and answers in the interview log in `TECHNOLOGY_FINDINGS.md`.

### 5.1 Sources to read

Go through all of the following that exist. Each one is useful for specific documents:

| Source | Useful for |
|--------|-----------|
| READMEs, `docs/` folders, wikis in the repo, architecture decision records, design docs, specs | Product, glossary, people |
| Changelogs, release notes, version history | Product (features, history) |
| **UI text**: labels, menu items, page titles, button text, help text, error messages, translation/locale files | Glossary (the words users actually see), product (features, navigation) |
| **Navigation and route/screen definitions** | Product (main areas, structure) |
| **Roles, permissions, user types, plans/tiers, feature flags** | Product (ways of interacting), personas |
| **Domain/data models**, entity and type names, enums and status values, API endpoint names | Glossary (domain concepts), product (features) |
| Onboarding flows, emails and notification templates | Product (interaction channels), personas |
| Analytics event names | Product (important actions) |
| `CODEOWNERS`, package manifests (author/maintainer fields), git commit history, docs authorship | People |
| Issue/PR templates, contribution guides | People (process), glossary (internal jargon) |
| Test fixtures and seed/demo data | Glossary and product examples only. **Never** as a source of people (see section 5.4). |

Read broadly, but don't try to read everything in a very large repository. Prioritize docs, UI text, navigation, roles and domain models.

### 5.2 GLOSSARY.md

#### What to include
Terms a designer would hear or see while working on this product and its requirements:
- **Domain terms**: the business concepts the product deals with (for example "Policy", "Shipment", "Tenant", "Workspace").
- **Product and feature names**, including internal code names and how they map to what users see.
- **User roles and account types.**
- **Statuses, states and lifecycle values** shown in the UI (for example Draft → Submitted → Approved).
- **Acronyms and internal jargon** used in docs and conversations.
- **UI-specific names** for areas of the product (for example "the Hub", "Command Bar").

#### What to leave out
Generic technology terms (for example "API", "React", "database") unless they appear in the product's UI or a designer is likely to run into them in requirements.

#### One entry per concept
Each **concept** gets **one entry** under **one preferred term**. Every other word used for the same concept (in the UI, code, docs, data or conversation) is listed **as a variant inside that entry**, not as a separate entry.

**Choosing the preferred term**, in this order:
1. The term **users see in the UI**.
2. If the UI uses more than one, the one used **most often in the UI**.
3. If the concept doesn't appear in the UI, the term used most often in **docs**, then in **code**.

Mark the preferred term *(chosen by AI, confirm)* whenever the choice wasn't clear-cut.

**One word, several meanings:** make a separate entry for each meaning, with a short qualifier in brackets (for example **Account (billing)** and **Account (login)**), and cross-reference them.

#### Format

```markdown
# Glossary

> Generated by AI from the source project on <date> (commit <SHA>). Review before relying on it.

## Index
| Preferred term | Also known as | One-line definition |
|----------------|---------------|---------------------|

## Terms
### <Preferred term>
**Category:** Domain / Feature / Role / Status / Acronym / Jargon / UI area
**Definition:** plain language (mark *(inferred)* if inferred)
**Variants:** each other word for it, where it's used (UI / code / docs / data) and its source
**Related terms:** links to other entries

## Inconsistencies
Concepts with conflicting names or meanings, each with one line on why it matters for design
(e.g. "UI says Company on settings but Account on billing").
```

Sort alphabetically. Statuses can be grouped under their parent concept (for example **Order status**: Draft → Submitted → Approved).

### 5.3 PRODUCT.md

```markdown
# Product Overview

> Generated by AI from the source project on <date> (commit <SHA>). Review before relying on it.

## 1. In one sentence
## 2. What kind of product it is
(e.g. B2B SaaS web app, consumer mobile app, internal tool, developer platform, device software)
## 3. Purpose
The problems it solves and for whom. The value it provides.
## 4. Who it's for
Customer types, user types and roles at a high level (details go in PERSONAS.md).
## 5. Ways people interact with it
Every channel and surface: web app, desktop app, mobile app, admin console, public site,
API/integrations, CLI, email/SMS/push notifications, embedded widgets, reports/exports, support tools.
For each: who uses it, and what for.
## 6. Structure and main areas
The main navigation or areas of the product, as a simple outline.
## 7. Major features
For each feature: name (as users see it) | what it does | who uses it | where it lives | status
(current / beta / behind a flag / legacy) | source.
## 8. Key workflows
3–7 of the most important end-to-end things users do, as short step lists.
## 9. Roles, permissions and plans
Which roles, tiers or plans exist and how they change what someone can see or do.
## 10. Integrations and related products
## 11. History and direction
Versions, legacy vs new areas, anything that suggests where the product is heading.
## 12. Focus area for design
What the confirmed scope covers and how it fits into the whole product.
## 13. Open questions
```

Keep it to what a designer needs. Aim for something readable in 10–15 minutes.

### 5.4 PEOPLE.md

#### What to include
People who **work on or with the project**: product owners and managers, designers, engineering leads, frequent contributors, code owners, stakeholders named in docs, and people the person tells you about.

For each person, record **only work-related information** found in project sources or given by the person:
- Name
- **Work** email, if it appears in project sources (commit metadata, `CODEOWNERS`, docs, manifests)
- Role or title, if stated. Otherwise an inferred role from their work, marked *(inferred)*.
- Relation to the project (for example "maintains the shared UI library", "wrote the billing specs", "owns the mobile app")
- Areas of the codebase or product they're associated with
- Activity: roughly when they were active (for example "active through 2026", "last commit 2023")
- Source

#### What to leave out
- **Personal contact details**: personal email addresses (gmail, outlook, etc.), phone numbers, home addresses, social profiles. If a person only appears with a personal email, record their name without the email.
- **Customers, end users or anyone in test data, fixtures, logs, support tickets or seed data.** Those are not project people.
- Bots and automated accounts (list them in one line at the end if useful).
- Opinions or evaluations of people's work.

#### Format

```markdown
# People

> Generated by AI from the source project on <date> (commit <SHA>).
> Work-related information from project sources only. Review before sharing.

## Key contacts for design
The few people a designer is most likely to need (product owner, UI library owner, etc.), if identifiable.

## Everyone
| Name | Work email | Role | Relation to the project | Areas | Active | Source |
|------|-----------|------|-------------------------|-------|--------|--------|

## Teams or groups
Any team names found (e.g. from CODEOWNERS) and what they own.
```

When git history is large, focus on **recent and frequent** contributors to the target area, plus anyone named in docs as an owner or decision-maker. Don't list every contributor ever.

### 5.5 PERSONAS.md

**These personas are preliminary.** They are your **analysis and hypotheses**, based on the product's features, roles, permissions, UI text and docs, plus general knowledge of this type of product. They are **not** based on user research. Say so clearly at the top, and keep saying so in how each persona is written.

```markdown
# Personas (PRELIMINARY)

> ⚠️ PRELIMINARY — AI-generated hypotheses, not user research.
> Based on evidence in the source project (roles, features, docs) and general knowledge of
> <type of product>. Validate with real users and stakeholders before relying on these.
> Generated <date> (commit <SHA>).

## Summary
| Persona | One-line description | Primary surfaces | Confidence |
|---------|---------------------|------------------|------------|

## <Persona title>
- **Confidence:** High / Medium / Low, and why
- **Evidence in the project:** roles, permissions, features or docs that point to this persona (with sources)
- **Who they are:** role, context, how technical they are (hypothesis)
- **Goals:** what they're trying to get done
- **Key tasks:** the features and workflows they'd use (link to PRODUCT.md features)
- **How and when they use it:** surfaces, frequency, environment (desk, mobile, on the go, under time pressure)
- **Likely pain points:** (hypothesis)
- **What we'd need to validate:** specific questions to ask real users

## Personas this type of product often has that we found no evidence for
## Open questions
```

Guidance:
- Use **role-based titles** (for example "Operations Manager", "Field Technician", "Account Admin"). Don't invent names, photos or demographic details.
- Usually 3–6 personas. Include **admin or back-office** users if the product has them. They are often overlooked by designers.
- Base confidence on how much evidence you found, not on how plausible it sounds.

### 5.6 CONTEXT_NOTES.md

```markdown
# Background — Notes
## Snapshot (repository, branch/commit SHA, date, analyzed by, with whom)
## Sources consulted (folders/files read in the repository)
## Outside documents mentioned by the person (not used; for a later run)
## Sources not available or skipped (and why)
```

The confirmed scope, the interview log and open questions are in `technology/TECHNOLOGY_FINDINGS.md`. Don't repeat them here.

## 6. Finish checklist

- [ ] The person confirmed the scope, and it covers **exactly one** system.
- [ ] Every findings section is present, or marked `N/A`/`UNKNOWN` with a reason.
- [ ] Every T1/T2 component and **every app shell** is described well enough to recreate without the source.
- [ ] The main page is captured: composition, states, data fields (made-up values only), interactions, and screenshots or a noted gap.
- [ ] Every copied file is in `MANIFEST.md` with a justification, and a search of the bundle for `token`, `secret`, `password`, `_authToken`, `apiKey` and `BEGIN` found no secrets.
- [ ] Unless the person declined Part 2: all four background documents and `CONTEXT_NOTES.md` exist, and PERSONAS.md is labeled **PRELIMINARY**.
- [ ] `kobo-project-analysis.zip` contains `technology/` and `background/`, and its size is reported.
- [ ] Nothing outside `_setup-handoff/` changed.

When finished, tell the person in plain language where `kobo-project-analysis.zip` is, give a short summary of what you found (including a 3–5 line summary of the product as you understand it), and list any blocking questions. Unless they declined Part 2, remind them to **review PEOPLE.md before sharing it**.
