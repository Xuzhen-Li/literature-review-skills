[中文](README.zh.md) / [English](README.md)

# literature-review-skills

This collection of skills works across different AI agents and guides a researcher from a rough topic to a review manuscript and through revision, with every claim tied to a source the project actually holds. The skills follow public reporting practices (PRISMA 2020, PRISMA-S, Cochrane Handbook chapter 4, JBI scoping guidance, ICMJE, and COPE) and the official workflows of PubMed, Web of Science, Scopus, Zotero, Unpaywall, Crossref, and RightsLink. The agent stops at human gates, and it does not invent citations.

This suite is meant for researchers writing a narrative, systematic, scoping, or umbrella review who want a repeatable folder layout and an agent that will not skip eligibility criteria, search reporting, or permissions.

## Quick start

1. Install the skills for the tool you use by running `bash install.sh --target claude` (or swap the target for `cursor`, `codex`, or `all`). If you use ChatGPT or DeepSeek instead, follow the instructions in `platform/README.md`.
2. Open [docs/START_HERE.md](docs/START_HERE.md) and pick the row below that matches what you already have:

| You have | Start with |
| --- | --- |
| Only a topic | `start a new review on <topic>` (for example, `start a new review on drought responses in grapevine`, which runs `review-project-setup`) |
| Your own papers or a DOI list | Export them as RIS from Zotero or create a `doi,title,year` CSV, then run with `--source manual` |
| A draft | `review-writing` (no project folder needed) |
| A near-final manuscript | `journal-selection`, then `manuscript-polishing`, then `submission-package` |
| Reviewer comments | `reviewer-response` |

3. If you are not sure where you are in the workflow, tell the agent `what is the next step` to run `review-orchestrator`.

## Features

- The suite includes eighteen skills covering everything from project setup to a point-by-point reviewer response. Whenever you are ready to move on, `review-orchestrator` reads `project.yaml` and sends you to the right next skill.
- You do not need any logins to get started. The agent searches free APIs (OpenAlex, Europe PMC, PubMed, Semantic Scholar, arXiv, and optionally Crossref), downloads open-access PDFs, and asks you only for a short ranked list of essential papers it could not retrieve, along with each paper's DOI and why it matters. Web of Science, Scopus, and Zotero are optional.
- Six human approval gates let you lock in the topic, search strings, inclusion criteria, outline, target journal, and final submission. An optional seventh gate, `institutional_access`, applies only when you use subscription databases. To pass a gate, you reply with one exact confirmation sentence, and the agent logs your decision.
- The workflow keeps a central evidence table so draft sentences tie directly to evidence ids or remain marked `[NEEDS SOURCE]`.
- A tested deduplication script matches duplicates by `DOI`, then `PMID`, and then normalized title and year, and writes PRISMA identification counts from both the API CSV files and any RIS, PubMed NBIB, or CSV exports you add.
- An identifier checker (`skills/search-export-and-dedup/scripts/verify_ids.py`) verifies DOIs (Digital Object Identifier strings, usually starting with 10., that uniquely name papers) through Crossref (a DOI registration agency) and PMIDs (PubMed numeric ids) through NCBI (the US National Center for Biotechnology Information). It writes any flagged results (`[VERIFY]`) to `identifier_check.csv` without touching your original input file.
- You can use `skills/manuscript-polishing/scripts/export_refs.py` to export your records table into BibTeX (a plain text reference format used by LaTeX) and CSL-JSON (a reference format used by Pandoc and Zotero).
- The workflow works with ASReview LAB, letting you export your library for screening there and import the screening results back into your staging files.
- Built-in citation snowballing uses OpenAlex to automatically find backward and forward citations from your seed articles.
- Figures are created as original artwork by default, saved as both an editable SVG and a PDF. A published panel can only be cropped from a PDF you already have on disk, with its origin recorded in a source ledger, and any panel marked `needs-permission` is not treated as ready for publication.
- For narrative reviews, the workflow keeps the most relevant records up to `narrative_core_cap` (500 by default) and logs the remaining records as not read, while keeping any ties right at the cutoff. Systematic, scoping, and umbrella reviews still screen every single deduplicated record.
- Every outline sets aside separate sections for limitations and next questions. Once you lock your target journal, the style brief is refreshed from that journal and manuscript polishing follows its heading pattern, abstract structure, and figure budget.
- All project files, templates, and agent-written outputs are written in English.

