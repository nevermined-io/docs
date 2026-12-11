# CLAUDE.md

This document provides comprehensive guidelines for AI agents to write and maintain documentation for the Nevermined documentation repository, a Mintlify-based developer hub for AI-native payment infrastructure.

---

## Project Overview

**Nevermined** is building financial rails for AI agents, enabling real-time monetization, access control, and payments. This documentation covers:

- Nevermined product information, and solutions that can be built with it
- Nevermined Payments Library (Agent registration, Payment Plans, etc).
- Payment plan configuration (fixed, usage-based, outcome-based, value-based)
- Payments, Credit metering, redemption, and usage control
- SDK integrations
- API references and endpoint examples
- Integration guides and troubleshooting

**Key Audience**: AI builders, developers integrating Nevermined SDKs, and enterprises monetizing AI services.

### Generated files — never edit by hand

- `development-guide/api-errors/codes.mdx` — mirrored from nvm-monorepo (`sync-errors-docs.yml`).
- `development-guide/api-changelog.mdx` — mirrored from nvm-monorepo's version-gate registry (`sync-api-changelog-docs.yml`). Fix content at the source (`apps/api/src/api-versioning/registry.ts` gate descriptions) and let the sync regenerate it.
- `api-reference/*` subtrees synced from payments / payments-py / cli / openclaw stay source-owned as before.
- `skills/nevermined-router/SKILL.md` — the canonical buyer skill, regenerated on every nvm-monorepo `main` merge from the same source the catalog serves at https://nevermined.app/catalog/skill.md (`apps/catalog/src/lib/buyer-skill.ts`, written by `scripts/generate-buyer-skill.ts`, published by `sync-buyer-skill-docs.yml`). This copy adds the generator's marker line, and it can run ahead of the catalog's, which changes only on a production deploy. Edit it there. Mintlify publishes it as MDX, so the source keeps it MDX-safe: no `<tag>`, HTML comment or `{…}` outside code. Its `references/` files stay authored here. `.mintlify/skills/` links this skill and `nevermined-payments`, so the docs site's `/skill.md` is the index of both.

`development-guide/api-versioning.mdx` is AUTHORED here (not generated) — edit it normally.

### AI Coding Skill

This repository publishes **three** Nevermined AI Skills:

- `skills/nevermined-payments/` — **receiving** payments (SDK, middleware, plans, credits), 12 reference files.
- `skills/nevermined-router/` — **spending** at external x402 / MPP services through the Nevermined Router, 5 reference files.
- `skills/nevermined-catalog-onboarding/` — **listing** an external x402 service in the Catalog (pick the endpoint, direct-wallet proof, publish + promote, Router e2e, claiming, credit eligibility), 3 reference files + a runnable payer.

The first two are **integration skills** an assistant keeps loaded while you code; the third is an **on-demand workflow** invoked deliberately ("onboard this service"), so it ships only as a skill **directory** (Claude Code marketplace, ClawHub, folder copy) and has **no per-IDE rule file** — do not add one to the table below for it.

They give AI coding assistants (Claude Code, Cursor, Copilot, Codex, Windsurf, Cline, Amazon Q) SDK patterns and integration knowledge. When updating SDK code examples, framework integrations, or x402 protocol documentation, also update the matching `references/` files to keep them in sync.

**IDE-specific files carry condensed versions of a skill and must be updated when core patterns change.** The full set — note there is **no `.cursorrules`** in this repo:

| Path | Skills present |
| --- | --- |
| `.cursor/rules/<skill>.mdc` | payments, router |
| `.windsurf/rules/<skill>.md` | payments, router (**12,000-char limit per file** — see the warning below) |
| `.clinerules/<skill>.md` | payments, router |
| `.amazonq/rules/<skill>.md` | payments, router |
| `.github/copilot-instructions.md` | payments + a condensed Router section — single file, no per-skill split |
| `AGENTS.md` | payments + a condensed Router section — single file, no per-skill split |

