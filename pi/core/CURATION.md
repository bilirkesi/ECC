# Curation

pi/core includes 28 of 94 skills and 16 of 57 commands from the root of ECC.
Everything excluded is listed here with its reason.

## Rules

Include: language/framework skills; testing/TDD; code review; security review (non-offensive); planning; refactoring; docs; git/PR workflows; prompt commands that are pure prompt workflows.

Exclude anything that:
- makes network calls, needs API keys, or downloads at runtime (npx, pip install, curl|sh)
- wraps third-party SaaS (exa, context7, fal, videodb, x-api, social/marketing/SEO/outreach)
- integrates commercial products (ECC Tools, ecc.tools, AgentShield, billing/ops skills)
- depends on Claude-Code-only mechanics (hooks, agent rosters/orch-*, continuous-learning, loops, hookify, cost tracking, session save/resume, gateguard)
- venture-specific (ito-*, prediction-market-*, hermes-*, nasiko-*, openclaw-*, x402)
- niche domain pack (healthcare/HIPAA, supply chain/logistics, homelab, scientific, visa/legal docs) or offensive security (bug bounty)

## Excluded skills

| Skill | Reason |
|---|---|
| `agent-payment-x402` | venture-specific x402 payments; wallet and network runtime |
| `agent-sort` | ECC install planner over the full ECC catalog; not portable |
| `article-writing` | content/marketing writing, not engineering |
| `browser-qa` | requires a browser automation MCP server at runtime |
| `ck` | Claude-Code-only persistent memory commands |
| `config-gc` | Claude-Code-only config garbage collection (~/.claude) |
| `config-health` | Claude Code startup hook and configuration monitoring |
| `configure-ecc` | ECC-specific setup wizard |
| `context-budget` | Claude-Code-only context window audit |
| `continuous-learning` | Claude-Code-only hooks-based continuous learning (deprecated) |
| `continuous-learning-v2` | Claude-Code-only hooks-based continuous learning |
| `cost-tracking` | Claude Code cost tracking |
| `customer-billing-ops` | billing/ops skill over connected billing tools |
| `deep-research` | requires firecrawl and exa SaaS MCP tools |
| `defi-amm-security` | crypto/DeFi niche domain |
| `delivery-gate` | Claude-Code-only stop hook |
| `documentation-lookup` | wraps Context7 SaaS MCP |
| `ecc-guide` | ECC repository self-reference |
| `ecc-recipes` | ECC command catalog self-reference |
| `eval-harness` | reads and writes .claude/evals (Claude-Code-only) |
| `evm-token-decimals` | crypto/EVM niche domain |
| `finance-billing-ops` | billing/ops skill |
| `gateguard` | Claude-Code-only PreToolUse gate |
| `github-ops` | makes GitHub API calls via gh at runtime |
| `google-workspace-ops` | wraps Google Workspace SaaS |
| `hookify-rules` | hookify (Claude-Code-only hooks) |
| `iterative-retrieval` | multi-agent subagent context mechanics; links to external social post |
| `knowledge-ops` | ops skill over MCP memory and vector stores |
| `llm-trading-agent-security` | trading-agent niche domain |
| `loop-design-check` | agent loop design mechanics |
| `nodejs-keccak256` | crypto/EVM niche domain |
| `opensource-pipeline` | multi-agent roster pipeline |
| `orch-add-feature` | Claude-Code-only orch-* orchestration |
| `orch-change-feature` | Claude-Code-only orch-* orchestration |
| `orch-fix-defect` | Claude-Code-only orch-* orchestration |
| `orch-pipeline` | Claude-Code-only orch-* orchestration |
| `orch-refine-code` | Claude-Code-only orch-* orchestration |
| `plan-canvas` | Claude-Code-only plan canvas server |
| `prediction-market-oracle-research` | venture-specific prediction-market-* |
| `prediction-market-risk-review` | venture-specific prediction-market-* |
| `prompt-optimizer` | ECC command/agent catalog self-reference |
| `repo-scan` | downloads an external skill at runtime |
| `roundhouse-x402` | hosted x402 service discovery and settlement integration |
| `rules-distill` | Claude-Code-only rules distillation mechanics |
| `safety-guard` | Claude-Code-only PreToolUse hooks |
| `santa-method` | multi-agent adversarial review roster |
| `scientific-db-uspto-database` | scientific niche domain pack |
| `scientific-thinking-literature-review` | scientific niche domain pack |
| `search-first` | network searches (npm/PyPI/GitHub) at runtime |
| `security-scan` | wraps AgentShield commercial product |
| `seo` | SEO/marketing |
| `skill-comply` | runs agent rosters for compliance checks |
| `skill-host-compat` | runs an ECC repo CI script (scripts/ci/validate-skill-host-compat.js) |
| `skill-scout` | network searches of skill marketplaces |
| `skill-stocktake` | subagent-based Claude skill audit |
| `strategic-compact` | Claude Code session compaction mechanics |
| `unified-memory` | ECC memory vault (session save/resume family) |
| `workspace-surface-audit` | ECC harness surface audit |
| `osint-investigation` | External source investigation and evidence collection are outside the curated offline Pi core. |
| `mcp-dependency-review` | MCP server configuration and selector review are outside the curated Pi core. |
| `token-card` | Requires a downloaded tokenchit CLI and reads provider session logs. |
| `issue-review` | Requires authenticated GitHub reads and optional remote issue mutations through gh; outside the offline core profile. |
| `leanrea` | specialized local binary reverse-engineering workflow |
| `dox` | fork-local vendored skill, not curated for Pi |
| `okf-consume` | fork-local vendored skill, not curated for Pi |
| `okf-generate` | fork-local vendored skill, not curated for Pi |

