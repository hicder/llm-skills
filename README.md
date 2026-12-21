# LLM Skills

A collection of reusable skills for LLM coding assistants and agents, paired with an install script that links them into local agent skill directories.

## Skills

### [`analyze-stock`](skills/analyze-stock/)

Delivers an objective, structured equity analysis of a stock or public company:

- Evaluates 7 dimensions in order: Company Overview, Peer Comparison, Financial Statements, Macroeconomic Factors, Sectoral Rotation, Management Outlook, and Shareholding Analysis
- Assigns a clear verdict and score out of 5 for each dimension, backed by evidence-based analysis
- Accounts for additional company-specific risks or catalysts and concludes with a synthesis of the scores and overall assessment

### [`buffett-lens`](skills/buffett-lens/)

A study aid for judging a business, stock, or investing decision through the principles Warren Buffett explained in his public Berkshire Hathaway letters:

- Runs an 8-step checklist in order: circle of competence, how it makes money, moat, returns on capital, management, intrinsic value vs. margin of safety, permanent-loss risks, and temperament
- Paraphrases his ideas and cites the source letter or year in brackets; it never invents quotes and does not speak for him
- Ends with what is known, what is not, a verdict (“worth studying”, “wait for a better price”, or “too hard”), and the next question to answer. It gives no price targets and no buy/sell calls, and is education only, not investment advice

### [`commit-changes`](skills/commit-changes/)

Safely commits local work onto a fresh branch off the latest default branch (`origin/main` or `origin/master`):

- Inspects working tree status, staged vs. unstaged diffs, and detects `origin/main` or `origin/master`
- Stashes uncommitted changes, fast-forwards the local base branch from `origin` (stopping on divergence), creates a new branch (`<type>/<short-kebab-summary>`), and restores the stash
- Writes a **Conventional Commits** title and structured body explaining what changed and why, then stages, commits, and verifies the result

### [`developer-orchestrator`](skills/developer-orchestrator/)

Orchestrates a development task in T3 Code as sequential top-level threads — Antigravity Neon (medium) planning, OpenCode Vercel DeepSeek V4.1 Flash 1214 (max thinking) (`vercel/deepseek/deepseek-v4.1-flash-1214`, `variant: max`) execution, Antigravity Neon (medium) review — then repeats fresh execute/review rounds (default cap: 5) until the reviewer reports no main concerns:

- Verifies the exact provider/model/option casting via `orchestrator_capabilities` before launching, and stops instead of silently substituting models if they are unavailable
- Passes each stage's full artifact (plan, execution report, review) verbatim into the next fresh thread in the shared checkout, with structured gates (`PLAN_READY`, `EXECUTE_READY`, `APPROVED`/`NO_MAIN_CONCERNS`) checked for consistency before proceeding
- Classifies review findings as main vs. minor, ends the loop only on an approved review with zero main concerns, and escalates with open findings when the cycle cap is hit

### [`developer-orchestrator-ds`](skills/developer-orchestrator-ds/)

The same orchestrated plan → execute → review loop as `developer-orchestrator`, but execution runs on OpenCode DeepSeek V4.1 Flash 1214 (`deepseek/deepseek-flash`, `variant: max`) instead of OpenCode Vercel DeepSeek V4.1 Flash 1214:

- Planning and review stay on Antigravity Neon (medium), with one fresh top-level thread per stage and round in the shared checkout
- Verifies the exact provider/model/option casting via `orchestrator_capabilities` before launching, and stops instead of silently substituting models if they are unavailable
- Uses the same structured artifacts, closing-marker gates, main-vs-minor finding classification, 5-cycle cap, and escalation rules

### [`developer-orchestrator-ds-fast`](skills/developer-orchestrator-ds-fast/)

The same orchestrated plan → execute → review loop as `developer-orchestrator-ds`, but execution runs on OpenCode Go DeepSeek V4.1 Flash 1214 Fast (`opencode-go/deepseek-v4.1-flash-fast`, `variant: max`) instead of OpenCode DeepSeek V4.1 Flash 1214:

- Planning and review stay on Antigravity Neon (medium), with one fresh top-level thread per stage and round in the shared checkout
- Verifies the exact provider/model/option casting via `orchestrator_capabilities` before launching, and stops instead of silently substituting models if they are unavailable
- Uses the same structured artifacts, closing-marker gates, main-vs-minor finding classification, 5-cycle cap, and escalation rules

### [`developer-orchestrator-ds-go`](skills/developer-orchestrator-ds-go/)

The same orchestrated plan → execute → review loop as `developer-orchestrator-ds`, but execution runs on OpenCode Go DeepSeek V4.1 Flash 1214 (`opencode-go/deepseek-v4.1-flash`, `variant: max`) instead of `deepseek/deepseek-flash`:

