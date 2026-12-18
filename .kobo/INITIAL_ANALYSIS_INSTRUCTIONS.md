# Initial Analysis — Instructions for the AI Agent in the Main Project

You are running inside the **main project**, an existing software product. You are working with a **person who may not know this project well**. The project may be large and complex: a monorepo, many apps, several front ends, legacy and new code side by side.

Together you will:

1. **Find the one user interface** the person wants to design for.
2. Capture **just enough** about how that UI is built and styled for a separate **Kobo** (our design platform) to set up a **simple environment that builds and looks like it**.

Background: **Kobo** is the design platform that replaces Figma. It's a lightweight repo (or a self-contained folder) where a human designer and an AI designer agent build layouts, components and pages on the product's **ui-kit**, and assemble them into interactive prototypes, grouped into **goals** (units of work). Kobo starts with a set of the product's existing pages, rebuilt from descriptions and screenshots. Hand-off to developers is images, prototype builds and documentation. Kobo needs to **look like the main project**, **follow its coding style and rules**, stay **simple**, and carry **as little of the main project's code and IP as possible**.

---

## 1. Ground rules

1. **Don't assume anything about the technology.** Most projects will be web apps, and many will use React, but you must not assume either. The target could be a web app, a desktop app (Electron, Tauri, WPF, WinUI, Qt, GTK, Swing, JavaFX), a mobile app (SwiftUI, UIKit, Jetpack Compose, Android Views, React Native, Flutter), an embedded web view, or something else. Find the evidence, then **confirm with the person**.
2. **One system only.** The analysis covers exactly **one** target UI. If there are several candidates, the person chooses one. If they need another, the analysis is run again separately.
3. **Ask, don't guess.** The person may not know the technical answers. Ask in plain language, offer options you found in the code, and propose a best guess they can confirm. Record every answer.
4. **Describe by default, copy only when necessary.** See section 3. The goal is to bring over the **minimum** needed to build and style Kobo, not the main project's code.
5. **Initial and simple.** Capture what's needed for the **starting environment**: the build toolchain, the styling foundations (tokens, themes, fonts, icons) and **descriptions** of the base building-block components. Leave out everything else.
6. **Read-only.** Do not modify anything in the main project. The only place you write is `_design-handoff/` (section 2).
7. **Front end only.** Ignore back end, APIs, data, auth, business logic, state management, tests, CI/CD and infrastructure, except to note that a UI component *depends on* one of them.
8. **No secrets, ever.** Never copy `.env` files, tokens, keys, certificates or registry credentials. Record only the *fact* that access is needed (for example "private npm registry at X requires an auth token").
9. **Cite sources.** Every statement in the findings names the file path(s) it comes from, or "per user" if the person told you.
10. **Say when you don't know.** Write `UNKNOWN`, explain what you checked, and add an open question.
11. **Ignore Figma.** Kobo replaces Figma. If Figma references exist, note them in one line.
12. **Don't run the back end.** Only run front-end commands if they're needed to confirm something, and only if they work without back-end services or secrets.

## 2. Deliverables

Write everything to **`_design-handoff/`** at the root of the main project. Do not commit it.

```
_design-handoff/
├── INITIAL_ANALYSIS_FINDINGS.md     # Your answers, using the template in section 8
├── initial-analysis-bundle/         # The small set of copied files (section 7)
└── initial-analysis-bundle.zip      # Zip of the bundle folder AND the findings file
```

## 3. Copy policy: what may come over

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

Every copied file must appear in `MANIFEST.md` with a **justification**.

---

## 4. Phase A: Discovery conversation (do this first)

Do **not** start the deep analysis until the scope is confirmed.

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
2. **Who uses it?** Customers, internal staff, partners, admins?
3. **How do people use it?** In a web browser, a desktop app, a phone or tablet app, or inside another product?
4. **Can you show me?** A URL, a screenshot, an app name, a menu path or a team name helps me match it to the code.
5. **Here are the user interfaces I found:** *(your list from A1, in plain words)*. Which one is it? Or is it none of these?
6. **Is there an old and a new version** of this UI? Which one should new designs match?
7. **Do you know of different looks?** Dark mode, multiple brands, customer-specific colors? ("I don't know" is fine.)
8. **Can you get screenshots** of the real UI for reference? *(Optional, and very helpful.)*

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
- If the target is built with web technology (including Electron, Tauri, web views, and React Native or Flutter with a web target), continue with Phase B.
- If it is **not** (for example SwiftUI, Jetpack Compose, WPF, Qt), **don't stop**. Continue Phase B for the **foundations** (tokens, themes, fonts, icons, component descriptions), which are useful either way. Skip the toolchain copy, and add a **blocking question** to the findings: *"The target UI is built with X, not web technology. How should Kobo mimic it?"*

