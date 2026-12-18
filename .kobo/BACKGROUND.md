<p align="center"><img src="kobo-logo.svg" alt="Kobo 工房 logo" width="420"></p>

# Kobo background: what it is and why

## In short

Kobo is a design workspace where designers work with AI in real product code. It guides the workflow and keeps the work organized, so designers can focus on design.

Kobo replaces Figma as the main place where designers work. Each product gets its own Kobo, built on that product’s ui-kit: ideally the same shared ui-kit the product itself uses, so designs and the shipped product use the same building blocks. The designer directs; an AI designer does the production work.

The name comes from the Japanese *kōbō* (工房), a workshop or studio where craftspeople make things.

## Why we’re doing it

Designs made in code from the product’s own building blocks look and behave like the real product, and AI now makes that practical for designers who don’t write code.

**What gets in the way today**

- **Drawings drift from the product.** Static design files are redrawn by hand, so colors, spacing, components and states slowly stop matching what’s actually built.
- **Prototypes don’t feel real.** Clicking through linked pictures can’t show real interaction, real states or real themes.
- **Hand-off loses detail.** Developers rebuild from pictures and guess at states, behavior and edge cases.
- **Knowledge is scattered.** Requirements, decisions, terms and feedback live in different tools, apart from the designs.
- **Product code is too complex to design in.** The real product carries back ends, data and architecture a designer shouldn’t need to understand.

**What Kobo gives us**

- Designs that match the product, because they’re built from the same tokens, themes, fonts, icons and ui-kit.
- Interactive prototypes with real states and themes, not linked pictures.
- Requirements, decisions and feedback stored next to the designs, in the same structure every time.
- Designers who focus on design decisions, while AI does the production work.
- A simpler, front-end-only copy of the product’s look, without its back end or complexity.

## What Kobo is

Kobo is a set of tools with three parts that work together.

| Part | What it does | What it means for the designer |
| --- | --- | --- |
| **A realistic environment** | Real code built on the product’s ui-kit, ideally shared with the product, plus the same stack, coding style and rules, tokens, themes, fonts and icons. | Designs look and behave like the real product. |
| **Guided workflows** | Offers the designer and the AI designer a clear set of next steps: start a goal, start a prototype, add states, make a component, publish, hand off. | The designer works in design terms and never needs to understand the code. |
| **Consistent storage** | Saves every goal, prototype, component, page, requirement and decision in the same structure every time, in every product’s Kobo. | Work is easy to find, reuse and hand off. |

The designer is the decision-maker. The AI designer carries out the workflows and handles the code structure.

## How designers work in Kobo

Designers build in levels, each made from the level below, and assemble pages into interactive prototypes, grouped into goals.

```
Goal          the unit of work: one purpose, often a ticket      ┐ the work
Prototypes    each one idea or outcome, pages in a flow          ┘
Pages         full screens in a layout, each with states         ┐
Components    reusable pieces built from ui-kit pieces           │ made by designers:
Layouts       page frames: app shells and content areas          ┘ local first, then published
ui-kit        basic building blocks, shared with the product     ┐ the base everything is built on;
Foundations   colors, type, spacing, icons, themes               ┘ designers can contribute
```

Everything is built on the ui-kit. Ideally it is shared with the product, so Kobo and the product use the same building blocks. Designers can contribute to it, and those contributions go into the product’s ui-kit rather than staying only in Kobo. Layouts, components and pages are designed in Kobo.

- **Goals.** A goal is the unit of work: one purpose, often a Jira ticket but not always. It holds one or more prototypes, each a different idea or outcome to present and compare, along with the brief, decisions and review notes.
- **Current-product pages.** A starter set of the product’s existing pages is rebuilt in Kobo and kept in the shared Library, labeled Current product. New designs start from them instead of a blank screen.
- **States.** Every page has named states: conditions such as Empty, Loading, Error or Admin view, and small alternatives such as “Option B – Cards”.
- **Publish.** New layouts, components and pages start local to a goal. When the goal is finished, the designer chooses which to publish to the Library. The AI flags likely duplicates.
- **Hand-off.** Developers receive one package per goal, from the chosen prototype: images of every page and state next to today’s page, a clickable prototype build, documentation, and possibly shared code later.

The full workflow is in [`DESIGNER_WORKFLOW.md`](DESIGNER_WORKFLOW.md).

## What Kobo is not

- **Not the product.** No back end, APIs, databases, auth or business logic. Mock data only drives the UI.
- **Not a copy of the product’s code.** Kobo shares the product’s ui-kit where it can. Beyond that, as little of the main product comes over as possible.
- **Not a coding tool for designers.** Designers work through workflows with the AI designer, never directly in the code.
- **Not Figma alongside something else.** Kobo replaces Figma as the main place designers work.

## More

- How a Kobo is set up, the decisions made so far and the repository layout: [PROJECT_SETUP.md](PROJECT_SETUP.md)
- How designers work day to day: [DESIGNER_WORKFLOW.md](DESIGNER_WORKFLOW.md)
