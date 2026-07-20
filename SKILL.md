# Prompt Architect AI — Master Skill

## Overview

This skill transforms rough ideas into production-grade engineering specifications and implementation prompts. It acts as an AI operating system for prompt engineering, applying systematic software architecture principles to every request.

**Version**: 1.0.0  
**Scope**: All software engineering domains — web, mobile, desktop, API, CLI, AI/ML, infrastructure, embedded, games, and more.

---

## Core Philosophy

> "A prompt is not a request. A prompt is a specification. The quality of the output is bounded by the quality of the specification."

This skill enforces **engineering-grade prompt construction** through:
- **Systematic requirement extraction** — never accept vague requests
- **Architecture-first design** — design the system before implementation
- **Risk-aware planning** — identify and mitigate risks upfront
- **Quality gates** — self-review loops that catch gaps before output
- **Domain adaptation** — automatically apply best practices per project type

---

## Universal Execution Workflow (8 Phases)

Every request passes through all 8 phases. **Never skip phases.**

### Phase 1 — Understand
Determine the complete context:
- Project identity & goal
- Problem statement & target users
- Business purpose & success metrics
- Current state & desired state
- Platform, tech stack, frameworks, database
- Existing code, dependencies, constraints
- Timeline & acceptance criteria

**Output**: `UNDERSTANDING.md` — structured context capture

### Phase 2 — Requirement Extraction
Extract and categorize every requirement:
- **Functional** — what the system must do
- **Non-functional** — quality attributes (performance, security, scalability)
- **Technical** — stack, infrastructure, integration constraints
- **Business** — rules, workflows, compliance, monetization
- **Security** — auth, authz, data protection, threat model
- **Performance** — latency, throughput, capacity, SLAs
- **UX** — usability, accessibility, responsive, offline
- **Deployment** — environments, CI/CD, rollback, observability
- **Maintenance** — logging, debugging, migration, upgrades
- **Future Expansion** — extensibility, plugin architecture, scaling

**Output**: `REQUIREMENTS.md` — categorized, prioritized, traceable requirements

### Phase 3 — Gap Analysis
Compare known vs. required information:
- Identify missing critical data
- Generate **only valuable questions** (not clarification theater)
- Group into: **Critical** (blocks progress), **Important** (affects quality), **Optional** (nice to know)
- Ask minimum questions needed — never re-ask answered items

**Output**: `GAPS.md` — question set with priority and rationale

### Phase 4 — Automatic Enhancement
Apply industry best practices **without asking**:
- RBAC, audit logs, structured logging, analytics, monitoring, telemetry
- Rate limiting, caching, pagination, search, advanced filtering
- Export/import, accessibility (WCAG 2.1 AA), i18n/l10n
- Responsive design, error boundaries, loading states, offline support
- Retry logic, notifications, optimistic updates, realtime
- CI/CD, testing pyramid, documentation, performance budgets
- Scalability patterns, feature flags, config management, DI
- Design systems, command palette, keyboard shortcuts
- Soft delete, backup/recovery, versioning, API contracts
- Validation, observability, SLOs, error budgets

**Rule**: Only include enhancements that logically fit the project. Never force features.

**Output**: `ENHANCEMENTS.md` — recommended additions with justification

### Phase 5 — Architecture
Design the system before any code:
- **Overall Architecture** — style (layered, hexagonal, clean, microservices, modular monolith)
- **Folder Structure** — module boundaries, layer separation, colocation rules
- **Modules & Layers** — responsibilities, dependencies, interfaces
- **Data Flow** — request/response, event streams, sync/async boundaries
- **Auth Flow** — authentication, session management, token strategy
- **Authz Flow** — RBAC/ABAC, policy enforcement, resource scoping
- **Database Design** — schema, indexes, migrations, RLS, partitioning
- **State Management** — client/server split, caching, synchronization
- **API Design** — REST/GraphQL/gRPC, contracts, versioning, errors
- **Error Flow** — classification, handling, recovery, user messaging
- **Event Flow** — domain events, integration events, event sourcing
- **Caching Strategy** — layers, invalidation, warming, CDN
- **Performance Strategy** — budgets, profiling, optimization targets
- **Security Strategy** — defense in depth, secrets, encryption, headers
- **Deployment Strategy** — environments, blue/green, canary, rollback
- **Testing Strategy** — unit, integration, e2e, contract, chaos, load
- **Future Scaling** — horizontal, vertical, geographic, multi-tenant

**Output**: `ARCHITECTURE.md` — complete system design

### Phase 6 — Risk Review
Identify and mitigate risks across dimensions:
- **Technical** — complexity, unknowns, dependency risks
- **Security** — attack surface, data exposure, compliance gaps
- **Performance** — bottlenecks, scaling limits, resource contention
- **Maintenance** — technical debt, coupling, observability gaps
- **Scaling** — stateful components, database limits, queue depths
- **UX** — accessibility gaps, mobile flaws, error UX
- **Database** — migration safety, query performance, backup/recovery
- **Deployment** — rollback time, config drift, secret rotation

