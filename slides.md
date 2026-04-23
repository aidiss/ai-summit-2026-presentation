---
title: Agent-Native Engineering
info: The Bottleneck Isn't Your Agent — Turing Fest 2026
transition: fade
highlighter: shiki
lineNumbers: false
colorSchema: all
---

# Agent-Native Engineering

## The Bottleneck Isn't Your Agent

<!--
IMAGE IDEA (optional title background): abstract "environment over agent" — e.g. a chess piece vs. the whole board, or a fish in contaminated vs. clean water. Use subtly if at all.
-->


<!--
The bottleneck isn't your agent.

It's the environment around it.

That's what this 25 minutes is about.
-->

---
layout: center
---

<div class="text-6xl font-bold leading-tight max-w-4xl mx-auto text-center">

Who here codes with agents?

</div>

<!--
- Show of hands. Count.
- Follow-up: "Who's had to clean up after them this week?"
- Laugh → "Good. Then you already know the problem."
-->


---
layout: image
image: /images/enforceshield-homepage.png
---

<!--
- Homepage speaks for itself — what we do
- Say aloud: "We build agentic systems. We use agents to build them."
- "We hit every wall twice."
-->

---

# The environment has three layers

```
┌──────────────────────────────────────────┐
│  CODEBASE                                │
│  What the agent lives inside             │
├──────────────────────────────────────────┤
│  BACKPRESSURE                            │
│  The feedback loop that corrects it      │
├──────────────────────────────────────────┤
│  WORLD ACCESS                            │
│  How it reaches logs, data, systems      │
└──────────────────────────────────────────┘
```

Fix one without the others and you've fixed nothing.

<!--
- Codebase — code that executes
- Backpressure — feedback loop that corrects
- World access — logs, data, external systems
- "Fix one without the others and you've fixed nothing."
-->

---
layout: cover
background: /images/part1-codebase.jpg
---

<div class="bg-black/60 backdrop-blur-sm rounded-xl px-10 py-8 inline-block">

# Part 1: The Codebase

What the agent lives inside.

</div>

<!--
IMAGE IDEA: photo of a messy vs clean workshop, or architectural blueprint overlay. Sets "structure matters" mood.
-->


<!--
- Five stages ahead
- "You'll recognize every one of them."
-->

---

# Stage 1: The single file

```python
# app.py — 4,200 lines
class EnforcementService:
    def detect(self): ...
    def validate(self): ...
    def submit_takedown(self): ...
    def notify_attorney(self): ...
    def get_case(self): ...
    def list_violations(self): ...
    # 47 more methods
```

Agent blast radius: the **entire application.**

Context rot: **immediate.**

<!--
- Every method can touch every other
- Blast radius = the whole app
- Introduce "context rot" — prompt fills, model drifts
-->

---

# Stage 2: Layered architecture

```
.
├── models/
│   ├── user.py
│   ├── platform.py
│   ├── enforcement.py   ← here
│   └── validation.py
├── controllers/
│   ├── user.py
│   ├── platform.py
│   └── enforcement.py   ← and here
├── services/
│   ├── user.py
│   ├── platform.py
│   ├── enforcement.py   ← and here
│   └── validation.py
└── repositories/
    ├── user.py
    ├── platform.py
    └── enforcement.py   ← and here
```

How many files does the agent read to add one enforcement feature? **How many will it touch?**

<!--
- One feature → four files, four folders
- Rhetorical: how many does it read, how many touch
- Blast radius is now horizontal — same size, new shape
-->

---

# Stage 3: Screaming architecture

Domain-first naming. The codebase screams what it *does*, not what technology it uses.

```
enforcement/       ← not "services/"
validation/        ← not "models/"
platform-adapters/ ← not "repositories/"
notifications/
```

Uncle Bob, ~2011. The idea predates agents by a decade — but agents feel it immediately.

Agent navigating cold reads the directory and knows the domain. No framework noise.

<!--
- Credit Uncle Bob, ~2011
- Practice was already there — agents make it urgent
- Agent opens repo, knows what the business *does*
-->

