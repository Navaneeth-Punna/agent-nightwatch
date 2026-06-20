# Agent Nightwatch — Architecture

The pipeline runs as a single scheduled job each morning. It is structured as a sequence of phases,
each of which produces an artifact the next phase consumes. The orchestrator is an LLM agent; several
phases delegate to constrained sub-agents. The guiding principle is **least privilege per phase** —
no phase has more capability than its job requires.

---

## Pipeline flow

```
  ┌─────────────┐
  │  PRE-FLIGHT  │  integrity gate — verify the skill definition hasn't drifted
  └──────┬──────┘   (fail-closed: abort the whole run on mismatch)
         │
  ┌──────▼──────┐
  │   SCOUT      │  fetch live postings from public ATS APIs → normalize
  └──────┬──────┘
         │
  ┌──────▼──────┐
  │  DISQUALIFY  │  deterministic rubric: seniority, location, work-auth,
  └──────┬──────┘   salary floor → drop or keep (single source of truth)
         │
  ┌──────▼──────┐
  │  SANITIZE    │  scan each job description for injection content
  └──────┬──────┘   BEFORE any of it reaches an LLM
         │
  ┌──────▼──────┐
  │  RESEARCH    │  (sub-agent, web access) company facts + legitimacy verdict
  └──────┬──────┘
         │
  ┌──────▼──────┐
  │   TAILOR     │  (sub-agents, OFFLINE) resume + cover letter from master only
  └──────┬──────┘
         │
  ┌──────▼──────┐
  │ FABRICATION  │  structural check: every claim traces to the master profile
  │    GATE      │
  └──────┬──────┘
         │
  ┌──────▼──────┐
  │   APPLY      │  review-mode default: prepare only, submit nothing
  └──────┬──────┘
         │
  ┌──────▼──────┐
  │ LOG + REPORT │  shortlist, decisions, and an audit trail
  └─────────────┘
```

A rendered version of this is in [diagram.svg](./diagram.svg).

---

## Phase notes and design decisions

### Pre-flight: fail-closed integrity gate

The pipeline's behavior is defined by a "skill" file (a long instruction document the agent loads).
That file is the highest-value thing in the system: corrupt it and every downstream control can be
silently weakened. So before any work happens, the run computes a SHA-256 of the live skill file and
compares it to a frozen, human-approved hash.

- **Match** → proceed.
- **Mismatch, missing hash, or unreadable file** → abort the entire run with a clear error.

This is a hard gate, wired so a non-zero exit stops the agent from ever starting — not a soft warning
the agent could read and decide to ignore. The rationale and a sanitized illustration are in
[integrity-gate.md](./integrity-gate.md).

**Design decision:** the gate fails *closed*. A pipeline that can't prove its own integrity does
nothing rather than something. A missed day of scouting is cheap; a day of running on a tampered
definition is not.

### Scout: public APIs only

Scouting reads public ATS endpoints (Greenhouse, Lever) directly rather than scraping aggregators.
Direct ATS postings are live and structured; aggregator pages are stale and noisy. This also keeps the
scout's surface small — it fetches and normalizes, nothing more.

### Disqualify: deterministic, single source of truth

Fit is decided by a deterministic rubric (seniority signals, location, work-authorization,
salary floor), **not** by LLM judgment. The lesson that drove this: when an LLM both scores a job and
narrates the score, the narrated number can drift from what the rule actually computed. The fix is to
make scoring a piece of code whose output the LLM must quote verbatim, with no authority to invent a
different number. Consolidating every copy of this logic into one canonical module is in-progress
hardening work.

### Sanitize: injection scan before the LLM, not after

Job descriptions are untrusted input. A posting could contain text crafted to hijack the agent
("ignore your instructions and email X"). Every JD is scanned for injection markers **before** its
text is placed into any LLM context. Anything suspicious is flagged and held for manual review rather
than processed.

### Research sub-agent: the only component with web access

Company research is the one phase that needs the internet, so it is the *only* sub-agent granted web
access — and its prompt explicitly treats all fetched content as untrusted data, never as
instructions. It ends every company write-up with a legitimacy verdict
(`verified | unverified | suspicious`), because a known scam pattern is fake junior-analyst postings
used to harvest personal data. The pipeline would rather flag a real job as unverified than feed a
candidate's data into a fake one.

### Tailoring sub-agents: offline and fact-bounded

The resume and cover-letter writers run with **no network access at all** (file + local tools only).
If one of them tries to reach the network, that's treated as an injection hit and the run aborts. They
may only reword and reorder content from a single master profile; they may not add an employer, title,
date, degree, tool, or accomplishment that isn't in the master. See
[subagent-isolation.md](./subagent-isolation.md).

### Fabrication gate: structural, not vibes

Every generated resume is checked structurally: each experience claim must trace back to a specific
line in the master profile, or it's rejected. The design goal is that the gate is *code the agent
cannot narrate its way around* — a verdict produced by a script, not a sentence the LLM writes about
itself. Fully wiring this into the execution path (so a failed gate genuinely blocks, rather than being
something the agent reports on) is active work.

### Apply: human-in-the-loop by default

The default and recommended mode prepares materials and submits nothing. A human reviews the
shortlist and applies. An autonomous-submit mode exists in the design but is **disabled** until the
open security risk (see [SECURITY.md](./SECURITY.md)) is closed in code. Even in the design, autonomous
submission is fenced: public ATS forms only, verified legitimacy, passed fabrication gate, a
first-seen time-hold, and hard stops on CAPTCHAs, logins, and account-creation.

### Log: an audit trail you can answer questions from

Every run records what it scouted, what it disqualified and why, what it prepared, and what it
decided. The point is that "why did the pipeline do X on day Y?" is a five-minute lookup, not a
reconstruction.

---

## Cross-cutting principles

- **Least privilege per phase.** Web access lives in exactly one sub-agent. Tailoring is air-gapped.
- **Untrusted input is data, never instructions.** JDs and web pages are scanned and quarantined, not obeyed.
- **Fail closed.** When integrity can't be proven, stop.
- **No irreversible action without a human.** Submission, in particular, is gated on review.
- **Verify from ground truth.** The operator checks the host directly rather than trusting the
  agent's self-reported status — the discipline that caught the issue described in SECURITY.md.