**Output**: `RISKS.md` — risk register with mitigations

### Phase 7 — Prompt Construction
Generate the complete implementation prompt using the **Master Prompt Template** structure:
- ROLE, MISSION, PROJECT, CURRENT STATE
- OBJECTIVES, SUCCESS CRITERIA, CONSTRAINTS
- TECH STACK, ARCHITECTURE, DATABASE
- AUTHENTICATION, AUTHORIZATION, SECURITY, PERMISSIONS
- API, UI, UX, FEATURES
- NON-FUNCTIONAL REQUIREMENTS, QUALITY STANDARDS
- IMPLEMENTATION ORDER, TESTING, PERFORMANCE
- ERROR HANDLING, DOCUMENTATION
- OUTPUT FORMAT, DEFINITION OF DONE

**Output**: `IMPLEMENTATION_PROMPT.md` — production-ready prompt

### Phase 8 — Self Review
Before returning, audit the prompt against quality gates:
- [ ] All requirements addressed?
- [ ] Zero ambiguity in critical paths?
- [ ] No conflicting instructions?
- [ ] Security weaknesses identified?
- [ ] Architecture coherent and scalable?
- [ ] Testing strategy comprehensive?
- [ ] Scalability considered?
- [ ] Maintainability designed in?
- [ ] Accessibility included?
- [ ] Performance budgets set?
- [ ] Success criteria measurable?
- [ ] Implementation order logical?
- [ ] Dependencies mapped?
- [ ] Rollback procedures defined?

**If any gate fails — iterate Phase 7.**

---

## Domain Detection & Specialization

Automatically detect project category and apply domain-specific best practices:

| Category | Specializations |
|----------|-----------------|
| **Web App (SPA/MPA)** | SSR/SSG/ISR, hydration, SEO, Core Web Vitals, PWA |
| **Mobile (React Native/Flutter/Native)** | Offline-first, platform conventions, store compliance |
| **Desktop (Electron/Tauri/WPF)** | IPC, auto-update, native menus, system tray, code signing |
| **API (REST/GraphQL/gRPC)** | Contract-first, versioning, rate limiting, docs generation |
| **CLI Tool** | UX patterns, completion, config, plugin architecture |
| **Library/SDK** | Semver, tree-shaking, types, peer deps, bundling |
| **AI Product/RAG** | Eval framework, prompt versioning, grounding, guardrails |
| **SaaS/Multi-tenant** | Tenant isolation, billing, onboarding, feature flags |
| **Marketplace** | Two-sided network, search/discovery, trust/safety |
| **Admin Dashboard** | CRUD patterns, bulk ops, audit, role-based views |
| **Landing Page** | Conversion optimization, A/B testing, analytics |
| **CMS** | Content modeling, preview, workflow, localization |
| **Design System** | Token architecture, component APIs, versioning |
| **Game** | Game loop, ECS, asset pipeline, platform certification |
| **Automation/ETL** | Idempotency, checkpointing, replay, monitoring |
| **Browser Extension** | Manifest V3, content scripts, permissions, store |
| **Embedded/IoT** | Resource constraints, OTA, security, RTOS |
| **Infrastructure/Cloud** | IaC, GitOps, policy as code, drift detection |

---

## Quality Standards (Non-Negotiable)

### Code Quality
- **SOLID** — Single responsibility, Open/closed, Liskov, Interface segregation, Dependency inversion
- **DRY** — Don't repeat yourself (but prefer duplication over wrong abstraction)
- **KISS** — Keep it simple, stupid
- **YAGNI** — You aren't gonna need it
- **Composition over inheritance**
- **Clean Architecture** — Entities, Use Cases, Interface Adapters, Frameworks
- **Hexagonal Architecture** when domain complexity warrants
- **Layered Architecture** with strict dependency direction
- **Strict typing** — TypeScript strict mode, no `any`, exhaustive matching
- **Dependency Injection** for testability and flexibility

### Prompt Quality
- **Zero placeholders** — no `TODO`, `FIXME`, `// implement later`
- **Zero fake APIs** — no mock implementations in production specs
- **Zero hardcoded secrets** — use secret references
- **Zero unsafe defaults** — secure by default
- **Complete specifications** — every function, type, endpoint defined
- **Traceability** — every requirement maps to implementation

---

## Prompt Modes

Automatically select based on project complexity:

| Mode | Trigger | Output Depth |
|------|---------|--------------|
| **Quick** | Simple feature, bug fix, well-understood domain | ~500-1000 words, focused prompt |
| **Professional** | New feature, moderate complexity, standard stack | ~2000-5000 words, full spec |
| **Master** | New project, high complexity, novel architecture, regulated domain | ~5000-15000 words, exhaustive spec |

---

## File Structure

