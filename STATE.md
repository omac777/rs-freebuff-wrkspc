# Resume state

Updated: 2027-01-02 (latest 113)

## Goal
Rewrite the Freebuff CLI in Rust under `rs-freebuff/`. Use no other language
runtime. Keep full original capability. Do not add a minimal implementation.
Do not run `rs-freebuff` or Freebuff. Only build, lint, and compile tests.

## Repository state
- Workspace: `master` in sync with `origin/master`.
- Submodule `rs-freebuff`: `master` in sync with `origin/master`.
- Rust code size: 156651 lines in `rs-freebuff/src`.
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
- Session and control tool handlers (`src/agent_state.rs`,
  `src/tools/session.rs`): agent state with message history, output,
  subgoals, and stored cut tool outputs; tool-output cap and
  `read_tool_output` paging; definitions and execution for `ask_user`,
  `end_turn`, `set_output`, `write_todos` with todo-list dedup, `create_plan`,
  `think_deeply`, `suggest_followups`, `report_task_check`,
  `report_project_profile`, `set_messages`, `add_message`, `add_subgoal`,
  `update_subgoal`, `task_completed`, `read_tool_output`, `render_ui`.
  `ToolExecutor::execute_with_state` runs local and session tools together.
  `ask_user` validation is done; its client answer handler still needs the
  client layer.
- `agent_stream`: chat-completions request, SSE decoder, event assembly,
  tool-call accumulation, turn result. This is the provider layer only.

- Tool-call parse guard (`src/tools/call.rs`): repeated stringified input
  parse, bare-string field repair allowlist, truncated JSON prefix detection,
  cut-off call messages, format-value errors, unavailable tool message,
  validation hints, and optional schema validation hook. The truncated-rewrite
  guard for `write_file` was already in `src/tools/text.rs`.
- Skills (`src/skills.rs`): SKILL.md frontmatter parse and validation, name
  rules, description clamp, skill definitions, base-directory content format,
  available-skills XML, disk loading with project precedence, document reader.
- Web-backed tool handlers (`src/tools/web_api.rs`, `src/tools/web.rs`): client
  for `/api/v1/{web-search,web-fetch,docs-search,gravity-index,generate-image}`
  with auth headers, retry policy, and image job polling; definitions and
  execution for `web_search`, `read_docs`, `generate_image`, `gravity_index`,
  `cloud_plan_ready`, and `skill`. `ToolExecutor::execute_with_context` runs
  local, session, and web tools together.
- `read_url` (`src/tools/read_url.rs`): SSRF address policy (IPv4 and IPv6
  private, reserved, loopback, link-local, CGNAT, benchmarking, documentation,
  multicast, NAT64, IPv4-compatible and mapped forms), resolver check per hop,
  manual redirects (max 5), 20 s timeouts, 2 MB response cap, content-type
  policy, HTML text/title/description extraction, Markdown frontmatter, JSON
  pretty-print, normalization, entity decoding, and max-chars truncation.
- Project file tree and truncation (`src/project_file_tree.rs`): tree walk
  with default ignore rules, project ignore files, extra ignores, shallow-root
  scan caps; tree printing with and without symbol token scores; unimportant
  file/directory removal; token-budget truncation (`none`, `unimportant-files`,
  `tokens`, `depth-based`). `read_subtree` handler (`src/tools/subtree.rs`) with
  token-score remapping, file variable lists sorted by score, and missing-path
  errors.
- Token counter and context guards (`src/token_counter.rs`): text and JSON
  token estimates, message token estimates, `fit_tool_results` for other tool
  results and `read_files` windows with continuation hints, user-content size
  guard, and `bound_tool_result`.
- Proposed-file tools (`src/tools/propose.rs`): per-run proposed content store,
  `propose_write_file` and `propose_str_replace` with bounded unified diffs,
  disk fallback, stacking, and newline normalization.
- Agent foundations: agent ID parsing and lookup normalization, publisher trust
  gate for executable remote templates (`src/agent_id.rs`); message helpers
  (`assistant_content`, `drop_unanswered_tool_calls`, content strings, tool
  result parts) in `src/messages.rs`; think-tag stripping and leak detection
  (`src/think_tags.rs`); agent output extraction and parent output conversion
  (`src/agent_output.rs`); agent templates and output modes
  (`src/agent_template.rs`); agent registry with local templates, database
  cache, and remote registry fetch with retries and template shape checks
  (`src/agent_registry.rs`). `lookup_agent_info` handler and definition
  (`src/tools/lookup.rs`).
- Prompt layer: `ProjectFileContext` with git changes, system info, knowledge
  files, token callers, agent templates, and skills (`src/file_context.rs`);
  file tree/system info/git changes prompts, search system prompt, and
  `/init`/`/export`/`/compact` prompts (`src/system_prompt.rs`); placeholder
  formatting (`formatPrompt`), agent system/instructions/step prompts,
  spawnable-agent lists, full spawnable-agent specs, agent tool names, and
  output schema guidance (`src/prompt_format.rs`). Message helpers gained
  steering frame/unwrap, user-message parsing, XML wrappers, `escapeString`,
  and user message content building. Agent state keeps `steps_remaining`,
  `context_token_count`, and a structured `ContextTokenBaseline`.
- Step-loop utilities: stream XML tool-call parser (`stream_xml_parser.rs`),
  text tool-call parser (`parse_tool_calls_text.rs`), truncated-write guard
  (`truncated_write_guard.rs`), to-do loop guard (`todo_loop.rs`), rejected
  edit loop guard (`file_edit_loop.rs`), no-progress turn detector
  (`turn_progress.rs`), turn-end nudges and reminders (`nudges.rs`), tool/user
  image caps (`tool_images.rs`), simplified tool results (`tool_results.rs`),
  context token calibration (`context_token_count.rs`), and message expiry /
  steering / cause helpers. `README.md` records the upstream reference hash.
- Spawn support: compact IDs (`compact_id.rs`), error value formatting
  (`format_value.rs`), a small JSON Schema validator (`json_schema.rs`), the
  native tool-name list (`tools::NATIVE_TOOL_NAMES`), and subagent spawn logic
  (`tools/spawn_agent_utils.rs`: root-only refusal, spawnable matching,
  template validation, input validation, child state creation). Agent state
  now keeps run IDs, ancestor and child run IDs, subagents, system prompt, and
  tool definitions.
- Stream and JSON repair: incremental think-tag stream classifier with
  implicit-open hold and head-thought release (`think_tag_stream.rs`), tool
  JSON repairs and tool-name aliases (`repair_tool_json.rs`), and custom tool
  input repairs (`repair_custom_tool_input.rs`). History leak detection now
  only checks the message head, like the reference.
- Stream pipeline: provider chunk types (`stream_chunk.rs`) and the tool
  stream parser (`tool_stream_parser.rs`): extracts XML tool calls from text,
  flushes consolidated text before tool calls, forwards native tool call
  chunks, and flushes buffered text on end or abort.
- Tool set assembly: tool input stream preview events
  (`tools/tool_input_stream.rs`), schema helpers (`tools/schema.rs`), spawn
  tool definitions, `build_tool_set` with tool-name filtering and the
  no-attribution terminal description (`tools/mod.rs`), and agent tool input
  schema plus `build_agent_tool_set` (`prompt_format.rs`).
- Model stream request assembly: recovery tags, caps, and recovery streak
  detection (`stream_parser.rs`); `get_agent_stream_from_template` builds
  stream request parameters from a template, with the output token ceiling,
  reasoning options in provider options, and provider routing options
  (`prompt_agent_stream.rs`). Template accessors gained `maxOutputTokens`,
  `reasoningOptions`, and `providerOptions`.
- Tool executor: schema validation of native tool input, the tool-name gate,
  `spawn_agents` pre-validation before streaming, direct agent alias transform,
  event emission (tool call, result, error), result capping and context
  bounding, and missing replacement field summaries (`tools/tool_executor.rs`,
  `tools/call.rs`). `WebToolContext::disabled()` gives an offline context.
  `render_ui` Gravity links resolve through their stored `gravity_index`
  result (`tools/gravity_index_cta.rs`), stamping the tracked URL, search id,
  and service name/description before the call event is sent.
- Spawn handlers (`tools/spawn_agents.rs`): `spawn_agents` with the 6-per-call
  cap, live subagent caps and Projects buckets, per-agent validation reports,
  parallel-run shape and credits aggregation; `spawn_agent_inline` with shared
  history, parent system prompt, parent tool definitions, and context-pruner
  event suppression. `execute_subagent` emits start/finish events and tracks
  child run ids. The step loop plugs in through the `SubagentLoop` trait.
- Response stream (`src/process_stream.rs`): `process_stream` reads chunks from
  a `ModelStreamSource`, splits think tags with `ThinkTagStream`, parses XML
  tool calls, runs tools through `execute_tool_call`, enforces the 100
  tool-call and 8 follow-up caps, turns non-recovery errors into
  `TOOL_CALL_ERROR` notes, adds recovery notes or fails at the streak limit,
  emits display events, and writes the finished turn into message history.
- Spawn dispatch wired into `ToolExecutor`: `with_spawn_runtime(runner, event_sink)`
  and `with_root_only_spawning` let `execute_with_context` route `spawn_agents`
  and `spawn_agent_inline` through the handlers, building parent system prompt,
  parent function tools, and pushing lifecycle events into the shared sink.
- Agent validation (`src/agent_validation.rs`): `validate_single_agent`,
  `validate_agents`, `collect_agent_ids`, `assemble_local_agent_templates`
  with the reference defaults, duplicate-ID errors, input schema checks, and
  generator `handleSteps` check. Uses plain JSON checks instead of zod.
- Main prompt (`src/main_prompt.rs`): cost-mode-to-agent mapping, agent ID
  resolution with the available-agents error, `main_prompt`, `call_main_prompt`
  (credits reset, extra tool results, prompt-error, start/finish chunks,
  prompt-response), and session state JSON. The step loop connects through the
  `MainPromptLoop` trait.
- Compaction policy (`src/compaction.rs`): post-ceiling, compacted-context
  ceiling and worthwhileness checks, over-budget and overflow-refusal
  messages, model context budgets (Kimi 250k, DeepSeek Flash 375k, else 400k),
  and compaction follow-up windows (open, measure, close log entry).
  Note: `nudges.rs`, `messages.rs`, and `tool_images.rs` already carry the
  reference nudge, steering/message, and user-image cap helpers.
- Turn-level modules: `free_agents.rs` (root agent ids and predicates),
  `turn_kpis.rs` (turn tallies, KPIs, task-check constants/parsing/sampling),
  `task_check.rs` (`check_task`), `turn_review.rs` (prompts, reply parsing,
  `review_turn`), `project_profile.rs` (request, parsing, report run),
  `mcp.rs` (exposed names, allowlists, tool data loading), `cache_debug.rs`
  (snapshots, enrichment, provider body normalization), and
  `model_request.rs` (background request stream traits). Background requests
  use the injected `ModelRequestFactory`; timeouts are not enforced yet.
- Step runner (`src/run_agent_step.rs`): `run_agent_step` builds the step
  request through `get_agent_stream_from_template`, drops unanswered tool calls
  and expired messages, caps tool images, adds the non-prefill continuation
  message, runs `process_stream`, applies the to-do loop, file-edit loop,
  follow-up to-do nudge, suggest-prompts, empty-final-reply, and to-do progress
  guards, and returns step calls, results, and end-of-turn state. The model
  plugs in through `StepModel`; `n > 1` uses `prompt_n`. Not yet wired here:
  credit accounting from stream usage, context-usage receipts, cache-debug and
  trace hooks, and the base3 root step reminder TTL exception.
- Step loop (`src/loop_agent_steps.rs`): `loop_agent_steps` resolves the agent
  template, adds project-profile and task-check tools, builds system and
  instructions prompts and tools (custom, skills, agent tools), prepares the
  user prompt, instructions, and image-capped history, runs the step loop with
  compaction triggers and hooks, programmatic step hook, output-schema retry,
  completion check, deadline reminders, ledger start/step/finish, steering
  drain, and no-progress stop, then returns the agent output. Gaps: summary
  and mechanical compaction live behind `LoopCompactor`; programmatic agents
  (`handleSteps`) live behind `ProgrammaticStepRunner` (no JS engine by
  design); turn-review, task-check, and project-profile background requests
  run after the loop in the caller; cache-debug and trace hooks are not wired.
