# Prompt Architect — Slash Commands

## Core Pipeline Commands

### `/prompt-architect:full-pipeline "<description>"`
Execute the complete 8-phase pipeline on a project description.
```
> /prompt-architect:full-pipeline "Build a SaaS dashboard with React, Supabase, Stripe billing"
```
Outputs: `IMPLEMENTATION_PROMPT.md` + all intermediate artifacts

### `/prompt-architect:understand "<description>"`
Phase 1 only — Deep context gathering.
```
> /prompt-architect:understand "Migrate legacy PHP app to Next.js with Supabase"
```
Outputs: `UNDERSTANDING.md`

### `/prompt-architect:extract-requirements`
Phase 2 only — Extract structured requirements from understanding.
```
> /prompt-architect:extract-requirements
```
Outputs: `REQUIREMENTS.md` (requires `UNDERSTANDING.md`)

### `/prompt-architect:analyze-gaps`
Phase 3 only — Identify missing information, generate clarifying questions.
```
> /prompt-architect:analyze-gaps
```
Outputs: `GAPS.md` + questions (requires `REQUIREMENTS.md`)

### `/prompt-architect:enhance`
Phase 4 only — Apply automatic best-practice enhancements.
```
> /prompt-architect:enhance
```
Outputs: `ENHANCEMENTS.md` (requires `REQUIREMENTS.md`, `GAPS.md`)

### `/prompt-architect:design-architecture`
Phase 5 only — Design system architecture.
```
> /prompt-architect:design-architecture
```
Outputs: `ARCHITECTURE.md` (requires prior phases)

### `/prompt-architect:review-risks`
Phase 6 only — Risk identification and mitigation.
```
> /prompt-architect:review-risks
```
Outputs: `RISKS.md` (requires `ARCHITECTURE.md`)

### `/prompt-architect:construct-prompt`
Phase 7 only — Build the implementation prompt.
```
> /prompt-architect:construct-prompt
```
Outputs: `IMPLEMENTATION_PROMPT.md` (requires all prior phases)

### `/prompt-architect:self-review`
Phase 8 only — Quality gates and iteration.
```
> /prompt-architect:self-review
```
Outputs: `REVIEW.md` + final `IMPLEMENTATION_PROMPT.md` (requires prior phases)

---

## Mode Commands

### `/prompt-architect:mode <quick|professional|master>`
Set the prompt mode for subsequent runs.
```
> /prompt-architect:mode master
Mode set to: master (exhaustive specification)
```

### `/prompt-architect:mode`
Show current mode.
```
> /prompt-architect:mode
Current mode: professional
```

---

## Utility Commands

### `/prompt-architect:score <file>`
Score a prompt file against quality criteria (0-100).
```
> /prompt-architect:score IMPLEMENTATION_PROMPT.md
Score: 92/100
Breakdown: completeness=95, clarity=88, traceability=94, security=90, performance=92
```

### `/prompt-architect:checklist <domain>`
Show checklist for a domain.
```
> /prompt-architect:checklist security
# Security Checklist (OWASP Top 10 2021)
[ ] A01: Broken Access Control
[ ] A02: Cryptographic Failures
...
```

### `/prompt-architect:patterns <category>`
Show reusable patterns.
```
> /prompt-architect:patterns architecture
# Architecture Patterns
- Layered Architecture
- Clean Architecture
- Hexagonal Architecture
- Modular Monolith
- Microkernel
- Event-Driven
```

### `/prompt-architect:knowledge <topic>`
Show knowledge base entry.
```
> /prompt-architect:knowledge auth
# Authentication Best Practices
- Use OIDC/OAuth2 with PKCE
- Short-lived access tokens (15m)
- Refresh token rotation
- Secure HttpOnly cookies
...
```

### `/prompt-architect:workflow <phase>`
Show workflow for a phase.
```
> /prompt-architect:workflow design-architecture
# Phase 5: Design Architecture Workflow
1. Analyze requirements for architectural drivers
2. Select architectural style(s)
3. Define module boundaries...
```

### `/prompt-architect:template <type>`
Show a template.
```
> /prompt-architect:template saas
# SaaS Prompt Template
...
```

### `/prompt-architect:example <name>`
Show an example output.
```
> /prompt-architect:example saas_dashboard
# Example: SaaS Dashboard (Professional Mode)
...
```

---

## Batch Commands

### `/prompt-architect:run-until <phase>`
Run pipeline up to a specific phase.
```
> /prompt-architect:run-until design-architecture
```

### `/prompt-architect:resume`
Resume from last completed phase.
```
> /prompt-architect:resume
```

### `/prompt-architect:reset`
Clear all intermediate artifacts.
```
> /prompt-architect:reset
```

---

## Configuration Commands

### `/prompt-architect:config`
Show current configuration.
```
> /prompt-architect:config
{
  "defaultMode": "professional",
  "qualityThreshold": 85,
  "autoEnhance": true
}
```

### `/prompt-architect:config-set <key> <value>`
Set a configuration value.
```
> /prompt-architect:config-set defaultMode master
```

---

## Help

### `/prompt-architect:help`
Show this command reference.
```
> /prompt-architect:help
```