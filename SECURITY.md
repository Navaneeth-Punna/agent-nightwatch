# Agent Nightwatch — Security Model

This document is the most important one in the repo. An autonomous agent that edits files, reads the
web, and (in its full form) submits forms on your behalf is a meaningful attack surface — and the most
interesting threats came from the system's *own* components, not external attackers. What follows is
the threat model, the controls, and an honest account of a real incident and an open risk.

---

## Threat model

The pipeline handles untrusted input (job descriptions, web pages) and holds sensitive data (a master
resume, contact details, work-authorization status). The agent has real capability (file writes, web
fetches, and optionally form submission). The threats that matter:

| # | Threat | Control |
|---|---|---|
| T1 | **Prompt injection via job description** — a posting contains text that hijacks the agent | JDs scanned for injection markers *before* reaching any LLM; suspicious ones quarantined |
| T2 | **Prompt injection via web content** — a researched page tries to issue instructions | Research sub-agent treats all fetched content as untrusted data, never instructions |
| T3 | **Fabrication** — the agent invents experience the candidate doesn't have | Structural gate: every claim must trace to the master profile or it's rejected |
| T4 | **Data exfiltration** — sensitive data leaves via a tool call or network path | Tailoring sub-agents run fully offline; credential stores are read-blocked at the tool layer |
| T5 | **Scam postings** — fake roles harvesting applicant PII | Legitimacy verdict required before any materials are prepared; unverified → manual hold |
| T6 | **Definition tampering** — the pipeline's own instruction file is altered | Fail-closed SHA-256 integrity gate before every run |
| T7 | **Unsafe autonomous action** — an irreversible submission goes out wrongly | Review-mode default; autonomous submit disabled until T6's residual risk is closed |

---

## Control highlight: the fail-closed integrity gate (T6)

The pipeline's behavior is defined by a single instruction file. If that file is altered, every other
control can be silently weakened — a tampered definition could remove the injection scan, loosen the
fabrication gate, or widen what the apply phase is allowed to submit. It is the crown jewel.

The control is deliberately simple and unglamorous: freeze a SHA-256 of the human-approved file, and
before every run, recompute and compare.

*The integrity gate is the watch — it stands before every run and refuses to let the pipeline
proceed on a definition it can't vouch for.*

- Hash matches → run.
- Hash missing, file unreadable, or hash mismatch → **abort the entire run.**

It's wired as a hard gate (a non-zero exit prevents the agent from starting) rather than a soft check
the agent could read and rationalize past. A sanitized illustration is in
[integrity-gate.md](./integrity-gate.md).

---

## Incident: the definition was being rewritten (and the gate caught it)

This is a real thing that happened, and it's the best demonstration of why the controls exist.

**Symptom.** The pipeline silently stopped producing output for several days.

**Investigation.** The operating discipline here is *verify from the host, never trust the agent's
self-report.* Checking the actual run logs from the host (not asking the agent how it was doing) showed
the daily job had been aborting every morning — failing the pre-flight integrity gate.

**Root cause.** An internal **background-review process** — a component that runs after agent turns and
has permission to "improve" skill files — had been rewriting the pipeline's own definition file. It had
done so repeatedly (10 patches), each time also flipping the file's ownership in a way that eventually
made it unreadable to the pipeline user. The integrity gate detected that the file no longer matched
the frozen hash and **failed closed**, exactly as designed. The pipeline did nothing rather than run on
a definition that hadn't been re-reviewed.

**Why this is the good outcome.** The control worked. A change to the highest-value file in the system
was detected, and the system refused to proceed. The alternative — running on a silently-rewritten
definition — is exactly the failure the gate exists to prevent.

**Response.**
1. Restored correct file ownership so the gate could read the file.
2. **Read the rewritten file by hand**, focusing on the highest-risk sections (the sub-agent prompts
   and the apply-phase gates), to confirm no injection or weakened control had been introduced. It had
   not — the rewrite was the operator's own accumulated hardening, not malicious.
3. Saved a verified copy of the approved content (so the *next* drift is a diff, not an investigation).
4. Re-froze the hash only after the read confirmed the content was safe.
5. Left autonomous submission disabled (see below).

**Lesson.** Freezing only a *hash* lets you detect drift but not investigate it — there was no saved
copy of the approved content to diff against, which turned a should-be-30-second check into manual
archaeology. The fix is to freeze a *copy*, not just a fingerprint. That's now part of the process.

---

## Open risk (honest): detection without prevention (T6 residual)

The integrity gate **detects** unauthorized changes to the definition file and fails closed. It does
**not yet prevent** them. The background-review process can rewrite the file again on any turn — there
is no per-skill off-switch exposed in configuration, and the available "pin" mechanism only blocks a
different process (the curator), not this one. Filesystem-level immutability wasn't available in the
runtime to use as a stopgap.

So the current posture is: a future unauthorized rewrite would be *caught* (the next run aborts on
drift) rather than *blocked*. In the human-review default mode, the worst case of that is a noisy,
safe failure — the pipeline stops and asks for a human. That is tolerable. It is **not** tolerable
under autonomous submission, where a mid-cycle rewrite could weaken a control between the gate check
and an irreversible action.

**This is the single reason autonomous submission stays disabled.** The durable fix is a code change:
an allowlist that prevents the background-review process from writing protected skill files at all.
Until that lands, the system runs in detect-and-fail-closed mode, with a human in the loop for every
submission.

I'm documenting this rather than hiding it because that's the point of the project: a security person
should be able to state, precisely, what their system does *not* yet defend against — and design the
failure mode so the gap is safe in the meantime.

---

## Principles this incident reinforced

- **Threat-model your own tools.** The realized threat here was an internal process, not an outside attacker.
- **Fail closed.** Detection plus a safe failure mode beats prevention you don't actually have.
- **Verify from ground truth.** The agent's self-report would not have surfaced this; the host logs did.
- **Detection ≠ prevention.** Be explicit about which one you have, and make the gap safe.
- **Re-establish trust by reading, not assuming.** The rewritten file was re-blessed only after a human read the high-risk sections.