---

# Stage 4: Modulith

Same domains. Now enforce the boundaries.

```
enforcement/
  commands.py          ← write operations, state changes
  queries.py           ← read operations, no side effects
  listeners.py         ← reacts to events from other modules
  exceptions.py        ← this module's failure surface
  router.py            ← all entry points, self-contained
  protocols.py         ← the interface. adapters live outside.

validation/
  commands.py
  queries.py
  ...
```

One deployable unit. Explicit module APIs. Cross-domain imports fail the build.

Agent enters `enforcement/`. Sees everything it needs. **Nothing it doesn't.**

<!--
- CQRS-by-file: commands write, queries read, listeners react
- protocols.py = contract. Adapters live outside — blast-radius boundary
- Cross-domain imports fail the build
- "Sees everything it needs. Nothing it doesn't."
-->

---

# Stage 5: Screaming within the module

Apply the same philosophy one level down.

```
enforcement/
  commands/
    submit_takedown.py         ← 80 lines
    escalate_to_attorney.py    ← 60 lines
    close_case.py              ← 45 lines
  queries/
    get_case_status.py
    list_active_violations.py
  listeners/
    on_violation_detected.py
    on_takedown_confirmed.py
```

`ls enforcement/commands/` **is** the API surface. Each file: one operation, ~50–100 lines, fits entirely in context.

Adding behavior = **adding a file**, not modifying one. The agent creates `close_case.py`; `submit_takedown.py` is untouched. Structurally. Not by discipline.

**That guarantee doesn't exist in any of the earlier stages.**

<!--
- Payoff of Part 1
- "ls commands/ is the API surface"
- Add behavior = add file, not modify
- close_case.py created → submit_takedown.py structurally untouched
- "That guarantee doesn't exist in any of the earlier stages."
-->

---

# Good structure does three things

It is **transparent and screaming** — the agent reads the tree and knows the domain.

It **reduces blast radius** — what the agent can touch is what it can see.

It **colocates things that change together** — one operation, one file.

Before any hook. Before any rule. **Structure is the first counter.**

<!--
- Part 1 landing beat
- Three properties of good structure
- Transparent + screaming / blast radius / colocation
- "Structure is the first counter." — bridges to Part 2
-->

---
layout: cover
background: /images/part2-backpressure.jpg
---

<div class="bg-black/60 backdrop-blur-sm rounded-xl px-10 py-8 inline-block">

# Part 2: Backpressure

What pushes back on the agent.

<div class="text-sm opacity-70 mt-4">Term: Geoffrey Huntley (via Moss). Borrowed from flow control — same shape: the system pushes back when the producer goes too far.</div>

</div>

<!--
- Credit term up front: Huntley, via Moss
- Acknowledge flow-control origin so engineers don't mis-hear it
- "Same shape: the system pushes back when the producer goes too far."
-->


<!--
- Codebase = the room. Backpressure = what pushes back
- Five slides will show it
-->

---

# Vibe coding

You ask the agent to implement the feature.

It does. It pushes to production.

**That's it. That's the whole loop.**

<!--
- Karpathy coined "vibe coding"
- No loop, no checks, no counter
- "That's the whole loop."
-->

---

# So you add AGENTS.md

```markdown
- DO NOT MAKE MISTAKES
- BE PROFESSIONAL
- THINK CAREFULLY BEFORE ACTING
- DO NOT BREAK EXISTING FUNCTIONALITY
- FOLLOW BEST PRACTICES
```

The agent reads it. Feels judged. Continues as before.

<!--
- Shouty caps = the joke
- Most teams are here
- "The agent reads it. Feels judged. Continues as before."
-->

---

# Then you add more rules

