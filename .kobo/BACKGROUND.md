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

Designers build pages from the product's ui-kit and link them into clickable prototypes, grouped into goals. The building blocks, the workflows and the hand-off to developers are described in [DESIGNER_WORKFLOW.md](DESIGNER_WORKFLOW.md).

## What Kobo is not

- **Not the product.** No back end, APIs, databases, auth or business logic. Mock data only drives the UI.
- **Not a copy of the product’s code.** Kobo shares the product’s ui-kit where it can. Beyond that, as little of the source project comes over as possible.
- **Not a coding tool for designers.** Designers work through workflows with the AI designer, never directly in the code.
- **Not Figma alongside something else.** Kobo replaces Figma as the main place designers work.

## More

- How to set up a Kobo: [SETUP.md](SETUP.md). The repository layout is in [SETUP_INSTRUCTIONS.md](SETUP_INSTRUCTIONS.md)
- How designers work day to day: [DESIGNER_WORKFLOW.md](DESIGNER_WORKFLOW.md)
