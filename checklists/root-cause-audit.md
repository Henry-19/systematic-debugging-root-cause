# Root-Cause Debugging Audit Checklist

- [ ] Bug reproduced deterministically with an exact command or test case before editing code.
- [ ] Root cause proven with concrete file/line evidence (not guessed).
- [ ] Regression test written and verified to fail before the fix and pass after the fix.
- [ ] Fix targets the root cause with zero symptom hacks (`catch {}`, `sleep()`, `@ts-ignore`).
- [ ] Full test suite, typecheck, and linter pass with zero temporary debug logs left behind.