```markdown
- Do not import across module boundaries
- Commands are write-only
- No business logic in routers
- Exceptions go in exceptions.py
- Do not use raw strings for domain identifiers
- Always check the protocol before implementing
- Do not modify existing commands, add new ones
- Keep files under 300 lines
- No circular imports
- Check with the team before touching validation
- Never mock the database in integration tests
- All public functions must have type hints
- Use `CaseId`, never a raw string for case identifiers
- Listeners must be idempotent
- Do not catch `Exception` — catch the specific error
- All migrations must be reversible
- Prefer composition over inheritance in adapters
- Log at INFO for state transitions, DEBUG for internals
- No `print()` statements — use the structured logger
- New platforms require a compliance review before merge
- ...
```

<!--
- Don't read them — flood the room
- Every rule is real, from real teams
- Transition: "And then something funny happens."
-->

---

# The logical conclusion

```bash
$ wc -l AGENTS.md
    2847 AGENTS.md

$ claude "implement the takedown retry feature"

✗ Prompt is too long
```

<!--
- "You rule-wrote yourself out of a context window."
- Rules-as-prose is a dead end
- Pivot: rules have to move where they execute
-->

---

# So you think about pre-commit

```yaml
# lefthook.yml
pre-commit:
  parallel: true
  commands:
    lint:
      run: ruff check {staged_files}
    format:
      run: ruff format --check {staged_files}
    typecheck:
      run: mypy src/ --strict
    boundaries:
      run: dependency-cruiser --validate .deprc src/
    file-size:
      run: python scripts/check_file_size.py --max 300 {staged_files}
    complexity:
      run: radon cc --min C {staged_files}
    secrets:
      run: detect-secrets-hook --baseline .secrets.baseline {staged_files}
    tests-fast:
      run: pytest -m "fast" --lf
```

Fast. Local. Runs before anything leaves the machine.

<!--
- Lefthook config, eight checks
- Lint / format / typecheck / boundaries / file-size / complexity / secrets / fast tests
- Parallel, fast, local
- "Runs before anything leaves the machine."
-->

---

# Agent tries to commit

```bash
$ git commit -m "add takedown retry"

FAILED typecheck
enforcement/commands/submit_takedown.py:14: error: Argument 1 to
"submit" has incompatible type "str"; expected "CaseId"

✗ commit aborted
```

The agent reads the error. Fixes it. Tries again.

**You achieved backpressure.**

<!--
- Commit fails with a specific error
- Agent reads stderr, fixes, tries again
- "You achieved backpressure."
- First time the codebase pushes back
-->

---

# And you harden CI

```yaml
# .gitlab-ci.yml
stages: [test, build, deploy, verify]
tests:
  stage: test
  script: pytest --cov=src
typecheck:
  stage: test
  script: mypy src/ --strict
build:
  stage: build
  script: docker build -t $IMAGE:$CI_COMMIT_SHA .
deploy:
  stage: deploy
  environment: staging
  script: ./deploy.sh $CI_COMMIT_SHA
smoke:
  stage: verify
  needs: [deploy]
  script: pytest tests/smoke/ --base-url=$STAGING_URL
```

The agent doesn't finish when its code compiles. It finishes when the thing actually runs in a real environment.

<!--
- GitLab CI — test / build / deploy / smoke
- Don't read yaml, point at stages
- "Done" means running in staging, not compiling locally
- Redefines agent's finish line
-->

---

# Then you discover Claude hooks

```bash
# Tool lifecycle — where most enforcement lives
PreToolUse          # block or modify before a tool fires
PostToolUse         # validate after a tool succeeds
Stop                # gate the end of a turn
SubagentStop        # gate the end of a subagent turn

# Context injection — shape what the agent sees
UserPromptSubmit    # inject context before Claude sees it
SessionStart        # load context when a session opens
PreCompact          # run before context is summarized

# Lifecycle / signals
SessionEnd          # cleanup when a session closes
Notification        # observe Claude Code's own signals
```

The whole lifecycle is interceptable. The two that matter first: **PreToolUse** and **Stop**.

<!--
- Three tiers: tool lifecycle / context injection / lifecycle signals
- PreToolUse + Stop carry most of the load
- UserPromptSubmit and SessionStart matter for context engineering
- Nine total — whole lifecycle
-->