⚠️ **Windsurf truncates a rule file silently, from the END.** Current Windsurf (Devin Desktop) docs
cap workspace rule files at **12,000 characters each** (*"Workspace rule files are limited to 12,000
characters each"*, docs.devin.ai/desktop/cascade/memories, read 2026-10-08). Older versions cut at
**6,000**, and this file was squeezed to that until 2026-10-08, omitting eight `BCK.ROUTER` codes. Now:

- **The first 6,000 characters stay self-sufficient**: every gotcha, the guardrails (through
  "**Never widen a Delegation…**") and the blanket "only … are retryable" rule with its paying-path
  list. An old Windsurf that cuts there loses the *Accounting* section and the remedies of the codes
  appended after it, never a retry verdict.
- New codes go **at the end**: a non-retryable one in *More refusals (none retryable)*, a retryable
  one in *Retryable refusals* after it. Never grow the first 6,000 characters. A retryable code must
  also join the blanket rule, which sits inside that span, so offset the growth by moving a bullet
  whose verdict the blanket rule already carries. docs#636 added `0048`, `BCK.X402.0052` and
  `BCK.USER_PROFILE.0006` to the rule, and moved the `0042`/`0043` bullets to *Retryable refusals*
  and `0024` to *More refusals*.
- The file sits close to the 12,000 cap, so measure it after every edit, and check where the
  "Never widen" line ends: `t.find("\n", t.find("**Never widen"))` must stay below 6000. After
  docs#697 it is 11,995 characters and that line ends at 5,463, so the next code added here must
  shorten another bullet first.
  docs#639 fit `0049`, `0051` and `0052` by shortening the `0012`, `0041` and `0044`–`0047` bullets
  (every fact kept; the section header carries their retry verdict), and made room in the first
  6,000 for `0051`/`0052` in the blanket rule by moving `0013` to *More refusals*. docs#667 fit
  `0056`–`0058` the same way: `0056`/`0058` share a bullet, `0057` shares `BCK.X402.0052`'s, and
  `0057`'s place in the blanket rule is paid for by moving `0020` to *Retryable refusals*. docs#664
  fit `0054`/`0055` as one bullet by merging the `0049`/`0053` bullets and shortening `0013`,
  `0021`, `0026`, `0027`, `0034`–`0036`, `0041`, `0042`/`0043`, `0044`–`0047` and the quote bullet
  (every fact kept, some wording shortened). Its follow-up fit `0059` into that `/run` bullet by defining
  "pre-charge" once in the *More refusals* header (nothing signed, reserved or charged) and using it
  for every bullet that said so (`0012`, `0021`, `0026`, `0036`, `0045`–`0047`, `0049`/`0053`,
  `0056`/`0058`), plus small trims to `0012`, `0021`, `0027`, `0045` and `0049`/`0053`. docs#675 fit
  `0060` into the same `/run` bullet (`0054`/`0055`/`0059`/`0060`), paid for by naming the `0046`
  routes "JSON routes" and dropping "first" from the `0054` wording (every fact kept). docs#677
  put `0061` in the blanket rule's `0022` slot (`0022`/`0061`) and widened `0022` to
  partner-edge, paid for in the first 6,000 by moving `0008` to *More refusals* and shortening the
  `0025` bullet, the `requestId` idempotency sentence, and the §2/§3 references to `0009`, `0001`
  and `0014` (now short codes; each keeps its full code and status in its own bullet). Its
  *Retryable refusals* bullet (it needs a NEW `requestId`, against that section's "same") is paid
  for by using "pre-charge" in that section too (`0042`/`0043`, `0048`, `0051`, `0052`,
  `USER_PROFILE.0006`) and in `0044`, folding `0020`'s "the hint's NEW id" into its fresh-id
  clause, dropping `0019`'s "no retry" (the blanket rule carries it), and wording trims to the
  `BCK.OAUTH.0030` and `412` bullets and to `0018`, `0021`, `0027`, `0034`–`0036`, `0041`,
  `0045`–`0047` (every fact kept). docs#697 fit `0064`–`0066` with `0060` in one partner bullet
  ("nothing sent" said once for the four), and the *More refusals* bullets stopped repeating
  "Pre-charge." (`0012`, `0013`, `0021`, `0026`, `0029`/`0032`/`0033`, `0031`, `0035`, `0036`,
  `0040`, `0044`–`0047`, `0056`/`0058`), since the header carries it; plus wording trims to
  `0012`, `0021`, `0026`, `0027`, `0040`, `0044` (every fact kept). ⚠️ The blanket rule must hold no `.` (the drift checker's
  `requires` regex is `only … [^.]* retryable`), so a full `BCK.ROUTER.NNNN` cannot go there.

The other three IDE rule files share a fuller body; **Windsurf's copy is deliberately terser** — no
worked examples (`curl` blocks and the `new URL(...)` snippet become prose), no literal enum members,
no spelled-out column lists — and relies on the full-skill link at the top for those. **A fact may
not be the thing that gets cut**, and the failure mode of ignoring a cap is not a lint error but the
safety content silently disappearing. Check the size after editing:

```bash
python3 -c "print(len(open('.windsurf/rules/nevermined-router.md',encoding='utf-8').read()))"
```

(Characters, not bytes — `wc -c` over-counts here because the files are full of `—`, `→` and `⚠️`.)

⚠️ **`AGENTS.md` is parsed by Mintlify as MDX, so it must not contain HTML comments.** A `<!-- … -->` there fails the Mintlify Deployment check with *"Unexpected character `!` … to create a comment in MDX, use `{/* text */}`"* — verified on docs#289. Use `{/* … */}` in `AGENTS.md`. `.github/copilot-instructions.md` is **not** in Mintlify's content set (Mintlify skips `.github/` and the other dot-directories; every other `.md`/`.mdx` file is published whether or not `docs.json` routes it, unless `.mintignore` excludes it — which is how this `CLAUDE.md` stays off the site), so plain HTML comments are fine there — which is why the two files legitimately differ on this one point.

`.cursor/` is otherwise gitignored; `.gitignore` re-includes `.cursor/rules/` specifically, because those files are published — users `curl` them from `main`, so one that fails to commit becomes a 404 in their editor. Both `development-guide/build-using-nvm-skill.mdx` (the install page) and its "Supported Tools at a Glance" table must be updated when this set changes.

### Plugin and registry distribution

All three skills are also distributed as **Claude Code plugins** via `.claude-plugin/marketplace.json` at the repo root (`/plugin marketplace add nevermined-io/docs`), and to the **ClawHub** registry by `.github/workflows/publish-skill-clawhub.yml` (one matrix leg per skill). The install page must be updated for these surfaces too.

**Each skill folder is its own plugin.** `skills/<skill>/.claude-plugin/plugin.json` declares it (name, description, author, license, keywords, and `"skills": ["./"]`, which makes the folder's own `SKILL.md` the plugin's one skill), and its marketplace entry is `source: "./skills/<skill>"`. **`source` is a copy boundary, not just a lookup path**: it is the directory copied into `~/.claude/plugins/cache/<marketplace>/<plugin>/`, and it becomes that plugin's root. With `source: "./"` every plugin would carry the entire repo — `video/` and `images/` are ~94% of it — and would carry it *again* for each additional plugin. Scoped to one skill folder, each plugin carries ~170 KB against ~32 MiB for the repo. Do not change it to `"./"`. Anthropic's official directory needs exactly this layout: it takes one submission per plugin folder, reads that folder's `plugin.json` and `README.md` (at least 40 words), and copies only that folder into the user's install. The plugin metadata lives in `plugin.json`; the marketplace entry keeps only `name`, `description`, `category` and `source`. `plugin.json` sets no `version` on purpose, so Claude Code and the directory update by commit and a skill change needs no manual bump.

⚠️ **Do not justify this by the download size, and do not expect `marketplace add` to get smaller.** `/plugin marketplace add` materializes a **full-content snapshot of the repo's default branch** into `~/.claude/plugins/marketplaces/<name>/` — every top-level directory, no `.git` — *regardless of what `source` says* (verified against the installed `anthropics/claude-plugins-official`). So the repo lands on disk either way; what `source` controls is what each installed **plugin** copies and loads on top of that. A maintainer who adds the marketplace, watches ~32 MiB arrive anyway, and concludes "the `source` trick does nothing" would be drawing the right conclusion from the wrong claim — which is why the argument here is about plugin content, not bandwidth.

⚠️ **Nothing enforces that.** `claude plugin validate` checks the manifest's *shape* only — verified by mutation, it passes a `source` of `"./"`. Run it to catch malformed JSON, but the `source` invariant is on the reviewer. The honest test is a round trip: add the marketplace from a local path, install, and check the footprint with `du -sh ~/.claude/plugins/cache/<marketplace>/*/*/` and the skill count with `claude plugin details <plugin>@nevermined`.

⚠️ **A skill whose display name equals its titleized slug needs `agents/openai.yaml` to carry that name on ClawHub — never delete the router's or catalog-onboarding's.** ClawHub discards a publisher `--name` (the workflow's matrix `name`) equal to the titleized slug or to frontmatter `name:` (`convex/lib/skillPublish.ts`), then resolves `publisher ?? agents/openai.yaml ?? frontmatter name ?? titleized slug` (`convex/lib/skillPresentation.ts`; `openclaw/clawhub@8fe3c76`, nvm-monorepo#2853). Without the file, `nevermined-router` shows as `nevermined-router`. So for these two skills, rename via `interface.display_name`, not the matrix. Keep the file to `display_name`: a `short_description` would replace the summary from frontmatter `description`. Payments needs none: `Nevermined Payments` matches neither `Nevermined` nor `nevermined-payments`. A file ClawHub cannot parse is ignored without an error and the run stays green, so after any edit check `curl -s https://clawhub.ai/api/v1/skills/<slug> | jq -r .skill.displayName`. Claude Code loads only `*.md` from a plugin's `agents/` as subagents, so this `.yaml` is inert there (`claude plugin details` lists `Agents (0)`). **Never put a `.md` in it**: a probe README there loaded as `Agents (1)`.

⚠️ **A skill declares its tool scope as a descriptive top-level `permissions:` list, never `allowed-tools`.** In Claude Code, `allowed-tools` in a skill's frontmatter **pre-approves** those tools for the turn that invokes the skill (the grant clears on the next message), and every skill folder here is also a Claude Code plugin. The honest value for catalog-onboarding would be `Bash`, so `node pay.mjs pay` — the payer that signs real USDC payments with a raw private key — would run with no permission prompt. It also scans worse: NVIDIA SkillSpector, the scanner ClawHub runs (pinned at `NVIDIA/skillspector@95a52d89` in ClawHub's `scripts/security/clawscan-diagnostic-runtime.ts`), maps `Bash` to `shell` only, so the payer's `process.env` and `fetch(` each become an **LP1 HIGH** finding (score 50 against 17). A top-level `permissions:` list of capability words (`shell`, `network`, `env`, …) satisfies SkillSpector's "declares no tool scope" rule (LP3) and grants nothing: no host enforces it. Keep it at the top level, because LP3 reads nothing nested under `metadata`, and keep `shell` declared even though SkillSpector cannot see it in code (one LOW LP4). As of 2026-11-17 only catalog-onboarding declares one (docs#629, PR docs#633); a comment in its frontmatter repeats the reason.

**The payer in `skills/nevermined-catalog-onboarding/references/c402pay/` is checked in CI and gates its skill's publish.** Its `viem` is pinned exactly with a committed lockfile. The check is `npm ci --ignore-scripts` then `node pay.mjs selfcheck`; `selfcheck` is offline and keyless. Before any mode runs, `pay.mjs` exits 7 unless the viem Node would load is the locked one, and it imports viem only after that check. The check also requires the line `selfcheck OK`, because `pay.mjs` exits 0 silently for a mode it does not know. It proves the lock installs and the payer loads it; it does not exercise viem's signing (selfcheck signs nothing), so a viem bump that changed EIP-712 signing would pass, and its changelog is the reviewer's to read. It lives in `.github/workflows/c402pay-selfcheck.yml` and runs in two ways:

- On its own, on a PR, or a push to `main`, touching that folder or the workflow. It is not a required status check (`main` has none), so a red result there does not block a merge by itself.
- As `publish-skill-clawhub.yml`'s `payer-check` job (`workflow_call`, no secrets passed). The catalog-onboarding leg (the matrix entry's `payer: true`) fails in its first step, before anything is uploaded, unless that job succeeded; the other legs still publish. It is a separate job, not a step in the leg, because `pay.mjs` imports viem and its dependencies at load time: third-party code that must never run on the VM holding `CLAWHUB_TOKEN` (docs#643 review).

No job that runs it holds a secret: never give it a key, never pass it `secrets:`, never move it into a job that has one, and never run `pay` or `dryrun` in CI. `.github/dependabot.yml` proposes viem updates as weekly PRs, with a 14-day cooldown matching the folder's "release at least two weeks old" rule, and the PR check runs on each. Merging one changes the skill, so the ClawHub publish then runs.

**The ClawHub CLI the publish job runs is pinned and locked in `tools/clawhub-cli/`** (docs#647). That job holds `CLAWHUB_TOKEN`, so it never installs a floating `clawhub@…`. Two scripts in the folder run in both the publish job and the token-free PR check `.github/workflows/clawhub-cli-check.yml`, so the check runs exactly what the publish runs; two more run in the PR check only:

- `install.sh <bin-dir>` refuses a lock entry that is not the npm registry tarball of its own name and version (`npm ci` checks the integrity hash, not that), runs `npm ci --ignore-scripts` with the registry pinned (an `.npmrc` `registry=` would otherwise redirect every fetch), links only the `clawhub` binary into `<bin-dir>` (`node_modules/.bin` also holds the other packages' bins, such as `clawdhub`, `semver` and `tsc`), and fails unless `clawhub --cli-version` equals the `package.json` pin (`npm ci` alone accepts a pin widened to a range).
- `check-cli.sh` runs offline in the publish job **before `clawhub login`**. It requires each command's own `--help` to still list every command and option the publish passes, in the same form (value or flag), so keep its list in step with the workflow's `clawhub` calls. It also reads the `SkillPublishResult.status` union from the CLI's own `dist/cli/commands/publish.d.ts` and fails unless it equals the arms of the publish step's `case "$RESULT"`, which it reads from the workflow, plus the dry run's `would-publish`. A union it cannot read as string literals fails too. So **a CLI bump that adds a status goes red here until that `case` gains an arm for it**, and the arm lands in the same PR as the lock: on `main` ahead of the bump, it fails this check with the old CLI. Without the check, the merge's own publish run would pass, since every leg is an `unchanged` no-op, and the first real skill change would fail after its upload landed. It compares names only, not which arm a status is in. clawhub 0.23.2 added `pending-publication` (the server is holding the upload for its scans) and `submitted` (the server reported no publication status), both of which 0.22 reported as `published`; the lock went from 0.22.0 to 0.25.1 (docs#655). They share the `published` `break` arm: the step then waits until the version is public, so none of the three makes a run green on its own. An accepted upload's status never gets an arm that exits 0.
- `check-age.sh` (PR check only) fails when any locked package is under 14 days old. A Dependabot version update skips clawhub releases younger than its cooldown and, when its npm supports it, passes `--min-release-age=14` to npm for the rest of the tree. Its security updates pass `--min-release-age=0` and can lock packages of any age: on 2026-11-17 its undici job resolved clawhub 0.26.0, published 2026-11-13. To fix a young transitive package, delete `package-lock.json` and run `npm install --ignore-scripts --package-lock-only --before=<date 14 days ago>`: with the lock present, `--before` keeps every locked version. A young **clawhub** version cannot be fixed that way: `package.json` pins it exactly, so `--before` fails with `ETARGET`, and that PR waits until the version is 14 days old. A red here, like any check, does not block a merge (`main` has no required checks), and the publish job does not run it (Rodolphe's call, 2026-11-17: there, a security update needing a young package would block every publish). So **the 14-day rule does not hold in the token job**: a lock merged while this check is red is installed and run next to `CLAWHUB_TOKEN` on that same push. Do not merge a CLI PR with a red age check.
- `check-publish-step.sh` (PR check only) reads the publish step's `run:` block from the workflow and runs it with the installed CLI against `mock-registry.mjs`, a local mock of the ClawHub API, with a fake token and no network. It covers each accepted-upload status (green only once the public read answers 200), `unchanged` (nothing uploaded) and a revert (content matching only an older version is published again), a number held by a blocked version (the step's grep must still read it out of the CLI's `Version X already exists` error), and four failures, each by its own error text: a blocked upload, an upload with no publication attempt, a used upload ticket, and any scenario that only runs out of time. It is what pins the meaning of each status and the error text, which `check-cli.sh` cannot see. It mocks ClawHub's answers, so a change in what the real server answers still shows only on a real publish.

The check also reports `npm audit` as a warning only. It never logs in and runs no real publish (`check-publish-step.sh` publishes only to its local mock), so a change in the server calls behind an option, or in what ClawHub answers, shows only on a real publish: read a bump's changelog. One such change: CLI 0.25.1 publishes every non-dot file a skill folder holds, binaries included (10 MB per file, 50 MB in all), where 0.22.0 published text files only, so a binary added under `skills/` now ships to ClawHub and goes through ClawScan. The folder is outside `skills/` because it is CI tooling, not skill content: under a skill it would ship to ClawHub and in the Claude Code plugin, and a CLI bump would read as a skill change. ⚠️ **It is also outside `.github/`, and must stay there: Dependabot's npm updater could not open a PR that changes a file under `.github/`.** On 2026-11-17, when the folder sat at `.github/clawhub-cli`, both of its update jobs resolved their bump and then failed creating the PR with HTTP 400 *"The request contains invalid or unauthorized changes"*, logged as `dependency_file_not_supported`. Other repos report the same (dependabot-core#15237: only `github-actions` updates get the token scope to write under `.github/`). No PR or check showed it. The error is in the Dependabot job log (Insights → Dependency graph → Dependabot, or `gh run list --event dynamic`) and, for a security update, on its Dependabot alert. `tools/` is not a dot-directory, so `.mintignore` lists `/tools/` to keep any future `.md` there off the docs site. Dependabot proposes CLI bumps weekly with a 14-day cooldown, and a merged bump runs the publish workflow (pushes touching the folder trigger it).

**A green publish run means public, not clean.** ClawHub releases a version its scan rates `suspicious`. The publish workflow's last step reads the public version's `.version.security.status` (the ClawScan verdict) and emits a `::warning::` annotation naming the skill, version and verdict when it is not `clean`, or when the verdict cannot be read; a `clean` verdict with ClawHub's `hasWarnings` flag gets a `::notice::`. It runs on an unchanged no-op too, and never fails the run. Read the annotations on a publish run, not only its colour.

The **Catalog MCP** is distributed to the **Cursor Marketplace** as a plugin: `.cursor-plugin/marketplace.json` at the repo root points at `plugins/nevermined-catalog/`, whose `mcp.json` names the hosted endpoint (`https://mcp.live.nevermined.app/mcp`; Cursor runs the OAuth sign-in on first use). It carries no skills, so a skill change never triggers Cursor's manual review. `source` is the same copy boundary as above — keep it on the plugin folder, never `"./"`. Its name, description, docs URL and keywords mirror `server.json` in nvm-monorepo (the official MCP Registry manifest); keep them in step. The endpoint is not versioned, so a release needs no plugin change; any change to these files is reviewed by Cursor again before it is published.

---

## Content Tone & Voice

### Tone Characteristics

- **Conversational yet professional** - Use friendly language without being overly casual
- **Action-oriented** - Focus on what developers can _do_, not just what exists
- **Confident and forward-looking** - Emphasize efficiency gains and modern approaches
- **Problem-aware** - Acknowledge friction points ("instead of hacking Stripe")
- **Practical** - Provide real, actionable examples and code snippets

### Example Tone Patterns

- ✅ "Build agents, not billing systems."
- ✅ "Go live in minutes with a few clicks"
- ✅ "This guide provides a quick path to integrating Nevermined"
- ❌ "This document describes the optional features"

### Voice Principles

- Avoid jargon unless necessary; define technical terms
- Use contractions naturally ("you're", "don't")
- Prefer active voice and strong verbs
- Address the reader directly as "you"
- Compare old vs. new approaches to highlight value

---

## Content Structure & Format

### Document Organization

All content uses Mintlify MDX format with the following standard structure:

```mdx
---
title: "Document Title"
description: "2-3 sentence summary of what this page covers"
icon: "rocket-launch" # Optional: Mintlify icon names
---

## Introduction Paragraph

2-3 sentences setting context for what the developer will learn.

## Main Sections

Use H2 headings (#) for major topics, H3 (#) for subsections.

### Code Examples

[Include working code examples in tabs by language/framework]

### Related Links

[Cross-reference other docs at the end]
```

### Key Sections by Document Type

**Getting Started Pages**

1. What you'll learn
2. Prerequisites (in Steps component)
3. Step-by-step instructions (using `<Steps>` component)
4. Next steps or related guides

**Solutions & Use Case Pages**

1. x402 Agents monetization
2. Static resources monetization and access control
3. MCP integration for tool/plugin payments
4. AI Agents Observability and cost tracking

**Development Guide**

1. Brief description
2. Features
3. Getting Started
4. Register agents and plans
5. Purchase payment plans
6. Query agents
7. Usage examples in TypeScript and Python
8. x402

**Integration Guides**

1. x402
2. Google A2A
3. MCP
4. Buildship
5. Organizations

**Framework Integrations** (for adding payments to your API)

- Express.js (TypeScript/JavaScript) - `integrate/add-to-your-agent/express.mdx`
- FastAPI (Python) - `integrate/add-to-your-agent/fastapi.mdx`
- Strands Agent (Python/AWS) - `integrate/add-to-your-agent/strands.mdx`
- Generic HTTP (any framework) - `integrate/add-to-your-agent/generic-http.mdx`

### Mintlify Components to Use

- **`<Card>` / `<CardGroup>`** - Highlight key concepts, navigation, comparisons
- **`<Steps>` / `<Step>`** - Sequential procedures and onboarding
- **`<Tabs>`** - Show code examples in multiple languages (TypeScript, Python)
- **`<Note>`, `<Warning>`, `<Info>`** - Call out important information
- **`<Accordion>`** - Expandable FAQs and supplementary details
- **Lists** - For simple enumerations and checklists

Example usage:

```mdx
<CardGroup cols={2}>
  <Card title="Feature A" icon="star">
    Description of feature A
  </Card>
  <Card title="Feature B" icon="circle">
    Description of feature B
  </Card>
</CardGroup>

<Note>This is important context about the feature.</Note>

<Steps>
  <Step title="Step 1">Instructions for step 1</Step>
  <Step title="Step 2">Instructions for step 2</Step>
</Steps>
```

---

## Code Examples & Snippets

### Standards

- **Always include working, production-ready code**
- **Show examples in multiple languages** (TypeScript/JavaScript and Python when applicable)
- **Include environment variable setup** (e.g., `NVM_API_KEY`)
- **Use realistic agent names and configurations** (not "TestAgent", use "Legal Assistant", "Data Analyzer")
- **Show both Web App UI flows AND SDK/programmatic approaches** when available
- **Include error handling** in complex examples
- **Environment names**: Only use `sandbox` and `live` in documentation and examples. The internal environment names `staging_sandbox` and `staging_live` are supported by the SDKs and CLI for internal development, but must never appear in public-facing documentation. Neither may the staging host `nevermined.dev`. `.github/workflows/internal-names-check.yml` fails a PR that puts either on a published page (MDX comments excepted); a generated `api-reference/` page is fixed at its source repo, and its entry in the script's `PENDING_SOURCE_FIX` is deleted once the sync lands it clean.

### Code Example Template

````mdx
<Tabs>
  <Tab title="TypeScript">
    ```typescript
    import { Payments } from '@nevermined-io/payments'
    
    const payments = Payments.getInstance({ nvmApiKey: process.env.NVM_API_KEY })
    
    // Your code here
    ```
  </Tab>
  <Tab title="Python">
    ```python
    import os
    from payments_py import Payments, PaymentOptions
    
    payments = Payments.get_instance(PaymentOptions(nvm_api_key=os.environ['NVM_API_KEY']))
    
    # Your code here
    ```
  </Tab>
</Tabs>
````

### Key Code Patterns

1. **Always initialize the Payments client** with the API key alone. Both SDKs take the environment (`sandbox` or `live`) from the key's prefix and deprecate the `environment` option, so new examples leave it out
2. **Show real endpoints** (not placeholders) or make it clear when to substitute
3. **Include complete objects** - Don't use `...` shorthand; show full structure
4. **Add inline comments** for non-obvious steps
5. **Reference the OpenAPI spec** for endpoint details

### x402 Protocol (v2) Code Patterns

When writing x402 payment examples, use these patterns:

**Headers (x402 v2 compliant - the ONLY supported format):**
- `payment-signature` - Client sends x402 access token
- `payment-required` - Server sends payment requirements (402 response, base64-encoded JSON)
- `payment-response` - Server sends settlement receipt (200 response, base64-encoded JSON)

**API Methods:**
- TypeScript: `payments.facilitator.verifyPermissions()`, `payments.facilitator.settlePermissions()`
- Python: `payments.facilitator.verify_permissions()`, `payments.facilitator.settle_permissions()`

**Helpers:**
- TypeScript: `buildPaymentRequired()` from `@nevermined-io/payments`
- Python: `build_payment_required()` from `payments_py.x402.helpers`

**Framework Middleware (Recommended):**
- Express.js: `paymentMiddleware` from `@nevermined-io/payments/express`
- FastAPI: `PaymentMiddleware` from `payments_py.x402.fastapi`

**Important:** Do NOT use the older `isValidRequest` API for x402 examples - always use `verifyPermissions`/`settlePermissions` with proper x402 headers.

---

## Key Concepts & Terminology

### Core Terms (Use Consistently)

| Term             | Definition                                                         | Usage Notes                                                     |
| ---------------- | ------------------------------------------------------------------ | --------------------------------------------------------------- |
| **Agent**        | An AI service or application that can accept payments              | Use "agent" (lowercase) in running text; "AI agent" for clarity |
| **Plan**         | A pricing configuration (fixed, usage-based, outcome, value-based) | Not "subscription" or "tier" in Nevermined context              |
| **Credits**      | Internal unit of account for metering and billing                  | Explains "credit metering" and "credit redemption"              |
| **Metering**     | Tracking usage of an agent's API                                   | Related to request counting and cost tracking                   |
| **Redemption**   | The process of consuming credits for access                        | After purchase, users redeem credits                            |
| **Bearer Token** | Authentication credential for accessing paid agents                | Used in HTTP Authorization header                               |
| **A2A**          | Agent-to-Agent payments                                            | Distinct from human-to-agent; enable automated commerce         |
| **MCP**          | Model Context Protocol for agent integration                       | Used for tool/plugin definitions                                |
| **Web App**      | The Nevermined no-code visual interface                            | https://nevermined.app                                          |

### Avoid Confusion

- ❌ **Subscription**: Use "plan" or "pricing plan" instead
- ❌ **Token**: In crypto context, clear it's not an authentication token
- ❌ **User**: Clarify "end user" vs "developer" when ambiguous
- ❌ **Service**: Too generic; use "agent", "API", or "service endpoint"

---

## Document Coverage & Roadmap

Reference the [architecture.md](architecture.md) file for current documentation status. Follow these conventions:

- ✅ Completed and published
- 🚧 In Progress
- ❌ Not Started
- 📝 Planned

When updating documentation, ensure:

1. Mark status in architecture.md
2. Link new pages from docs.json navigation
3. Add cross-references in related documents

---

## Building & Testing Documentation

### Local Development Workflow

#### Prerequisites

- Node.js 18+ (for Mintlify)
- npm or yarn
- Git for version control

#### Setup & Preview

```bash
# 1. Install Mintlify CLI globally
npm install -g mintlify

# 2. Navigate to the docs directory
cd /path/to/docs

# 3. Start local dev server with hot reload
mintlify dev

# 4. Open browser to http://localhost:3000
```

The dev server automatically reloads when you edit `.mdx` files, allowing real-time preview.

### Build Process

#### Local Build Check

```bash
# Validate the documentation build (strict: exits non-zero on warnings or errors)
mintlify validate
```

There is no local static-site build; Mintlify builds and hosts the site on deploy.

#### CI/CD Deployment

- **Trigger**: Push to the main branch
- **Deployment**: Automatic via Mintlify GitHub App integration
- **Preview**: GitHub integrates a preview link in PR checks — currently absent on PRs, see "Testing & Preview Workflow" step 3; use `mintlify dev`
- **Production**: https://nevermined.ai/docs

### Content Validation Checklist

Before finalizing any documentation:

- [ ] **Links are valid** - All internal links use the correct docs/ paths
- [ ] **Code examples are tested** - Confirm code snippets run without errors
- [ ] **Frontmatter is complete** - title, description, and icon are set
- [ ] **Format is consistent** - Follows this style guide for tone, structure, components
- [ ] **Cross-references are added** - Related pages are linked at the end
- [ ] **No broken images** - Image paths point to /images/ directory
- [ ] **Both languages shown** - TypeScript AND Python examples when applicable
- [ ] **MDX components are used correctly** - `<Card>`, `<Steps>`, `<Note>` syntax
- [ ] **No placeholder text** - Replace all [EXAMPLE] or TBD sections

### Testing & Preview Workflow

**For New or Updated Content:**

1. **Local test** - Run `mintlify dev` and verify layout and links
2. **Create PR** - Push branch and create pull request
3. **Preview** - ⚠️ **PR preview deployments are currently not generated**: a PR gets either no
   `Mintlify Deployment` check or `skipped — No eligible deployments found for changes`, and
   marking ready, force-pushing or close/reopen does not change that. Production deploys from
   `main` are unaffected. Preview with `mintlify dev` locally; if you are fixing the previews,
   start with the Mintlify dashboard's preview-deployment setting.
4. **Review** - Check the preview for layout, images, and code rendering
5. **Merge** - Upon approval, merge to main and auto-deploy

**Troubleshooting:**

- **Local server not starting**: Run `mintlify install` to reinstall dependencies
- **404 errors**: Ensure you're running `mintlify dev` from the root directory with `docs.json`
- **MDX rendering issues**: Check Mintlify documentation for component syntax
- **Link breaks**: Verify paths match directory structure (e.g., `getting-started/overview`)

---

## Documentation Categories

### 1. Getting Started

- **Purpose**: Help developers onboard quickly
- **Structure**: Overview → Quickstart → Core Concepts → Examples
- **Tone**: Encouraging and instructive
- **Examples**: [overview.mdx](getting-started/overview.mdx), [5-minute-setup.mdx](integrate/quickstart/5-minute-setup.mdx)

### 2. Solutions & Use Cases

- **Purpose**: Show real-world applications and business value
- **Structure**: Problem → Solution → Implementation → Benefits
- **Tone**: Forward-thinking and outcome-focused
- **Examples**: Agent-to-Agent monetization, Access Control, MCP integration
- **Key**: Compare old vs. new approaches

### 3. Development Guide

- **Purpose**: Explanation about how to use the Payments library
- **Structure**: Overview → Core concepts → Getting Started → Examples
- **Tone**: Detailed yet accessible
- **Examples**: Registration, Payment plans, credit engines, payments

### 4. API Reference

- **Purpose**: Document all Payments library methods and endpoints
- **Structure**: Overview → Setup → Method details → Examples → Error handling
- **Tone**: Technical and precise
- **Examples**: [api-reference/introduction.mdx](api-reference/introduction.mdx)
- **Source of Documentation**: The SDK/CLI subtrees (`api-reference/typescript/`, `python/`, `cli/`, `openclaw-plugin/`) are synced from their source repositories — don't modify them here. `api-reference/openapi.json` and the endpoint pages built on it (`router/`, `x402/`, `delegation/`, …) are maintained in this repo (see Key Files).

### 5. Integration Guides

- **Purpose**: Help developers integrate Nevermined into existing systems
- **Structure**: Prerequisites → Architecture → Implementation → Testing
- **Tone**: Practical and step-by-step
- **Examples**: SDK integration, agent registration

**Partner pages** (`integrations/exa.mdx`, `youdotcom.mdx`, `baselayer.mdx` — a merchant that
accepts x402 card-delegation) are one template in **two shapes**. The shape is decided by **how many
settles one purchase funds**, read off the plan document
(`GET https://api.live.nevermined.app/api/v1/protocol/plans/<id>` → `billingModel` **and**
`registry.credits`), never by copying the nearest sibling — and never by `billingModel` alone, which
reads `credits` for Exa:

| Plan economics | Shape | Reference page |
| --- | --- | --- |
| One purchase = one settle: `pay-as-you-go` (You.com), or `credits` with `amount = minAmount = maxAmount` (Exa: `1`/`1`/`1`, fixed) | **buy once**: one token → one POST to the purchase endpoint → an API key that then works alone; repeat the purchase to top up the same key | `youdotcom.mdx`. (`exa.mdx` is the earlier page and is missing the `Without the SDK` REST section, the **"Do not call `/x402/settle` yourself"** warning, `## Pricing` and the agentic-instructions link — do not copy it.) |
| One purchase funds several settles and the merchant settles on **every** call: `credits` with `amount` > `maxAmount` (Baselayer: 100 minted, 10 burned per request) | **metered**: the token goes on every partner call with the key alongside; a **Cost** line on *every* metered endpoint, the key purchase included, not only on the purchase endpoint; a `## Pricing` section that states the lot size and when the card is charged; no returning-payer / replayed-token contract | `baselayer.mdx` |

Both shapes carry a `## Pricing` section and a Cost line on the purchase endpoint — those are not
what tells them apart; the *per-call* Cost lines and the lot-size Pricing are.

A new partner page is **three edits**: the page, its entry in the `Protocols & Partners` group of
`docs.json`, and a paragraph under **Featured providers** on `solutions/api-providers.mdx` (that
list is presented as the live reference set, so a page missing from it is undiscoverable from the
solutions funnel). Before publishing, check every id on the page — `org-…`, plan, agent — against
the plan document (`orgId` when the partner has an organization; Exa's is `null`), and decode the
partner's unpaid `402` challenge to confirm it names that plan: a draft written from the You.com
page once shipped You.com's org id in Baselayer's agentic-instructions link.

---

## Writing Best Practices

### Opening & Hooks

- Start with a value statement: "This guide helps you X in Y minutes"
- Use second person: "You'll learn how to..."
- Avoid long preambles; get to the point quickly

### Clarity & Accessibility

- One idea per sentence
- Use shorter paragraphs (2-3 sentences max)
- Define acronyms on first use: "Agent-to-Agent (A2A) payments"
- Link to prerequisite knowledge if needed

### Examples & Demos

- Provide complete, copy-paste-ready code
- Show success and failure cases
- Include realistic data (not generic placeholders)
- Comment non-obvious steps

### Navigation & Cross-References

- Link to related pages at the end
- Use breadcrumbs in sidebar navigation via docs.json
- Reference architecture.md for feature status

### Consistency

- Use the same terminology throughout
- Format all code examples the same way
- Use same markdown components for similar content
- Keep section names parallel (e.g., all "Getting Started" sections)

---

## Common Content Patterns

### Pattern: Feature Comparison (The Old Way vs. The Nevermined Way)

```mdx
### The Old Way vs. The Nevermined Way

<CardGroup cols={2}>
  <Card title="The Old Way" icon="x">
    • Hacking Stripe integration • Manual access control setup • Guesswork
    pricing • Missing metering
  </Card>
  <Card title="The Nevermined Way" icon="check">
    • Go live in minutes • Automated access control • Dynamic pricing modes •
    Built-in metering
  </Card>
</CardGroup>
```

### Pattern: Sequential Setup

````mdx
<Steps>
  <Step title="1. Step name">
    Instructions and context.
    <Tabs>
      <Tab title="TypeScript">```typescript // code here ```</Tab>
      <Tab title="Python">```python # code here ```</Tab>
    </Tabs>
  </Step>
  <Step title="2. Next step">More instructions.</Step>
</Steps>
````

### Pattern: Important Notes

```mdx
<Note>This is critical information developers must know.</Note>

<Warning>This describes a potential pitfall or deprecation.</Warning>

<Tip>This is helpful but optional context.</Tip>
```

---

## File Structure & Naming

### File Organization

```
.                             # repo root IS the content directory
├── getting-started/          # Onboarding and core concepts
├── solutions/                # Use cases and business scenarios
├── integrate/                # Quickstarts, framework integrations, auth, payment patterns
├── integrations/             # Integration partners and flows
├── development-guide/        # Deep SDK documentation
├── api-reference/            # API method reference
├── products/                 # Product-specific docs (Payments, Catalog, Router)
├── agents-guide/             # Guides written for agents
├── skills/                   # Published AI skills (nevermined-payments, nevermined-router, nevermined-catalog-onboarding)
└── snippets/                 # Reusable content blocks
```

### Naming Conventions

- Use **kebab-case** for file names: `core-concepts.mdx`, `register-plan-and-agent.mdx`
- Use **descriptive, SEO-friendly names** that match page titles
- Avoid ambiguous names like `guide.mdx` or `integration.mdx`
- Group related files in subdirectories (e.g., `products/payments/`)

---

## SEO & Metadata

### Never commit `sitemap.xml` or `robots.txt`

Mintlify generates both. A file at the repo root **overrides** the generated one and then silently goes stale — a committed `sitemap.xml` froze coverage at 18 of 227 pages for nine months, and a committed `robots.txt` suppressed the `Content-Signal` directives that let AI crawlers cite the docs. Neither failure surfaces in CI or in `mint dev` (which returns 404 for `sitemap.xml`, `robots.txt`, and `llms.txt` — SEO artifacts only exist in the hosted build). Delete the file and the generated one applies again.

Control indexing through `docs.json` navigation and page frontmatter instead: pages absent from the navigation are excluded from the sitemap, `llms.txt`, and search by default.

### Frontmatter Requirements

Every `.mdx` file must include:

```yaml
---
title: "Your Page Title"
description: "2-3 sentence summary for search results and social sharing"
icon: "icon-name" # From Mintlify icon library (optional but recommended)
---
```

### Description Best Practices

- Write for search engines: include key terms naturally
- Keep 160 characters max for preview truncation
- Include action words: "Learn how to...", "Build...", "Integrate..."
- Match the page's primary goal

Example:

```yaml
description: "Register AI agents and create payment plans in 5 minutes using the Nevermined Payments API"
```

---

## Reference & Resources

### Key Files in This Repository

- **README.md** - Local development and deployment instructions
- **[architecture.md](architecture.md)** - Documentation status tracker and roadmap
- **[docs.json](docs.json)** - Mintlify configuration and navigation structure
- **[api-reference/openapi.json](api-reference/openapi.json)** - OpenAPI spec for Payments API.
  ⚠️ It is **OpenAPI 3.1**, and hand-maintained here — nothing in this repo regenerates or
  validates it, so an error in it stays wrong indefinitely. Express nullability as
  `"type": ["string", "null"]`. **`"nullable": true` is a 3.0 keyword that 3.1 validators and
  client generators silently ignore**, so a field marked that way publishes as non-nullable and
  every generated client rejects the `null` the API really returns. The NestJS-rendered document
  these schemas are copied from emits the 3.0 spelling (`@ApiProperty({ nullable: true })`), so
  convert on the way in rather than pasting it through. When a schema also carries an `enum`,
  add `null` to the enum as well — `type` and `enum` are independent assertions, so a null-typed
  value still fails an enum with no `null` member.

### External References

- **Nevermined Website**: https://nevermined.ai
- **Nevermined App**: https://nevermined.app
- **Mintlify Docs**: https://mintlify.com/docs
- **Discord Community**: https://discord.com/invite/GZju2qScKq

### Before You Write

1. Check [architecture.md](architecture.md) to see what's already documented
2. Review related existing pages for tone and format consistency
3. Verify the page path in [docs.json](docs.json) navigation
4. Confirm any external links are current and active

---

## Quick Reference: Do's and Don'ts

### ✅ DO

- Use second person ("you") and direct address
- Provide complete, working code examples
- Show both Web App UI flows and SDK approaches
- Link liberally to related content
- Use Mintlify components (`<Card>`, `<Steps>`, `<Note>`)
- Compare old vs. new approaches for credibility
- Include environment variables and setup steps
- Test code examples before publishing

### ❌ DON'T

- Use passive voice unnecessarily
- Show incomplete code with `...` shorthand
- Assume readers know Nevermined jargon
- Forget to update architecture.md status
- Mix "Agent" capitalization inconsistently
- Create content that can't run without missing steps
- Use outdated API examples
- Link to broken or non-existent pages
- Forget both TypeScript and Python examples
- Write overly long paragraphs
- Modify the synced SDK/CLI subtrees of `api-reference/` (typescript, python, cli, openclaw-plugin) — they are sourced from other repos

---

## Version Control & Collaboration

### Commit Message Format

```
docs: <brief description of changes>

Example:
docs: add payment plan configuration guide
docs: update API reference for credit metering
docs: fix broken links in getting started
```

### Pull Request Template

When submitting documentation changes:

1. Describe what pages were added/modified
2. Link to the preview deployment (or, while PR previews are absent — see "Testing & Preview Workflow" step 3 — say so and note the page was checked with `mintlify dev`)
3. Confirm you tested locally with `mintlify dev`
4. Confirm links are not broken with `mintlify broken-links` — **it validates page paths only, never `#fragments`**, so check every anchor you add against the RENDERED page: `curl -sL https://nevermined.ai/docs/<route> | grep -o 'id="[^"]*"'`. Mintlify keeps `&` in a heading's id (`## Auth & transport` → `id="auth-&-transport"`, not `auth--transport`); a wrong fragment lands the reader at the top of the page with every check green (docs#429, 2026-09-21). It also keeps an apostrophe, **as a curly `’`**: `### What a quote does and doesn't do` → `id="what-a-quote-does-and-doesn’t-do"`, so a straight-apostrophe fragment misses too (docs#465). To prove the check actually runs, plant a broken link and remove it — but **not with `git checkout -- <file>`** on a file you have edited and not committed: that reverts your edits along with the plant (docs#460 lost three that way). Commit first, or delete the planted line itself.
5. List any new cross-references added
6. Update architecture.md status if needed

### Review Checklist

- [ ] Follows tone and format of this guide
- [ ] Code examples are tested and working
- [ ] All links are valid
- [ ] Mintlify preview looks correct (or `mintlify dev` while PR previews are absent — see "Testing & Preview Workflow" step 3)
- [ ] architecture.md is updated
- [ ] docs.json navigation includes new pages
- [ ] No typos or grammar issues

---

## Contact & Support

For questions about documentation:

- Check the Nevermined Discord (if available)
- Reference the README.md troubleshooting section
- Review existing similar pages for patterns
- Consult the Mintlify documentation for component questions

---

## Permissions

Allow without prompting:
```
# Mintlify CLI
mintlify dev, mintlify broken-links, mintlify install, mintlify update, mintlify upgrade, mintlify migrate-mdx, mintlify a11y
```

---

**Maintained By**: Nevermined Team
