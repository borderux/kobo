<p align="center"><img src="kobo-logo.svg" alt="Kobo 工房 logo" width="420"></p>

# .kobo

This folder holds the **generic Kobo documents**: the same in every Kobo, not edited per product, and synced from the [Kobo template](https://github.com/borderux/kobo) when it changes. Everything outside `.kobo/` belongs to the product's Kobo.

New to Kobo? Start with [BACKGROUND.md](BACKGROUND.md).

## Setting up a Kobo

Follow [SETUP.md](SETUP.md).

## Documents

| Document | What it's for | Who uses it |
| --- | --- | --- |
| [BACKGROUND.md](BACKGROUND.md) | What Kobo is and why we're building it | Anyone |
| [SETUP.md](SETUP.md) | How to set up a Kobo, step by step, with the prompts to give the AI | The person setting up a Kobo |
| [KOBO_PROJECT_ANALYSIS.md](KOBO_PROJECT_ANALYSIS.md) | Setup step 1: analyzing the source project's technology (stack, ui-kit, app shells, pages to bring over) and background (glossary, product overview, people, preliminary personas) | An AI agent in the source project's repository |
| [KOBO_PAGES_ANALYSIS.md](KOBO_PAGES_ANALYSIS.md) | Later: capturing more of the source project's existing pages to bring over | An AI agent in the source project's repository |
| [SETUP_INSTRUCTIONS.md](SETUP_INSTRUCTIONS.md) | Setup step 2: building the Kobo, its repository layout and the AI designer's starting rules | An AI agent in the new Kobo |
| [DESIGNER_WORKFLOW.md](DESIGNER_WORKFLOW.md) | How designers work in Kobo. Copied to `docs/` during setup | Designers and the AI designer |
| [kobo-logo.svg](kobo-logo.svg) | The Kobo logo | — |

## Status

Draft. The designer workflow still needs input from designers (see the open questions at the end of [DESIGNER_WORKFLOW.md](DESIGNER_WORKFLOW.md)).
