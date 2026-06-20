# Agent Nightwatch

### An autonomous job-search pipeline — architecture & security model

*Runs overnight. Stands watch over its own integrity. Reports at dawn.*

> A self-hosted, agent-driven pipeline that scouts security-analyst job postings, tailors
> application materials against a master profile, researches each employer, and produces a
> human-reviewed shortlist. **This repository documents the design and security model — it is
> not the running system.** No live code, credentials, or personal data are published here.

I'm an early-career security professional job-searching for SOC / security-analyst roles. Rather
than only filling out applications, I built the system that runs the search — and, more usefully,
treated that system as something to secure and threat-model. This repo is the write-up.

*Named **Agent Nightwatch** because it runs overnight, stands watch over its own integrity, and
reports at dawn.*

The design philosophy throughout: **I direct, an AI agent implements under my review, and nothing
takes an irreversible action without a human.** The interesting engineering is not the automation —
it's the integrity controls that keep an autonomous agent honest.

---

## What it does

Every morning the pipeline:

1. **Scouts** new security-analyst postings from public applicant-tracking-system (ATS) APIs.
2. **Disqualifies** postings that don't fit a fixed profile (seniority, location, work-authorization,
   salary floor) using a deterministic rubric.
3. **Sanitizes** each job description for prompt-injection content before any of it reaches an LLM.
4. **Researches** each surviving company (industry, size, recent news, legitimacy check).
5. **Tailors** a resume and cover letter from a single master profile — reword/reorder only,
   never invent.
6. **Gates** every generated document through a structural anti-fabrication check.
7. **Prepares** a shortlist. In the default mode it submits **nothing** — a human reviews and applies.

---

## Honest status

This is a working system with real, documented gaps. I'd rather show the threat model than a feature
list, so here's the true state:

| Capability | Status | Notes |
|---|---|---|
| Daily scouting from public ATS APIs | ✅ Working | Greenhouse / Lever public endpoints |
| Deterministic disqualify rubric | 🟡 Partial | Canonical scorer exists; consolidating divergent copies into one code path |
| JD prompt-injection sanitization | ✅ Working | Keyword/regex scan before any LLM call |
| Company research + legitimacy verdict | 🟡 Partial | Works offline from model knowledge; live web-verification backend not yet wired |
| Resume / cover-letter tailoring | ✅ Working | Single master profile as sole source of facts |
| Structural anti-fabrication gate | 🟡 In progress | Designed; being wired into the execution path so the agent can't narrate around it |
| Fail-closed pre-run integrity check | ✅ Working | SHA-256 freeze of the skill definition; aborts on drift |
| Human-review gating (no auto-submit) | ✅ Working | Default and recommended posture |
| Autonomous submission | ⛔ Disabled by design | Stays off until the open risks below are closed in code |

**Known open risk:** an internal background-review process can rewrite the pipeline's own skill
definition with no per-skill off-switch. The integrity gate makes this *fail safely* (detected, aborts)
but does not yet *prevent* it. See [SECURITY.md](./SECURITY.md) for the full write-up. This is the
single reason autonomous submission stays disabled.

---

## Repo contents

- **[ARCHITECTURE.md](./ARCHITECTURE.md)** — the phase-by-phase pipeline flow and the design decisions behind it.
- **[SECURITY.md](./SECURITY.md)** — the threat model, the fail-closed integrity control, and an honest account of the open risk.
- **[diagram.svg](./diagram.svg)** — system architecture diagram.
- **[integrity-gate.md](./integrity-gate.md)** — sanitized illustration of the pre-run integrity check.
- **[subagent-isolation.md](./subagent-isolation.md)** — how the tailoring subagents are sandboxed and constrained.

---

## What is deliberately NOT here

- No credentials, API keys, or tokens.
- No live configuration or host/path specifics.
- No master resume or personal data.
- No company-targeting or scoring data.
- No runnable copy of the pipeline.

This is a security-project repo authored by a security candidate. Publishing the live system —
especially one that contains its own operator's credentials and job-search strategy — would be the
exact mistake the project is meant to demonstrate avoiding.

---

## License

Documentation released under [CC BY 4.0](./LICENSE). The design is shared for learning; it is not a
supported product.
