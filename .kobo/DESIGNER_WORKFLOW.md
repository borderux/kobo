# Kobo — Designer Workflow

> **Status: draft for review with designers.** This describes a proposed way of working in Kobo. Sections marked **Proposed** are suggestions to confirm or change. Open questions are collected in section 11, with space for answers.

Kobo is where designers work. It replaces Figma. You work with an **AI designer**: you describe what you want, in design terms, and it builds it. You never need to read or write code.

---

## 1. The building blocks

Everything in Kobo is built on the product's **ui-kit**. Each level is made from the levels below it.

```
   Goal         the unit of work: one or more prototypes for one purpose
     │
  Prototype     one idea or outcome: pages linked into a clickable flow
     │
    Pages       full screens, each with one or more states
     │
  Components    reusable pieces of UI
     │
   Layouts      page frames (app shell + content areas)
     │
   ui-kit       building blocks shared with the main product
     │
 Foundations    colors, type, spacing, icons, themes
```

| Level | What it is | Built from | Who changes it |
|-------|-----------|------------|----------------|
| **Foundations** | Colors, typography, spacing, icons, themes | — | Matches the main product. |
| **ui-kit** | Basic building blocks: buttons, inputs, checkboxes, menus, dialogs, etc. | Foundations | **Shared with the main product.** Ideally Kobo uses the product's own ui-kit. Designers can **contribute** to it (section 4.13). |
| **Layouts** | Page frames: the app shell (header, navigation, sidebar) and the areas where content goes. Kobo starts with one layout for each app shell in the main product. | ui-kit | Designers |
| **Components** | Reusable pieces of UI, for example a user card, a filter bar or an order summary | ui-kit | Designers |
| **Pages** | Full screens, placed in a layout | Components and ui-kit pieces | Designers |
| **States** | Named versions of a page | — | Designers |

### States
Every page has one or more **states**. A state is a named version of the page, usually a **condition**: "Empty", "Loading", "Error", "Admin view", "Viewer view", "Mobile". A state can also be a **small alternative** within one page ("Option B – Cards"). **Bigger alternatives**, such as a different idea or outcome, are separate **prototypes** in the same goal.

### Components or straight in the page?
Pages can use ui-kit pieces directly, or use components. **Proposed guideline:** make something a component when it **appears more than once**, or when it's something people will want to **discuss or review on its own**. Otherwise, build it directly in the page. The AI designer will suggest when something looks like a component. You decide.

## 2. Goals and prototypes

A **goal** is the unit of work: the purpose you're designing for. It's often a Jira ticket, but doesn't have to be. Exploration and ideas can be goals too. A goal contains:

- **Brief:** the problem, the goals, the requirements and a link to a ticket if there is one.
- **Research:** everything you collect along the way, such as screenshots, notes, meeting notes, ticket text, sketches, reference examples and findings. It all goes in the goal's research folder.
- **Prototypes:** one or more. Each is a different **idea or outcome** for the same purpose, to present and compare.
- **Local layouts and components:** new ones made during this goal, usable by all its prototypes.
- **Decisions:** what was decided and why, including which prototype was chosen.
- **Review notes:** feedback from each review round.
- **Hand-off:** what developers receive.

A **prototype** contains **pages** with their **states**, and a **flow**: how the pages link together so the prototype is clickable. A prototype can use Library pages as they are. A page is only copied into the prototype when you change it, so it's always clear what's new.

## 3. Current-product pages, local work and the Library

### The Library
The **Library** holds everything shared: layouts, components and pages that any goal can use. The ui-kit and foundations are always shared too.

### Current-product pages
When a Kobo is set up, a starter set of the main product's **existing pages** is rebuilt in Kobo and published to the Library, labeled **Current product**. They are not copied from the product's code. They're rebuilt from the ui-kit, layouts and components with mock data, and checked against screenshots of the real product. They give you:
- **starting points:** duplicate a current-product page into a prototype and change it, instead of starting from a blank screen;
- **clear hand-off:** developers see today's page next to the proposed change;
- **a record of drift:** each page notes when it was captured, so you know when it may no longer match the product.

### Mock-data
Designs show made-up data, called **mock-data** so it's never confused with real data. The Library holds shared mock-data for each kind of thing in the product (orders, customers, users): its **types** (what fields it has) and **sample data** (realistic, well-formed examples), so every page shows consistent data. **Edge-case data**, such as very long names, empty lists, missing values or huge numbers, is made inside each prototype, often for states like "Long content".