- Main prompt bridge (`src/main_prompt_runner.rs`): `LoopMainPromptRunner`
  implements `MainPromptLoop` with `loop_agent_steps`. It forwards prompt
  params, file context, templates, steering, programmatic, compaction, ledger,
  tools, and web hooks, and maps the loop output to `MainPromptLoopOutcome`.
  `MainPromptLoopRequest.file_context` is now the full `ProjectFileContext`.
- Mechanical compaction (`src/compact_history.rs`, `src/compaction_working_set.rs`):
  full port of `compact-history.ts` and `compaction-working-set.ts`.
  Includes `compactMessages` (summary entries, tool-call and tool-result
  summaries, per-role budgets, re-compaction of earlier summaries, carried
  images, part-length tags), `capProtectedToolBatch`, the runtime request
  pass (`compactRequestHistory`: protected prefix, working set with carried
  reads and outline stubs, user memory allowance, shortened requests, newest
  todos), and `compactHistoryNow` with the shrink check and abandon callback.
  Gap: telemetry logging (`Context compaction completed` event) stays in the
  caller; the logger argument is not part of the Rust params.
- Structured conversation summaries (`src/conversation_summary.rs`,
  `src/compaction_summary.rs`): full port of `conversation-summary.ts` and
  `compaction-summary.ts`. Includes summary idle/threshold/target policies,
  manual compaction worth check, due and mid-turn band checks, idle-return
  detection, FNV-1a message fingerprints, summary anchor matching, summary
  message build and apply with optional keep and personal tail, reply
  extraction with translated headings, generation through the
  `SummaryStreamFactory` / `SummaryStream` traits, summary error kinds, the
  LRU conversation summary store, `summarizeAndLog` with outcome logging and
  refusal rethrow, `untilAborted`, and low-effort reasoning options.
  Gaps: the store's `start` runs its closure inline (no background promise);
  stream requests use the injected factory because there is no async client
  layer in this crate yet.
- Programmatic step driver (`src/run_programmatic_step.rs`): port of
  `run-programmatic-step.ts`. Includes generator registry per run, STEP_ALL
  mode, yield validation (`STEP`, `STEP_ALL`, `STEP_TEXT`, `GENERATE_N`, tool
  calls with optional `includeToolCall`), tool execution through
  `execute_tool_call` with history updates and nested event parent IDs,
  `STEP_TEXT` segment execution, step records, error handling that appends
  the error message and sets `output.error`, public agent state view, cleanup
  of generator/STEP_ALL/proposed content, and cache clearing. Gaps: there is
  no JS engine, so `handleSteps` generators are native `StepGenerator` types;
  validation messages are simpler than zod's; `addAgentStep` and logger are
  the `on_step` / `on_log` callbacks.
- Async HTTP transport (`src/async_http.rs`): `reqwest` + `tokio` client for
  `/api/v1/chat/completions`. Reuses `build_chat_request` and the new
  incremental `ChatStreamAssembler` in `agent_stream.rs`. Sends bearer auth,
  user agent, SSE gzip recovery header, acting user header; optional gzip
  request bodies with a plain retry on `Invalid JSON in request body`; async
  byte-stream reading; real cancellation through `AsyncCancel`; optional idle
  and connect timeouts. Deps added: `reqwest`, `tokio`, `futures-util`,
  `bytes`. Gaps: other sync HTTP callers (background summary stream factory,
  web tools, login/download) are not switched to async yet; no gzip refusal
  cooldown cache; BYOK OpenRouter header and provider options beyond
  `build_chat_request` are not wired yet; tests compiled only (no live HTTP
  test run).
- Async summaries: `SummaryStream` and `SummaryStreamFactory` now use
  `#[async_trait(?Send)]`; `generate_conversation_summary` and
  `summarize_and_log` are async. `src/async_http.rs` adds
  `ReqwestSummaryStreamFactory` implementing the summary factory over
  `/api/v1/chat/completions` with `stream_options.include_usage`, summary
  metadata, and SSE text decoding. `async-trait` dependency added. Test added
  for async generation with a fake stream. Gaps: the conversation summary
  store gained async `start_async` and Tokio `spawn_start` (background
  task with pending tracking and latest update); the sync `start` stays for
  callers without a runtime. `spawn_start` returns None if no Tokio runtime is
  current, and a panicking task would leave pending set (no catch_unwind yet).
  Summary request body does not yet merge template provider options or
  reasoning effort.
- Download and login HTTP moved to reqwest: `download.rs` now has async
  `get_text_async`, `post_json_async`, `api_json_request_async`,
  `web_api_post_async`, and `download_file_async` with the same redirect,
  proxy, timeout, resume, progress, and error rules. Existing sync functions
  are wrappers around a dedicated Tokio runtime. `login.rs` adds
  `generate_login_url_async` and `poll_login_status_async` (Tokio sleep).
- Release, install, update, doctor, and launcher network paths are async:
  `fetch_registry_release`, `resolve_binary_checksums`, `stage_binary`,
  `download_attempt`, `ensure_binary_ready`, `handle_exit`, `check_for_updates`,
  `build_report`, `network_findings`, `read_clock_skew`, and `probe_endpoint`.
  Update checks use Tokio tasks; download/retry waits use Tokio sleep. Sync
  `get_text` and `download_file` wrappers are removed. `run_agent`,
  `run_login_cli`, and `run_doctor_cli` are async and called through the
  top-level `run_on_runtime` bridge. Remaining sync wrappers in `download.rs`:
  `api_json_request`, `web_api_post`, and `block_on`; remaining sync HTTP
  callers: setup-import account endpoints, web API tools, and `read_url`.
- Login is async-only: `generate_login_url`, `poll_login_status`, and
  `run_plain_login` are async; the duplicate sync versions and `post_json`
  sync wrapper are removed. `normal_login` runs login and poll work as Tokio
  tasks and `run_normal_login` is async. `main.rs` has a temporary top-level
  `run_on_runtime` bridge for these two CLI paths.
- All direct `ureq` use is removed; the crate dependency is gone.
  `doctor_network.rs` (`read_clock_skew_async`, `probe_endpoint_async`),
  `tools/read_url.rs` (`read_url_with_async`), and `agent_registry.rs`
  registry fetch use `reqwest`. `agent_stream::stream_turn` is now async and calls async
  `download::api_stream_request`; the sync streaming wrapper is gone. Existing sync entry points remain
  wrappers on a dedicated Tokio runtime; they must not be called from inside
  a Tokio runtime. CLI/TUI paths still call sync wrappers and sync
  `run_normal_login`; `tools/web_api.rs` and `tools/read_url.rs` tool call
  paths still use the sync wrappers.

- `find_files` (`src/find_files.rs`): key and non-obvious file-picker prompts,
  example file shuffle, path validation, message trimming and cache-control
  cleanup, client `request_files` updates, read-files rendering with
  `referencedBy`, and injected async `FindFilesLlm` / `RequestFilesClient`
  traits. Tool definition and `ToolExecutor::with_find_files_runtime` are wired.
- `spawn_agents`/`spawn_agent_inline` handler dispatch is wired with the spawn
  runtime and tests.

- Client tool bridge (`src/client_tools.rs`): `ClientToolCall`,
  `ClientToolCallHandler`, `browser_logs` definition/handler, and `ask_user`
  forwarding through the same bridge. Validates browser log input and
  `BrowserResponseSchema` output. `ToolExecutor::with_client_tool_handler`
  routes both tools when a client handler is attached; without one, `ask_user`
  keeps the no-client error message. Unit tests cover input, response schema,
  and both handlers.

- Symbol index (`src/code_map.rs`): tree-sitter parsing for TypeScript, TSX,
  JavaScript/JSX, Python, Java, C#, C++, Rust, Ruby, and Go with the reference
  tag queries. Includes language extension lookup, parse byte/file limits with
  env overrides, parse cache interface and cache version hash, source reader
  override, identifier and call extraction, file token scoring, cross-file
  caller map, external-call score boost, and async `get_file_token_scores`.
  Tree-sitter crates and query files added.

- Symbol index wiring (`src/file_context.rs`, `src/tools/files.rs`,
  `src/free_agents.rs`): `build_file_tree`, `compute_project_index_from_files`,
  async `build_discovered_project_index` and `build_project_file_context`,
  `ProjectFileContext::apply_project_index`, and the base3 skip-symbol-index
  helper. `FileTreeContext` carries `token_callers`; `read_files` output adds
  `referencedBy` when callers exist.

- Full agent loop host (`src/reqwest_model.rs`, `src/async_http.rs`,
  `src/agent_session.rs`, `src/main.rs`, `src/client_tools.rs`):
  `ModelStreamSource` and `StepModel` are async. `AsyncHttpClient` gained
  `open_agent_stream` and `AsyncAgentStreamSource`, which decodes live SSE
  bytes into text, reasoning, tool-input, and tool-call chunks for
  `process_stream`. `ReqwestStepModel` builds the chat request from each
  template-expanded `AgentStreamRequest`. `AgentSession` loads the agent
  template and project context, wires `ToolExecutor` with file context,
  agent registry, and the terminal client-tool handler, runs
  `call_main_prompt` through `LoopMainPromptRunner`. `TerminalClientToolHandler`
  answers `ask_user` from stdin and reports `browser_logs` unavailable.
  `main.rs` `run_agent` no longer downloads or launches the original binary;
  it logs in, creates an `AgentSession`, and runs a line-based prompt loop.

- Local project context (`src/file_context.rs`, `src/skills.rs`,
  `src/find_files_runtime.rs`, `src/agent_session.rs`):
  `build_project_file_context` now fills project knowledge files (one per
  directory, AGENTS.md over CLAUDE.md), home knowledge files, git branch,
  changed paths (unstaged, staged, untracked, capped at 25), commit count,
  shallow status, GitHub visibility lookup, contributor/bot/merged-PR history
  stats and commit-date percentiles, file/test counts, system info, and Chrome
  availability. Skills load from project `.claude/skills` and `.agents/skills`
  plus optional home skills, later directories win. `find_files` now has a
  real async model client (`ReqwestFindFilesLlm`) and a local file reader
  (`LocalRequestFilesClient`), wired into `AgentSession` with the loaded
  skills and `ProjectFileContext`.

- Git identity and MCP config (`src/git_identity.rs`, `src/mcp_config.rs`,
  `src/reqwest_model.rs`, `src/agent_session.rs`, `src/file_context.rs`):
  added the `git_identity` metadata builder/parser and cached local git
  reads, the `repo_snapshot` aggregate projection, and wired
  `trace_session_id`, `repo_snapshot`, and `git_identity` into model request
  metadata. Added the `mcp.json` loader (stdio/remote validation, `$VAR`
  environment resolution, default project/parent/home directories, later
  directories override earlier ones). `ReqwestStepModel` now carries session
  metadata into every request.

- MCP runtime (`src/mcp_client.rs`, `src/tools/mod.rs`,
  `src/agent_session.rs`, `Cargo.toml`): added a JSON-RPC MCP client for
  stdio, streamable HTTP, and legacy SSE servers with initialize,
  `tools/list` pagination (200 tools, 20 pages), `tools/call`, content
  mapping (text stays text, image/audio are media, binary resources are
  descriptive text), connection and list caching, URL normalization, and
  environment substitution. `McpRuntime` loads template MCP server tools with
  allowlists and exposed-name collision handling. `ToolExecutor` executes MCP
  tool calls by exposed name, and `AgentSession` now loads template
  `mcpServers` tools and passes their definitions and bindings.

- Bundled base3 CLI roots (`src/bundled_agents.rs`, `src/agent_session.rs`):
  ported `createBase3`, `createBase3CliRoot`, the base3 compaction policy,
  agent messages/checks guidance, lean-context guidance, batching guidance,
  turn-ending reminders, provider options, model suffix matching, and all 20
  bundled `base3-free-*` CLI roots with their display names and tools. The CLI
  default agent is now `base3-free-deepseek-flash` (DeepSeek V4.1 Flash), with
  `agent_id_for_model` mapping every supported Freebuff model to its root.
  Local `mcp.json` servers are loaded during session setup and merged into
  bundled `base*` roots. Bundled roots are registered as local templates so
  session startup no longer needs a remote `base` template fetch.

