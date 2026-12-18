<p align="center"><img src="kobo-logo.svg" alt="Kobo 工房 logo" width="420"></p>

# .kobo

This folder holds the **generic Kobo documents**: the same in every Kobo, not edited per product, and synced from the [Kobo template](https://github.com/borderux/kobo) when it changes. Everything outside `.kobo/` belongs to the product's Kobo.

New to Kobo? Start with [BACKGROUND.md](BACKGROUND.md).

## Documents

| Document | What it's for | Who uses it |
| --- | --- | --- |
| [BACKGROUND.md](BACKGROUND.md) | What Kobo is and why we're building it | Anyone |
| [PROJECT_SETUP.md](PROJECT_SETUP.md) | Decisions, the setup steps and the repository layout | The AI agent setting up a Kobo, and the person guiding it |
| [INITIAL_ANALYSIS_INSTRUCTIONS.md](INITIAL_ANALYSIS_INSTRUCTIONS.md) | Technical analysis of the main product: stack, ui-kit, app shells, pages to bring over | An AI agent in the main product's repository |
| [INITIAL_PROJECT_INSTRUCTIONS.md](INITIAL_PROJECT_INSTRUCTIONS.md) | Glossary, product overview, people and preliminary personas | An AI agent in the main product's repository (optional) |
| [DESIGNER_WORKFLOW.md](DESIGNER_WORKFLOW.md) | How designers work in Kobo. Copied to `docs/` during setup | Designers and the AI designer |
| [kobo-logo.svg](kobo-logo.svg) | The Kobo logo | — |

## Setting up a Kobo

The full steps are in [PROJECT_SETUP.md](PROJECT_SETUP.md). In short:

1. **Create the product's Kobo.** Make a new repository (preferred) or a self-contained folder from this template, for example `billing-kobo`.
2. **Run the technical analysis in the main product.** Give an AI agent in the main product's repository [INITIAL_ANALYSIS_INSTRUCTIONS.md](INITIAL_ANALYSIS_INSTRUCTIONS.md). It talks with you to pick the user interface you're designing for, then produces `INITIAL_ANALYSIS_FINDINGS.md` and `initial-analysis-bundle.zip`. Answer any blocking questions in the findings.
3. **Optionally, capture project context.** In a separate run, give an AI agent [INITIAL_PROJECT_INSTRUCTIONS.md](INITIAL_PROJECT_INSTRUCTIONS.md). It produces `project-context.zip` with a glossary, product overview, people and personas. Review `PEOPLE.md` before sharing it.
4. **Set up the Kobo.** In the new Kobo, give an AI agent the outputs from steps 2 and 3 and ask it to follow Phase 2 of [PROJECT_SETUP.md](PROJECT_SETUP.md). It installs the toolchain and ui-kit, creates the starting layouts, rebuilds the chosen current-product pages and copies [DESIGNER_WORKFLOW.md](DESIGNER_WORKFLOW.md) to `docs/`.
5. **Check the result.** Run Kobo with one command, look through the Library in every theme, and compare the current-product pages with the real product.

A prompt to start step 4:

> Read `.kobo/PROJECT_SETUP.md` in full, then follow Phase 2 using `INITIAL_ANALYSIS_FINDINGS.md` and `initial-analysis-bundle.zip` (and `project-context.zip` if provided). Before writing code, give me a short plan and any blocking questions, and wait for my OK. Keep `docs/setup/SETUP_LOG.md` as you go: what you did, what you had to guess, what was missing or unclear, and anything you did differently from the instructions.

## Status

Draft. The designer workflow still needs input from designers (see the open questions at the end of [DESIGNER_WORKFLOW.md](DESIGNER_WORKFLOW.md)).
