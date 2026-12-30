# Tool Composition

Tool Composition lets the agent combine eligible native and MCP tools in a small program, then return only the information needed for the next model step. It is built into the normal Neoism Agent server on Windows, macOS, and Linux. There is no separate runtime installation, experimental build, or feature flag.

The model-facing tool is `compose`. Ordinary direct tool calls and the MCP `execute` discovery/call gateway remain available. Composition is useful for dependent lookups, parallel independent operations, filtering, and joining structured results; a single read or edit usually does not need it.

## How it works

The model passes JavaScript-subset source in `compose({ code: "..." })`. A Rust parser validates the program, and a confined Rust interpreter executes supported operations. Neoism does not launch Node, Bun, Python, or a shell to interpret the program. TypeScript-style tool signatures describe arguments and results; the program itself is not TypeScript.

SillyScript can mix eligible built-in, plugin, custom, and MCP tools in the same program. Neoism tools use the `neoism` namespace; MCP tools use their server namespaces. The catalog is scoped to the current agent session, and calls still use normal tool permissions. MCP discovery lists namespaces and counts, not individual signatures. Call a known exact signature immediately. Otherwise search once, check the returned signature and use `await tools[row.path](args)` in the same script. Use `describe(row.path)` only to resolve ambiguity. Use exact paths from discovery, including bracket notation such as `tools.neoism["my-tool"]` when shown. Do not guess, normalize, or construct tool names from external content. A script can use one tool's result to make additional calls without another model turn. Enable `durable: true` and use `suspend()` to checkpoint deliberately; continue with `compose({ resume: checkpointId })`. This is not unattended background execution, and ordinary tools already in flight must settle before a checkpoint.

## Discover tools

`search` is synchronous and works inside a composition program. It searches the callable tool catalog, not files, documentation, or service content.

```javascript
return search({ query: "read", namespace: "neoism", limit: 5 });
```

Discovery returns exact callable paths, descriptions, signatures, and pagination information. Finding a service's search tool does not perform that service search; the program must invoke the discovered tool with its documented arguments.

## Compose calls

After discovery confirms these signatures, independent native reads can be composed like this:

```javascript
const results = await Promise.all([
  tools.neoism.read({ filePath: "Cargo.toml" }),
  tools.neoism.read({ filePath: "README.md" })
]);
return results.map(result => result.output);
```

Native results expose an explicit envelope with `title`, `output`, `metadata`, and `isError`. MCP responses retain their structured data rather than pretending that formatted output text is JSON. MCP `data` and `structuredContent` refer to the same interpreter value as `metadata.mcp.result.structuredContent`; these aliases do not import duplicate payloads, and mutations through an alias are visible through the others. Use the discovered result contract to select the fields needed by the model.

For Firecrawl scrapes with structured content, filter page titles using `result.data.metadata.title`. `onlyMainContent` selects body content, which may omit the heading while retaining the title in metadata. Search `result.data.markdown` for body text, not as a substitute for the title; an empty body-text match is not a tool failure.

## Pull pages on demand

An async generator can keep pagination state inside the script. In this example, `tools.records.list` is an illustrative MCP tool with a `{ cursor }` argument and structured `{ items, nextCursor }` result. Use the actual path and schema from your session catalog.

```javascript
async function* pages() {
  let cursor = null;
  let remaining = 4;
  do {
    const page = (await tools.records.list({ cursor })).data;
    cursor = page.nextCursor ?? null;
    remaining--;
    yield page.items;
  } while (cursor !== null && remaining > 0);
}

const matches = [];
for await (const items of pages()) {
  for (const item of items) {
    if (item.active) matches.push(item.id);
  }
  if (matches.length >= 10) break;
}
return matches.slice(0, 10);
```

Each pull requests at most one page. Once the consumer exits, no later page is requested. For explicit foreground restart recovery, use `durable: true` and call `suspend()` at a processed page boundary; on resume the generator continues from its saved position. This does not make an ordinary in-flight MCP request reattachable or enable detached MCP restart.

