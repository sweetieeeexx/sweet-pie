## Commit Message Guidelines

We follow the [Conventional Commits](https://conventionalcommits.org) specification to maintain a clean, readable Git history and automate release notes.

### Format
Every commit message must follow this structure:

```text
<type>(<scope>): <subject>

<body>

<footer>
```

### Allowed Types
* **feat**: A new feature for the user
* **fix**: A bug fix for the user
* **docs**: Documentation-only changes
* **style**: Code formatting, missing semicolons, etc. (no logic changes)
* **refactor**: Code change that neither fixes a bug nor adds a feature
* **perf**: A code change that improves performance
* **test**: Adding missing tests or correcting existing tests
* **build**: Changes affecting the build system or external dependencies
* **ci**: Changes to CI configuration files and scripts
* **chore**: Routine tasks, maintenance, or tooling updates

### Rules
1. **Atomic Commits:** Keep each commit focused on a single logical change. All tests must pass on every commit.
2. **Imperative Mood:** Write the `<subject>` as a command (e.g., `add`, `fix`, `update` — not `added` or `fixes`).
3. **Length Limits:** Keep the header under **72 characters**. Wrap body text at **72 characters** per line.
4. **No Period:** Do not end the `<subject>` line with a period.
5. **Explain Why:** Use the `<body>` for non-trivial changes to explain *why* the change was necessary and any side effects.
6. **Reference Issues:** Include issue references in the `<footer>` (e.g., `Closes #42`, `Refs #18`).
7. **Breaking Changes:** Append `!` after the type/scope (e.g., `feat(api)!: remove v1 endpoints`) AND include `BREAKING CHANGE: <description>` in the footer.

### Examples

**Good (Feature with context and issue link):**
```text
feat(auth): add password reset rate limiting

Prevent brute-force attacks on the password reset endpoint by limiting
requests to 5 attempts per IP address every 15 minutes.

Closes #204
```

**Good (Simple bug fix):**
```text
fix(cart): prevent negative item quantities on decrement
```

**Good (Breaking change):**
```text
refactor(api)!: change user ID format from integer to UUID

BREAKING CHANGE: The `user_id` field in all JSON responses is now a
string UUID instead of an integer. Clients must update their parsers.
```

**Bad (Vague and non-atomic):**
```text
fixed stuff and updated readme
```
