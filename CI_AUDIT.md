# CI audit — ai-smart-cleaner

Last detected failure: Run Tests: ##[error]Unable to resolve action microsoft/setup-powershell, repository not found

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (PowerShell)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
# TODO: scrie aici comenzile reale de rulare pentru acest proiect
```