## Workflow

The numbered folders in your project are simply storage slots, whereas the chart below shows the actual order of the work. Journal lock comes before polishing so the manuscript can follow that journal's instructions. You can start `figure-permissions` as soon as the figure ledger lists an adapted or reused item, and submission waits until those items are cleared.

```mermaid
flowchart TD
  userNode([Researcher]) --> orch[review-orchestrator]
  orch --> setup[review-project-setup]
  setup --> scope[review-scoping-and-gaps]
  scope -->|topic lock| strat[search-strategy-builder]
  strat -->|search lock| dedup[search-export-and-dedup]
  dedup --> screen[literature-screening]
  screen -->|inclusion lock| zotero[zotero-library-sync]
  zotero --> read[paper-deep-reading]
  read --> exemplars[exemplar-review-analysis]
  exemplars --> outline[review-outline-builder]
  outline -->|outline lock| figs[review-figures-and-tables]
  figs --> draft[review-section-drafter]
  draft --> journal[journal-selection]
  journal -->|journal lock| refresh[exemplar-review-analysis]
  refresh --> polish[manuscript-polishing]
  polish --> perms[figure-permissions]
  perms --> submit[submission-package]
  submit -->|final submit by the user| decision([Decision letter])
  decision --> respond[reviewer-response]
  respond --> polish
```

## Skills

| # | Skill | Purpose |
|---|-------|---------|
| 0 | `review-orchestrator` | Your main entry point. It reads `project.yaml` and `LOG.md`, tells you which stage you are in, guides you to the next skill, and checks that human gates are passed. |
| 1 | `review-project-setup` | Creates the project folders, asks you a few setup questions (topic, field, review type, audience, and timeline), and writes `project.yaml` including `narrative_core_cap`. It never asks for logins because the default uses free APIs and open-access downloads; Web of Science or Scopus is added only if you say you have a library login. |
| 2 | `review-scoping-and-gaps` | Runs an initial scan of the literature to produce candidate angles, gap statements, feasibility counts, and one recommended angle, ending at the topic lock gate. Optional post-export clustering can later ask whether to reopen that lock. |
| 3 | `search-strategy-builder` | Turns PICO, PEO, or SPIDER concepts into synonyms, MeSH terms, and field tags, then builds search strings for the free APIs (OpenAlex, Europe PMC, PubMed, Semantic Scholar, and arXiv) plus Web of Science or Scopus if enabled. The agent checks hit counts, drafts a PRISMA-S block, and stops at the search lock gate; when a hit count is extreme, it can offer wide, middle, and tight strings while keeping one string locked. |
| 4 | `search-export-and-dedup` | Runs the locked searches through the free APIs (`api_search.py`) and saves one CSV file per source. You can drop in optional exports from subscription databases before it merges everything, removes duplicates, and writes the PRISMA identification counts. |
| 5 | `literature-screening` | Defines inclusion and exclusion criteria, guides title/abstract screening followed by full-text screening with documented reasons, calculates optional Cohen's kappa, and produces PRISMA 2020 flow numbers. Narrative reviews keep records up to the project cap and log the rest as not read. |
| 6 | `zotero-library-sync` | Downloads legal OA PDFs (`find_oa_pdfs.py`), retries missed papers using the agent's own browser or fetch tool (`agent_retry.py`), triages anything still missing, and hands you only a ranked `please_fetch.md` list of essential papers. Reading can move ahead without waiting for uploads; Zotero import, collections, and note export are optional, and shadow libraries are never used. |
| 7 | `paper-deep-reading` | Creates per-paper reading notes and adds rows to the evidence table, using only short quotes paired with page numbers. |
| 8 | `exemplar-review-analysis` | Reads 3-5 recent reviews that you can open and turns them into a style brief. After journal lock, it refreshes that brief using reviews published in the locked journal. |
| 9 | `review-outline-builder` | Builds a thematic outline with section claims, evidence ids, planned figures, a word budget, limitations, and next questions, ending at the outline lock gate. Systematic reviews also receive a registration reminder and a bias-tool checklist. |
| 10 | `review-figures-and-tables` | Plans an original Fig. 1 argument map, synthesis tables, and a figure ledger, producing an SVG and a PDF for each original item. Published panels are cropped only from a local PDF logged in `panel_crop_ledger.csv`. |
| 11 | `review-section-drafter` | Drafts one section at a time using the outline and the evidence table, matching the certainty of each claim to the underlying evidence. A finished draft must include limitations and next questions. |
| 12 | `journal-selection` | Shortlists 3-5 journals from their official pages (checking scope, review article types, invitation rules, OA and APC, turnaround, and indexing), recommends one, and stops at the journal lock gate. Any partition or citation metric is recorded only from an official page opened that day. |
| 13 | `manuscript-polishing` | Aligns the draft with the refreshed style brief and target journal, edits the prose, and checks every claim against the evidence table without introducing new claims. |
| 14 | `figure-permissions` | Tracks every reused or adapted item by recording its license, RightsLink or publisher request, credit line, and any remaining risk. |
| 15 | `submission-package` | Prepares the cover letter (in markdown and docx), a field guide quoted from the journal's author page, title page, declarations, suggested reviewers with a conflict check, and an upload checklist. Highlights and an original visual abstract are drafted only when the author page requires them. |
| 16 | `reviewer-response` | Numbers every reviewer comment and drafts a point-by-point reply citing only changes that were actually made. |
| on request | `review-writing` | Revises an existing review draft or Word file by taking inventory, diagnosing the argument, restructuring by mechanism or question, clearing out template prose, keeping Zotero fields live, and checking every rendered page. Works either inside a project or on a standalone manuscript. |