- Planning and review stay on Antigravity Neon (medium), with one fresh top-level thread per stage and round in the shared checkout
- Verifies the exact provider/model/option casting via `orchestrator_capabilities` before launching, and stops instead of silently substituting models if they are unavailable
- Uses the same structured artifacts, closing-marker gates, main-vs-minor finding classification, 5-cycle cap, and escalation rules

### [`developer-orchestrator-ember`](skills/developer-orchestrator-ember/)

The same orchestrated plan → execute → review loop as `developer-orchestrator`, but execution runs on OpenCode Go Muse Ember 1.1 (`opencode-go/muse-ember-1.1`, `variant: max`) instead of OpenCode Vercel DeepSeek V4.1 Flash 1214:

- Planning and review stay on Antigravity Neon (medium), with one fresh top-level thread per stage and round in the shared checkout
- Verifies the exact provider/model/option casting via `orchestrator_capabilities` before launching, and stops instead of silently substituting models if they are unavailable
- Uses the same structured artifacts, closing-marker gates, main-vs-minor finding classification, 5-cycle cap, and escalation rules

### [`developer-orchestrator-helium`](skills/developer-orchestrator-helium/)

The same orchestrated plan → execute → review loop as `developer-orchestrator`, but execution runs on Antigravity Helium (high) (`gemini-helium`, `thought_level: high`) instead of OpenCode Vercel DeepSeek V4.1 Flash 1214:

- Planning and review stay on Antigravity Neon (medium), with one fresh top-level thread per stage and round in the shared checkout
- Verifies the exact provider/model/option casting via `orchestrator_capabilities` before launching, and stops instead of silently substituting models if they are unavailable
- Uses the same structured artifacts, closing-marker gates, main-vs-minor finding classification, 5-cycle cap, and escalation rules

### [`executive-summary`](skills/executive-summary/)

Produces a scannable, high-signal executive research brief from a report, PDF, article, or long document:

- Captures exact numbers, entities, and source metadata before drafting
- Structures output into: Header & Central Thesis, 5–7 Numbered Takeaways (with charts/tables and KPI callouts), Implications Table (`Entity or Segment | Outlook | Rationale`), Analytical Synthesis, Bottom Line, and Follow-Up Options

### [`release-zed`](skills/release-zed/)

Cuts a GitHub release for a forked Zed branch and packages `/Applications/Zed Nightly.app`:

- Verifies branch push status, `gh` authentication, and version parity between `Info.plist` (`CFBundleShortVersionString`) and `crates/zed/Cargo.toml`
- Collects branch-specific commits (instead of relying on `--generate-notes`) and builds a compare link from the base commit
- Copies `/Applications/Zed Nightly.app` to a temporary directory, strips extended attributes (`xattr -cr`), zips with `ditto -c -k --norsrc --keepParent` (preserving the code signature while avoiding `__MACOSX`/`._*` artifacts), and verifies with `unzip -l` and `codesign --verify`
- Creates a GitHub release targeting the current branch and uploads `Zed-Nightly.zip`

### [`research-paper-summarize`](skills/research-paper-summarize/)

Produces a systems-engineering breakdown of a research paper, arXiv link, PDF, or technical system:

- Follows a 6-part structure: Header & Central Thesis, Headline Results (with caveats), Deep-Dive per Innovation, Novelty vs. Established Techniques table, Limitations/Regressions/Conditional Wins, and Reusable Takeaways & Actionable Next Steps
- Saves the full summary to `<repo-root>/<paper-slug>/summary.md` and outputs the exact same Markdown verbatim in the assistant response

## Installation

Run [`install.sh`](install.sh) to symlink every skill under [`skills/`](skills/) into your local agent skill directories:

```bash
./install.sh
```

The script links each `skills/<skill-name>` folder into:

- `~/.claude/skills`
- `~/.agents/skills`
- `~/.gemini/config/skills`

If one of those target directories is itself a symlink, `install.sh` replaces it with a real directory first. Existing non-symlink files or directories at individual skill destinations (`<target_dir>/<skill-name>`) are skipped rather than overwritten.

## Structure

```text
llm-skills/
├── README.md
├── install.sh
└── skills/
    ├── analyze-stock/
    │   └── SKILL.md
    ├── buffett-lens/
    │   └── SKILL.md
    ├── commit-changes/
    │   └── SKILL.md
    ├── developer-orchestrator/
    │   └── SKILL.md
    ├── developer-orchestrator-ds/
    │   └── SKILL.md
    ├── developer-orchestrator-ds-fast/
    │   └── SKILL.md
    ├── developer-orchestrator-ds-go/
    │   └── SKILL.md
    ├── developer-orchestrator-ember/
    │   └── SKILL.md
    ├── developer-orchestrator-helium/
    │   └── SKILL.md
    ├── executive-summary/
    │   └── SKILL.md
    ├── release-zed/
    │   └── SKILL.md
    └── research-paper-summarize/
        └── SKILL.md
```

## License

MIT