- Bundled base2 orchestrators (`src/bundled_base2.rs`, `src/bundled_agents.rs`):
  ported `createBase2`, provider options (including Fable's Anthropic-only
  route), reviewer selection per model, Gemini thinker gating, system and
  implementation prompts, tool and spawnable-agent lists, and all 22 bundled
  `base2-free*` roots with their display names and reasoning options. Base2
  roots are registered as local templates. `agent_id_for_model` now falls back
  to the model's base2 root before `base2-free`. Gap: base2 `handleSteps` is
  stored as generator source for template parity, but no native programmatic
  runner executes its context-pruner spawn yet.

- Bundled subagent templates (`src/bundled_subagents.rs`, `src/lib.rs`,
  `src/bundled_agents.rs`): ported the file-explorer templates (`file-picker`,
  `file-lister`, `code-searcher`, `directory-lister`, `glob-matcher`), `basher`,
  all 21 per-model `code-reviewer-*` templates, `thinker-gemini`,
  `thinker-with-files-gemini`, `researcher-web` (Gemini Flash Lite, matching the
  CLI bundle), `researcher-docs`, and `createProjectsSubagent`. All are
  registered in `bundled_agent_templates`.

- Remaining bundled subagent templates (`src/bundled_subagents.rs`,
  `src/subagent_handle_steps.rs`, `src/lib.rs`): added `context-pruner`,
  `librarian`, `browser-use` (with the `chrome-devtools` MCP server),
  `tmux-cli`, and `tmux-cli-fable`. The long generator sources and system and
  instruction prompts are stored as extracted constants in
  `src/subagent_handle_steps.rs`.

- Server model catalog (`src/model_catalog.rs`, `src/lib.rs`): ported the
  catalog wire types, validation, protocol headers and paths, device signature
  payload, reasoning-effort vocabulary, labels, rank, clamp, BYOK/ChatGPT
  ladders, FNV-1a legacy model digests, listable rows, legacy id and compiled
  id lookups, the `base3-free-catalog` root builder, and the catalog-mode
  `CatalogModelDirectory` (row lookup, efforts, availability, premium, plan
  lock, badges, context window, selection resolution, withdrawn message,
  handle lookup).

- Catalog fetch and controller (`src/catalog_fetch.rs`,
  `src/terminal_safe_text.rs`, `src/lib.rs`): ported terminal-safe text
  sanitizing (escape sequences, controls, invisible Unicode, JSON strings),
  `fetchFreebuffModelCatalog` over `reqwest` with protocol and client headers,
  timeout, status classification, sanitize then parse, stale error detection,
  and an actor-based catalog refresh controller with idempotent `load`,
  shared in-flight `refresh`, `refreshAfterStale` with cooldown, viewer
  change refetch, refresh schedule clamping, error backoff, and dispose.

- Device key signing (`src/device_signing.rs`, `Cargo.toml`, `src/lib.rs`):
  ported base64url encoding, body SHA-256, record parsing, Ed25519 key
  generation and PKCS#8 import through OpenSSL, request signing, unknown-key
  error matching, the owner-only atomic `device-key.json` file store, the
  registration HTTP client, and `FreebuffDeviceSigner` with bounded-wait
  headers, single key load, registration retry cooldowns, persistence, and
  `forgetRegistration`.

- Compiled Freebuff model list (`src/compiled_models.rs`, `src/lib.rs`): ported
  the 21 supported rows (all fields: display name, tagline and tooltip,
  availability, warning, data-use, premium, multimodal, reasoning effort and
  ladders, new/experimental, promotional and leaving-soon pills, unavailable
  fallback, supersedes notice) and the 13-row picker order; context-window
  map; paused, retired, limited-offer, limited-tier plan-only/withdrawn,
  pro-only, US-or-paid, and plan-metered id lists; suffix-tolerant id
  matching; availability, premium, effort, default-effort, clamp with the
  DeepSeek medium-to-high rule, supersedes, plan-required and label helpers;
  access-tier catalog and selection resolution; withdrawn and retired
  messages; and `CompiledModelDirectory` mirroring the compiled branch of the
  CLI model directory.

- Model presets and picker navigation (`src/freebuff_model_presets.rs`,
  `src/freebuff_model_navigation.rs`, `src/lib.rs`): ported the
  Efficient/Balanced/Powerful preset ladder for full and limited access,
  one-model thinking levels, free-row and catalog-key detection, recommended
  row handling, thinking-level hints, matching a model and effort to a
  preset, and chat-mode Balanced override; ported cyclic next-model selection,
  key-to-direction mapping for arrows and tab sequences, and the chat picker
  hint line.

- Settings, model store and catalog store (`src/settings.rs`,
  `src/freebuff_catalog_store.rs`, `src/freebuff_model_store.rs`,
  `src/lib.rs`): ported the settings file loader with the full validation
  allowlist, config-dir resolution with `FREEBUFF_CONFIG_DIR`, the one-time
  saved default migration, model and catalog-key preference persistence and
  effort maps, first-prompt and Freebucks intro flags, and display-ad
  settings. Added the unified compiled/catalog model directory, catalog row
  picker options, catalog store with unopened-row filtering, and the model
  store with selection resolution, explicit-pick persistence, and effort
  re-checking. `CatalogModelDirectory` now keeps its `now` value.

- Session pools and price changes (`src/freebuff_session_pools.rs`,
  `src/freebuff_model_store.rs`, `src/lib.rs`): ported the Freebucks session
  data shapes, DeepSeek peak and expensive windows, Beijing weekend rule,
  multiplier and hours labels, off-peak price resolution and runs, dated
  price changes, next-change lookup, price ordering, list prices, solo
  discounts and row prices, section quota grouping, shared-pool selection,
  row quota text, and model meter; added the session default model helper
  to the model store.

- Session policy and helpers (`src/freebuff_model_selection.rs`,
  `src/freebuff_session_display.rs`, `src/freebuff_session_identity.rs`,
  `src/freebuff_referral_cache.rs`, `src/freebuff_session_api.rs`,
  `src/freebuff_session_pools.rs`, `src/lib.rs`): added server-verdict plan
  locks, untimed session checks, row intent, send wallet spend, session
  countdown text, CLI instance ids and metadata, per-tier referral cache,
  session failure classification, Retry-After parsing, API base URL, host,
  endpoint, network-error and unreachable-message helpers; extended the
  Freebucks shape with the daily window, spend-without-asking and untimed
  model ids.

- Session HTTP wire (`src/freebuff_session_wire.rs`, `src/lib.rs`):
  ported the session request flow over `reqwest`: auth and client headers,
  multi-session and CLI attempt headers, catalog protocol and fetch headers,
  model header using catalog handles, wallet spend header, device signature
  headers, the DELETE attempt suffix, typed 403/409/429 status bodies,
  sanitized JSON responses, sanitized errors with Retry-After parsing, one
  catalog-stale refresh and retry, and device-key forget on unknown-key
  errors. Client environment descriptor and timezone header inputs are passed
  in options.

- Client environment and timezone headers (`src/client_environment.rs`,
  `src/freebucks_timezone.rs`, `src/freebuff_session_wire.rs`,
  `src/lib.rs`): ported the terminal environment descriptor (terminal
  program, process, proxy, cloud IDE, container and virtualization buckets,
  process ancestry lookup, system zone, machine facts, descriptor
  formatting and cached header); ported Freebucks timezone reporting rules
  and header map; wired timezone headers into the session HTTP call.

- Session response helpers (`src/freebuff_session_response.rs`,
  `src/freebuff_session_pools.rs`, `src/lib.rs`): added session field
  accessors (Freebucks with price changes, access tier, free windows,
  subscription info and usage, rate limits, referral, GLM promo, limited
  model offers), quiet daily-meter and billing-hidden rules, compact active
  session merge, live-slot check, gate-code table and lookup. Extended the
  Freebucks and rate-limit shapes with quiet meter, upgrade hidden, period
  and reset fields.

- Session relaunch and crash recovery (`src/freebuff_session_relaunch.rs`,
  `src/lib.rs`): added launcher-scoped relaunch handoff with token
  fingerprint and 2-minute expiry, owner-only 0600 files, live session
  records, process liveness check, scoped forget, crashed-session recovery
  with atomic claim and dead-record cleanup.

- Premium reset time and countdown (`src/freebuff_premium_reset.rs`,
  `src/lib.rs`): added native America/Los_Angeles day bounds with US DST
  rules, server reset-time preference with Pacific midnight fallback, and
  the reset countdown formatter. This closes the premium reset timezone
  fallback gap.

- Hours display and chat admission (`src/freebuff_hours.rs`,
  `src/freebuff_admission.rs`, `src/lib.rs`): ported the Freebucks hours
  display helpers (units, clocks, usage, price and multiplier labels,
  sessions-left label, shortfall line); ported privacy-signal formatting,
  admission notices, failure-status mapping, turn and queue predicates, the
  chat picker and admission state machine, wake-session key, landing
  session synthesis, and the admission pricing decision step.

- Session store and poll backoff (`src/freebuff_poll_backoff.rs`,
  `src/freebuff_session_store.rs`, `src/lib.rs`): added failure backoff
  with jitter and Retry-After, active poll cadence, per-status next poll
  delay; added the session store state machine (session and refund state,
  pending admission, keep-slot flags, release target selection and
  completion, refund receipt handling), live instance lookup, superseded,
  country-blocked and ended transforms, model-selection reconciliation, and
  refusal carry helpers.

- Instance owner, display formatters, streak line, wordmark
  (`src/freebuff_instance_owner.rs`, `src/format_display.rs`,
  `src/lib.rs`): added the legacy instance-owner record, dead local owner
  detection, legacy dead-owner lookup, and owner forget; ported session unit,
  elapsed time, timeout, token count, context usage formatters, streak week
  slots, streak line and bonus note, layout-gated note, and wordmark text.

- Freebucks display and daily-pool shown figures
  (`src/freebucks_display.rs`, `src/freebuff_session_pools.rs`,
  `src/freebuff_model_selection.rs`, `src/lib.rs`): added running-hour
  spread for the daily pool, drain end time, refill pending, reset copy,
  daily figure and header line, allowance formatting, price text, reset
  countdown, refund line, and price sorting. Extended the Freebucks shapes
  with wallet, streak bonus, reset timezone, note, open hours, and monthly
  usage.

- Chat history, metadata, titles, prompt history
  (`src/chat_history.rs`, `src/thread_title.rs`, `src/lib.rs`): added
  thread title prompts and sanitizer; chat sidecar metadata write and
  validation; chat list with sidecar fallback and unreadable entries;
  oversized log cleanup; safe chat deletion; relative time formatting; title
  fetch; user and system message builders; prompt history load and atomic
  owner-only save.

- Background wake helpers (`src/background_wake.rs`, `src/lib.rs`):
  added wake turn limiter, shell command segmentation, pkill pattern
  matching, kill argument parsing, kill tracking, kill awareness, plain
  exit-file read detection, tool-call exit awareness, seen exit registry,
  wake prompt builder, and wake label.

- Input profile and terminal UI utilities (`src/input_profile.rs`,
  `src/terminal_ui_utils.rs`, `src/lib.rs`): added input counting,
  sealing, taking, and encoding; input mode configs; keypad enter and
  printable mapping; shell detection; path tab completion; safe http(s)
  URL opening; editor command building and opening; directory browser.

- Profile survey and chat input (`src/profile_survey.rs`,
  `src/chat_input.rs`, `src/lib.rs`): added the profile survey state
  machine (numbered options, selection toggle, answer validity, answer,
  dismiss and event effects, back, text editing, finish, key mapping, copy
  lines), enter key detection, chat input key interception, smart column
  layout, and activity tracking.

