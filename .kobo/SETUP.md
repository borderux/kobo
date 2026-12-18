# Kobo — Project Setup

How to set up a Kobo for a product. You don't need to know the code: AI agents do the work, and you answer their questions. New to Kobo? Read [BACKGROUND.md](BACKGROUND.md) first.

There are two steps:

1. **Analyze the source project**, the product the designs are for, in its own repository.
2. **Set up the Kobo** from the results.

## Step 1: Analyze the source project

The analysis has two parts: **technology** (how the product is built and styled) and **background** (what the product is, its terms, the people involved and who uses it). One file covers both.

1. Copy [KOBO_PROJECT_ANALYSIS.md](KOBO_PROJECT_ANALYSIS.md) into the source project's root folder.
2. Open the source project with an AI agent and say:

   > Follow the instructions in `KOBO_PROJECT_ANALYSIS.md`.

3. The agent asks you which user interface you're designing for, whether to do the background part, and other questions it can't answer from the code. It writes only to a `_setup-handoff/` folder and changes nothing else. When it's finished you get `_setup-handoff/kobo-project-analysis.zip`.
4. Answer any **blocking questions** listed at the end of the findings, and review `PEOPLE.md` before sharing the zip.

Don't commit `KOBO_PROJECT_ANALYSIS.md` or `_setup-handoff/` to the source project.

## Step 2: Set up the Kobo

1. **Create the Kobo.** Make a new repository from the [Kobo template](https://github.com/borderux/kobo), named after the product, for example `billing-kobo`. If it has to live in an existing repository instead, use a self-contained folder.
2. **Add the analysis.** Copy `kobo-project-analysis.zip` into the Kobo's root folder.
3. **Start the setup.** Open the Kobo with an AI agent and say:

   > I need to set up this Kobo with the analysis zip, `kobo-project-analysis.zip`. Follow the instructions in `.kobo/SETUP_INSTRUCTIONS.md`.

   It gives you a short plan and any questions before it starts building.
4. **Check the result.** Run Kobo with the one command the agent gives you, look through the Library in every theme, and compare the main page with the real product.

## Later: bring over more pages

Setup rebuilds only the product's main page, so the Kobo works first. When you're ready for more of the product's existing pages:

1. Copy [KOBO_PAGES_ANALYSIS.md](KOBO_PAGES_ANALYSIS.md) into the source project's root folder, open it with an AI agent and say:

   > Follow the instructions in `KOBO_PAGES_ANALYSIS.md`.

   It asks which pages to bring over and gives you `_setup-handoff/pages/kobo-pages-analysis.zip`.
2. Copy `kobo-pages-analysis.zip` into the Kobo's root folder, open the Kobo with an AI agent and say:

   > Bring over the pages in `kobo-pages-analysis.zip`, following section 6 of `.kobo/SETUP_INSTRUCTIONS.md`.

You can repeat this whenever you need more pages.
