## Summary
<!-- Briefly describe what changed and link the related issue (e.g., Closes #12) -->

## Type of Change
- [ ] Feature (`feat`)
- [ ] Bug fix (`fix`)
- [ ] Refactor / Tech debt (`refactor`)
- [ ] Infrastructure / CI (`chore`)

## Pre-Merge Checklist
- [ ] TypeScript compiles cleanly (`pnpm typecheck` / `tsc --noEmit`)
- [ ] Linter and formatting rules pass
- [ ] Database migrations (Drizzle) are backward-compatible and tested
- [ ] All dates/timestamps are handled in UTC-0
- [ ] No hardcoded secrets, API keys, or client-specific credentials exposed