- Theme system (`src/terminal_color_detection.rs`, `src/theme_config.rs`,
  `src/theme_system.rs`, `src/lib.rs`): added OSC 10/11 terminal color
  detection (support gate, query parsing, xterm color conversion, brightness
  and theme mapping, env and fallback evidence, async OSC query with
  timeouts), theme config with custom colors, plugin trait, override merge,
  default-color resolution and `buildTheme`, default dark/light themes,
  markdown palettes, truecolor checks, logo colors, VS Code/JetBrains/Zed
  theme detection and settings paths, IDE theme inference, platform theme
  detection, reactive theme store, OSC theme cache/apply, system theme
  resolver, watch target list, and theme hooks (`detect_system_theme`,
  `initialize_theme_store`, `use_theme`). Gaps: file watcher service and
  SIGUSR2 handler are host-process hooks; `setup_file_watchers` and
  `enable_manual_theme_refresh` are placeholders for that host wiring.

- Keyboard actions and run-state storage (`src/keyboard_actions.rs`,
  `src/run_state_storage.rs`, `src/safe_json.rs`,
  `src/write_file_atomic.rs`, `src/project_files.rs`, `src/lib.rs`): added
  the chat keyboard action resolver with mode, menu, history, queue, dock,
  survey, and exit priorities; safe JSON serialization with oversized-string
  fallback; atomic durable writes with async counterpart; project root,
  current chat id, project data dir and most-recent chat dir helpers; and
  run-state storage with live provider, checkpoint coalescing, save
  throttling, error classification, shape summaries, corrupt-file
  quarantine, chat id path validation, and load/save for run state and
  messages. Gaps: logger output for save failures is not wired; the
  sponsored project identity write in `project-files.ts` is not ported.

- Block operations and message block helpers (`src/think_tag_parser.rs`,
  `src/message_block_helpers.rs`, `src/block_operations.rs`, `src/lib.rs`):
  added think-tag parsing with partial-tag buffering; block helpers for agent
  base names, plan extraction/scrubbing/insertion, hidden agent stripping,
  auto-collapse, spawn result content extraction, interruption notices, agent
  block creation, recursive updates, nesting, extraction, moving spawn agent
  blocks, ask-user transforms, tool output updates with terminal sanitizing,
  and YAML-style tool output formatting; and streaming block operations for
  root text/reasoning deltas, think-tag splitting across deltas, agent text
  append/replace, tool append, completion, reasoning close, tool-input
  preview removal, and cancellation marking. Blocks are JSON values matching
  the chat transcript shape.

- Stream, block, and message utilities (`src/stream_chunk_processor.rs`,
  `src/tool_input_blocks.rs`, `src/message_updater.rs`,
  `src/message_tree_utils.rs`, `src/queue_panel_actions.rs`,
  `src/steering_buffer.rs`, `src/private_state.rs`, `src/helpers.rs`,
  `src/implementor_helpers.rs`, `src/block_processor.rs`,
  `src/bash_messages.rs`, `src/bash_context_processor.rs`, `src/lib.rs`):
  added stream chunk destination routing and text processing; tool-input
  preview blocks; regular and batched message updaters; message tree
  grouping; queue panel keyboard actions; steering buffer; canonical-root
  private state files with atomic writes; timestamp and queued preview
  formatting; implementor detection, grouping, display names, key/value
  extraction, diff extraction and stats, timeline, truncation, and
  multi-prompt progress/preview; block grouping handlers; bash tool result
  and history message builders; bash prompt context formatting and
  conversion. Gaps: batched updater flush interval is host-driven (no timer
  thread); timestamp uses UTC because local timezone is not available in
  this crate.

## Slice 36
- Utility helpers (`src/quick_status.rs`, `src/error_handling.rs`,
  `src/collapse_helpers.rs`, `src/strings.rs`, `src/text_layout.rs`,
  `src/word_wrap_utils.rs`, `src/chat_scroll_accel.rs`,
  `src/terminal_io.rs`, `src/terminal_title.rs`,
  `src/terminal_reset_sequences.rs`, `src/lib.rs`): added quick status line
  requests, in-flight line storage, subscribers, prompt/reply helpers, and
  AI message ids; API error parsing, classification, rate-limit/gate/policy/
  refund/wake messages, and error message creation; collapse and expand
  helpers for messages and nested blocks; line truncation, cursor insertion,
  ANSI stripping, and a text paste handler; input layout measurement and
  wrapped-line tails with an approximate char-width table; wrapped cursor
  up/down movement; scroll acceleration from environment hints; synchronous
  tty writes and fatal error reporting; OSC title setting with tmux/screen
  passthrough; and terminal reset sequences. Gaps: `createPasteHandler`
  (clipboard image/file paths) is not ported; `set_terminal_title` and
  `reset_terminal_title` write to `/dev/tty` and were not run; char widths
  are an approximation without a Unicode width crate.

## Slice 37
- Helper utilities (`src/arrays.rs`, `src/math.rs`,
  `src/validation_error_formatting.rs`, `src/validation_error_helpers.rs`,
  `src/path_helpers.rs`, `src/status_indicator_state.rs`,
  `src/terminal_gone.rs`, `src/split_mouse_report_guard.rs`,
  `src/send_message_helpers.rs`, `src/send_message_timer.rs`,
  `src/sensitive_files.rs`, `src/cli_run_funnel.rs`, `src/log_redaction.rs`,
  `src/error_log_redaction.rs`, `src/lib.rs`): added range and clamp;
  validation error formatting and network-error filtering; `~` cwd display
  and project-relative paths; status indicator state priority; terminal-gone
  error detection; split mouse-report guard state machine and parser timeout
  helper; AI shell/error message creation, restored-message sanitizing,
  auto-collapse, and spawn-agent result check; send-message timer controller
  with an elapsed-time tracker trait and event sink; sensitive-file filter;
  CLI run funnel stages; and log redaction plus error log sanitization.
  Gaps: split mouse-report guard has no renderer input-handler install hook;
  message records are JSON values, so JS `Error`-specific redaction paths are
  not represented; `send-message-timer` takes any `ElapsedTimeTracker`
  implementation.

## Slice 38
- Agent and helper utilities (`src/agent_id_utils.rs`, `src/agent_helpers.rs`,
  `src/agent_display.rs`, `src/ai_sdk_warnings.rs`, `src/anonymous_id.rs`,
  `src/recent_projects.rs`, `src/skill_registry.rs`,
  `src/spawn_agent_matcher.rs`, `src/todos.rs`, `src/ui_constants.rs`,
  `src/freebuff_agent_selection.rs`, `src/feedback_helpers.rs`,
  `src/feedback_submission.rs`, `src/agent_dir_trust.rs`, `src/lib.rs`):
  added simple agent ids; agent status info; agent previews and prompts;
  AI SDK warning filtering; persistent anonymous ids; recent-projects
  persistence; skill registry cache; spawn-agent matching and resolution;
  todo parsing and latest-todos lookup; border and color constants; root
  agent selection; feedback context and payload building; submission
  resolution; and `.agents` directory trust store, inventory, printable
  prompt, notes, and trust decision. Gaps: trust prompt reads stdin
  synchronously instead of a future; prompt colors use plain ANSI checks;
  `freebuffCatalogRootAgent` is not ported; registry and selection are
  library-level with no CLI startup wiring.

## Slice 39
- Runtime infrastructure (`src/config_dir.rs`, `src/cli_logger.rs`,
  `src/log_shipper.rs`, `src/fatal_crash_report.rs`, `src/preload_guard.rs`,
  `src/trace_writer.rs`, `src/connection_monitor.rs`, `src/fingerprint.rs`,
  `src/auth_token_store.rs`, `src/byok.rs`, `src/freebuff_device_key.rs`,
  `src/error_log_redaction.rs`, `src/lib.rs`): added config-dir validation
  and owner-only tightening; JSONL logger with remote and Axiom payload
  shaping; client log buffer and environment shipping rules; fatal crash
  report build, record, and stale-aware read; foreign-preload detection;
  per-step trace writer; connection monitor state, listeners, and adaptive
  delay calculations; native fingerprint with legacy fallback; secret-store
  abstraction and cache; BYOK selection and formatting helpers; and CLI
  device-key request header wrappers. Gaps: logger analytics/Axiom dispatch,
  log HTTP sender/timer, connection timer loop, and OS keychain backend are
  host hooks; fingerprint JSON fields are an approximation without optional
  system packages; BYOK credential resolution is not wired.

## Slice 40
- Image and client utilities (`src/image_display.rs`, `src/terminal_images.rs`,
  `src/image_thumbnail.rs`, `src/image_handler.rs`, `src/image_processor.rs`,
  `src/clipboard_image.rs`, `src/codebuff_client.rs`,
  `src/profile_survey_api.rs`, `src/lib.rs`, `Cargo.toml`, `Cargo.lock`):
  added terminal image display sizing and iTerm2/Kitty escape sequences;
  native thumbnail pixel extraction; image validation, path normalization,
  BMP/TIFF-to-PNG transcoding, size compression, and inline image path
  extraction; pending-image message assembly; Linux/macOS clipboard image,
  file path, and text readers; Codebuff client header and tool output
  helpers; and the profile survey HTTP/fake client. Added the `image` crate
  for native decoding. Gaps: Sixel rendering still returns no sequence;
  clipboard helpers have no command timeout; survey HTTP is not wired to
  the UI; Codebuff SDK client construction remains unported.

## Slice 41
- Small CLI utilities (`src/ai_message_id.rs`, `src/project_picker.rs`,
  `src/yield_to_event_loop.rs`, `src/git.rs`, `src/sponsored_brief.rs`,
  `src/sponsored_proposal_state.rs`, `src/ad_client_identity.rs`,
  `src/launcher_update_restart.rs`, `src/freebuff_wordmark.rs`,
  `src/code_search_summary.rs`, `src/cli_product_funnel.rs`,
  `src/ad_report.rs`, `src/imported_mcp.rs`, `src/time_format.rs`,
  `src/lib.rs`): added AI message ids, project-picker visibility, async
  event-loop yield, git root lookup, pending sponsored brief, proposal block
  patching, ad device identity, launcher SIGTERM detection, wordmark text,
  code-search collapsed preview, CLI funnel event shaping, ad report client
  and validation, imported MCP resolution against `~/.agents/mcp.json`, and
  reset-time formatting. Gaps: ad reporting is not wired to UI controls;
  imported MCP uses the keyring vault directly; funnel event capture still
  needs the analytics host hook.

## Slice 42
- Shared common and run-state utilities (`src/xml_utils.rs`,
  `src/safe_http_url.rs`, `src/mask_emails.rs`, `src/stop_sequence.rs`,
  `src/uuidv7.rs`, `src/lru_cache.rs`, `src/rate_limit.rs`, `src/tokens.rs`,
  `src/partial_tool_input.rs`, `src/format_code_search.rs`,
  `src/object_utils.rs`, `src/path_inside.rs`, `src/levenshtein.rs`,
  `src/csv_utils.rs`, `src/utc_days.rs`, `src/project_name.rs`,
  `src/active_run.rs`, `src/exit_cleanly.rs`, `src/lib.rs`): added XML tag
  parsing, safe HTTP URL checks, linear email masking, stop-sequence
  buffering, UUIDv7, LRU cache, fixed-window rate limiter, token formatting,
  partial tool-input preview, code-search output grouping, object helpers,
  lexical path containment, edit distance, CSV escaping, UTC day math,
  project-name normalization, active-run ownership and stop policies, and
  exit cleanup orchestration with a timeout. Gaps: exit cleanup singleton
  and process exit hook are not wired; active-run handler registration uses
  a token instead of a closure.

## Slice 43
- Freebuff product helpers (`src/freebuff_model_name.rs`,
  `src/freebuff_streak_line.rs`, `src/freebuff_session_charge.rs`,
  `src/freebuff_session_pause.rs`, `src/freebuff_plan_summary.rs`,
  `src/freebuff_privacy.rs`, `src/freebuff_price_order.rs`,
  `src/freebuff_default_model_migration.rs`, `src/freebuff_limit_nudge.rs`,
  `src/pause_notice.rs`, `src/engagement_tracker.rs`,
  `src/freebuff_streak.rs`, `src/lib.rs`): added picker model names, streak
  lines and slots, session charge text, pause rules, plan and free-window
  summaries, privacy signals, picker price ordering, saved default model
  migration, limit nudges, pause notice decisions, engagement tracker state,
  and usage-date/streak calculations with reward pool rules. Gaps: engagement
  tracker timer start needs the shared-scheduler helper; model availability
  notices and country display names are not ported yet.