## Excluded commands

| Command | Reason |
|---|---|
| `auto-update` | ECC self-update/reinstall |
| `checkpoint` | writes .claude/checkpoints.log (Claude-Code-only) |
| `cost-report` | Claude Code cost tracking |
| `ecc-guide` | ECC repository self-reference |
| `evolve` | instincts/continuous-learning mechanics |
| `harness-audit` | ECC harness audit |
| `hookify-configure` | hookify (Claude-Code-only hooks) |
| `hookify-help` | hookify (Claude-Code-only hooks) |
| `hookify-list` | hookify (Claude-Code-only hooks) |
| `hookify` | hookify (Claude-Code-only hooks) |
| `instinct-export` | instincts (continuous-learning) |
| `instinct-import` | instincts (continuous-learning) |
| `instinct-status` | instincts (continuous-learning) |
| `learn-eval` | continuous-learning session extraction |
| `learn` | continuous-learning session extraction |
| `loop-start` | autonomous loops |
| `loop-status` | autonomous loops |
| `model-route` | ECC model routing/cost mechanics |
| `orch-add-feature` | Claude-Code-only orch-* orchestration |
| `orch-change-feature` | Claude-Code-only orch-* orchestration |
| `orch-fix-defect` | Claude-Code-only orch-* orchestration |
| `orch-refine-code` | Claude-Code-only orch-* orchestration |
| `orch-review` | Claude-Code-only orch-* orchestration |
| `plan-canvas` | Claude-Code-only plan canvas server |
| `project-init` | ECC install-manifest onboarding plan |
| `projects` | instincts (continuous-learning) |
| `promote` | instincts (continuous-learning) |
| `prune` | instincts (continuous-learning) |
| `python-review` | invokes ECC agent roster (python-reviewer) |
| `quality-gate` | drives the ECC PostToolUse formatter hook script |
| `resume-session` | Claude Code session save/resume (~/.claude/session-data) |
| `review-pr` | invokes ECC agent roster (specialized review agents) |
| `santa-loop` | multi-agent adversarial review loop |
| `save-session` | Claude Code session save/resume (~/.claude/session-data) |
| `security-scan` | wraps AgentShield commercial product |
| `sessions` | Claude Code session management |
| `skill-create` | Claude Code skill authoring plus instincts |
| `skill-health` | ECC skill analytics dashboard |
| `skill-host-compat` | runs an ECC repo CI script (scripts/ci/validate-skill-host-compat.js) |
| `token-card` | Requires the tokenchit CLI and provider session logs via the token-card skill. |
| `issue-review` | Compatibility shim for the authenticated issue-review workflow; outside the offline core profile. |

## Renames

- `council` is shipped as `ecc-council` inside pi/core (the root skill keeps its original name).
