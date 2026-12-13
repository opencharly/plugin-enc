# AGENTS.md — plugin-enc

Standalone plugin repo for the `enc` capability (`verb:enc`). The plugin is a Go
module at `candy/plugin-enc/` (module path
`github.com/opencharly/plugin-enc/candy/plugin-enc`); the root `charly.yml`
declares `discover: candy`, so the repo is a project and
its candy is scanned, and in `plugin:` the plugins its documents use.

Canonical files:

- `candy/plugin-enc/charly.yml` — the `plugin-enc:` candy entity (`plugin:`
  block, `plan:` check).
- `candy/plugin-enc/enc.go` — the provider (`NewProvider()` + `NewMeta()`) and
  the gocryptfs mount/unmount/ensure/passwd mechanics.
- `candy/plugin-enc/schema/enc.cue` — the served declaration surface.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — user overview only; never agent guidance.

## Load these skills first (R0)

- `/charly-internals:plugin` — the plugin authoring reference: the `plugin:`
  block, the unified Provider model, the per-plugin CUE-schema contract,
  placement. Load before touching the provider or schema.
- `/charly-automation:enc` — the encrypted-volume (gocryptfs) semantics and the
  `charly config` surface that drives this verb.
- `/charly-internals:git-workflow` — before any git/PR action.

## Build / validate / test

- `go build ./...` in `candy/plugin-enc/` — compile the plugin module.
- `go test ./...` in `candy/plugin-enc/` — the plugin's Go tests
  (`schema_serve_test.go`, `schema_splice_test.go`).
- `charly box validate` at the repo root — the structural check (the candy +
  `plugin:` block, CUE schema).
- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo has **no**
  per-repo candy gate.

## Modify this repo

- Edit the `plugin-enc:` candy entity, the Go source, and `schema/enc.cue`
  **together**; the schema is the served declaration surface.
- This plugin is **compiled-in** (charly's in-core shim invokes `verb:enc`
  in-proc so the passphrase never crosses a socket); do not describe it as
  out-of-process-only.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge on
  PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
