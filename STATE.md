# Resume state

Updated: 2026-12-30 (later)

## Goal
Rewrite the Freebuff CLI in Rust under `rs-freebuff/`. Use no other language
runtime. Keep full original capability. Do not add a minimal implementation.
Do not run `rs-freebuff` or Freebuff. Only build, lint, and compile tests.

## Repository state
- Workspace: `master` in sync with `origin/master`.
- Submodule `rs-freebuff`: `master` in sync with `origin/master`.
- Rust code size: 15,101 lines in `rs-freebuff/src/`.
- All tests are compiled with `cargo test --no-run`. No test is executed.

## Checks
Run from `rs-freebuff/`:

    cargo +nightly build
    cargo +nightly clippy --all-targets -- -D warnings
    cargo +nightly test --no-run

Use the toolbox for git push:

    TB="toolbox run -c fedora-toolbox-45 --"
    $TB git push -q origin master

Push `rs-freebuff` first. Then commit the submodule pointer in the workspace
root and push that too. End commit messages with the Codebuff footer.

## Done
- Local tool registry (`src/tools/`): tool definitions and input repair, plus
  `read_files`, `list_directory`, `glob`, `code_search`, `write_file`,
  `str_replace`, `apply_patch`, `run_terminal_command`, and
  `run_file_change_hooks`. Includes env-file policy, image reads, project
  ignore rules and walk, read windows and budgets, fuzzy replace with hints,
  Codex-style patch parser, ripgrep flags and output formatting, background
  command logs, and timeout handling.
- CLI argument handling and install, launcher, update, and login modules.
- URL handling, redirects, HTTP policy, checksums, downloads, archives.
- Config, metadata, release, crash, and deferred update modules.
- `doctor` checks: network, TLS, DNS, hosts, proxies, clock, PATH, Node,
  logs, processes, git, disk, memory, inotify, synced folders, Rosetta.
- `/import`: scan formats, fingerprints, local sinks, keyring secrets,
  account skill and instruction sync.
- `agent_stream`: chat-completions request, SSE decoder, event assembly,
  tool-call accumulation, turn result. This is the provider layer only.

## Next slices
1. `find_files` handler and the remaining tool handlers (web search, read_url,
   read_docs, spawn_agents, skills, set_output, write_todos, and the rest).
2. Full agent step loop and main prompt. Replace the launcher call in
   `main.rs` `run_agent`.
3. Local file context and project tree for the system prompt.
4. TUI and slash commands.
5. Session admission, model catalog and picker, MCP, hooks, skills,
   subagents, history and resume, telemetry and ads.

## Reference
Upstream TypeScript sources are in `freebuff-src/freebuff` (not committed).
Tool code: `packages/agent-runtime/src/tools/`, `sdk/src/tools/`,
`common/src/tools/params/tool/`. Loop: `packages/agent-runtime/src/`.
TUI: `cli/src/`.
