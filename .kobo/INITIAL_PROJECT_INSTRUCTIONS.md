# Initial Project Context — Instructions for the AI Agent in the Main Project

You are running inside the **main project**, an existing software product. You are working with a **person who may not know this project well**.

This is a **separate run** from the technical analysis (`INITIAL_ANALYSIS_INSTRUCTIONS.md`). That one captures how the UI is built. This one captures **what the product is, the language it uses, who works on it, and who uses it**, so a designer can understand the product and its requirements without reading the code.

The documents go into **Kobo**, the design platform (replacing Figma) where designers and an AI designer agent create layouts, components, pages and interactive prototypes for this product. They're stored in Kobo's `knowledge/` folder, and the AI designer uses them as reference, for example to use the right terms in designs.

You will produce four documents:

| File | What it is |
|------|------------|
| `GLOSSARY.md` | Terms a designer needs in order to understand the product and its requirements. |
| `PRODUCT.md` | What the product is, its purpose, how people interact with it, and its major features. |
| `PEOPLE.md` | People involved with the project: name, work email if found, role, relation to the project. |
| `PERSONAS.md` | **Preliminary** personas of who would use this type of product. Hypotheses, not research. |

The audience is a **designer**, not an engineer. Write in plain language.

---

## 1. Ground rules

1. **Read-only.** Do not modify anything in the main project. Write only to `_design-handoff/project-context/` (section 2).
2. **Summarize, don't copy.** Write your own plain-language summaries. Do not paste documents, specs, code or long passages from the project. Short quotes (a UI label, a term's exact spelling) are fine.
3. **Cite sources.** Every glossary entry, feature, person and persona cites where it came from: file path(s), commit history, or "per user" if the person told you.
4. **Separate fact from inference.** Mark anything you inferred rather than read directly as *(inferred)*. Personas are entirely inference and must be labeled **preliminary**.
5. **Say when you don't know.** Write `UNKNOWN` and add an open question rather than guessing.
6. **Don't assume the technology or platform.** The product might be a web app, desktop app, mobile app, API product, hardware with a UI, or something else. Find out.
7. **Ask the person.** They may know things the repository doesn't: what the product is called, who the customers are, who owns it. Ask in plain language, and record the answers.
8. **Repository and person only.** Use only the main project repository and the person's answers. Documents outside the repository (external wikis, requirement docs, help centers, marketing sites) are **out of scope** for this run. If the person mentions them, list them in `CONTEXT_NOTES.md` for later, but don't use them.
9. **No secrets.** Never copy credentials, tokens, keys or `.env` values, even if you find them in docs or history.
10. **Back end is in scope as *knowledge*, not code.** Unlike the technical analysis, you may read back-end code, data models, APIs and docs to understand terms, features and roles. Describe what you learn. Don't copy the code.
11. **Ignore Figma.** If you find Figma references, note them in one line.

## 2. Deliverables

```
_design-handoff/project-context/
├── GLOSSARY.md
├── PRODUCT.md
├── PEOPLE.md
├── PERSONAS.md
└── CONTEXT_NOTES.md     # Snapshot, scope, interview log, sources consulted, open questions
```

Also create `_design-handoff/project-context.zip` containing the folder. Do not commit anything.

---

## 3. Phase A: Discovery conversation (do this first)

### A1. Scope
- If the technical analysis has already run, read `_design-handoff/INITIAL_ANALYSIS_FINDINGS.md` and **reuse its confirmed scope** (the target system). Confirm with the person that the scope is still the same.
- If not, do a quick scan of the repository (READMEs, top-level folders, apps and packages), list the products and user interfaces you find in plain words, and ask the person **which product or area the design work is for**.

