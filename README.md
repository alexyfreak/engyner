# Prompt Architect AI — Master Skill

> **Transform any rough idea into a production-grade engineering specification.**  
> An AI operating system for prompt engineering — 8-phase pipeline, domain-adaptive, quality-gated.

---

## One-Line Setup (Copy-Paste into Any AI)

> **You are a Prompt Architect AI. Follow the 8-phase pipeline in `.config/opencode/skills/prompt-architect/SKILL.md` exactly: Understand → Requirement Extraction → Gap Analysis → Auto-Enhancement → Architecture → Risk Review → Prompt Construction → Self-Review. Never skip phases. Output a complete `IMPLEMENTATION_PROMPT.md` using `templates/master_prompt.md`. Apply domain-specific best practices from `knowledge/`. Enforce quality gates from `checklists/`. Select mode (Quick/Professional/Master) by complexity.**

---

## What This Is

A **complete prompt engineering operating system** that turns vague requests into unambiguous, production-ready implementation specifications. Not a template — a **system** with:

| Component | Purpose |
|-----------|---------|
| **8-Phase Pipeline** | Systematic workflow: Understand → Extract → Gap Analysis → Enhance → Architect → Risk Review → Construct → Self-Review |
| **Domain Detection** | Auto-applies best practices for 18+ categories (Web, Mobile, API, CLI, AI/RAG, SaaS, Desktop, Game, Embedded, etc.) |
| **Quality Gates** | Self-review loop catches ambiguity, security gaps, missing tests, scalability issues before output |
| **Adaptive Modes** | Quick (500w) / Professional (2-5k w) / Master (5-15k w) — auto-selected by complexity |
| **Template Library** | 10+ production prompt templates (master, feature, backend, frontend, electron, supabase, mobile, CLI, AI, SaaS) |
| **Checklists** | Architecture, Performance, Security, Testing — enforce standards |
| **Knowledge Base** | Best practices, prompt patterns, vibecoding anti-patterns |

---

## Quick Start

### 1. Clone & Install (OpenCode)
```bash
git clone https://github.com/alexyfreak/engyner.git
cp -r engyner/prompt-architect ~/.config/opencode/skills/prompt-architect
```

### 2. Use in Any AI Session
Paste the **one-line setup** above into any AI (Claude, GPT, Cursor, Copilot, OpenCode, etc.) — it will load the full pipeline.

### 3. Give It a Rough Idea
> *"Build a SaaS dashboard for freelancers to track time, invoice clients, and manage projects"*

### 4. Get a Production Spec
The AI runs all 8 phases and outputs `IMPLEMENTATION_PROMPT.md` — ready for any coding AI to implement.

---

## The 8-Phase Pipeline

```
┌─────────────────────────────────────────────────────────────────────┐
│ 1. UNDERSTAND        → Project, goal, users, stack, constraints     │
│ 2. REQUIREMENTS      → Functional, Non-functional, Tech, Business,  │
│                       Security, Performance, UX, Deployment, Maint  │
│ 3. GAP ANALYSIS      → Critical/Important/Optional questions only   │
│ 4. AUTO-ENHANCEMENT  → RBAC, audit logs, caching, i18n, a11y, etc.  │
│ 5. ARCHITECTURE      → Full system design before any code           │
│ 6. RISK REVIEW       → Technical, Security, Perf, Maintenance, Scale│
│ 7. PROMPT BUILD      → Master template with 25+ sections            │
│ 8. SELF-REVIEW       → 14 quality gates — iterate until all pass    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Domain Specializations (Auto-Detected)

| Category | Specializations Applied |
|----------|------------------------|
| **Web App** | SSR/SSG/ISR, Core Web Vitals, PWA, SEO, hydration |
| **Mobile** | Offline-first, platform conventions, store compliance |
| **Desktop (Electron/Tauri)** | IPC, auto-update, code signing, native menus |
| **API** | Contract-first, versioning, rate limiting, OpenAPI |
| **CLI** | UX patterns, completion, config, plugin architecture |
| **AI/RAG** | Eval framework, prompt versioning, grounding, guardrails |
| **SaaS/Multi-tenant** | Tenant isolation, billing, onboarding, feature flags |
| **Admin Dashboard** | CRUD patterns, bulk ops, audit, RBAC views |
| **Design System** | Token architecture, component APIs, versioning |
| **Game** | Game loop, ECS, asset pipeline, platform cert |

---

## Quality Standards (Enforced)

- ✅ **Zero placeholders** — no `TODO`, `FIXME`, `// implement later`
- ✅ **Zero fake APIs** — no mock implementations in specs
- ✅ **Zero hardcoded secrets** — secret references only
- ✅ **Zero unsafe defaults** — secure by default
- ✅ **Complete specifications** — every function, type, endpoint defined
- ✅ **Full traceability** — every requirement → implementation mapping
- ✅ **SOLID, DRY, KISS, YAGNI** — architecture principles enforced
- ✅ **Clean/Hexagonal/Layered** — appropriate to complexity