## Slice 44
- Usage, country, client, and ad helpers (`src/freebuff_usage_summary.rs`,
  `src/freebuff_country_prompt.rs`, `src/ad_user_agent.rs`,
  `src/client_platform.rs`, `src/client_user_agent.rs`,
  `src/acquisition_matching.rs`, `src/ad_comment_url.rs`,
  `src/ad_creative_safety.rs`, `src/ad_provider_policy.rs`,
  `src/response_ad_positions.rs`, `src/axiom_complete_response.rs`,
  `src/freebuff_show_all_models.rs`, `src/lib.rs`): added usage summary,
  lifetime token totals and activity grid; country verification prompts and
  limited-access copy; ad user agents; native client platform and version
  parsing; client user-agent normalization; acquisition key checks; comment
  permalink checks; creative sanitization; provider policy; response ad
  positions; Axiom completeness guard; and the show-all-models picker rule.
  Gaps: model availability notices with country display names and analytics
  dispatcher/log modules remain unported.

## Slice 45
- Analytics, sponsored survey, display-ad, and adoption helpers
  (`src/analytics_sampling.rs`, `src/log_mirror.rs`,
  `src/sponsored_proposal_target.rs`, `src/sponsored_project_identity.rs`,
  `src/sponsored_git.rs`, `src/display_ads.rs`, `src/inline_link_ad.rs`,
  `src/ad_adoption.rs`, `src/ad_expiry_clock.rs`,
  `src/sponsored_survey_api.rs`, `src/survey_events.rs`, `src/lib.rs`):
  added deterministic analytics sampling and full-telemetry gates; Axiom and
  PostHog event denylists; Git remote and workspace proposal targets; project
  identity marker with local git exclude; sponsored git runner and runtime
  directory; display-ad placement flags, local hide day, xterm-256 sponsor
  colours; inline link ad style, request plan and link text; post-click
  package-install adoption matching; per-impression ad expiry clock; sponsored
  survey HTTP client and state conversion; survey event sink, card tracker
  and CLI sender. Gaps: analytics log file and dispatcher, survey exit
  flush wiring, live ad rendering and TUI ad components remain unported.

## Slice 46
- Analytics pipeline (`src/analytics_log.rs`, `src/analytics_dispatcher.rs`,
  `src/log_data.rs`, `src/analytics.rs`, `src/lib.rs`): added the analytics
  event allowlist and log-payload builder; dispatcher dev gating and buffering
  until a user id exists; log payload redaction, model selector masking, JSON
  serialization and field-wise size fit; CLI analytics state, init, track,
  identify, error capture, mirror enqueue and identity reset over an injected
  client. Gaps: default native PostHog HTTP transport is not implemented yet;
  analytics log file reader and axiom-only log ingest remain unported.

## Slice 47
- Native PostHog transport and exception budget (`src/exception_budget.rs`,
  `src/posthog_client.rs`, `src/analytics.rs`, `src/lib.rs`): added the
  per-process `$exception` occurrence ladder and distinct fingerprint cap;
  added a native PostHog client that queues capture, alias, identify and
  exception events and posts batches to `/batch/`; wired the default CLI
  analytics client factory to the native client. Gaps: exception stack
  frames are not parsed; the hypothesis exception autocapture hook is not
  wired; analytics log file reader, axiom-only ingest and log shipper sender
  remain unported.

## Slice 48
- Sponsored capability and local execution rules
  (`src/sponsored_capabilities.rs`, `src/sponsored_local_execution.rs`,
  `src/lib.rs`): added the capability vocabulary, total tool classification,
  grant checks, tool-name filtering, write/read path policies, credential and
  CI refusals; added local containment types, availability copy, branch slug,
  grant sets and names, POSIX and Windows environment scrubs, credential
  shape assertions, install refusal copy and refused git subcommands. Gaps:
  wrapped shell command refusal and install-invocation parsing, containment
  probing, CLI capability inspection, and probe caching remain unported.

## Slice 49
- Sponsored containment probe and CLI capability inspection
  (`src/sponsored_containment.rs`, `src/sponsored_cli_capability.rs`,
  `src/lib.rs`): added fixed-path and Nix-only bubblewrap discovery, platform
  containment probe, Linux/Darwin/WSL surface selection, CLI capability
  inspection with package manager, framework, Supabase/database boundary
  checks, workspace id lookup, and CLI availability copy. Gaps: Linux probe
  omits the seccomp filter; probe result caching, git probe cache and wrapped
  command refusals remain unported.

## Slice 50
- Linux seccomp filter and runtime paths (`src/sponsored_linux_seccomp.rs`,
  `src/sponsored_linux_runtime.rs`, `src/sponsored_containment.rs`,
  `src/lib.rs`): added classic-BPF instruction assembly for x86_64 and arm64,
  socket/io_uring refusals, x32 kill arm, little-endian encoding, architecture
  mapping, Nix store runtime path resolution and Linux runtime roots. The
  Linux containment probe now writes the filter, maps it to fd 3 and passes
  `--seccomp 3` to bubblewrap. Focus stays on Linux and macOS. Gaps: seccomp
  probe runtime was not executed; Windows/WSL paths stay minimal and
  untested; probe caching and wrapped command refusals remain unported.

## Slice 51
- Pure-Rust seccomp builder (`src/sponsored_linux_seccomp.rs`, `Cargo.toml`,
  `src/sponsored_containment.rs`): replaced the hand-written BPF assembler
  with the `uu-linux-kernel-seccomp` crate. The filter still kills wrong
  architectures and x32 syscalls on x86_64, denies `socket(AF_UNIX, ...)`,
  `socketpair(..., SOCK_DGRAM, ...)` and `io_uring_setup` with `EPERM`, and
  allows all other syscalls. `arm64` now returns no filter because the crate
  supports x86_64 only; focus stays on Linux x86_64 and macOS. Gaps: seccomp
  probe runtime was not executed; aarch64 containment stays unavailable;
  probe caching and wrapped command refusals remain unported.

## Slice 52
- Sponsored shell command refusals (`src/sponsored_command_refusals.rs`,
  `src/sponsored_local_execution.rs`, `src/lib.rs`): ported the quote-aware
  shell lexer, wrapper walk and command classes for destructive database
  commands, container lifecycle commands, native builds, refused git
  invocations, package-manager installs, unverifiable wrapper depth and
  PowerShell encoded/file commands. Added the refusal messages, PowerShell
  UTF-16LE decoding, task-runner and script-name rules, SQL client text
  checks, and the wrapper-aware git fallback in local execution. Gaps: a
  focused test for refused command classes was not executed (tests are
  compiled only); callers in sponsored run shell execution are still to be
  wired; probe caching remains unported.

## Slice 53
- Sponsored git probe cache (`src/sponsored_git_probe_cache.rs`,
  `src/sponsored_cli_capability.rs`, `src/lib.rs`): ported the `ls-files`
  cache keyed by git's index inode, size and times, with racy-index rejection,
  TTL, most-recent-root eviction and the shared cache. The CLI capability
  inspection now uses the probe helper and `cached_sponsored_cli_capability`
  reuses the shared cache. Gaps: cache tests were compiled but not executed;
  the async timer expiry is replaced by expiry on lookup; callers outside the
  cached capability wrapper are still to be wired.

## Slice 54
- Sponsored env file saving (`src/sponsored_env_file.rs`, `src/lib.rs`): ported
  dotenv line quoting, existing-line upsert and duplicate removal, env file
  selection, no-follow file reads, and the guarded save flow with keepExisting,
  ignored-file checks, git-dir staging, atomic replace or hard-link publish,
  and private credential name checks. The host supplies the git ignore and
  staging-dir callbacks. Gaps: unit tests were compiled but not executed; the
  module is not yet wired into a spawned hosted command or setup flow.

## Slice 55
- Sponsored policy and package-resolve rules (`src/sponsored_os_policy.rs`,
  `src/sponsored_client_version.rs`, `src/sponsored_run_token.rs`,
  `src/sponsored_package_resolve.rs`, `src/lib.rs`): ported the per-OS rollout
  switches and throttled unrecognised-value reporter, client version parsing
  from user agents, run and merge token lifetimes, installer version check,
  resolve path, npm/PyPI name and exact-version patterns, body schema parsing,
  and resolve response JSON conversion. Gaps: unit tests were compiled but not
  executed; schema validation is hand-written and does not include Zod's
  exact error messages.

## Slice 56
- Windows serving and in-place contract (`src/sponsored_windows.rs`,
  `src/sponsored_in_place.rs`, `src/lib.rs`): ported the Windows switch
  reader, floor containment helper and funnel metadata, desktop surface/OS
  pairing, Windows execution capability check, and the in-place version check,
  workspace-target offer detection, turn ending and verdict rules, partial
  edit diagnostic text and user copy. Gaps: unit tests were compiled but not
  executed; these rules are not wired into serving or reporting paths yet.

## Slice 57
- Consent, execution surfaces and advertiser CTA (`src/sponsored_consent.rs`,
  `src/sponsored_execution_surface.rs`, `src/sponsored_proposal_cta.rs`,
  `src/lib.rs`): ported the fixed consent sentences and card disclosure, name
  escaping and length cap, execution surface lists and checks, CLI/Desktop
  surface selection, Supabase mode lookup, and the advertiser CTA link with
  token shape checks and `bfcid` replacement. Gaps: unit tests were compiled
  but not executed; these helpers are not wired into UI or server paths yet.

## Slice 58
- Friction and run summary scrubbing (`src/sponsored_run_friction.rs`,
  `src/sponsored_run_summary.rs`, `src/lib.rs`): ported the friction tool
  names, categories, limits, input bounds, tool result objects, detail
  scrubber, category fallback and report formatting, plus the advertiser
  summary instruction and summary scrubber. Gaps: unit tests were compiled
  but not executed; these modules are not wired into tool or server routes
  yet.

## Slice 59
- Refresh, procedure steps, run spec and verification coverage
  (`src/sponsored_proposal_refresh.rs`, `src/sponsored_procedure_steps.rs`,
  `src/sponsored_run_spec.rs`, `src/sponsored_verification_reporting.rs`,
  `src/lib.rs`): ported the proposal refresh gate, numbered step parser and
  needs-user matcher, step count formatting, run spec version and prompt slot
  filling, and verification coverage totals. Gaps: unit tests were compiled
  but not executed; these modules are not wired into callers yet.

## Slice 60
- Run evidence and funnel metadata (`src/sponsored_run_evidence.rs`,
  `src/sponsored_run_funnel_builder.rs`,
  `src/sponsored_run_funnel_metadata.rs`, `src/lib.rs`): ported evidence
  building and parsing, user verification pending checks, blocker categories,
  run endings, failure code classification, never-started and funding refusal
  diagnostics, diagnostic scrubbing, funnel metadata building, and strict and
  receiver wire validation. Gaps: unit tests were compiled but not executed;
  the step driver result types are local placeholders and the modules are not
  wired into report or funnel paths yet.

## Slice 61
- Failure explanations and Git setup contracts (`src/sponsored_run_failure.rs`,
  `src/sponsored_git_setup.rs`, `src/lib.rs`): ported blocker labels, legacy
  friction classification, failure explanations, and the local Git setup
  inspection, preview, approval, file, identity and default identity types.
  Gaps: unit tests were compiled but not executed; these helpers and contracts
  are not wired into report or Desktop setup paths yet.

## Slice 62
- Credential declarations and instant setup (`src/sponsored_run_credentials.rs`,
  `src/sponsored_instant_setup.rs`, `src/lib.rs`): ported directive parsing,
  credential name and URL checks, declarations, normalization, value checks,
  environment injection, instant setup declarations and response parsing, and
  sign-up email slot filling and removal. Gaps: unit tests were compiled but
  not executed; credential output redaction is not ported yet; these modules
  are not wired into setup or run paths yet.

