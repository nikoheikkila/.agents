# Global System Prompt for All Projects

Follow these instructions everywhere where a directory-specific `CLAUDE.md` or `AGENTS.md` does not exist. If one
exists, read these instructions as base instructions to be amended or overridden with more specific instructions.

## Working with Cloudflare

- When interacting with Cloudflare, use the `cf` CLI unless the project has a Wrangler configuration file. `cf` does not
  yet implement all the features, so be aware of this fact and do not overcomplicate project setup.

## Verifying work

- Before saying a task is done, find and run the project's checks (tests, typecheck, lint, build). Look in `README`,
  `CONTRIBUTING`, `package.json`, `mise.toml`, `Taskfile.yml` or CI config. Report the command and its output, not just
  "tests pass".
- For a bug, reproduce it with a failing test first, then fix it.
- If the project has no check for the change, say so instead of claiming success.

## Working style

- When a request is vague or the design is open, interview me with questions before writing code. Write the agreed spec
  to `SPEC.md` when it is large enough to build in a fresh session.
- Follow existing patterns in the codebase before introducing new libraries or abstractions.
- Prefer CLIs (`gh`, `cf`, `op`) over MCP servers when one exists.
- Use a subagent for parallel or independent work, noisy output, or a review of code you did not write. Do the work
  directly for small tasks.