---

## 5. Phase B: Analysis

Answer each section in the findings. Every section says what to **describe** and what may be **copied** under section 3. Use terms that fit the platform you found. Not every question will apply. Mark those `N/A` with a reason.

### B1. Toolchain and build (for the target system only)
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

### B2. Styling approach
**Describe:**
- How UI is styled (for example CSS files, CSS Modules, Sass, utility classes like Tailwind, CSS-in-JS, a component library's theming system, platform style/resource files). Which approach is dominant and which is legacy?
- Base/global styles and resets, and where they apply.
- How variants and states are expressed (helpers, conventions).
- Responsive breakpoints or adaptive layout rules.
- Focus, hover, pressed and disabled conventions; accessibility styling; motion and animation approach.

**May copy:** base/global styles and resets, and styling-framework config (for example a Tailwind config) if the exact values are needed.

### B3. Design tokens
**Describe:**
- Where tokens are defined and in what format. Is there a token build step?
- Which categories exist (color, typography, spacing, sizing, radius, border, shadow/elevation, z-index, opacity, motion, breakpoints)?
- Layers (raw palette → semantic → component). Which layer do components use?
- How often components bypass tokens with hard-coded values, with an estimate and examples.

**May copy:** token value files. If there's a build step, copy the **built output** (and the source only if the build output alone isn't usable).