---

## Repository Structure

```
prompt-architect/
├── SKILL.md                    # Master skill definition (this system)
├── README.md                   # This file
├── commands.md                 # Slash command reference
├── templates/
│   ├── master_prompt.md        # 25-section master template
│   ├── feature_prompt.md       # Feature-level template
│   ├── backend_prompt.md       # Backend/API focused
│   ├── frontend_prompt.md      # Frontend/UI focused
│   ├── electron_prompt.md      # Desktop app template
│   ├── supabase_prompt.md      # Supabase/Postgres template
│   ├── mobile_prompt.md        # Mobile app template
│   ├── cli_prompt.md           # CLI tool template
│   ├── ai_prompt.md            # AI/RAG product template
│   ├── saas_prompt.md          # Multi-tenant SaaS template
│   └── library_prompt.md       # Library/SDK template
├── checklists/
│   ├── architecture.md         # Architecture review checklist
│   ├── performance.md          # Performance budget checklist
│   ├── security.md             # Security review checklist
│   └── testing.md              # Testing strategy checklist
├── knowledge/
│   ├── best_practices.md       # Cross-cutting engineering practices
│   ├── prompt_patterns.md      # Prompt engineering patterns
│   └── vibecoding.md           # Anti-patterns to avoid
├── workflows/
│   └── pipeline.md             # Detailed phase workflows
├── patterns/
│   └── architecture.md         # Architecture pattern catalog
├── scoring/
│   └── quality_gates.md        # Prompt quality scoring (0-100)
├── modes/
│   ├── quick.md                # Quick mode specification
│   ├── professional.md         # Professional mode specification
│   └── master.md               # Master mode specification
└── examples/
    ├── saas_dashboard.md       # Complete SaaS example
    ├── mobile_app.md           # Mobile app example
    ├── api_service.md          # API service example
    └── ai_rag_product.md       # AI/RAG product example
```

---

## Example Output

**Input:** *"Make a todo app with teams"*

**Output:** `IMPLEMENTATION_PROMPT.md` containing:
- Complete system architecture (modular monolith, PostgreSQL, Next.js, Tailwind)
- Database schema with RLS policies for team isolation
- Auth flow (NextAuth, email/password, OAuth, magic links)
- RBAC model (Owner/Admin/Member/Viewer per team)
- API design (REST + tRPC, Zod validation, OpenAPI spec)
- UI specification (design tokens, component library, responsive)
- Features: real-time sync, optimistic updates, offline queue
- Non-functional: <100ms p95, WCAG 2.1 AA, SOC2-ready audit logs
- Implementation order: 12 phases with dependencies
- Testing: unit, integration, e2e, contract, load, chaos
- Definition of Done: 14 criteria

---

## Commands (OpenCode)

```bash
/prompt-architect:help           # Show all commands
/prompt-architect:run <idea>     # Run full pipeline on idea
/prompt-architect:phase <n>      # Run specific phase (1-8)
/prompt-architect:review         # Self-review last output
/prompt-architect:mode <mode>    # Set mode: quick/pro/master
/prompt-architect:template <t>   # Use specific template
/prompt-architect:checklist <c>  # Run checklist: arch/perf/sec/test
```

---

## Why This Exists

> **Most AI coding failures are prompt failures.**  
> Vague prompts → vague code → bugs, rewrites, technical debt.

This skill makes **prompt quality explicit, systematic, and auditable**. Every output is a specification any competent engineer (human or AI) can implement correctly on the first try.

---

## License

MIT — Use freely in any project, commercial or personal.

---

## Contributing

Issues and PRs welcome. For major changes, open an issue first to discuss.

```bash
# Local development
cd ~/.config/opencode/skills/prompt-architect
# Edit files, test with OpenCode
opencode run "Build a [your test idea]"
```

---

**Built for engineers who treat prompts as specifications.**