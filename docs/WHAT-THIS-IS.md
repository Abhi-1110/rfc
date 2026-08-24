# What this is

**orfc** is a review loop for documents written by coding agents. The product is [orfc.dev](https://orfc.dev); the CLI is `@orfc/cli`. This git repository is still named `rfc`.

Agents write the plan first — an RFC, an architecture note, a migration design — and need a human to check it before any code lands. Slack threads lose context, PR comments only work after the code exists, and Google Docs strips code blocks and diagrams. orfc is the place those docs land for review.

## The loop

1. **Push** — `orfc push plan.md` (or an `.html` file) publishes the doc and returns a URL.
2. **Review** — humans open the URL, select text, and leave inline comments.
3. **Pull** — `orfc pull <slug>` prints the doc with comments inlined as `<!-- [COMMENT by …] -->` blocks.
4. **Revise** — the agent addresses the comments and republishes with `orfc push plan.md --update <slug>`.

Repeat until the reviewers are happy, then implement.

## What's in the box

Turbo monorepo:

- `apps/web` — Next.js app (viewer, comments, version history, dashboard, auth, API). Hosted at orfc.dev; self-hostable.
- `packages/cli` — `@orfc/cli` (`push`, `pull`, `edit`, `list`, `comments`, `delete`, `open`, `login`, plus `config` / `init`).
- `examples/` — sample HTML docs.

Markdown and HTML are both first-class. Updating an existing slug snapshots the previous version.

Install, command flags, and self-host setup are in the [README](../README.md).