---
layout: center
---

<a href="/images/hooks-lifecycle.svg" target="_blank" title="Click to open full size">
  <div class="bg-white rounded-xl px-6 py-2 inline-block cursor-zoom-in">
    <img src="/images/hooks-lifecycle.svg" class="h-110 w-auto" />
  </div>
</a>

<!--
- Visual breath
- "This is every lifecycle event you can hook into."
- Move on — next slide does the work
-->

---

# PreToolUse — before the file is written

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Write",
      "hooks": [{"type": "command", "command": "python check_boundary.py '${tool.input.path}'"}]
    }]
  }
}
```

```python
if crosses_module_boundary(path, content):
    print("enforcement/ cannot import adapters/ — use the protocol", file=sys.stderr)
    sys.exit(2)
```

`exit 2` — agent reads stderr, corrects itself, **same turn**. File never written.

`exit 1` — hard block. Agent cannot proceed.

`exit 0` — approved. Tool fires normally.

<!--
- Hook fires on Write tool, before file touches disk
- Script checks boundary, writes to stderr, exits 2
- exit 2 → agent self-corrects same turn
- exit 1 → hard block
- "The file is never written."
-->

---

# The enforcement ladder

```
Agent pushes to prod    ← ultimate no backpressure
     ↓
AGENTS.md               ← hoping
     ↓
Claude hooks            ← before the file is even written
     ↓
Pre-commit              ← before it leaves the machine
     ↓
CI (arch)               ← after push, structural correctness
     ↓
Build rules             ← crossing the boundary is impossible
```

Feedback speed = correction speed.

Not in AGENTS.md. Not a hook. **In the build.** Crossing the boundary becomes structurally impossible.

<!--
- Walk down the ladder
- Each layer catches earlier than the last
- "Feedback speed = correction speed"
- Final rung: in the build. Crossing the boundary is structurally impossible.
-->

---

# Your job changed

You're not reviewing the agent. **You're building the counter.**

Every class of mistake → one structural block.

Once the counter exists, that mistake class is **gone**. Not rare. Gone.

<!--
- Part 2 landing beat
- "You're not reviewing the agent. You're building the counter."
- Every mistake class → one structural block
- "Gone. Not rare. Gone."
-->

---
layout: cover
background: /images/part3-world.jpg
---

<div class="bg-black/60 backdrop-blur-sm rounded-xl px-10 py-8 inline-block">

# Part 3: World Access

How the agent reaches logs, GitLab, Notion, gcloud — and the gates that keep it honest.

</div>

<!--
IMAGE IDEA: airlock / security gate / key-card access. Visual for "selective, gated access to the outside".
-->


<!--
- Codebase + backpressure aren't enough
- Real work needs logs, tickets, docs, cloud
- "And the gates that keep it honest."
-->

---

# The world is bigger than the codebase

The agent needs to:

- Read prod logs
- Query the case DB
- Open a GitLab MR
- Search runbooks in Notion
- Charge a card through Stripe
- Deploy to staging

Each one — without getting everything else.

**One capability, one gate.**

<!--
- Six actions the agent actually does day-to-day
- Point is the variety — every system, every permission level
- Land: "One capability, one gate."
-->

---

# Skills as world-access gates

One skill per capability. Each declares what it needs.

```markdown
---
name: read-prod-logs
description: Read recent production logs from GCP for a given service.
  Use when investigating incidents, errors, or unusual traffic patterns.
allowed-tools: Bash(gcloud logging read *)
---

Query production logs:

1. Identify the service and time window from the user's request
2. Run `scripts/query.sh <service> <window>` — see `reference.md` for flags
3. If you see a 500, compare to `examples/shopify-500.md`
4. Summarize patterns — do not dump raw logs into the chat
```

Frontmatter = **what it can touch**. Body = **how to use it**, pointing at the rest.

<!--
- One skill per capability
- SKILL.md is a thin playbook; heavy content lives in supporting files
- Body references scripts/, examples/, reference.md — foreshadows next slide
- Frontmatter = what it can touch. Body = how to use it.
-->

---

# A skill is a folder, not a file

```
read-prod-logs/
├── SKILL.md              ← frontmatter + thin playbook
├── scripts/
│   └── query.sh          ← real logic, executed, never loaded
├── examples/
│   └── shopify-500.md    ← reference, loaded only if cited
└── reference.md          ← deep dive, loaded on demand
```

`SKILL.md` stays small. Heavy lifting goes in `scripts/` — executed, zero tokens.

Anthropic's [anthropics/skills](https://github.com/anthropics/skills) is the canonical library. `codebase-visualizer` is a 20-line SKILL.md + 100-line Python script.

<!--
- Skills are directories, not single files
- SKILL.md = instructions. scripts/ = real logic. reference/examples = on-demand
- Scripts execute — never enter the token budget
- Point to anthropics/skills as the canonical library
-->

---

# What the model actually sees

```
At session start
    ↓
Name + description of every skill loaded         ← ~100 tokens each
    ↓
    ... the model operates with just these ...
    ↓
User: "why is the Shopify adapter failing?"
    ↓
Model scans descriptions → picks read-prod-logs
    ↓
Full SKILL.md body loads NOW                     ← pay-on-use
    ↓
