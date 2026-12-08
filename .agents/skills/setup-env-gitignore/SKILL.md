---
name: setup-env-gitignore
description: Set up or audit local .env files, placeholder-only templates, and Git ignore rules when a repository needs environment configuration or secret protection.
---

# Set up .env and .gitignore safely

1. **Inspect without reading secrets.** Inspect the repository instructions, code and docs for supported variable names and how they are loaded. Check whether local config files exist, and use `git ls-files` and `git diff --cached --name-only` to check tracked or staged paths without displaying their contents. Don't read, print, or copy live credential values.
2. **Preserve existing ignore rules.** Add only missing protections such as `.env`, `.env.*`, and repository-specific credential files. If a root template is useful, put `!/.env.example` after the ignore pattern so only that template is allowed. If a secret path is tracked or staged, stop before committing: ignoring it isn't enough. Report only the path and agree on how to remove it from Git while keeping any needed local copy.
3. **Document only supported variables.** Keep `.env.example` free of credentials. Mark required and optional variables accurately and explain how the project loads them. Don't invent variable names, add a dotenv dependency, or source an untrusted file. Create a local `.env` only if the project uses one and it is verified ignored and untracked. Never overwrite existing values. Leave a keyless project keyless.
4. **Verify before sharing.** Use `git check-ignore --no-index` to test secret paths and confirm the intended template isn't ignored. Recheck the tracked paths and staged file names and review only the intended safe changes. Share templates and documentation, never the local `.env`, credential files, or live values. Report exactly what was verified.
5. **If a live secret was committed,** revoke or rotate it promptly. Assess exposure and agree on any coordinated history cleanup separately. Don't rewrite history or force-push as part of this skill.