## Install

The `install.sh` script installs each `skills/<name>` directory that contains a `SKILL.md` file (a skill), either by linking it (the default) or copying it. In link mode, each skill reaches `shared/` through the symlink (a shortcut) target, so your clone (the local copy of this repository) needs to stay where it is. In copy mode, the script copies the repository's `shared/` folder into `<name>/shared/` inside every installed skill.

| Tool | User Destination | Project Destination |
|------|------------------|---------------------|
| Cursor | `~/.cursor/skills/<name>` | `DIR/.cursor/skills/<name>` |
| Claude Code | `~/.claude/skills/<name>` | `DIR/.claude/skills/<name>` |
| Codex / agents | `~/.agents/skills/<name>` | `DIR/.agents/skills/<name>` |

```bash
bash install.sh --target cursor --mode link
bash install.sh --target claude --mode copy
bash install.sh --target codex
bash install.sh --target all --dry-run
bash install.sh -h
```

Here is what each option does. Set `--target` to `cursor`, `claude`, `codex`, `agents`, or `all` (the default is `all`, which installs for `cursor`, `claude`, and `agents`). Set `--mode` to `link` (the default) or `copy`. Pass `--project DIR` to install into a specific existing folder instead of `$HOME` (your user home directory), or add `--dry-run` to preview the installation plan without writing any files. Running a link install a second time leaves valid symlinks untouched, while running a copy install again replaces each destination skill directory along with its `shared/` copy. After installing, open a fresh session so your tool reloads the skills.

All paths honor `$HOME`. On macOS, open the Terminal app (Applications > Utilities > Terminal) to run these commands. On Windows, use Git Bash if you have Git for Windows installed, or use PowerShell only if `bash` is already on your PATH. For example:

```
bash install.sh --target all --mode link
```

To remove the skills later, pass `--uninstall`. It deletes only this repository's symlinks and any copied folders marked with `.lrs-installed` (a small marker file). Unmarked copies from older versions are left alone; if you want to remove those, either run a copy install again first or delete them manually. Uninstalling also cleans up broken (dangling) symlinks that share a skill name from this repository and point to a target ending in `/skills/<name>`, while leaving unrelated broken links untouched. Empty skill root folders are left in place, and the older `~/.codex/skills` folder is not cleared automatically, so you can delete it by hand if you no longer need it.

To check that everything works locally, run the repository's test suite:

```bash
python3 -m pytest
```

## PRISMA 2020 flow diagram

This script draws a PRISMA 2020 flow diagram (the standard chart showing how many records, reports, and studies move through Identification, Screening, and Included in a systematic review) and saves it as both SVG and PDF files. You pass in a `.json` or `.csv` file with your counts, and you can inspect an example JSON file inside `skills/literature-screening/references/prisma_flow_examples/`. The script outputs `<stem>.svg` and `<stem>.pdf`, or you can add `--check` to verify that all the numbers add up without generating the images. To try it out, open a terminal in the repository root (the folder containing the `skills/` directory) and run the commands below:

```bash
python3 skills/literature-screening/scripts/prisma_flow.py \
  skills/literature-screening/references/prisma_flow_examples/counts_example.json \
  --out prisma_flow
python3 skills/literature-screening/scripts/prisma_flow.py counts.csv --out prisma_flow --check
```

![PRISMA 2020 flow example](skills/literature-screening/references/prisma_flow_examples/prisma_flow_example.svg)

## Project folder

Running `review-project-setup` creates the following folder layout for your review:

```text
<project>/
  project.yaml
  LOG.md
  00-scope/
  01-search/
  02-records/
  03-screening/
  04-library/
  05-reading/
  evidence/evidence_table.csv
  06-exemplars/
  07-outline/
  08-figures/
  09-draft/
  10-polish/
  11-journal/
  12-permissions/
  13-submission/
  14-revision/
```

The `evidence/evidence_table.csv` file is created during your first deep read based on `shared/evidence_table_schema.md`. You can find the human gate definitions in `shared/gates.md` and the sentence-level writing rules in `shared/writing_rules.md`.

## Principles

1. Every factual sentence either links to `evidence/evidence_table.csv` or stays marked `[NEEDS SOURCE]`.
2. Any unknown identifier or number is marked `[VERIFY]`. The agent does not invent DOIs, PMIDs, authors, years, journals, or statistics.
3. The agent stops at human gates and waits for you to reply with the exact confirmation sentence. Database logins, payments, copyright transfers, and clicking the journal's Submit button stay strictly in your hands, and passwords are never typed or stored.
4. Details like impact factor, APC, word limits, and journal scope are copied directly from the official journal page and dated.
5. Figures are produced as original SVG and PDF files unless the figure ledger marks them as adapted or reused, in which case `figure-permissions` runs before submission. Published panels are cropped only from a PDF you already hold locally, and any crop marked `needs-permission` cannot be included in the submission.
6. Everything lives inside one project folder, where each skill reads from earlier folders and writes its own outputs into its slot.
7. Every decision is appended to `LOG.md` and never deleted. Even when a decision card is shown, it does not replace the exact lock sentence. If the agent cannot download a paper, it gives you the DOI so you can supply the PDF yourself.

## Disclaimer

This suite does not replace the authors' responsibility for the review, for checking every citation and number, or for complying with database terms and publisher contracts. It does not submit a manuscript, pay an APC, transfer copyright, or log into a database on your behalf. Passing `final_submit` only records that you judged the package ready to upload yourself. AI tools are not authors (ICMJE: https://www.icmje.org/recommendations/).

## License

MIT. Copyright (c) 2026 Xuzhen Li. See [LICENSE](LICENSE).

## Plugin Installation

If you prefer installing through a plugin system, a plugin is simply an add-on that gives a program new abilities, and a marketplace file is a small directory file that tells the program how to load it. Claude Code uses the `.claude-plugin/` layout and reads `.claude-plugin/marketplace.json`. To install it, type these two commands directly in the Claude Code chat box:

```text
/plugin marketplace add Xuzhen-Li/literature-review-skills
/plugin install literature-review-skills@literature-review-skills
```

Tools that support the Agent Plugins standard use the root `plugin.json` package instead, and Codex reads `.agents/plugins/marketplace.json`. To install for Codex, open a terminal (a text window where you type commands directly to your computer, called Terminal on macOS or PowerShell on Windows) and run the command below. After that, finish installing the plugin by typing `/plugins` in the Codex chat box:

```bash
codex plugin marketplace add Xuzhen-Li/literature-review-skills
```

This repository does not include a Cursor marketplace file, so for Cursor you will clone it instead (cloning just means downloading an exact copy of a folder from the internet to your computer). Open Terminal on macOS or PowerShell on Windows and run:

```bash
git clone https://github.com/Xuzhen-Li/literature-review-skills $HOME/.cursor/plugins/local/literature-review-skills
```

Keep in mind that a symlink (a shortcut file pointing to another folder on your computer) placed inside `plugins/local` will be skipped if it points elsewhere, so make sure you copy or clone the folder directly into that location.