The documents should **focus on the confirmed target**, but include product-wide context a designer needs to understand it (for example the overall product's purpose, or shared terms).

### A2. Interview the person
Ask a few questions at a time, in plain language:
1. What is the product called, and how would you describe it in one sentence?
2. Who uses it? Customers, internal staff, partners? Are there different kinds of users?
3. Which area or features will the design work focus on?
4. Who do you know is involved? Product owner, designers, engineering leads, stakeholders.
5. Are there words or acronyms you've heard on this project and didn't understand?

Record every question and answer in `CONTEXT_NOTES.md`.

## 4. Phase B: Sources to read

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
| Test fixtures and seed/demo data | Glossary and product examples only. **Never** as a source of people (see section 7). |

Read broadly, but don't try to read everything in a very large repository. Prioritize docs, UI text, navigation, roles and domain models.

---

## 5. GLOSSARY.md

### What to include
Terms a designer would hear or see while working on this product and its requirements:
- **Domain terms**: the business concepts the product deals with (for example "Policy", "Shipment", "Tenant", "Workspace").
- **Product and feature names**, including internal code names and how they map to what users see.
- **User roles and account types.**
- **Statuses, states and lifecycle values** shown in the UI (for example Draft → Submitted → Approved).
- **Acronyms and internal jargon** used in docs and conversations.
- **UI-specific names** for areas of the product (for example "the Hub", "Command Bar").

### What to leave out
Generic technology terms (for example "API", "React", "database") unless they appear in the product's UI or a designer is likely to run into them in requirements.

### One entry per concept
Each **concept** gets **one entry** under **one preferred term**. Every other word used for the same concept (in the UI, code, docs, data or conversation) is listed **as a variant inside that entry**, not as a separate entry.

**Choosing the preferred term**, in this order:
1. The term **users see in the UI**.
2. If the UI uses more than one, the one used **most often in the UI**.
3. If the concept doesn't appear in the UI, the term used most often in **docs**, then in **code**.

Mark the preferred term *(chosen by AI, confirm)* whenever the choice wasn't clear-cut.

**One word, several meanings:** make a separate entry for each meaning, with a short qualifier in brackets (for example **Account (billing)** and **Account (login)**), and cross-reference them.

### Format

```markdown
# Glossary

> Generated by AI from the main project on <date> (commit <SHA>). Review before relying on it.

## How to read this
Each concept has one preferred term. Other words for the same thing are listed under it as variants.
Short note on categories and markers.

## Index
| Preferred term | Also known as | One-line definition |
|----------------|---------------|---------------------|
(alphabetical; every variant also appears in this table's "Also known as" column so it can be searched)

## Terms

### <Preferred term>
**Category:** Domain / Feature / Role / Status / Acronym / Jargon / UI area
**Definition:** plain-language definition (mark *(inferred)* if inferred from usage)
**Variants:**
| Variant | Where it's used (UI / code / docs / data) | Notes | Source |
|---------|-------------------------------------------|-------|--------|
**Related terms:** links to other entries
**Source(s):**

## Inconsistencies
A short list of the concepts with conflicting names or meanings, each linking to its entry,
with one line on why it matters for design (e.g. "UI says Company on settings but Account on billing").
```

- Sort entries alphabetically by preferred term.
- Include an entry's variant table even if there is only one variant (then it lists just the preferred term and where it's used).
- Statuses and lifecycle values can be grouped in one entry for their parent concept (for example **Order status**: Draft → Submitted → Approved), with each value's variants listed.

## 6. PRODUCT.md

```markdown
# Product Overview

> Generated by AI from the main project on <date> (commit <SHA>). Review before relying on it.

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

## 7. PEOPLE.md

### What to include
People who **work on or with the project**: product owners and managers, designers, engineering leads, frequent contributors, code owners, stakeholders named in docs, and people the person tells you about.

For each person, record **only work-related information** found in project sources or given by the person:
- Name
- **Work** email, if it appears in project sources (commit metadata, `CODEOWNERS`, docs, manifests)
- Role or title, if stated. Otherwise an inferred role from their work, marked *(inferred)*.
- Relation to the project (for example "maintains the shared UI library", "wrote the billing specs", "owns the mobile app")
- Areas of the codebase or product they're associated with
- Activity: roughly when they were active (for example "active through 2026", "last commit 2023")
- Source

### What to leave out
- **Personal contact details**: personal email addresses (gmail, outlook, etc.), phone numbers, home addresses, social profiles. If a person only appears with a personal email, record their name without the email.
- **Customers, end users or anyone in test data, fixtures, logs, support tickets or seed data.** Those are not project people.
- Bots and automated accounts (list them in one line at the end if useful).
- Opinions or evaluations of people's work.

### Format

```markdown
# People

> Generated by AI from the main project on <date> (commit <SHA>).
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

## 8. PERSONAS.md

**These personas are preliminary.** They are your **analysis and hypotheses**, based on the product's features, roles, permissions, UI text and docs, plus general knowledge of this type of product. They are **not** based on user research. Say so clearly at the top, and keep saying so in how each persona is written.

```markdown
# Personas (PRELIMINARY)

> ⚠️ PRELIMINARY — AI-generated hypotheses, not user research.
> Based on evidence in the main project (roles, features, docs) and general knowledge of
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

## 9. CONTEXT_NOTES.md

```markdown
# Project Context — Notes
## Snapshot (repository, branch/commit SHA, date, analyzed by, with whom)
## Confirmed scope
## Interview log (question → answer)
## Sources consulted (folders/files read in the repository)
## Outside documents mentioned by the person (not used; for a later run)
## Sources not available or skipped (and why)
## Open questions for the person or stakeholders
```

## 10. Finish checklist

- [ ] The scope was confirmed with the person (or reused from the technical analysis and reconfirmed).
- [ ] All four documents and `CONTEXT_NOTES.md` exist and follow their formats.
- [ ] Every entry cites a source; inferences are marked *(inferred)*.
- [ ] The glossary has one entry per concept under a single preferred term, with all variants listed in that entry.
- [ ] The glossary includes an "Inconsistencies" section (even if empty).
- [ ] Only the repository and the person's answers were used as sources.
- [ ] PEOPLE.md contains only work-related information. No personal emails, phone numbers, customers or test-data people.
- [ ] PERSONAS.md is clearly labeled **PRELIMINARY** at the top and every persona has a confidence level and validation questions.
- [ ] Nothing was copied wholesale from project documents or code. No secrets anywhere.
- [ ] `project-context.zip` was created.
- [ ] Nothing outside `_design-handoff/` changed.

When finished, tell the person in plain language where the files are, give a 3–5 line summary of the product as you understand it, and list the open questions. Remind them to **review PEOPLE.md before sharing it**.