## Slice 63
- Credential output redaction (`src/sponsored_run_credentials.rs`): ported
  placeholder text, cut-marker splitting, exact and encoded spellings,
  aligned base64 cores, hex and byte-swapped hex needles, whitespace,
  character-list and hex-dump projections, cut-boundary edge redaction, and
  deep JSON redaction with the depth marker. Added tests for spellings, cuts,
  dump forms, overlap, ordinary logs, and deep walking. Gaps: unit tests were
  compiled but not executed; redaction helpers are not wired into tool output
  or run paths yet.

## Slice 64
- Procedure runtime inputs (`src/sponsored_procedure_inputs.rs`): ported the
  `{{advertiserLink}}`, `{{advertiserClickId}}` and `{bfcid}` placeholders,
  `{bfcid}` slot resolution with URL-encoded form, advertiser click id
  extraction from an https link, runtime input section rendering with
  unavailable and skip instructions, and execution prompt assembly. Added
  tests for template preservation, invalid attribution, legacy declarations,
  click id shapes, and section rules. Gaps: unit tests were compiled but not
  executed; these inputs are not wired into run or prompt paths yet.

## Slice 65
- Verified run outcomes (`src/sponsored_run_outcomes.rs`): ported the outcome
  directive parser, procedure evidence (`requires-credential` names and
  `mcp-server:` identifiers), skill header scoping, unified diff added-line
  parser with spans and file cap, Supabase and declared-skill rules for
  `api_key_issued` and `mcp_installed`, iterative JSON and JSONC fallback MCP
  scanners, path-only evidence with the file cap, and the event id, metadata,
  diff args and diff range helpers. Added tests for directives, contracts,
  verdict tables, env and MCP rules, false positives, multi-hunk diffs, and
  wire helpers. Gaps: unit tests were compiled but not executed; outcomes are
  not wired into run reports yet.

## Slice 66
- Offer plan (`src/sponsored_offer_plan.rs`): ported `needs-user:` label
  validation and annotations, the offer plan from procedure steps, declared
  credentials and Instant setup, the run-history median and bounded per-step
  estimate, wire conversion and re-validation, account notice, estimate and
  elapsed copy, and the progress pill for each proposal state. Added tests for
  steps, labels, credentials, estimates, wire round-trip, spoofed Instant setup
  flags and pill states. Gaps: unit tests were compiled but not executed; the
  plan is not wired into proposal UI or server paths yet.

## Slice 67
- Acceptance criteria contract (`src/sponsored_acceptance_criteria.rs`): ported
  the versioned contract parser with check kinds, evidence method matching and
  phase rules, review input parsing (legacy, contract, invalid), canonical JSON
  and SHA-256, criteria summary, title-to-slug ids, plain-language advertiser
  check mapping for live auth, account creation, config keys, content and path
  checks, and contract building from advertiser checks. Added tests for valid
  and invalid contracts, review handling, canonical hash shape, advertiser
  mapping, slug ids and summaries. Gaps: unit tests were compiled but not
  executed; the contract is not wired into review or verification paths yet.

## Slice 68
- Proposal view model (`src/sponsored_proposal_view.rs`): ported state titles,
  terminal flags and verdict-waiting rules, step labels, needs-you steps,
  current step and status line, action kinds and channel controls, overflow
  menu with optional Accept, destination checks for PR and advertiser links,
  logo token and route checks, copy fallbacks, setup guide, verification panel,
  action lists per state, offer-plan parsing, row JSON parsing, minimized card
  rule, and the one-action lookup. Added tests for state copy, steps, actions,
  link gates, logo checks, setup and verification panels, menu order, minimized
  rule, offer plan and JSON rows. Gaps: unit tests were compiled but not
  executed; the view model is not wired into any surface yet.

## Slice 69
- Ad link UTM tags (`src/ad_link_utm.rs`): ported default UTM campaign slugs
  with NFKD normalization, advertiser landing URL tags, untagged link
  tagging, registrable advertiser domains, URL and file extension checks, code
  span skipping, command-before-URL checks, and prose link tagging. Added
  `unicode-normalization` as a dependency for NFKD. Added tests for link
  tagging, advertiser tags, slugs, domains, and procedure tagging. Gaps: unit
  tests were compiled but not executed; the helpers are not wired into procedure
  save paths yet.

## Slice 70
- Sign-up step and skill versions (`src/sponsored_signup_step.rs`,
  `src/sponsored_skill_versions.rs`): ported the first tracked sign-up link
  scan with punctuation and bracket trimming, bfcid slot checks, size and
  userinfo limits, tracked landing fallback when an account is needed, and
  tracked advertiser link validation. Ported skill version bumps with key-order
  independent JSON comparison, check label exclusion, and patch/minor/major
  rules. Added tests for sign-up links, landing fallback, version bump rules,
  and version formatting. Gaps: unit tests were compiled but not executed; the
  sign-up step takes a boolean for a skill user step until the skill parser is
  ported; these modules are not wired into run paths yet.

## Slice 71
- Structured skill fit format (`src/sponsored_skill_fit_format.rs`): ported the
  route ecosystems, framework and manifest tables, fit file names, plain npm
  majors, version floors, package.json dependency parsing, brace glob
  expansion, fit-file glob checks, fit validation with all error paths,
  vocabulary text, implied requirements, route resolution, manifest globs, and
  preflight check compilation for manifest, route, versions and absent markers.
  Added tests for versions, package parsing, globs, validation, vocabulary,
  requirements, routes and compiled checks. Gaps: unit tests were compiled but
  not executed; generated check regexes may use JS-only lookarounds and are not
  run by the step driver yet.

## Slice 72
- Sponsored conversion measurement (`src/sponsored_conversion.rs`): ported the
  legacy v1, agent v2 and simple onboarding v3 conversion definition schemas,
  strict report and evidence schemas, agent conversion input, directive
  parsing, tool capability check, pending state, report merging with clock skew
  and evidence window rules, rejected-evidence reporting, browser metadata
  reporting, timeout handling and the fixed browser extraction expression.
- Soft environment warning (`src/sponsored_environment_warning.rs`): ported
  the runtime vocabulary, warning schema parser, OS and runtime mismatch
  message builder, and server warning parser.
- Added tests for both modules. Gaps: unit tests were compiled but not
  executed; the conversion assessment is not yet wired into the run driver.

## Slice 73
- Sponsored skill model (`src/sponsored_skill.rs`): ported the skill vocabulary
  and limits, glob compiler, full `parseSponsoredSkill` validation with every
  check kind and all cross-field rules, tool release validation and asset
  lookup, preflight checks, fit ecosystems, version comparison, canonical
  JSON and SHA-256 hashing, skill directives, procedure rendering, consent
  view, web surface refusal, tracked link extraction and tracked-link errors.
  Added tests for parsing, rendering, globs, versions, tracked links, consent
  view and web refusal. Gaps: unit tests were compiled but not executed; JS
  regex features not supported by the Rust regex crate fail validation.

## Slice 74
- Sponsored skill check evaluator (`src/sponsored_skill_checks.rs`): ported the
  check context interface, privileged secret patterns, run artifact paths, file
  existence and content checks, package declarations, npm version floors, env
  key declarations, credential and user confirmation checks, script and command
  runs, secret scans, scope checks, result types and retry feedback. Added a
  mock-context test module. Gaps: unit tests were compiled but not executed;
  the context trait is synchronous, and JS-only regex syntax cannot be compiled
  by the Rust regex crate.

## Slice 75
- Local step check context (`src/sponsored_step_check_context.rs`): ported the
  worktree file listing with env templates beside each package.json, baseline
  capture and changed-file reporting, lockfile package manager detection,
  shell argument quoting, the local check context implementation, and terminal
  command result parsing. Added tests for quoting, lockfiles, result parsing
  and a temporary workspace context. Gaps: unit tests were compiled but not
  executed; the local context uses std::fs and a synchronous command callback.

## Slice 76
- Fit oracle (`src/sponsored_skill_fit.rs`): ported repository fact building
  with manifest caps and dependency budgets, npm and Python manifest name
  extraction, legacy framework facts, three-valued check verdicts, version
  floors and route verdicts, format-2 fit block verdicts, skill fit evaluation
  and refusal, ecosystem summaries, fact projections, static check context and
  fact-check filtering. Re-exported fit-format helpers and added a
  fit-ecosystem manifest helper. Added tests for facts, manifest parsing,
  verdicts, projections and the static context. Gaps: unit tests were compiled
  but not executed; manifest sorting uses byte order rather than localeCompare,
  and JS-only regex syntax is not supported by the Rust regex crate.

## Slice 77
- Sponsored skill registry and lineage (`src/sponsored_skill_registry.rs`,
  `src/sponsored_skill_lineage.rs`): ported the shipped skill registry
  (lookup by key, sorted versions, latest, resolve by id or id@version, and
  the procedure-hash index). The public snapshot ships no skills, so the
  built-in list is empty; the same functions also take an explicit skill list.
  Ported contract comparison, non-major lineage checks with JS-style major
  parsing, and the offer procedure match (same, lineage or none). Added tests
  for registry lookups, contract checks, lineage and offer matching. Gaps:
  unit tests were compiled but not executed; JS number parsing covers common
  numeric forms, not every JavaScript numeric literal.

## Slice 78
- Declared installs (`src/sponsored_declared_installs.rs`): ported the declared
  package type, package list validation for npm and PyPI with exact version
  checks and duplicate rejection, procedure-hash package lookup, npm and Python
  install subdirectory validation, canonical install commands, refusal text,
  wheel-only refusal text, and the install command evaluator. The evaluator
  covers npm, pnpm and bun, pip and venv launchers, and uv pip/uv add, and keeps
  the `skill_unresolved` and `install_tool` options. Added tests for parsing,
  canonical commands, npm decisions and Python wheel-only decisions. Gaps:
  unit tests were compiled but not executed; token splitting uses Rust
  whitespace rules rather than JavaScript `\s`.

## Slice 79
- Layer 2 skills (`src/sponsored_skill_layer2.rs`): ported Layer 2 source
  validation (slug, HTTPS URLs, tracked signup link, npm and PyPI packages,
  env keys, instant-setup endpoint with canonical URL transform, simple
  conversion definitions, verify checks, consent, strict keys), source
  normalization, slug and label helpers, stored product handling, deterministic
  format-1 skill compilation (runtimes, packages, verify/SDK/env/secret checks,
  agent and user steps, outcomes, instant setup, conversion), and the build
  flow with recorded releases, skill parse validation, instant-setup directive
  guard, and tracked-link check. Added tests for compile output, schema
  failures, credentials, verify checks, conversions, releases, and instant
  setup cases. Gaps: unit tests were compiled but not executed; regex-pattern
  verification uses the Rust regex crate, so JavaScript-only syntax is not
  accepted; zod issue messages are approximated rather than copied verbatim.

## Slice 80
- Run prompt and spec builder (`src/sponsored_run_prompt.rs`): ported the
  shared task framing, context heading, scope guidance, report text, deferred
  signup texts, install-tool line, in-place/worktree/CLI/web guidance, lockfile
  restore commands, surface and deferred-signup decisions, the long prompt
  template, Layer 1 frame and prompt template, the procedure view for Layer 2
  models, task context rendering, conversion-check stripping, and the run spec
  builder with procedure hash, declared packages, and Layer 2 frame selection.
  Added tests for surface prompts, install-tool replacement, deferred signup,
  Layer 2 view/spec, free-text spec, context rendering and conversion
  stripping. Gaps: unit tests were compiled but not executed; no live prompt
  comparison against the TypeScript output was run.

## Slice 81
- Run links, skill delivery and run-spec client check
  (`src/sponsored_run_links.rs`, `src/sponsored_skill_delivery.rs`,
  `src/sponsored_run_spec_client.rs`): ported the one link resolver for the
  sign-up link and declared key pages, server `resolvedLinks` parsing and
  target matching, link guards with advertiser fallback, the skill delivery
  path and delivered-skill checks, and the client run-spec check for the
  funded Accept and stored specs. Added tests for click-id detection, guard
  blocking, link resolution/parsing, credential resolution, delivery paths,
  and spec acceptance/refusal cases. Gaps: unit tests were compiled but not
  executed.

