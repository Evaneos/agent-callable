# Dev directives for `agent-callable`

`AGENTS.md` is a symlink to `CLAUDE.md`.

This file contains directives for **developing and maintaining** `agent-callable`.
For a runtime usage example in another project, see `SAMPLE_CLAUDE.md`.

## Tool purpose (context for design decisions)

- `agent-callable` is a **deny-by-default** command filter designed to be **pre-approvable** in an LLM agent's allowlist.
- Goal: reduce the surface of **accidental side effects** from an agent (push/PR/apply/destroy/etc.).
- This is a best-effort filter, not a security boundary. It offers no guarantee against intentional or creative bypass.
- Consequence for hardening: fix the confusions an LLM makes without intent (a real GraphQL query passed as `-f query=`, a pasted `@npm:` alias). Stop as soon as a bypass needs a deliberately contrived construction (a dangerous flag hidden inside a short-flag bundle, parse-options abuse): no innocent command looks like that.

## Policy principles (to follow in code)

- **Deny-by-default**: any new subcommand/flag starts **blocked** until explicitly classified as "OK".
- **Prefer false positives** (blocking too much) over false negatives (letting dangerous things through).
- **No shell**: never evaluate shell; execute the binary directly (reduces injection risk).
- **Non-interactive**:
  - neutralize `stdin` if TTY when relevant,
  - disable prompts (e.g. `GIT_TERMINAL_PROMPT=0`, `GH_PROMPT_DISABLED=1`),
  - avoid/neutralize pagers (e.g. `PAGER=cat` when useful).
- **LLM-friendly messages**: on block, return a **short** and **actionable** error (without requesting input).
- **Secrets**: block modes/flags that exfiltrate secrets (e.g. `kubectl get secrets -o yaml/json`, `pulumi --show-secrets`).
- **Persistent changes**: block commands that durably modify config (e.g. `helm repo add`, `gcloud config set`) unless explicitly decided.
- **Remote effects**: block remote/destructive operations (push, PR create/merge, apply/destroy, etc.).
- **Local "cache/artifact" writes**: usually OK if useful for investigation (e.g. `git fetch`, `docker pull`, `gh repo clone`), as long as it doesn't durably reconfigure the tool.

## Before writing or reviewing a tool filter

- Read the tool's official docs/`--help` output to know all flags, subcommands, and aliases. Don't rely on memory — CLIs have flags you don't expect.
- Keep the security model in mind: README.md § "What gets filtered" defines the three categories (remote effect / persistent config / local cache). Every decision must map to one.
- Don't forget universally harmless patterns: `--version`, `--help`, noop/dry-run flags. These are safe for any tool.

## Code organization

- Each tool is a `ToolSpec` in `internal/tools/<tool>/`.
- TOML-configured tools that write files must declare `write_target` (`"last"` or `"all"`) so destinations are checked against `writable_dirs`. See `internal/spec/configtool.go:checkWriteTarget`.
- Any allowlist change must be:
  - **tested** (table-driven unit tests),
  - **documented** in `README.md` (supported commands + philosophy/heuristics if needed).
- After any behavior change: check whether human docs (README.md, `help.txt`) and/or the LLM skill (`plugins/agent-callable/skills/configure/SKILL.md`) need updating.

## Git & PR conventions

- Rebase merge (fast-forward), no merge commits, no squash. Individual commits land on main as-is.
- Clean history: no fixup/revert commits in branches — amend or rebase before PR.
- [Conventional Commits](https://www.conventionalcommits.org/) with scope = tool or module (`defaults`, `engine`, `gcloud`, `spec`, …).
- Commit messages must be changelog-ready (_what_ and _why_).
- Rebase on `origin/main` before submitting the PR.

## Versioning & release

Single semver `v<major>.<minor>.<patch>` for both binary and plugin.
To release: merge the Release PR that release-please maintains on `main`. It bumps `plugin.json` and `marketplace.json`; never edit these versions by hand, nor push a `v*` tag.
The commit type decides the release: `feat` → minor, `fix`/`perf`/`revert` → patch, breaking (`!`) → minor while in 0.x. `build`, `ci`, `docs`, `chore` alone open no Release PR.
To release without any of these (e.g. rebuild for a Go stdlib fix), put a `Release-As: x.y.z` footer in a commit.
GoReleaser runs in CI, in the release-please workflow — do not run locally. If its job fails, use "Re-run failed jobs": "Re-run all jobs" skips the build and leaves the draft without archives.
`make build-all` and `make package` are for local dev only.

## Dev workflow

- **Go**: Go 1.27+ (see `go.mod`).
- **Local build**: `make build` or `make install`
- **Tests**: `make test`
- **Format / modules**: `make fmt`, `make tidy`
- **Distribution**: `make build-all`, `make package`, `make clean-all`
- **Claude Code plugin (dev)**: `make dev` points the plugin cache to the current directory (main or worktree) via `cplugins dev`
- **Claude Code plugin (repair)**: `make repair` fixes a broken cache (after a worktree is cleaned up) via `cplugins repair`
- **Info**: `make info` (version, plugin install status via `cplugins status`)