### Local and shared
Everything you create in a goal starts **local** to that goal. When you finish the goal, you **publish** the layouts, components and pages that should become shared. This works like publishing components to a library in Figma. A shared page can also act as a **template**: start a new page by duplicating it.

## 4. Workflows

These are the things you ask the AI designer to do. Examples are what you might say. Phrase them however you like.

### 4.1 Start a goal
*"Start a new goal for bulk-editing orders, ticket DES-142."* · *"Start an exploration goal for a new dashboard."*
The AI creates the goal, asks for the brief (problem, goals, requirements, who it's for, ticket if any) and records it.

### 4.2 Add requirements, notes and research
*"Add a requirement: admins can edit up to 500 orders at once."* · *"Note that we decided against inline editing because…"* · *"Save this screenshot and these meeting notes to research."*
Requirements and decisions go in the goal's brief. Everything collected goes in the goal's research folder.

### 4.3 Start a prototype
*"Start a prototype for the 'edit in a side panel' idea."* · *"Start a second prototype: edit in a full-page table."*
Creates a prototype in the current goal. The AI suggests which layout and current-product pages to start from.

### 4.4 Create or change a page
*"Create an Orders list page in the Admin app layout with a filter bar and a table."* · *"Start from the current Orders list page."*
The AI builds the page from the Library and ui-kit, in the chosen layout, or duplicates a Library page.

### 4.5 Add states to a page
*"Add Empty, Loading and Error states to the Orders list."* · *"Add a Long content state with very long customer names."*
You can switch between states in the prototype viewer. The AI uses the Library's sample data, and makes edge-case data in the prototype when a state needs it.

### 4.6 Create a component
*"Make the filter bar a component."* · *"Create a component for an order summary card."*
The AI builds it from ui-kit pieces, as a local component in this goal.

### 4.7 Create a layout
*"Create a layout like the Admin app but with a collapsible sidebar."*
A new local layout. Any prototype in this goal can use it.

### 4.8 Use something from the Library
*"Use the current Order Detail page as a starting point."* · *"What components do we have for filtering?"*
The AI finds Library items and uses or duplicates them.

### 4.9 Change something shared
*"The shared User Card needs a status badge."*
**Proposed:** the AI makes a **local copy** in this goal and changes it there. When you publish, you choose whether it **updates** the shared one for everyone, or is published as a **new** item.

### 4.10 Link the flow
*"Clicking a row opens the Order Detail page."* · *"Save takes you back to the list with a success message."*
Makes the prototype clickable.

### 4.11 Review
*"Get this goal ready for review."* · *"Record feedback from today's review: …"* · *"We're going with the side-panel prototype."*
The AI checks every page works in every theme and state, lists the goal's prototypes so they can be compared side by side, and records feedback and decisions. Each review round is kept.

### 4.12 Finish, publish and hand off
*"I'm finished with this goal."*
The AI:
1. Confirms which prototype was chosen (or none).
2. Lists the goal's local layouts, components and pages, suggests what to publish, and **flags anything similar to something already in the Library** to avoid duplicates.
3. Publishes what you choose. For changed shared items, you choose "update" or "new" (see 4.9).
4. **Proposed:** prepares **one hand-off package for the goal**, based on the chosen prototype:
   - **images** of every page in every state (and every theme, if needed), next to the current-product page where one exists;
   - a **prototype build** developers can click through;
   - **documentation:** for each page, its purpose, states, components used, interactions, and the relevant requirements and decisions;
   - possibly **shared code** (later).
5. Marks the goal as finished and merges it into the main version of Kobo.

### 4.13 Contribute to the ui-kit
*"We need a new segmented control in the ui-kit."* · *"The ui-kit's date picker needs a range mode."*
**Proposed:** because the ui-kit is shared with the main product, a change to it is a **contribution to the product**, not just to Kobo. The AI builds the change as a **ui-kit proposal** in this goal, so you can use it right away. When the goal is finished, the proposal is handed to the product team, who review it and add it to the product's ui-kit. Kobo then picks up the updated ui-kit.

## 5. Naming and referring to things (Proposed)

Clear names let designers, the AI and developers refer to the same thing.

| Thing | Name format | Example |
|-------|-------------|---------|
| Goal | Ticket key (if any) + short description, lowercase with hyphens | `DES-142-bulk-edit-orders`, `dashboard-exploration` |
| Prototype | Short description of the idea or outcome | `side-panel`, `full-page-table` |
| Layout | Plain name | Admin app, Customer app, Admin app – collapsible sidebar |
| Component | Plain name, singular | User Card, Filter Bar, Order Summary |
| Page | Area + page | Orders – List, Orders – Detail |
| State | Condition, or "Option X – description" | Empty, Error, Admin view, Option B – Cards |

**Referring to something:** goal / prototype / page / state, for example *DES-142-bulk-edit-orders / side-panel / Orders – List / Empty*. Library items are referred to by name, for example *Library: User Card* or *Library: Orders – List (current product)*.

Use the terms in the product glossary (`knowledge/GLOSSARY.md`) for anything users see.

## 6. Where things are stored

You don't need to know this to work, but it helps when browsing the repository:

```
goals/          Your work: one folder per goal
  <goal>/
    research/     Everything you collect for the goal
    reviews/      One file per review round
    layouts/      New layouts for this goal
    components/   New components for this goal
    prototypes/   One folder per idea, each with its pages and flow
    handoff/      What developers receive
library/        Everything shared: layouts, components, pages, mock-data
knowledge/      Glossary, product overview, people, personas
docs/           This guide, and the output of Kobo's setup
```

Every goal, prototype, layout, component and page has its own folder with a short README describing it. Finished goals stay in `goals/`.

## 7. Lifecycle (Proposed)

**Goal:** Draft → In review → Finished (published and handed off). Finished goals stay in Kobo for reference and can be archived.

**Prototype:** In progress → Chosen / Not chosen. Prototypes that weren't chosen stay in the goal as a record of the ideas considered.

**Library items:** Published → (Updated) → Deprecated. A deprecated item stays visible but is no longer suggested for new work. Current-product pages are refreshed when the product changes.

## 8. What you'll see

Run Kobo with one command (see `README.md`). A browser opens with:
- the **Library**: ui-kit, layouts, components and pages, with current-product pages labeled;
- **Goals**: each with its brief and prototypes, each prototype clickable, with a **state switcher** for each page;
- a **theme switcher**.

## 9. Behind the scenes (for reference)

You don't need this, but it helps to know:
- Everything is code that matches the main product, so designs look real.
- Work on a goal is kept separate until you **finish** it. Finishing merges it into the main version of Kobo. The AI handles this.
- The ui-kit is shared with the main product. Contributions go to the product team, and Kobo picks up the updated ui-kit.

## 10. Example

Goal `DES-142-bulk-edit-orders` has two prototypes, `side-panel` and `full-page-table`. Both start from the current-product page *Orders – List* and share a new local component, *Bulk Action Bar*. After review, the team chooses `side-panel`. When the goal is finished, *Bulk Action Bar* is published to the Library, and developers receive images of every page and state of `side-panel` next to today's *Orders – List*, a clickable build, and page documentation.

## 11. Open questions for designers

| # | Question | Answer |
|---|----------|--------|
| 1 | **Where does work start?** What makes a good goal, and how often is there a ticket? | |
| 2 | **How do you organize work in Figma today?** Files, pages, frames, libraries, variants, prototypes, Dev Mode. What should Kobo keep from that? | |
| 3 | **Naming:** do the formats in section 5 feel natural? | |
| 4 | **Prototypes vs. states:** is "different idea = separate prototype, small page variation = state" the right split? | |
| 5 | **When to make a component:** does the guideline in section 1 fit how you work? | |
| 6 | **Publishing:** who decides what gets published? Does anyone else need to approve it? | |
| 7 | **Changing shared items:** if you update a shared component, should older goals change too, or keep the old version? | |
| 8 | **Review:** who reviews, how is feedback given, how many rounds? How do you present several prototypes? | |
| 9 | **Hand-off:** one package per goal from the chosen prototype? What do developers need: specs, states, responsive behavior, annotations, interaction notes? What gets missed today? | |
| 10 | **Requirements:** where do they come from and who owns them? For now they live in each goal. Should some be shared? | |
| 11 | **Unfinished work:** should other designers see a goal while it's still in progress? | |
| 12 | **Several designers:** do people ever work on the same goal at the same time? | |
| 13 | **Finding old work:** how do you look for past designs? What should be archived? | |
| 14 | **Layouts:** how often do you expect to create new layouts? Do new layouts need approval? | |
| 15 | **Current-product pages:** which existing pages should be brought over first? | |
| 16 | **ui-kit contributions:** how should a designer's ui-kit proposal reach the product team, and who reviews it? | |
| 17 | **Edge-case data:** made per prototype for now. Should common edge cases be shared later? | |
| 18 | **Research:** what do you usually collect for a piece of work, and should it be organized inside the research folder? | |