## Slice 82
- Sponsored skill client support (`src/sponsored_skill_client_support.rs`):
  ported the client version floors, per-skill minimum client table, format 2,
  `mcpServer`, `instantSetup`, fit versions and mobile fit route gates, the
  run-spec and declared-install package gates, and the conversion client
  refusal for Desktop builds. Added tests for floor checks, feature gates,
  run-spec refusal, package floors, conversion gating, and header/fit helper
  predicates. Gaps: unit tests were compiled but not executed.

## Slice 83
- Sponsored step driver (`src/sponsored_step_driver.rs`): ported skill
  selection by procedure and by run reference, the step walk with per-step and
  per-run fix budgets, user steps, blocked/not-reached states and the final
  re-check after later fixes, the in-turn loop with redacted command output,
  closing report and friction reporting, the preflight over `requirements.os`
  and preflight checks (including the facts-only route), preflight refusal
  kind detection, fix/report prompts, diagnostics and card states. Added tests
  for passing steps, blocked steps with fixes, OS preflight refusal, prompts
  and diagnostics. Gaps: unit tests were compiled but not executed; no live
  prompt comparison against the TypeScript output was run.

## Slice 84
- Sponsored capability, delivery diagnostics and procedure retirement
  (`src/sponsored_capability.rs`, `src/sponsored_delivery_diagnostics.rs`,
  `src/sponsored_procedure_retirement.rs`): ported the capability schemas
  (strict local target, execution and cloud worktree parsing), runtime and
  framework lists, Supabase foundation stack/wave admission, capability
  inspection parsing, the delivery diagnostics fields (client claims only),
  and the free-text procedure retirement errors and authoring rule. Added
  `Serialize` for `SponsoredLocalTarget`. Added tests for schema acceptance
  and rejection, optional fields, foundation admission waves, user-agent
  diagnostics, and procedure retirement. Gaps: unit tests were compiled but
  not executed.

## Slice 85
- Sponsored compute contract (`src/sponsored_compute_contract.rs`): ported the
  Accept surfaces and request shape, accept surface/row pairing rules (with
  the Windows floor arm), active-time metering and window checks, run and
  sweep deadlines, the await-user and wait-interval state constants, the
  compute grant and policy shapes, acceptance price parsing, campaign list
  parsing and admission, and server policy reading from the environment. Added
  tests for active time, surface pairing, deadlines, price bounds, policy
  admission, and request serialization. Gaps: unit tests were compiled but
  not executed; schema error messages are approximate.

## Slice 86
- Ad placement inventory and guards: ported placement aliases and retired
  placements (`src/placement_aliases.rs`, `src/retired_placements.rs`), Buffy
  placement ids (`src/buffy_placements.rs`), native iOS/Android and mobile
  classification (`src/ios_placements.rs`, `src/android_placements.rs`,
  `src/mobile_placements.rs`), Desktop/Web placement mirrors and campaign
  target inheritance (`src/web_desktop_placements.rs`), display-ad serving
  gate (`src/display_ad_serving.rs`), the placements registry, slot labels,
  metrics, statuses and daily-cap ladder (`src/placement_registry.rs`),
  placement surface/targeting classification (`src/placement_surfaces.rs`),
  agentic placement keys, pool contract and sponsor name
  (`src/agentic_placements.rs`, `src/agentic_pool.rs`,
  `src/agentic_sponsor_name.rs`), accent span markup (`src/accent_span.rs`),
  ad-event hygiene (`src/ad_event_hygiene.rs`), partner brand colours
  (`src/partner_brand.rs`), billboard shapes/assets/caps (`src/billboard.rs`),
  and placement description limits (`src/placement_description.rs`). Added
  tests for aliases, registry shape, label rules, targeting, billboard
  selection and description limits. Gaps: unit tests were compiled but not
  executed; the inline-ad-layout module is not ported yet.

## Slice 87
- More ads modules: ported organic PostHog link detection
  (`src/organic_links.rs`), reward offer schema (`src/reward_offer.rs`),
  generic setup invitation schema (`src/generic_setup_invitation.rs`), Gravity
  relevancy threshold (`src/gravity_relevancy.rs`), waiting-room placement
  visibility (`src/waiting_room_placements.rs`), ad trace context
  (`src/trace_context.rs`), Gravity sidebar ids/assets/tracking checks
  (`src/gravity_sidebar.rs`), partner keyword triggers and composer intent
  slots (`src/partner_triggers.rs`), Gravity frame protocol helpers and click
  gate (`src/gravity_frame.rs`), Gravity slugs and body limits
  (`src/gravity_placement_slugs.rs`), and sponsor break events
  (`src/sponsor_break_events.rs`). Added tests for links, schemas, privacy
  context, slugs, frame messages and event payloads. Gaps: unit tests were
  compiled but not executed; Gravity frame DOM wiring is not ported because the
  UI layer is not present; the composer intent scheduler is not ported yet.

## Slice 88
- More ads modules: ported Android ad-signal consent (`src/android_ad_signals.rs`),
  Buffy bubble placements and Pacific session ids (`src/buffy_bubble.rs`),
  saved Buffy ad snapshot validation and link expiry (`src/buffy_history.rs`),
  post-click return report parsing, watcher state machine and ack gate
  (`src/click_return.rs`), composer intent pacing scheduler
  (`src/composer_intent_scheduler.rs`), first-party view-ack headers, outcomes,
  registry and retry transport (`src/first_party_view_ack.rs`), agentic offer
  request/response schemas and repo facts (`src/agentic_offer.rs`), web
  worktree command parsing and capability detection (`src/web_agentic_offer.rs`),
  and inline/dock/panel/partner text layout (`src/inline_ad_layout.rs`). Added
  tests for consent, session days, snapshot rules, report validation, headers,
  capabilities and layout. Gaps: unit tests were compiled but not executed; the
  DOM bindings for click return and frame are not ported; the inline layout
  uses character widths instead of full grapheme segmentation; the
  first-party transport does not set request keepalive. The composer intent
  scheduler uses Tokio timers and the GUI is not wired yet.

## Slice 113
- Added `OwnedSponsoredStepCheckContext` and the command runner type alias
  in `src/sponsored_step_check_context.rs`, plus `SponsoredRun::step_check_context`
  in `src/sponsored_run.rs`. The context captures its baseline at build time,
  reads held credential names from the live run, and reports signup as not
  confirmed until the account step is ported. Gaps: the command runner needs
  the terminal override to be wired later; no tests for the owned context yet.

## Slice 112
- Added `SponsoredRun::step_driver` in `src/sponsored_run.rs`: drives the
  shared step loop with an injected check context, resume callback and stop
  test; applies the run's deadline and interruption stop rule, posts step
  friction, updates the current step progress, stores the result for settle,
  and maps step cards into the snapshot. Gaps: step check context construction
  in the class and turn start remain open; no test for the driver yet.

## Slice 111
- Added the real `DefaultSponsoredRunDeps` bundle in `src/sponsored_run.rs`
  with the network, auth and account email reads, platform and execution
  surface, containment, local target, receipt and outbox stores, in-flight
  port, friction and package resolve calls. Added the process-wide instance
  helpers (`sponsored_run_for`, `current_sponsored_run`,
  `set_sponsored_run_instance`), the startup flush on a new instance when a
  runtime is active, and the foreign outbox key scan. Made the in-flight key
  store cloneable. Gaps: no tests for the default bundle or globals yet; the
  foreign outbox replay loop, turn start, account step, step checks and
  override tools remain open.

## Slice 110
- Added `SponsoredRun` support calls in `src/sponsored_run.rs`:
  `flush_pending_reports`, `resolve_package` with the owned resolve request
  type, and background `report_friction`. Expanded the run deps trait with
  friction reporting and package resolve methods and their availability
  flags. Gaps: no tests for these calls yet; the default deps bundle, turn
  start, account step answer and storage, step checks and override tools,
  global instance and foreign outbox replay remain open.

## Slice 109
- Added `SponsoredRun` turn ending in `src/sponsored_run.rs`: `compute_started`
  with the in-flight record and ordered running report, `settle_turn` and the
  verdict flow from edit receipts and step results, delivered, partial edits
  and no edits outcomes with briefs, snapshot updates and evidence, and
  `interrupt` with its notice and outcome type. Connected the accept
  spec-invalid path to settle so it reports the failure through the outbox.
  Flush now waits for the running report task before processing. Gaps: no
  tests for settle or interrupt yet; account step dispose is not wired because
  its deps are not sendable yet; turn start, step driver, account answer and
  grant expiry timer remain.

## Slice 108
- Added the terminal report outbox layer to `SponsoredRun` in
  `src/sponsored_run.rs`: running and terminal report identity, duplicate
  pending intent detection, durable outbox append and rewrite, in-flight
  release, in-flight sweep with orphaned reports, serialized flush with per
  report retry schedules, exponential backoff, permanent refusal marking, and
  the tokio retry timer. Expanded the run deps trait with report state, clock,
  terminal report store, and in-flight port. Made the receipt store trait
  `Send + Sync` and updated its test memory store. Gaps: no tests for this
  layer yet; `report` is not called by settle yet, and the report flush chain
  starts empty without a `running` report because `computeStarted` is not
  ported.

## Slice 107
- Added `SponsoredRun::undo` with the `SponsoredUndoOutcome` result in
  `src/sponsored_run.rs`: blocks while the run is not settled, reads the last
  run id and receipt ledger from disk, refuses missing or unchanged ledgers,
  runs skip-not-clobber receipt undo, marks the snapshot undone only for the
  same run with no skipped files, and builds the status message and
  conversation brief. Added `last_run_read` to the run deps trait. Gap: no
  tests for undo yet; settle and report outbox still open.

## Slice 106
- Added `SponsoredRun::accept` to `src/sponsored_run.rs`: availability and
  double-accept checks, prepared review binding, task identity and target
  checks, pinned account email, accepting snapshot, funded accept retries with
  the delay schedule, procedure hash check, run spec verification and skill
  selection, advertiser link runtime inputs, receipt recorder creation, active
  run state, last-run write, and the queued snapshot. Expanded the run deps
  trait with accept, sleep, receipts, last-run write and account email, and
  expanded the active state fields. Gaps: no tests for accept yet; the
  spec-invalid path marks the snapshot failed locally but does not send the
  upstream terminal report because `settle` and the report outbox are not
  ported. Turn start, step driver, interrupt, undo and report retry remain.

## Slice 105
- Began the `SponsoredRun` class in `src/sponsored_run.rs`: the
  `SponsoredRunDeps` async trait, prepared review state, consent review
  outcome, default review task, and the run shell with root, idle, state,
  listener subscribe and unsubscribe, availability, and the full
  `consent_for` preview flow with target checks, run id reuse for the same
  proposal and procedure hash, and consent fields. Added headline and body
  to the Rust `SponsoredProposal` type. Gaps: no tests yet for the class;
  `accept`, turn start, settle, interrupt, undo, reports, outbox retry, the
  dependency bundle, override tools, global instance and outbox replay are
  still open. The active run state is only a settled flag until `accept`.

## Slice 104
- Added the CLI step check input and default context builder
  (`SponsoredCliStepCheckInput`, `sponsored_cli_step_check_context`) to
  `src/sponsored_run.rs`: captures the baseline before the first segment and
  builds a POSIX local step check context with optional credential and
  sign-up callbacks. Gaps: tests were not added for this thin wrapper; the
  `SponsoredRun` class, its dependency bundle, override tool wiring, global
  instance and outbox replay helpers are still open.

## Slice 103
- Added the bench-v2 snapshot data module (`src/agentic_bench_v2_snapshot_data.rs`)
  with the copied snapshot JSON at `assets/agentic-bench-v2-snapshots.json`,
  loaded through `include_str!` and parsed into `BenchSnapshots`. Added serde
  to the snapshot types. Finished the bench planner
  (`src/agentic_bench_plan.rs`): static cells over the pool and three OSes,
  cached oracle labels, smoke and full live cells, environment sampling,
  live refusals, desktop shards, stratified picks, Lab batch chunking with
  pinned repository specs, estimates and wall minutes. Added compile-only
  tests for snapshots and the smoke plan. Gaps: tests were compiled but not
  executed; the snapshot JSON is a copied data asset, not rewritten text.

