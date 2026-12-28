> **Status: effectively archived (2026-12-28).** This project was interesting at the time and is kept here for reference. It is no longer maintained, and its dependencies and APIs may be out of date. Review the code and dependencies before reuse. Never commit secrets: keep values in a local `.env` and commit only `.env.example`.

# modals

## Security reminders for contributors

Please follow these practices so this repository stays safe to share:

- **Never commit secrets.** API keys, tokens, passwords, private keys, certificates and service-account files do not belong in git.
- **Keep real values in a local `.env` file** that is listed in `.gitignore`. Commit only a `.env.example` with placeholder values.
- **Do not commit virtual environments or installed libraries** (`venv/`, `env/`, `node_modules/`). List dependencies in `requirements.txt` or `package.json` instead.
- **Check `.gitignore` before your first commit** so env files, keys, caches, logs and build output are never staged.
- **Treat any committed secret as compromised.** Revoke or rotate it at the provider straight away. Deleting it in a later commit does not remove it from git history.
- **Scan for secrets before you push.** Run a scanner such as Betterleaks or Gitleaks locally, or as a pre-commit hook or CI step.
- **Review what you are about to commit** with `git status` and `git diff --staged`.
- **Use separate, least-privilege keys** for development and production, and prefer environment variables or a secrets manager.
