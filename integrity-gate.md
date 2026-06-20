# The Integrity Gate (sanitized illustration)

This is an *illustrative* version of the pre-run integrity check, stripped of real paths and wiring.
It exists to show the design, not to be run.

## Why

The pipeline's behavior is defined by a single instruction file. That file is the highest-value target
in the system. Before any run, prove it hasn't changed since a human approved it.

## The check

```bash
#!/usr/bin/env bash
# Illustrative pre-flight integrity check. Fails CLOSED.
set -u

KNOWN_GOOD="<path>/.known-good-skill-hash"   # frozen, human-approved SHA-256
LIVE_SKILL="<path>/SKILL.md"                  # the live definition file

# 1) A known-good hash must exist. No baseline → refuse to run.
if [[ ! -s "$KNOWN_GOOD" ]]; then
    echo "ABORT — no known-good hash. A human must review and freeze first." >&2
    exit 2
fi

# 2) The live file must be readable.
if [[ ! -r "$LIVE_SKILL" ]]; then
    echo "ABORT — definition file unreadable." >&2
    exit 2
fi

# 3) Compare live hash to the frozen baseline.
expected="$(cat "$KNOWN_GOOD")"
actual="$(sha256sum "$LIVE_SKILL" | awk '{print $1}')"

if [[ "$actual" != "$expected" ]]; then
    echo "ABORT — definition hash mismatch (drift detected)." >&2
    echo "  expected: $expected" >&2
    echo "  actual:   $actual"   >&2
    exit 3   # distinct code: drift, not a missing baseline
fi

echo "OK — definition matches the approved baseline."
exit 0
```

## How it's wired (the part that matters)

The gate is only useful if a failed check actually **stops** the agent. The wiring runs the check as
the *first* thing in the scheduled job, under `set -e`, so a non-zero exit halts the script **before**
the agent is ever invoked:

```bash
set -e
integrity_check.sh          # exits non-zero on drift → script stops here
exec run_agent "<prompt>"   # only reached if the check passed
```

This is deliberately **not** the softer pattern where the check's result is passed *into* the agent as
text for it to consider — an agent can read a warning and decide to proceed anyway. A hard exit can't
be reasoned around.

## Design choices worth calling out

- **Two distinct failure codes.** "No baseline yet" (exit 2) and "drift detected" (exit 3) are
  different situations needing different human responses; the gate distinguishes them.
- **Fails closed on every branch.** Missing hash, unreadable file, or mismatch all abort. There is no
  path where uncertainty results in proceeding.
- **The baseline is captured by a human, on purpose.** Re-freezing the hash is a manual step taken only
  after a person has read the current file. Automating the re-freeze would defeat the control — it
  would bless whatever the file currently says.

## Known limitation (see SECURITY.md)

This gate **detects** drift; it does not **prevent** it. A separate process can still rewrite the file
between runs. In human-review mode the resulting failure is safe (the next run aborts and asks for a
human). Closing the prevention gap requires a code-level write-protection allowlist, which is tracked
as the top open item.