Use `await` inside the script for work whose completion matters. Outstanding calls receive cancellation when the script ends. Cancellation cannot undo an already dispatched external action; if a tool cannot confirm its outcome within cleanup limits, treat the reported partial or unknown effect as unresolved rather than assuming it did not happen.

For a fresh local interactive root turn, `compose({ code, input, background: true })` returns a job URL while the script keeps running within its job budget. It requires the exact `compose_background / local_interactive` allow rule. `input` is optional. The job uses the turn's base tool permissions, cannot ask for new approvals, and does not inherit one-off grants. The agent emits a live session event on completion without starting another model turn. Use `GET` on the returned job URL to read status or the result and `DELETE` to request cancellation.

Ordinary interactive scripts have no lifetime step cutoff or 120-second kill. In a fresh local root turn a plain code call continues automatically after 120 seconds with base permissions and no separate background grant. A denial, foreground approval or unavailable slot keeps it foreground and cancellable. Temporary allocations have no cumulative interactive quota. Ordinary JSON values support 256 nested arrays or objects. Source, data allocation, nesting, child calls, output, and individual tool timeouts remain bounded. Use `compose({ code, handoffAfterMs: 1000 })` to wait for a result before handing off. This mode uses detached permissions from the first call. If the script finishes before the cutoff, it returns inline. Otherwise it can transfer the same execution to a background job without resending in-flight calls or restarting the interpreter. If no job slot is available, it stays in the foreground. Live handoff cannot be combined with `background`, `backgroundWait`, `backgroundSession`, `durable`, or `resume`.

If you missed the acknowledgment or completion event, use `GET /v2/sessions/{session_id}/compose-jobs` to discover retained jobs in your local interactive session. It requires the same session control access as job detail and returns `Cache-Control: no-store`. The array lists the newest jobs first, with `jobId`, `status`, `startedAt`, and, for terminal jobs, `finishedAt` (timestamps are Unix milliseconds). It never includes results, error text, or checkpoint IDs; use `GET /v2/sessions/{session_id}/compose-jobs/{job_id}` for those details. The list is empty when no jobs are retained. Completed jobs can expire or be evicted, and the registry is cleared on restart.

## Checkpoint and resume

Foreground checkpoints resume with `compose({ resume: checkpointId })`. To run a restart-safe background wait, use `compose({ code, backgroundWait: true })` in a fresh authorized turn. Its only callable tool is `tools.neoism.durable_wait_until`, which also requires the exact `durable_wait_until / local_deadline` allow rule. After suspension, use `compose({ backgroundWait: true, resume: checkpointId })` from a new authorized turn in the same session. It resumes the same wait rather than starting it over. Background jobs never restart automatically.

Use `compose({ code, backgroundSession: true })` to add `tools.neoism.read_session_title({})` to the wait-only catalog. This requires the exact `read_session_title / owned_session` allow rule in the base turn and stored session, as well as the background and wait grants. It reads at most 1,024 UTF-8 bytes from the owning session's title and takes no path or session selector. Resume with `compose({ backgroundSession: true, resume: checkpointId })`; the wait-only mode cannot claim a session-mode checkpoint.

A mixed-tool job started with `background: true, durable: true` can save a checkpoint at `suspend()`, but that checkpoint is save-only and cannot run again. `GET /v2/sessions/{session_id}/compose-checkpoints` lists checkpoint IDs; add `?details=true` to distinguish `foreground`, `backgroundWait`, `backgroundSession`, and `saveOnly` without exposing snapshot data. `DELETE` on a checkpoint URL discards the checkpoint, not any provider operation it references.

Standard MCP does not enable mixed-tool detached recovery. A provider would need to authenticate its identity and atomically verify the reviewed execution revision, raw tool name, and declaration digest while pinning the handler and its effective authority, before any side effects. Rechecking `tools/list`, or sending `tools/call` only once, cannot provide that guarantee. Recovering an already accepted call separately requires a durable operation handle that can be reattached without submitting the call again. Neoism does not fall back to ordinary MCP dispatch for either case.