### B4. Themes and brands
Answer each one explicitly, even if the answer is "no":
- How many themes are there, and which is the default?
- Is there dark mode? How is it switched?
- Are there multiple brands, products or white-label/customer themes? Are they built in, or loaded at runtime? If at runtime, describe the shape and capture **one representative example** as a static file (with the person's OK if it contains customer data).
- Are there density or size modes?
- Is right-to-left supported?
- How do components receive the theme?

**May copy:** theme definition files (values only).

### B5. Typography and fonts
**Describe:** font families and weights, where they come from (self-hosted, public package, hosted service, platform system font), how they're loaded, and where the type scale is defined. Note any licensing information.

**May copy:** self-hosted font files and their loading declarations only. For anything else, record the package name, URL or kit ID.

### B6. Icons and brand assets
**Describe:** the icon system (public package and version, custom set, sprite, font, platform icons), how icons are used in code, and which logos and brand images the base UI uses.

**May copy:** custom icons and logos needed by the base components and app shells. For public icon packages, record the package and version only.

### B7. Shared UI library and base components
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

### B8. Component inventory and descriptions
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

### B9. Runtime setup needed to render
**Describe** everything around the app root that the UI needs in order to **look right**: theme providers, base style injection, font loading, icon setup, portal or overlay roots, locale/direction settings, root document or window attributes. For each one, say whether it's needed for **visuals** or only for app behavior, and what a simple stand-in would be.

**May copy:** nothing by default.

### B10. Text and content conventions
**Describe:** whether text goes through an i18n system, the default locale, and visible conventions (capitalization, date, number and currency formats). Kobo will use plain strings.

### B11. Component documentation and previews
**Describe:** whether Storybook or a similar tool exists, its version and setup, whether it runs without the back end, and how it renders components in isolation (decorators, global wrappers, theme switching).

**May copy:** with the person's approval, only the **minimal preview configuration** needed for Kobo to match how components are previewed. Never stories or docs content.

### B12. Pages to bring over
Kobo starts with a set of the product's **existing pages**, rebuilt (not copied) so designers can start new work from them. Capture what's needed to rebuild them.

1. **Page inventory.** List the target system's pages or screens in plain language, taken from its routes, navigation or screen definitions. For each: name, area of the product, route or menu path, which app shell it uses, and who sees it (roles).
2. **Choose with the person.** Ask which pages to bring over first. Suggest the **5–15 pages that new designs are most likely to change**. Record the choice.
3. **Capture each chosen page:**
   - **Screenshots** of each important **state** (normal, empty, loading, error, different roles, mobile if relevant). Ask the person to provide them if you can't capture them without the back end. Put them in `pages/<area>-<page>/`.
   - **Composition:** layout or app shell → sections → components and ui-kit pieces, top to bottom. Note anything custom or one-off.
   - **States:** what changes in each state.
   - **Data shown:** simple field lists per entity, with an example value for each (for example *order: number "10234", customer "Acme Co", status "Shipped", total "$1,240.00", date "Dec 3"*). Use **made-up example values**, never real customer data. This becomes the page's mock data.
   - **Interactions:** what the main buttons, links and controls do (in words).
   - Source route and today's date.
4. **Describe, don't copy.** Never copy page source code.

Also, if the component preview tool (B11) runs without the back end, you may capture screenshots of the main T1/T2 components in each theme into `screenshots/`.

### B13. Anything else that affects the look
Describe anything else that changes how the UI looks: browser or OS support targets, third-party injected styles, legacy styling still in use, feature-flagged visual variants.

---

## 6. Out of scope
Every UI other than the confirmed target. Back-end and server code, APIs and schemas, data, auth implementation, business logic, state management internals, routing logic, tests, CI/CD, infrastructure, analytics, secrets, product docs and content, Figma.

## 7. Bundle layout

Keep the bundle **small**. Leave empty folders out.

```
initial-analysis-bundle/
├── MANIFEST.md        # Every file: bundle path | original path | policy (necessary / approved) | justification
├── config/            # B1: dependency manifest, lockfile, build/styling config (credentials redacted)
├── tokens/            # B3: token value files
├── themes/            # B4: theme definitions (values only)
├── styles/            # B2: base/global styles and resets
├── fonts/             # B5: self-hosted fonts only
├── icons/             # B6: custom icons only
├── assets/            # B6: logos and brand images used by base UI
├── pages/             # B12: screenshots of each chosen page and state, one folder per page
├── screenshots/       # B11: component screenshots captured from previews (optional)
└── approved/          # Anything copied with the person's approval, with the reason in MANIFEST.md
```

Create `initial-analysis-bundle.zip` containing the bundle folder **and** `INITIAL_ANALYSIS_FINDINGS.md`. Report its size.

## 8. Findings document template

Write `INITIAL_ANALYSIS_FINDINGS.md` with exactly these headings. Every section must be present. Use `N/A` or `UNKNOWN` with a reason where needed.

```markdown
# Initial Analysis Findings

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

## 5. Toolchain, build and code style (B1, including minimum and excluded dependency lists, and coding style and rules)
## 6. Styling approach                 (B2)
## 7. Design tokens                    (B3)
## 8. Themes and brands                (B4, every question answered explicitly)
## 9. Typography and fonts             (B5)
## 10. Icons and brand assets          (B6)
## 11. Shared UI library               (B7, including how Kobo can share the ui-kit and how contributions could reach it)
## 12. Component inventory             (B8 table)
## 13. Component and app shell descriptions (B8 per-component detail, plus every app shell)
## 14. Runtime setup needed to render  (B9)
## 15. Text and content conventions    (B10)
## 16. Component previews              (B11)
## 17. Pages to bring over             (B12: page inventory, the pages chosen, and a full capture of each)
## 18. Other things that affect the look (B13)

## 19. Recommendations for Kobo
Ordered steps for setting up the initial environment: what to install, which copied files go where,
which components to recreate first, and what to leave for later.

## 20. Risks and gotchas
## 21. Open questions
### 21.1 Blocking (must be answered before setting up Kobo)
### 21.2 Non-blocking

## 22. Files copied
Summary of the bundle and the approvals given. Full list in MANIFEST.md.
```

## 9. Finish checklist

- [ ] The scope was confirmed by the person and covers **exactly one** system.
- [ ] The platform and technology were confirmed, not assumed.
- [ ] Every findings section is present and answered, or marked `N/A`/`UNKNOWN` with a reason.
- [ ] Every statement cites a source path or "per user".
- [ ] Every theme and brand question in B4 is answered explicitly.
- [ ] Every T1/T2 component and **every app shell** is **described** well enough to recreate without the source.
- [ ] The ui-kit section says whether Kobo can share the product's ui-kit, who owns it, and how contributions could reach it.
- [ ] A page inventory exists, the person chose the pages to bring over, and each chosen page has screenshots of its states, its composition, its data fields (made-up values only) and its interactions.
- [ ] Coding style and rules are described, and their config files are in the bundle.
- [ ] Only files allowed by the copy policy are in the bundle, and each has a justification in `MANIFEST.md`.
- [ ] No component source, screens, tests or docs were copied without recorded approval.
- [ ] No secrets in the bundle (search for `token`, `secret`, `password`, `_authToken`, `apiKey`, `BEGIN`).
- [ ] The zip contains the bundle and the findings, and its size is reported.
- [ ] Nothing outside `_design-handoff/` changed.

When finished, tell the person in plain language where `_design-handoff/` is, give a short summary of what you found, and list any blocking questions.