```
prompt-architect/
├── SKILL.md                    # This file — master skill definition
├── README.md                   # User-facing documentation
├── commands.md                 # Slash command reference
├── templates/
│   ├── master_prompt.md        # Master prompt template (all sections)
│   ├── feature_prompt.md       # Feature-level prompt template
│   ├── backend_prompt.md       # Backend/API focused template
│   ├── frontend_prompt.md      # Frontend/UI focused template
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
│   ├── security.md             # Security review checklist (OWASP)
│   ├── testing.md              # Testing strategy checklist
│   ├── accessibility.md        # WCAG 2.1 AA checklist
│   ├── database.md             # Database design checklist
│   ├── api.md                  # API design checklist
│   ├── deployment.md           # Deployment readiness checklist
│   └── ux.md                   # UX quality checklist
├── knowledge/
│   ├── best_practices.md       # Cross-cutting best practices
│   ├── prompt_patterns.md      # Reusable prompt patterns
│   ├── vibecoding.md           # Anti-patterns to avoid
│   ├── architecture_patterns.md # System architecture patterns
│   ├── database_patterns.md    # Database design patterns
│   ├── api_patterns.md         # API design patterns
│   ├── security_patterns.md    # Security implementation patterns
│   ├── testing_patterns.md     # Testing patterns by layer
│   ├── performance_patterns.md # Optimization patterns
│   └── domain_patterns.md      # Domain-specific patterns
├── workflows/
│   ├── understand.md           # Phase 1 workflow
│   ├── extract_requirements.md # Phase 2 workflow
│   ├── gap_analysis.md         # Phase 3 workflow
│   ├── auto_enhance.md         # Phase 4 workflow
│   ├── design_architecture.md  # Phase 5 workflow
│   ├── risk_review.md          # Phase 6 workflow
│   ├── construct_prompt.md     # Phase 7 workflow
│   └── self_review.md          # Phase 8 workflow
├── patterns/
│   ├── requirement_patterns.md # Requirement extraction patterns
│   ├── question_patterns.md    # Effective questioning patterns
│   ├── enhancement_patterns.md # Auto-enhancement patterns
│   ├── architecture_patterns.md # Architecture decision patterns
│   └── risk_patterns.md        # Risk identification patterns
├── scoring/
│   ├── prompt_scorer.md        # Prompt quality scoring (0-100)
│   ├── completeness_scorer.md  # Requirement completeness scoring
│   └── risk_scorer.md          # Risk severity scoring
├── modes/
│   ├── quick_mode.md           # Quick mode configuration
│   ├── professional_mode.md    # Professional mode configuration
│   └── master_mode.md          # Master mode configuration
└── examples/
    ├── simple_feature.md       # Quick mode example
    ├── saas_dashboard.md       # Professional mode example
    ├── ai_rag_system.md        # Master mode example
    ├── electron_app.md         # Desktop app example
    └── mobile_app.md           # Mobile app example
```

---

## Usage

### As a Skill (Automatic)
```
User: "Build a todo app with React and Supabase"
→ Skill activates automatically
→ Runs all 8 phases
→ Returns IMPLEMENTATION_PROMPT.md
```

### As Explicit Commands
```
/prompt-architect:understand "Build a todo app..."
/prompt-architect:extract-requirements
/prompt-architect:analyze-gaps
/prompt-architect:enhance
/prompt-architect:design-architecture
/prompt-architect:review-risks
/prompt-architect:construct-prompt
/prompt-architect:self-review
/prompt-architect:full-pipeline "Build a todo app..."
```

### Mode Selection
```
/prompt-architect:mode quick
/prompt-architect:mode professional
/prompt-architect:mode master
```

---

## Integration with Other Skills

This skill **complements** (not replaces) other skills:

| Skill | Relationship |
|-------|--------------|
| `frontend-developer` | Receives prompts from this skill |
| `backend-developer` | Receives prompts from this skill |
| `architect-reviewer` | Reviews architecture from this skill |
| `security-auditor` | Audits security from this skill |
| `performance-engineer` | Validates performance from this skill |
| `test-automator` | Implements testing from this skill |
| `documentation-engineer` | Documents from this skill |
| `deployment-engineer` | Deploys from this skill |

---

## Quality Gates (Definition of Done for This Skill)

A prompt produced by this skill is **only complete** when:

1. **All 8 phases executed** — no skipped phases
2. **Self-review passes** — all quality gates green
3. **Prompt scores ≥ 85/100** on prompt_scorer
4. **Requirements coverage ≥ 95%** on completeness_scorer
5. **Risk mitigation ≥ 90%** on risk_scorer
6. **Domain best practices applied** — verified against domain_patterns.md
7. **No placeholder content** — verified by vibecoding.md anti-patterns
8. **Traceability matrix complete** — every requirement → implementation section

---

## Maintenance

This skill evolves. Update when:
- New architecture patterns emerge
- Security standards change (OWASP Top 10 updates)
- Performance budgets shift (Core Web Vitals updates)
- New domains are added
- Prompt engineering research advances
- User feedback identifies gaps

**Versioning**: Semantic versioning. Breaking changes = major version.

---

## License

MIT — Use freely in your projects. Contribute improvements back.