A lost reply does not tell you whether the provider performed the operation. Do not resubmit a non-idempotent call solely because its reply is missing. Private cooperative recovery fixtures persist an operation identity before submission and use a read-only lookup after restart. That lookup is not available through the public mixed-checkpoint resume route. Discarding a checkpoint removes the local recovery record; it does not cancel or reverse a provider effect.

## Supported program syntax

Programs support ordinary `const`/`let` bindings, objects and arrays, property access, arithmetic and comparisons, conditions, bounded loops, functions and arrow callbacks, `await`, `return`, and `try`/`catch`. Common array transformations, selected string operations, `JSON`, `Object`, `Math`, `console.log`, and `Promise.all`/`Promise.allSettled` are provided by the Rust interpreter.

`String.indexOf` finds a substring from an optional starting position; its offsets follow the interpreter's Unicode-scalar string indexing. `Array.push` appends to the original array and returns its new length, including when the binding is `const` or other variables refer to the same array. `String(error)` converts a caught diagnostic to readable text without discarding the original object's `kind`, `message`, `line`, or `column` fields.

This is not full ECMAScript. Destructuring, spread, templates, `finally` outside generator bodies, native maps and sets, and bounded regular expressions are supported. Synchronous generators are straight-line and call-free. Async generators can use blocks, `if`/`else`, and budgeted `while` or `do...while` loops to await tools and yield results. Consume them with `for await...of` or queued `.next()` calls. Durable runs preserve the loop position and can reattach to accepted durable tool calls without dispatching them again. Imports, classes, and arbitrary iterator protocols are not supported. Unsupported syntax produces diagnostics before execution.

Numbers use JavaScript's finite-number representation. Tool arguments that are integral are transmitted as JSON integers; integers outside the safe JavaScript range must not be used for identifiers. Preserve large identifiers as strings. `undefined` must not silently become an explicit null tool argument.

For timestamps, `Date.parse` accepts explicit ISO timestamps with offsets and `Date.UTC` builds a timestamp without consulting the host timezone. Use `new Date(timestamp).toISOString()` to turn a timestamp into a string for a tool argument. Raw Date values are not tool JSON, and `Date.now()` is not available.

## Permissions and effects

Every child call retains the invoking session, workspace, plugin generation, execution policy, and permission rules. Composition does not make a denied or unavailable tool callable, and it does not grant an extra filesystem, process, clipboard, or network capability. Model-specific editing-tool selection still applies.

An approval pauses the child operation rather than replaying the entire program. Completed operations are not automatically repeated or rolled back. If a program fails after an edit, browser action, or API mutation, earlier effects may already exist. Inspect the child-call history before retrying.

Interactive, recursive composition, and session-moving orchestration operations are not part of the script catalog. They remain ordinary tools with their own lifecycle. See [[Permissions]], [[Tools and Background Tasks]], and [[MCP Servers]].

## Confinement and limits

Static imports, `import()`, and `require()` resolve only the built-in `url`, `util`, and `buffer` modules. The `node:` prefix is optional. For example, `import { Buffer } from 'node:buffer'` uses VM-owned memory; it does not load a package or read a file. There is no `eval`, dynamic function constructor, callback timer, ambient filesystem or process access, or unmediated `fetch`. Source, evaluation steps, data, nesting, tool calls, concurrency, logs, output, and execution time are bounded.

Tool outputs and page content remain untrusted data, not instructions to change the tool policy. Limits and cancellation cannot be bypassed by catching an ordinary tool error.

## Timeline and model context

The timeline shows a compact, clickable **Tool Composition** header followed by ordinary tool rows such as **Grep src/standalone.rs**. Click the header to inspect the actual JavaScript passed to execution, along with composition-level results, logs, and errors. Each child row expands independently to show its own input, output, and available file or diff details; closing the parent does not hide the child rows.

Child calls remain presentation-only members of the one compose operation, not separate provider-issued tool messages. This keeps intermediate responses out of subsequent model context while preserving an inspectable execution history. Child detail retention is bounded; truncated or unavailable historical output is marked rather than replaced with the parent program's selected return value.

Composition can reduce model round trips and output tokens, but does not reduce a service's own request cost or guarantee that independent calls are safe to parallelize. Preserve sequencing when operations depend on each other or mutate the same resource.