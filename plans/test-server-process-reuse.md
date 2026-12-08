# Test suite: reuse parked server processes across fixtures

## Idea

Every server boot in the tests pays process start + JIT (Roslyn/MSBuild/F# core) + SDK
resolution before any real work. Instead of killing the server when a test client is
disposed, end the LSP session, park the bare process, and hand it to the next boot with the
same args/env/SDK. The fixture pool keeps reusing *loaded* solutions; this reuses *processes*.

## Measurement (2026-12-08, macOS, 10 cores, SDK 11)

Cold = new process; warm = same process, workspace folder swapped to a fresh fixture copy
(also pays for tearing down the old workspace). Both time copy → load → first `hover` →
first `textDocument/diagnostic`.

| Fixture | Cold | Warm | Saved |
|---|---|---|---|
| small console project | 3.9–4.5 s | 2.2–2.5 s | ~1.9 s (~45 %) |
| Razor MVC project | 5.5–6.0 s | 2.9–3.2 s | ~2.7 s (~48 %) |

A full run (404 tests, ~3 min wall) boots 204 servers (116 of the small console fixture, 42
Razor). ~2 s × 204 over 10 slots ≈ 40 s off wall time; the same share on smaller CI runners.

## Server

- `$/csharp/reset` request, sendable any time (no `shutdown` first), behind a hidden
  `--allow-reset` flag. It ends the whole session instead of resetting fields, so "known 0"
  is whatever a fresh boot builds.
- Transport (`Runtime/JsonRpc.fs`): reads are unbuffered (`readLine` takes a byte at a
  time, the body exactly `Content-Length`), but the next read starts as soon as a message
  is dispatched, before its handler runs. Add a "final message" mode: on `$/csharp/reset`
  the server starts no further read, drains/cancels handlers as on EOF, writes the reply and
  stops — nothing past the reset message is consumed from stdin. The client uses the same
  mode (below), so build it once in the transport.
- The reply must be the last byte written: clear the `Logging` trace client and level
  (`$/logTrace` is sent with `Async.Start` from a process-wide provider) before replying;
  the `ShuttingDown` phase already drops other notifications.
- `startCore` loops, with stdin/stdout opened once outside the loop: tear down the session
  (workspace as in `ClientShutdown`, tick timer, state actor, transport), reply, then start a
  new state actor + transport on the same stdin/stdout with the CLI-derived `Config`.
- Parked = as bare as a fresh boot before its first read: only `startCore` waiting on stdin.
  Carried over: JIT'd code, loaded assemblies, the MSBuildLocator registration, and
  (fine) a live MSBuild BuildHost — if session teardown kills it, keep it process-wide.
- `initializeMSBuild` runs on every `initialize` and `RegisterInstance` throws the second
  time: skip when `MSBuildLocator.IsRegistered`.
- Re-establish per session: `Logging` trace client/level. `CultureInfo` comes from CLI args
  and env, both in the park key, so it carries over unchanged.
- Already safe across sessions: the analyzer cache (`ConditionalWeakTable` on `Solution`)
  and the Razor reflection cache (keyed by type).

## Test harness

- Park key = (server args, extra env).
- Start servers in a stable CWD, not the fixture temp dir (deleted on dispose): a dedicated
  empty temp dir, not under the repo, whose `global.json` would switch every test's SDK.
  The server uses CWD for SDK selection (`MSBuildLocator.QueryVisualStudioInstances`
  defaults to it), relative `--solution`, and the workspace root fallback when `initialize`
  has no `rootUri` (tests always send one).
- `global.json`-patched fixtures (`rentFixtureWithSdk`) are left out: their SDK is picked
  from the fixture dir as CWD, which a stable CWD never sees.
- `LspTestClient.Dispose`: send `$/csharp/reset` through the client transport's final
  message mode — today the client starts a stdout read right after each inbound message, and
  one outliving the reply eats the next session's first bytes. Tear the transport down and
  park the process (stdin/stdout/stderr only) in `poolManager`. Kill instead if reset
  failed/timed out or the process exited. Reset client-side per-test state (rpc log,
  progress, diagnostics).
- Test outcome: `Dispose` can't see it (NUnit records the failure only after `Dispose`
  returns), so park as pending, tagged with the test id, and release to the pool, or kill,
  from an assembly-level `ITestAction.AfterTest` once the outcome is known.
- Stderr: the reader today is a loop of `ServerStderrLineRead` posts into the owning
  client's mailbox; move it onto the parked-process record with a sink each new owner swaps
  in.
- `bootClientAsync` takes a parked process for the key, else starts one. A parked process
  holds its semaphore permit and is evicted like an idle pooled instance (TTL/saturation).
- No opt-out needed: reset is valid after `shutdown`, so shutdown-phase tests park as usual,
  and a test that sends `exit` leaves an exited process, which is discarded, not parked.

## Steps

1. ~~Measure~~ — done, worth it.
2. Server reset + `IsRegistered` guard + test: load fixture A, reset, load B; B shows nothing
   from A, and `debugInfo` after reset + `initialize` matches a fresh process (modulo
   timestamps/paths).
3. Harness parking; full-suite wall time before/after, locally on SDK 10 (step 1 measured
   on SDK 11).
4. Run the suite a few times in shuffled order to catch cross-test leakage.

## Risks

- State leaking between sessions → order-dependent failures; mitigated by killing on any
  test failure (via `AfterTest`) and by step 4.
- Memory growth from path-keyed MSBuild/Roslyn caches in long-lived processes; bounded by
  TTL eviction.