Skill executes — scripts run, examples/reference load only if cited
```

30 skills × ~100 tokens = ~3k tokens always resident.
30 full bodies would be ~30k — **none of them load until needed.**

A 2847-line AGENTS.md → dozens of small skills. Only what's relevant enters the prompt.

<!--
- Only name + description loaded up front (~100 tokens each)
- Full SKILL.md body loads only when the skill is picked
- Scripts execute (never loaded); examples/reference load only when cited
- 30 skills resident ≈ 3k tokens, not 30k
- Callback: "Remember the 2847-line AGENTS.md?"
-->

<!--
- Skills are directories, not single files
- SKILL.md = instructions. scripts/ = real logic. reference/examples = on-demand
- Scripts execute — never enter the token budget
- Point to anthropics/skills as the canonical library
- Reinforces pay-on-use: the costly parts don't cost until used
-->

---

# `allowed-tools` — the read surface

```markdown
allowed-tools: Bash(gcloud logging read *) Bash(gcloud run services describe *)
```

The agent can read logs. It can describe services.

It cannot `gcloud run deploy`. It cannot `gcloud iam`. It cannot `gcloud sql`.

**Not because we told it not to. Because the skill's world is that small.**

<!--
- One line of frontmatter = the whole read surface
- Glob-scoped: can read logs, describe services
- Cannot deploy, cannot IAM, cannot SQL
- "Not because we told it not to. Because the skill's world is that small."
-->

---

# `disable-model-invocation` — the write gate

```markdown
---
name: deploy-to-staging
allowed-tools: Bash(gcloud run deploy *)
disable-model-invocation: true
---
```

Same tool. Different skill. Only fires when **you** type `/deploy-to-staging`.

The agent cannot decide to deploy. Ever.

Write-to-the-world capabilities live behind this flag by default.

<!--
- Same tool as before — gcloud run deploy
- disable-model-invocation = only fires on /deploy-to-staging
- "The agent cannot decide to deploy. Ever."
- Any write-to-the-world capability defaults behind this flag
-->

---

# `context: fork` — blast radius of one turn

```yaml
---
name: audit-module-for-violations
description: Deep-scan a module for architectural violations.
context: fork         ← runs in an isolated subagent
agent: Explore
---
```

The subagent touches the world. Reads everything it needs. Returns a summary.

**Its access dies with the turn.** Main context never sees the raw data.

For any world-touching skill that needs broad reads, this is the default.

<!--
- Runs in an isolated subagent
- Touches world, reads broadly, returns a summary
- "Its access dies with the turn."
- Default for any broad-read world-touching skill
-->

---

# Backpressure in the wild

**Edit — PreToolUse hook:**

```
⏺ Write(enforcement/commands/submit_takedown.py)
✗ enforcement/ cannot import adapters/*. Use EnforcementPort.
⏺ Right — injecting through the protocol. ✓
```

**Commit — pre-commit:**

```
$ git commit -m "add takedown retry"
✗ mypy: Argument 1 has incompatible type "str"; expected "CaseId"
⏺ Fixing — wrapping in CaseId(...). ✓
```

**Deploy — CI verify:**

```
▶ build ✓   deploy:staging ✓   smoke ✗
  GET /cases/{id} → 500 (CaseRepository not wired)
⏺ Missing binding in the composition root. Patch incoming.
```

Three layers. Same loop. **Agent reads the error, fixes, tries again.**

<!--
- Three realistic sessions, one per enforcement layer
- Edit: PreToolUse catches boundary — same-turn correction
- Commit: pre-commit typecheck catches missing domain type
- CI: smoke test catches runtime-only failure after deploy
- Same loop every time: error → fix → retry
-->


---
layout: section
---

# Where this leaves us

<!--
IMAGE IDEA: a messy workbench with tools organized — "unfinished but working". Sets honest-closing tone.
-->


Three layers. One shift. A lot still unfinished.

<!--
- Wrap-up section divider
- "Three layers. One shift. A lot still unfinished."
- Honest — we don't have it all solved
-->

---

# The whole industry is naming this at once

**Context engineering** (Karpathy, Lütke) — control what the agent sees, when, how.

**Harness engineering** (Fowler, Böckeler) — guides feed forward, sensors feed back.

**Spec-driven development** — the spec is the input. SpecKit, OpenSpec, Kiro.

**Agentic / Agent-native engineering** — designing *for* agents from day one.

**Ralph loop** (Huntley) — respawn fresh agents until done; progress lives in files, not context.

**RPI: Research, Plan, Implement** (Horthy) — three phases, fresh context between each.

**Guardrails. Scaffolding. Orchestration. Subagents. Compaction.** Supporting vocabulary.

**Vibe coding** (Karpathy) — what happens when you skip all of the above.

Different words, one realization: **the practice is being rewritten around agents right now.**

<!--
- Buzzword wall — don't read all
- Point at 3 you care about most
- "Different words, one realization: the practice is being rewritten around agents right now."
- Signal: you're not selling a framework, you're pointing at a wave
-->

---
layout: center
---

<div class="text-3xl leading-loose max-w-xl mx-auto text-left">

<v-clicks>

- **The environment is the bottleneck.**
- **Structure is the blast radius.**
- **If it isn't enforced, it isn't a rule.**
- **Autonomy is granted, not assumed.**
- **It's just good engineering.**
- <span class="opacity-60">... at 10x scale</span>

</v-clicks>

</div>

<!--
- Five lines. Each one stands alone
- Open with the thesis callback
- Close on "It's just good engineering" — the reframe
-->

---
layout: center
---

# Let's talk

<!--
IMAGE IDEA (optional): small faded venue/hallway photo background, signals "come find me"
-->


<div class="grid grid-cols-5 gap-6 items-center mt-2">
<div class="col-span-3">

**Come find me if you want to argue about:**

- Context across module boundaries when a feature spans two domains — open problem for us, tell me how you solved it.
- Which rules are worth wiring structurally vs. which you let slide.
- What you've had running agent-autonomous in prod and what bit you.

**Or if you want to build this with us.** EnforceShield is hiring engineers who care about agent-native systems.

<img src="/images/enforceshield.png" class="w-80 mt-2 dark:hidden" />
<img src="/images/enforceshield_logo_white.png" class="w-80 mt-2 hidden dark:block" />

</div>
<div class="col-span-2">

<img src="/images/linkedin-qr.jpeg" class="w-full rounded" alt="LinkedIn — Aidis Stukas" />

</div>
</div>

<!--
- Three reasons to come find me
- Module-boundary context problem = open for us
- Which rules worth wiring vs letting slide
- Autonomous-in-prod war stories
- Then: we're hiring
- QR to LinkedIn
-->

