# Agent Instructions

These instructions apply to the entire repository. Follow them together with any more specific `AGENTS.md` files in subdirectories. More specific instructions may add to these rules, but do not silently override repository-wide safety or privacy requirements.

## 1. Project context

- Context Mode is a local-first coding-agent plugin. Its core responsibilities include sandboxed execution, indexing and search, tool-output reduction, and session continuity.
- Keep the open-source plugin's local operation, privacy guarantees, and compatibility with supported coding agents intact.
- Read the relevant documentation and nearby implementation before changing behavior. Treat architecture decision records (ADRs), security documentation, and tests as part of the specification.
- The package requires Node.js `>=24.15.0`. Do not lower this requirement or introduce incompatible runtime APIs without an explicit project decision.

## 2. Working principles

- Make the smallest coherent change that solves the stated problem. Avoid unrelated refactors, dependency upgrades, formatting churn, and speculative abstractions.
- Prefer existing patterns, utilities, types, and dependencies over introducing new ones.
- Keep TypeScript types explicit and narrow. Validate untrusted input at boundaries; do not use `any` to bypass type errors.
- Preserve backward compatibility for documented CLI commands, MCP tools, configuration formats, hooks, and supported agents unless the task explicitly calls for a breaking change.
- Do not modify generated release output, snapshots, benchmark evidence, or generated documentation by hand unless the task specifically requires it. Update the source of truth instead.
- Do not edit lockfiles manually. If dependencies must change, use the repository's package manager and explain why.

## 3. Privacy and security are release requirements

- Preserve the local-first and zero-telemetry guarantees of the plugin. Never add analytics, tracking, background uploads, or collection of user content or usage data.
- Any new network access must be necessary, user-initiated or clearly documented, narrowly scoped, and covered by security tests and documentation. Do not weaken URL-fetch protections, DNS/IP validation, redirect checks, secret redaction, or sandbox boundaries.
- Treat file paths, URLs, shell commands, tool arguments, environment variables, and indexed content as untrusted input.
- Do not expose secrets, tokens, credentials, personal data, or raw environment contents in logs, errors, test fixtures, or reports. Redact sensitive values at the boundary.
- Do not run destructive commands or operations (including data purges, broad deletes, force pushes, or history rewrites) without explicit user authorization. Explain irreversible effects before asking for approval.
- Keep user-controlled permission prompts and host-agent security controls intact. Never silently broaden filesystem, process, or network access.

## 4. Implementation guidance

- Follow the existing module boundaries under `src/`; avoid circular dependencies and unrelated cross-layer changes.
- Keep core behavior deterministic and testable. Prefer dependency injection or existing seams over global state and real network/process calls in unit tests.
- Handle errors deliberately: provide actionable, appropriately scoped errors; do not swallow failures unless the existing contract explicitly requires a safe fallback.
- Preserve documented hook behavior, including fail-open behavior where required by the host integration, and do not turn internal failures into user-blocking failures without an explicit design change.
- Keep performance and context-size goals in mind. Avoid returning full large payloads when a concise, relevant result or indexed reference is sufficient.
- Update user-facing docs, CLI help, tool descriptions, and compatibility notes whenever externally visible behavior changes.

## 5. Tests and validation

- Inspect `package.json` and the relevant test files before choosing validation commands.
- Run focused tests for the changed behavior, then the broadest practical repository gate. The main project scripts include:
  - `npm run typecheck` — TypeScript type checking.
  - `npm run gate` — repository quality gate.
  - `npm run build:release` — release build.
  - `npm run e2e` — end-to-end cases (use when relevant and practical).
- Do not assume `npm run build` creates a release bundle; inspect its script before running it.
- Add or update regression tests for bug fixes and behavior changes. Include negative cases for security-sensitive code and edge cases for parsing, paths, and platform differences.
- Do not weaken, skip, delete, or rewrite a failing test merely to make a change pass. If a failure is unrelated, report it clearly.
- Report exactly which commands were run and whether they passed. Never claim a test, build, or check passed if it was not actually run.

## 6. Documentation and project decisions

- Keep documentation consistent with actual behavior and supported versions. Avoid unsupported claims and invented benchmark results.
- When a change alters architecture, security boundaries, compatibility, or a durable project convention, check whether an ADR or other design record should be updated.
- Preserve license and copyright notices. Do not change licensing terms or remove attribution.
- Use clear, direct English for repository-facing code comments, commit messages, and documentation unless the surrounding file establishes another convention.

## 7. Git and collaboration

- Do not commit, push, open a pull request, publish a package, create a release, or change repository settings unless the user explicitly asks.
- Never rewrite shared Git history or force-push without explicit authorization.
- Keep changes scoped and review the final diff for accidental edits, secrets, generated files, and unrelated changes.
- Use concise commit messages that describe the change and its intent when a commit is requested.

## 8. Communication

Before making substantial changes, briefly state the approach and any important risks. Ask one focused question when a requirement is genuinely ambiguous or a consequential action needs authorization; otherwise proceed using the safest reasonable interpretation.

At completion, summarize:
1. What changed and why.
2. Important files affected.
3. Validation commands and their actual results.
4. Remaining risks, limitations, or follow-up work.

Distinguish verified facts from assumptions. Be concise, specific, and transparent about anything not checked.