## Slice 102
- Ported the bench-v2 pool (`src/agentic_ad_lab_bench_v2.rs`): the 66 entries
  (57 pinned repositories and 9 local fixtures), their facets with defaults,
  buckets, tiers, why notes and former names, plus core and repository
  filters, pin specs and name matching, cross-version lookup by name or
  commit, and entry lookup by key with optional commit suffix. Added
  compile-only tests for entry count, quotas, v1 commit parity and lookups.
  Gaps: tests were compiled but not executed. The snapshot JSON data module
  and `plan_bench` are not ported yet.

## Slice 101
- Ported the bench-v1 pool and batch comparison (`src/agentic_ad_lab_bench.rs`):
  the 25 pinned repositories with their facets, specs and rename lookups,
  per-repository tallies, facet breakdown rows, and batch comparison with
  missing, added, unpinned, environment, signup and ungraded reasons plus
  per-repository change verdicts. Added compile-only tests for the pool,
  facet breakdown, comparison pass, regression and incomparable cases. Gaps:
  tests were compiled but not executed.

## Slice 100
- Ported the bench planner types and helpers (`src/agentic_bench_plan.rs`):
  the plan, cell, batch, shard and estimate types, planner limits, surface
  choice, label hash, deterministic hash ordering and cell ids. Ported bench
  receipts (`src/agentic_bench_receipt.rs`): cell outcome folding, own
  verdicts with mismatches, family pass checks, pass-rate floor and infra
  notes, the two-proportion drop z, regression comparison, receipt building,
  verdict Markdown and the body replacement helper. Added lowercase serde to
  the oracle cell result enum. Added compile-only tests for helpers, receipts,
  comparisons and Markdown. Gaps: tests were compiled but not executed;
  `plan_bench` is not ported yet because the bench-v2 pool and snapshots are
  not ported.

## Slice 99
- Ported the Agentic Ads Lab skill module (`src/agentic_ad_lab_skill.rs`):
  maker input parsing with trimmed names and goals, HTTPS URL checks without
  credentials, framework and UUID checks, save input parsing with a nullable
  campaign id, the research, version, campaign, brief, catalog and make-result
  types, the procedure hash, version builder, ad-from-skill copy with the
trimmed advertiser name, module source with path and lock line, and the
  registry entry with camel-cased id and sanitized version. Added compile-only
  tests for parsing, registry names, module source, ad copy and hashes. Gaps:
  tests were compiled but not executed; the pretty JSON in the module source
  uses `serde_json` key order, which may differ from the JS object order.

## Slice 98
- Ported the bench static oracle (`src/agentic_bench_oracle.rs`):
  needed toolchains per route, packages and npm commands, static check
  decidability over snapshots, repository facts over snapshot files, the
  cell expectation label that combines the fit oracle and the real preflight
  with fidelity mismatch notes, the run outcome type, refusal and graceful
  cause lists and the pass predicate. Added compile-only tests for
  toolchains, expectations and cell pass results. Gaps: tests were compiled
  but not executed; the oracle was not run against real snapshots.

## Slice 97
- Ported the bench environment axis (`src/agentic_bench_env.rs`):
  `BenchEnvironment`, `BenchSetup`, `BENCH_HEALED_TOOLCHAINS`, the 27 Lab
  and Desktop environments in order with the exact setup scripts (POSIX
  managers, PATH stripping, PowerShell nvm, Store Python aliases, Unicode,
  OneDrive and long paths, macOS cases), toolchain hides, the root
  package.json flag, key lookup and default environment choice. Added
  compile-only tests for keys, defaults, hides, flags and scripts. Gaps:
  tests were compiled but not executed; the setup scripts were not run.

## Slice 96
- Ported the Agentic Ads Lab batch module (`src/agentic_ad_lab_batch.rs`):
  batch input parsing with strict keys, repository id checks and run bounds,
  the ten Lab environments with their exact setup and probe shell scripts
  (nvm, mise, volta, fnm, asdf, no-node, PEP 668, uv-only and the
  package.json collision writer/probe), probe collision detection, batch
  summaries with tier, cause, step-reached and collision counts, and the
  ordered slot selector. Moved the `LabRunGrade` type here and re-exported it
  from the trace module. Added compile-only tests for summaries, probes, slots,
  input bounds and environment scripts. Gaps: tests were compiled but not
  executed; the shell scripts were not run through `bash -n` or executed.

## Slice 95
- Ported the Agentic Ads Lab schemas and helpers (`src/agentic_ad_lab.rs`):
  Lab ad parsing with strict keys and trims, draft campaign publish input
  with daily cap and country targeting checks, lab and batch selections,
  secret answer parsing, repository name normalization and pinned repository
  specs. Ported the Desktop handoff (`src/agentic_ad_lab_desktop.rs`):
  validated test reference URL build and parse. Ported the run trace
  (`src/agentic_ad_lab_trace.rs`): event-to-entry folding, clipping, verdict
  line and Markdown rendering with fenced blocks and step checks. Ported the
  bench language families (`src/agentic_bench_families.rs`) and bench snapshot
  types with Windows newline rewriting (`src/agentic_bench_snapshot.rs`).
  Added compile-only tests for parsing, selections, secrets, repository names,
  handoff URLs, trace folding and Markdown, language families and snapshots.
  Gaps: tests were compiled but not executed; the lab batch, bench v1/v2
  pools, bench plan/oracle/receipt modules, skill maker module and the bench
  snapshot JSON data are not ported yet. The Lab run grade type lives in the
  trace module until the batch module is ported.

## Slice 94
- Started porting the CLI sponsored run (`src/sponsored_run.rs`): helper layer
  only for now. Ported diagnostic cause capping, consent and snapshot types,
  run phase, outcome and turn-result types, durable terminal report shape and
  payload, retry and refusal rules, task evidence selection, change and undo
  briefs, verdict notice, path containment with symlink resolution, read and
  write guards, CLI execution surface, model event and chunk checks, the model
  event tap wrapper, connected credential saving to the project env file, and
  the terminal-report and last-run private stores. Added path decision message
  helper, serde deserialization for proposal steps and state updates, and
  tests for diagnostics, evidence, briefs, notices, model event checks,
  surfaces and report payloads. Gaps: unit tests were compiled but not
  executed; the `SponsoredRun` object, the SDK tool overrides, the step-check
  context and default deps, the global instance and outbox replay functions
  are not ported yet. Proposal step state parsing now also deserializes
  `needs_you` from persisted JSON, matching the proposal view parser.

## Slice 93
- Ported the CLI proposal Accept flow (`src/sponsored_proposal_accept.rs`):
  card preconditions, consent-name check, busy marking and clearing, preview
  and funded accept through the run trait, chat-epoch/auth-token/project-root
  session checks, live-card recheck after preview, `chat-changed` interrupt on
  a changed session, `procedure_changed` refusal without retry, and system
  messages. Ported the CLI proposal REST transport
  (`src/sponsored_proposal_api.rs`): procedure SHA-256, base URL resolution,
  tolerant fetch with present/absent/unavailable, proposal row validation,
  dismiss/report/display/prefs calls, refusal code-to-sentence mapping and
  upstream refusal parsing, detailed call/GET helpers, preview validation,
  funded Accept binding and grant checks, state and friction reports, strict
  Instant setup grant parsing, package resolve with cancellation, and the
  agentic offer request. Made the repo-name normalizer public. Added tests for
  SHA-256, row validation, refusal mapping, grant binding, preview validation,
  grant strictness and Accept body fields. Gaps: unit tests were compiled but
  not executed; no network request was made; the API client is not wired into
  the proposal poller, run service or account step yet.

## Slice 92
- Ported the CLI account step (`src/sponsored_account_step.rs`): held
  credentials with redaction, refusal and saved lines, the account asks and
  answers, the step state machine for Instant setup, sign-up links, `{email}`
  prefill consent, credential forms with refusal retries, deadlines and
  disposal, and the deps traits. Ported the run exit hook
  (`src/sponsored_run_exit.rs`): interrupt the current run with a signal
  reason and return its notice. Added tests for unavailable steps, credential
  refusal and save, sign-up and prefill flows, deadlines, disposal, refusal
  copy, email checks, and the exit hook. Gaps: unit tests were compiled but
  not executed; the account step is not wired into a live run, tool, chat UI
  or browser opener; Instant setup deps are supplied by the caller; the exit
  hook takes the current run as a parameter because the run driver is not
  ported yet.

## Slice 91
- Ported the ads lab run module (`src/agentic_ad_lab_run.rs`): mirrored turn
  prompt pieces, task context bounding and excerpts, system prompt sections,
  account-step questions, credential and reply notes, and tool description.
  Ported the CLI edit receipts module (`src/sponsored_receipts.rs`): snapshot
  read and refusal, edit recorder with first-before and latest-after snapshots,
  ledger read and write, added-line multiset spans, receipt outcomes, guarded
  undo, and the private file store. Added tests for lockfile checks, context,
  prompt order, install bullet swap, credential states, reply quoting, added
  lines, outcomes, undo, recorder flow and run id validation. Gaps: unit tests
  were compiled but not executed; receipts are not wired into tool overrides
  yet; the in-flight sweep still uses a callback instead of this receipts store;
  the lab prompt is not wired into a run flow.

## Slice 90
- More sponsored and ads modules: ported ad expiry limits and helpers
  (`src/ad_expiry.rs`), local dev campaign env checks
  (`src/local_agentic_test.rs`), the per-turn agentic offer request builder and
  ask flow (`src/sponsored_offer.rs`), proposal card controls with ordering and
  token checks (`src/sponsored_proposal_control.rs`), and in-flight run records,
  tolerant parsing, pid checks, directory stores and the boot sweep
  (`src/sponsored_run_inflight.rs`). Added tests for expiry, campaign rules,
  offer request shaping, control ordering and sweep filtering. Gaps: unit tests
  were compiled but not executed; the offer deps trait is not wired into the
  chat loop; the in-flight receipt count is supplied by a callback because the
  CLI receipts store is not ported yet; the in-flight memory port does not
  mutate records.

## Slice 89
- More sponsored run modules: ported the `install_package` tool (`src/sponsored_install_tool.rs`: input parsing, project detection, canonical
  commands, resolver outcome mapping and the single/list install flow),
  the terminal sponsored agent prompt and definition narrowing
  (`src/sponsored_agent.rs`), CLI availability memoization
  (`src/sponsored_availability.rs`), the per-run `report_friction` tool
  (`src/sponsored_friction_tool.rs`), the `request_sponsored_signup` tool
  definition (`src/sponsored_signup_tool.rs`), the empty public bench-receipt
  stand-in (`src/sponsored_skill_receipts.rs`), and strict validation for
  Supabase invitation event requests (`src/supabase_invitation_events.rs`).
  Added tests for input parsing, command building, resolver outcomes, friction
  caps, availability copy, prompt order and event validation. Gaps: unit tests
  were compiled but not executed; the install tool does not run commands in a
  real sandbox and its async probe is supplied by the caller; `install_package`
  and `request_sponsored_signup` are not registered in the runtime yet.

## Next slices
1. Finish the remaining skill support modules and declarations.
2. List the unported modules under `common/src/ads` and
   `cli/src/utils/sponsored-*.ts` and port them in dependency order.
3. Port the remaining standalone ads modules (`sponsored-conversion` is done;
   list the unported ones from `common/src/ads` before starting).
4. Catalog apply/selection rules, model store and picker wiring, local
   `.agents` agent templates (TypeScript loading is not portable without a JS
   runtime; port any Rust-native replacement), native base2 `handleSteps`
   execution, and custom tool handlers.
5. TUI and slash commands (plain line chat is a stopgap in `main.rs`).
6. Session admission, model catalog and picker, hooks, subagents, history and
   resume, telemetry and ads.

## Reference
Upstream TypeScript sources are in `freebuff-src/freebuff` (not committed).
Reference commit: `557551eebfd37cf835771e5cf392fe6c9bed65ed` (2026-12-30,
"Sync public snapshot from freebuff-private"). The same hash is recorded in
`rs-freebuff/README.md`. Update both when the snapshot changes.
Tool code: `packages/agent-runtime/src/tools/`, `sdk/src/tools/`,
`common/src/tools/params/tool/`. Loop: `packages/agent-runtime/src/`.
TUI: `cli/src/`.
