# Freebuff Rust rewrite workspace

This workspace contains the Rust rewrite of the Freebuff CLI. The rewrite lives
in the `rs-freebuff/` submodule.

## Projects

| Path | Purpose |
| --- | --- |
| `rs-freebuff/` | Rust CLI rewrite. No JavaScript runtime. |
| `STATE.md` | Resume state: completed slices, checks, gaps, next steps. |
| `freebuff-src/freebuff/` | Local TypeScript reference snapshot. Not committed. |

Reference commit: `557551eebfd37cf835771e5cf392fe6c9bed65ed`.

## Progress dashboard

Updated: 2027-01-02 (slice 107)

| Measure | Current |
| --- | --- |
| Rust source files | 443 |
| Rust source lines | 155374 |
| Reference non-test TypeScript files | 1,580 |
| Reference non-test TypeScript lines | 318,510 |
| Rough line coverage | about 38% |
| Completed slices | 107 |

The line percentage is an estimate. Rust files do not map one-to-one to
reference files. The count includes embedded prompts and tests.

### Done

- Local tools: file tools, search, terminal, background commands, hooks.
- Prompt layer, compaction, step runner, agent loop, client tool bridge, MCP.
- Bundled base3, base2, and subagent templates.
- Model catalog, compiled model rows, presets, navigation, stores.
- Freebucks pools, pricing, meter, selection, session API and wire calls.
- Session response helpers, relaunch and crash recovery, premium reset time.
- Hours display, chat admission, session store, poll backoff.
- Instance owner, display formatters, streak line, wordmark.

### Remaining gaps

- Local `.agents` TypeScript agent loading needs a JavaScript runtime or a
  Rust-native replacement design.
- Native base2 `handleSteps` execution needs async step integration.
- Terminal UI, hooks, theme and keyboard layers, slash commands.
- Chat history and resume.
- Sponsored runs, analytics, ads, telemetry.
- Full session driver and remaining hook logic.

## Documentation

- `rs-freebuff/USAGE.md`: usage, modes, commands, and safety rules.
- `rs-freebuff/BUILD.md`: build, lint, and test commands.
- `rs-freebuff/README.md`: project overview and reference details.
- `STATE.md`: slice log and next steps.

## Safety rule

Do not run `rs-freebuff` or Freebuff. Running them against Freebuff services
is against the terms of service. Build, lint, and compile tests only.
