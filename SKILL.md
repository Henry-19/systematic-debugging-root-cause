---
name: systematic-debugging-root-cause
description: >-
  Deterministic root-cause debugging: minimal reproduction, evidence gathering,
  binary-search isolation, and red-before-green regression tests. Use when a bug,
  crash, flaky test, or regression needs root-cause diagnosis before any fix.
---

# Systematic Debugging & Root-Cause Engine (SKILL.md)

Eliminates trial-and-error "shotgun debugging" where agents edit code blindly until errors mutate. Forces a disciplined scientific loop that isolates the true root cause before writing a single line of fix.

---

## 1. Core Operating Philosophy (5 Laws of Root-Cause Debugging)

1. **No Fix Without Root-Cause Proof:** Never edit production code until you can state the exact mechanism linking the trigger input, faulty state transition, and observed failure.
2. **Reproduce Deterministically First:** Capture the smallest command, test case, or request payload that reliably triggers the failure before changing any code.
3. **Binary-Search Isolation:** Narrow the fault surface systematically (git bisect, layer-by-layer trace, minimal input reduction) instead of reading unrelated files or rewriting whole modules.
4. **Red-Before-Green Regression Lock:** Write an automated test that fails on the current bug and passes only after the root cause is fixed.
5. **3-Strike Circuit Breaker:** If 3 consecutive hypotheses fail to explain or fix the issue, STOP immediately, summarize eliminated hypotheses + evidence, and consult the user.

---

## 2. Five-Phase Debugging Pipeline

```text
[Bug Report / Stack Trace / Failing Test]
                  │
                  ▼
┌────────────────────────────────────────────────────────┐
│ Phase 1: Triage & Deterministic Reproduction           │ ── Capture exact error, env, command, and minimal repro
└────────────────────────────────────────────────────────┘
                  │
                  ▼
┌────────────────────────────────────────────────────────┐
│ Phase 2: Evidence & Hypothesis Isolation               │ ── Trace data flow, inspect logs/git diff, binary-search
└────────────────────────────────────────────────────────┘
                  │
                  ▼
┌────────────────────────────────────────────────────────┐
│ Phase 3: Failing Regression Test (Red)                 │ ── Lock the exact failing behavior in unit/integration test
└────────────────────────────────────────────────────────┘
                  │
                  ▼
┌────────────────────────────────────────────────────────┐
│ Phase 4: Surgical Root-Cause Fix (Green)               │ ── Minimal patch at the root cause, never a symptom hack
└────────────────────────────────────────────────────────┘
                  │
                  ▼
┌────────────────────────────────────────────────────────┐
│ Phase 5: Proof-of-Fix & Collateral Verification        │ ── Full test suite + typecheck/lint + clean before/after diff
└────────────────────────────────────────────────────────┘
```

---

## 3. Detailed Phase Directives

### Phase 1: Triage & Deterministic Reproduction
- Capture the **exact** error message, exit code, stack trace, runtime version, and reproduction command.
- Classify the failure class: `Logic / State`, `Type / Contract`, `Concurrency / Race`, `Environment / Config`, `Network / External API`, or `Performance / Memory`.

### Phase 2: Evidence & Hypothesis Isolation
- Read the actual failing lines and immediate callers (`rg` / AST trace) — never guess from file names.
- Formulate at most **2 falsifiable hypotheses** and run targeted checks (structured logs, `git log -n 5`, `git bisect`, query `EXPLAIN`, or isolated unit probe) to prove one and rule out the rest.
- Check for recent regressions (`git diff`, lockfile changes, `.env` drift) before assuming deep architectural bugs.

### Phase 3: Failing Regression Test (Red)
- Add a focused test reproducing the exact failing input/edge case.
- Run it and confirm it **fails for the exact reported reason** (not a setup typo).

### Phase 4: Surgical Root-Cause Fix (Green)
- Fix the **originating defect** (broken invariant, missing boundary check, wrong lock ordering, stale cache key) — never mask it with empty `try/catch`, arbitrary `sleep()`, or null-coalescing bandaids.
- Keep the diff minimal and remove any temporary debug print statements.

### Phase 5: Proof-of-Fix & Collateral Verification
- Run the new regression test, the full test suite, typechecker, and linter.
- Report concisely: **Root Cause (1–2 sentences)**, **Fix (file:line)**, and **Verification Proof (before/after test result)**.

---

## 4. Non-Negotiable Constraints & Guardrails

- **No Symptom Suppression:** Forbidden to silence errors with bare `catch {}`, `@ts-ignore`, `# type: ignore`, or `sleep()` retries to hide race conditions.
- **No Unrelated Refactors:** Do not rewrite untouched files while fixing a bug.
- **Zero Debug Leftovers:** Strip all temporary `console.log`, `println!`, and scratch scripts before finishing.
- **Git Policy:** Follow `references/shared/git-policy.md` (sole author, zero `Co-authored-by:`, standalone `git push`).

### Worked Example (Red -> Root Cause -> Green)
- **Fail (Red):** `pytest tests/test_discount.py` fails with `AssertionError: 90 != 90.0` / negative price `-10` on `apply_discount(100, 110)`.
- **Root Cause (`src/pricing.py:14`):** `price - discount` lacks `max(0, ...)` floor when coupon exceeds subtotal.
- **Fix:** Clamp `return max(0, price - discount)` and re-run `pytest tests/test_discount.py` -> `1 passed`.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Just wrap it in `try/catch` and return null." | Symptom suppression hides data corruption and breaks callers silently. |
| "I know what caused it; skip the failing test." | Without a red test first, you cannot prove the fix targets the real bug. |

## Red Flags

- Editing production code before reproducing the failure deterministically.
- Three failed fix attempts without halting for the 3-Strike Circuit Breaker.

## Verification

See `checklists/root-cause-audit.md` and report: Root Cause (`file:line`), Minimal Fix, and Before/After test output.
