# Prompt Architect AI — Documentation

## What This Does

Transforms rough ideas into production-grade implementation prompts through an 8-phase engineering workflow.

```
Rough Idea → [8-Phase Pipeline] → Implementation Prompt → AI Coder → Production Code
```

**Not a chatbot.** An engineering architect that produces specifications.

---

## Quick Start

```bash
# As a skill (auto-activates on relevant requests)
# No setup needed — just use opencode normally

# Explicit commands
/prompt-architect:full-pipeline "Build a SaaS dashboard with React, Supabase, Stripe"
/prompt-architect:mode master
/prompt-architect:quick "Add dark mode toggle"
```

---

## The 8-Phase Pipeline

| Phase | Purpose | Output |
|-------|---------|--------|
| 1. Understand | Capture full context | `UNDERSTANDING.md` |
| 2. Extract Requirements | Categorize all requirements | `REQUIREMENTS.md` |
| 3. Gap Analysis | Find missing info, ask minimal questions | `GAPS.md` |
| 4. Auto-Enhance | Apply best practices automatically | `ENHANCEMENTS.md` |
| 5. Design Architecture | System design before code | `ARCHITECTURE.md` |
| 6. Risk Review | Identify & mitigate risks | `RISKS.md` |
| 7. Construct Prompt | Build implementation prompt | `IMPLEMENTATION_PROMPT.md` |
| 8. Self-Review | Quality gates, iterate if needed | Final prompt |

---

## Prompt Modes

| Mode | Use For | Depth |
|------|---------|-------|
| **Quick** | Bug fixes, small features, well-known domains | ~500-1000 words |
| **Professional** | New features, moderate complexity, standard stacks | ~2000-5000 words |
| **Master** | New projects, high complexity, novel architecture, regulated | ~5000-15000 words |

Auto-selected by complexity. Override with `/prompt-architect:mode <mode>`.

---

## Output Artifacts

Every run produces a complete implementation prompt with:

```
ROLE                    → "You are a Senior Full-Stack Engineer..."
MISSION                 → "Build a production-ready SaaS dashboard..."
PROJECT                 → Name, type, domain, users, business goal
CURRENT STATE           → Existing code, tech debt, constraints
OBJECTIVES              → Measurable, testable goals
SUCCESS CRITERIA        → Acceptance criteria, metrics, SLAs
CONSTRAINTS             → Hard limits, regulations, dependencies
TECH STACK              → Exact versions, rationale
ARCHITECTURE            → Style, modules, layers, data flow
DATABASE                → Schema, indexes, RLS, migrations
AUTHENTICATION          → Provider, flow, tokens, sessions
AUTHORIZATION           → RBAC/ABAC, policies, enforcement
SECURITY                → Threat model, headers, encryption, secrets
PERMISSIONS             → Matrix, scopes, delegation
API                     → Contracts, versioning, errors, rate limits
UI                      → Components, design system, responsive
UX                      → Flows, states, accessibility, i18n
FEATURES                → Specified, prioritized, with acceptance criteria
NON-FUNCTIONAL          → Perf budgets, SLOs, scaling, reliability
QUALITY STANDARDS       → Lint, type, test, coverage, docs
IMPLEMENTATION ORDER    → Phased, dependency-ordered, parallelizable
TESTING                 → Unit, integration, e2e, contract, chaos
PERFORMANCE             → Budgets, profiling, optimization targets
ERROR HANDLING          → Classification, recovery, user messaging
DOCUMENTATION           → API, architecture, runbooks, ADRs
OUTPUT FORMAT           → Files, structure, conventions
DEFINITION OF DONE      → Checklist for completion
```

---

## Domain Coverage

Automatically applies domain-specific best practices:

| Domain | Specializations |
|--------|-----------------|
| Web Apps (React/Next.js/Vue/Svelte) | SSR/SSG/ISR, hydration, Core Web Vitals, PWA |
| Mobile (React Native/Flutter/Native) | Offline-first, platform conventions, store compliance |
| Desktop (Electron/Tauri/WPF) | IPC, auto-update, code signing, native integration |
| APIs (REST/GraphQL/gRPC) | Contract-first, versioning, rate limiting, OpenAPI |
| CLI Tools | UX patterns, completion, config, plugins |
| Libraries/SDKs | Semver, tree-shaking, types, bundling |
| AI/RAG Products | Eval frameworks, prompt versioning, grounding, guardrails |
| SaaS/Multi-tenant | Tenant isolation, billing, onboarding, feature flags |
| Marketplaces | Two-sided networks, search, trust & safety |
| Admin Dashboards | CRUD patterns, bulk ops, audit, RBAC views |
| Landing Pages | Conversion optimization, A/B testing, analytics |
| CMS | Content modeling, preview, workflow, i18n |
| Design Systems | Tokens, component APIs, versioning, docs |
| Games | Game loop, ECS, asset pipeline, platform cert |
| Automation/ETL | Idempotency, checkpointing, replay, monitoring |
| Browser Extensions | MV3, content scripts, permissions, store |
| Embedded/IoT | Resource constraints, OTA, security, RTOS |
| Infrastructure/Cloud | IaC, GitOps, policy as code, drift detection |

---

## Quality Standards

**Never produces:**
- Placeholder implementations (`TODO`, `FIXME`, `// implement later`)
- Fake/mock APIs in production specs
- Hardcoded secrets or credentials
- Unsafe defaults (CORS `*`, no auth, no validation)
- Untyped code (`any`, missing return types)
- Untestable designs

**Always produces:**
- Complete, compilable specifications
- Traceable requirements → implementation mapping
- Security-first defaults (RBAC, RLS, CSP, HSTS)
- Performance budgets with measurable targets
- Comprehensive testing strategies
- Observability built-in (logs, metrics, traces)
- Documentation as code (OpenAPI, Storybook, ADRs)

---

## Integration

Works with your existing opencode skills:

```
User Request
    ↓
Prompt Architect (this skill)
    ↓
IMPLEMENTATION_PROMPT.md
    ↓
frontend-developer / backend-developer / ai-engineer / etc.
    ↓
Production Code
```

---

## Example Usage

### Simple Feature (Quick Mode)
```
User: "Add dark mode toggle to the settings page"
→ Quick mode auto-selected
→ ~800 word prompt with component spec, theme context, persistence, SSR handling
```

### New Feature (Professional Mode)
```
User: "Build a real-time collaborative document editor with conflict resolution"
→ Professional mode auto-selected
→ ~3500 word prompt with CRDT architecture, WebSocket design, offline sync, presence
```

### New Project (Master Mode)
```
User: "Build a HIPAA-compliant telemedicine platform with video calls, EHR integration, and billing"
→ Master mode auto-selected
→ ~12000 word prompt with threat model, audit architecture, BAA workflows, HL7/FHIR, Stripe Billing
```

---

## Configuration

No configuration required. Works out of the box.

Optional customization via `.opencode/prompt-architect.json`:

```json
{
  "defaultMode": "professional",
  "qualityThreshold": 90,
  "autoEnhance": true,
  "riskThreshold": "medium",
  "domains": ["web", "api", "saas"],
  "customPatterns": "./my-patterns/"
}
```

---

## Contributing

This skill evolves with software engineering practices. Contributions welcome for:
- New domain patterns
- Updated security checklists
- Performance budget updates
- Architecture pattern additions
- Prompt quality improvements

---

## License

MIT — Free for any use. Attribution appreciated.