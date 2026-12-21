# Changelog

All notable changes to Rift are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This changelog was backfilled from git history and release tags; it summarizes user-facing
changes and omits internal refactors, CI, and test-only commits. See the git log for the full
record.

## [Unreleased]

## [0.26.0] - 2026-12-21

### Added

- **The `chaos` behavior from Mountebank 2.10.0** (#1850). In the `behaviors` array,
  `{"chaos": {"errorRate", "errorStatusCode", "latencyRate", "maxLatencyMs"}}` turns a share of
  responses into an error (the status, default `500`, with the headers kept and an empty body) and
  delays a share by up to `maxLatencyMs` (default 1000). Fields are validated in Mountebank's words.
  As in Mountebank, a `chaos` key in the `_behaviors` object form is ignored. The rolls draw from the
  imposter's random stream, so `_rift.scriptEngine.seed` makes them replay. On an injected error
  the imposter's `defaultResponse` body, if it has one, takes the empty body's place, as in
  Mountebank. A lone `chaos` element was refused with `Unrecognized behavior` before.
  **Stored configs:** a `chaos` key that an engine up to v0.25.0 kept as an inert custom key now
  runs when the config is replayed from a `--datadir` or a store. That covers a `chaos` written
  beside another behavior in one element and, because the writer stores `_behaviors` in the array
  form, a `chaos` written in `_behaviors` too.

### Changed

- **The Mountebank oracle moves to 2.10.0** (#1850): the differential harness, the mbTest suite
  (`MBTEST_REF` v2.10.0) and the coverage baseline run against it, and the docs state compatibility
  with Mountebank 2.10.0. Its other changes (csv-parse 7.0.3, http-proxy-agent 9, the smtp
  libraries, node >= 20.19) change nothing Rift mirrors.

## [0.25.0] - 2026-11-23

### Fixed

- **An imposter and the intercept listener can no longer share a port** (#1841). Each checked
  whether the other held the port, bound, and only then made its own claim visible, so an imposter
  created on a port while the intercept listener was starting on it (or the other way round) passed
  both checks. On macOS both binds then succeeded and the port's clients were split between them;
  Linux refused the second bind. The reservation and the imposter's claim are now one step against
  each other: exactly one gets the port, and the other fails with the existing `already in use`
  refusal. The admin API, front door and metrics listeners reserve the same way, which matters for
  an embedder starting them through the C ABI while it creates imposters. `PortReservation::new`
  is unchanged; the new `PortReservation::try_new` refuses a port an imposter accepts on.

- **Overlapping reloads no longer mix two configurations** (#1840). `POST /admin/reload` reads its
  source, then applies imposters, front-door routes and intercept rules as three separate steps,
  and nothing serialized two reloads: one reload's imposters could end up with another's routes,
  and a reload that read an older file could finish last and win. Reloads now run one at a time,
  from reading the source to the last swap; a reload that arrives meanwhile waits, then reads the
  newest content. `ImposterManager::reload_gate` is the gate, for embedders that reload too.

- **The plain `librift_ffi` release asset is wasm-free and keeps the Quamina prefilter on every
  platform** (#1798). The release built the library with the server binary's feature flags, so on
  five of seven targets the default asset carried `wasm` (against #1753) and lacked
  `quamina-matching` (#777). It now builds with the library's own defaults.

- **An imposter source that takes over a datadir imposter's port removes the file that imposter left**
  (#1821): an apply entry tagged ephemeral (a `--configfile` imposter on `POST /admin/reload`, or an
  embedder's `apply_desired`) could take over a port without removing the runtime `{port}.json` of the
  datadir imposter it replaced or retagged. On a reload this needs an admin write to the port after
  the reload's datadir scan, or a concurrent `PUT /imposters` replace that loses the port to it. That
  file made every later reload fail with "declared by both stores", and brought the old imposter back
  once the source stopped declaring the port. A reload still refuses a port whose file was already in
  the datadir, and a startup source still leaves a colliding file alone: it is skipped and named.

- **An admin change finishes when its client disconnects** (#1801): hyper drops a connection's
  handler when the peer goes away, so a client that hung up after sending its request stopped the
  change at its next wait. A `PUT /imposters` could be applied to only some ports, and a delete could
  leave its imposter serving with its file already removed. Every admin request now runs on its own
  task once authorized, as Mountebank's handlers run to completion; only the response is lost. An
  admin handler that panics now answers `500` instead of resetting the connection. `/__rift/` gateway
  traffic is unchanged: a client that hangs up still cancels its request, as on the imposter's port.

- **A replaced imposter no longer comes back on restart after its port went to a failed create**
  (#1800): a `PUT /imposters` replace keeps `{port}.json` for its own create to overwrite. When a
  concurrent create took the port and then failed its datadir write, the port was left vacant with the
  replaced imposter's file still there, and the next start loaded it. Now the failed create's rollback
  removes the file when the port is still vacant. A create from a datadir load or reload still never
  touches its own input file. A create whose admin request is dropped while its rollback waits still
  leaves the file (#1801).

- **With a shared journal, sequencer or proxy store, a write racing a delete and same-port re-create no
  longer wipes the new imposter's state** (#1803): a stub replace, delete or patch, a `PUT /imposters`
  restart, `DELETE …/savedRequests`, `DELETE …/savedProxyResponses` or a space teardown looked the
  imposter up and then cleared the backend by port, so a delete and re-create in between lost the new
  imposter's recorded requests, response cycles or recordings. The lookup and the clear now run under
  the manager's persist lock, as a delete's do. The private default backends were never affected. An
  apply that loses its imposter to a concurrent delete now reports the port as failed (`NotFound`)
  instead of patching the deleted imposter and reporting `stubPatched`.

- **A proxy forget no longer removes a newer recording than the one it decided about** (#1776): both
  the shadow check and an edit decide what to forget a step before they forget, so a forget could take
  a recording that had landed in between, costing a second upstream call and a duplicate stub, or
  leaving a live stub the store no longer knew. A recorded stub now keeps the token of the claim that
  settled it, and a forget names that token. A request forgets every recording behind the stub that
  answered, and deleting an older copy of a recording keeps the newer one.
- **A proxy settle that recorded nothing no longer leaves a stub** (#1777): a `proxyOnce` request in
  flight across a clear or restart, or one whose store failed the settle, still inserted a stub. That
  stub answered as a recording no store held and stacked beside the current one, and after a failed
  settle it stopped the signature retrying. A store at its signature cap still gets the stub, and
  `proxyAlways` still appends. A request in flight across a clear now leaves no stub where Mountebank's
  would land, so the next request forwards once more.
- **A proxy recording forgotten mid-request no longer leaves a stub the store cannot see** (#1778): when
  an edit forgot a recording between a request's claim and its lookup, the request recorded a stub
  with no claim, so later bookkeeping missed it and a second request could stack another. The request
  now claims once more and records with that claim. If another request holds the claim, it forwards and
  leaves the recording to the holder. A custom store that keeps answering `AlreadyRecorded` with nothing
  to look up now forwards each request with no stub, where before one unclaimed stub stopped forwarding.
- **An apply no longer fails over a port a concurrent delete already removed** (#1774): a `PUT
  /imposters` or reload sweep took the port's `NotFound` as a failure, so the whole request could
  answer `500` when the port was exactly as asked. The port is now counted in neither `failed` nor
  `deleted`, since this apply did not delete it, which is what `delete_all` already does.
- **A same-port re-create is no longer told `304` for new content by a racing delete or a failed
  create** (#1762, completing #1301): a create that read the port's load floor before a delete
  recorded it could claim the freed port with a clock that never saw that floor, and a create whose
  datadir write failed left no floor for the stamps it had served. A create now reads the floor again
  after its claim, before it answers anyone, and a rollback records its floor.
- **A create that loses the race for a port no longer answers requests** (#1764): two creates on one
  port can both bind, and the one that lost the claim answered with its own config until it found
  out, then returned `PortInUse` as if nothing had run. Its requests also landed in the port's shared
  journal. Accept loops now wait for the claim before their first accept. A connection the kernel had
  already queued on the loser's socket is closed unanswered, so a client racing two creates can see a
  closed connection or a timeout, never the loser's response.
- **A scenario write that decided "no change" no longer moves the state unstamped** (#1780): a set,
  delete or clear of a key gating a conditional stub decided whether it moved the state a step before
  it wrote, so it could put back a state a racing transition had just left with no stamp. A client on
  `If-Modified-Since` alone then stayed on `304`. A set now decides against the value its
  compare-and-set replaced, a delete uses `set_key_ttl` with a zero TTL to delete and report in one step,
  and a clear re-checks the stamp map. On these keys only, `rift_flow_state_ops_total` now counts sets as
  `compare_and_set` and deletes as `set_key_ttl`, and a custom store without `set_key_ttl` records
  `set_key_ttl` `error` on each such delete, though the delete succeeds. Deleting a stored `"Started"`
  costs a poller one extra `200`.
- **A scenario transition during a stub scan no longer gives a no-match** (#1781): a scan read the state
  once per gated stub, so a transition mid-scan could fail every gate though every state had a stub, and
  under `defaultForward` the request went upstream. A scan now reads each scenario once, which also
  removes a store read per extra gate of a scenario.
- **A stalled scenario transition no longer takes `Last-Modified` backwards** (#1779): nothing ordered
  two transitions' stamps as they landed, so a stalled one could put a lower stamp over a higher one. A
  client revalidating with `If-Modified-Since` alone then stayed on `304` until the next transition. A
  scenario's stamp now only rises.
- **A TCP fault on an open HTTP/2 connection resets only its own stream** (#1782): a fault stub added
  under a connection already on HTTP/2 aborted the whole connection, killing every other stream on it.
  It now resets the one stream, as on the admin and front-door listeners. A delete that cuts off an
  HTTP/2 request also resets that stream now, where it aborted the connection, and the connection ends
  through the shutdown already under way.
- **A state write from a getter on a script's answer is no longer lost** (#1785): the state was saved
  before the answer was read out of its JS object, so a getter on the answer, on a thrown value's
  `message` or on a decorate's `config.response` wrote to a state nobody would read again, unless another
  request happened to be in flight. The answer is now read first, then the state saved, then the answer
  sent.
- **A job left behind by a finished script no longer fails another request** (#1786): when a run
  answered with another run of its imposter in flight, what it left queued passed to that run, and a
  throw in it failed that unrelated request with the other script's error. The throw is now logged and
  dropped. A request waiting on a promise only that job would have resolved fails as a promise that never
  settled, about 30 ms later, rather than with the throw's message.
- **A request keeps one script state across a restart** (#1784): each hook loaded the imposter's state
  on its own, so a `PUT /imposters` between two hooks of a request split it, and a response `inject` did
  not see what its predicate had written. A request now runs every hook on the state it started with,
  and a restart takes effect from the next request. Since #1799 a plain `PUT /imposters` also cuts
  such a request off.
- **A delete no longer wipes the imposter that took the port** (#1763): with a shared journal,
  sequencer or proxy store, a delete cleared the port's entries up to 5 seconds after freeing the port,
  so a same-port create lost its recorded requests, response cycles and recordings. The clears now run
  before the port is freed, and a replace's delete takes the same lock. A scenario transition during a
  delete no longer repeats its stamp on the next imposter (part of #1762), and a replace that loses to
  a concurrent delete now creates its config rather than reporting a failure.
- **A failed create no longer removes the imposter that took its port** (#1773): when a create's
  datadir write failed, the rollback removed whichever imposter held the port by then. That one
  left the port table with its listener still answering, unreachable by any delete until a restart.
  The rollback now removes only its own imposter, under the lock a delete that unlinks holds.

### Changed

- **`wasi:http/types` imports are admitted** (#1758) for every component; `wasi:http/outgoing-handler`
  is still refused, so no component can make a request. `should_inject_wasm` (rift-mock-core) returns
  a `WasmAnswer` (a decision, or an http component's response) instead of a `FaultDecision`.

- **Rhai, JavaScript and templates read the imposter's clock and seed** (#1756), as wasm, flow-state
  TTLs and `_rift.fault` already did. Rhai `timestamp_header()`, JavaScript `Date.now()`/`new
  Date()`, and the template `now` (and `{{NOW}}`, `{{DAYS±N}}`) read the imposter clock, or a
  request's `X-Rift-Now`. JavaScript `Math.random()` draws from the seeded stream. This holds in
  `_rift.script`, Mountebank `inject`/`decorate`/`wait` functions, and for Mountebank scripts of
  several imposters sharing a worker. On wall time with no seed nothing changes. Timers keep real
  time.

- **Script engine names are parsed in one place** (#1750): `ScriptEngineKind` (`rhai`, `javascript`
  or its alias `js`, `wasm`) replaces seven hand-written allowlists, with the same error messages.
  `wasm` (and a `.wasm` file) is recognised and refused with `engine "wasm" is not available in this
  build` until the engine lands (#1751); rift-lint's W016 accepts it. The wire field stays a string,
  so an unknown engine still decodes and fails when admitted.

- **A plain `PUT /imposters` cuts off the requests an imposter it keeps is still answering** (#1799),
  as Mountebank's recreate destroys their sockets: the connection closes without a response (over
  HTTP/2 only its stream resets), as on `DELETE /imposters/{port}`. Before, such a request was
  answered after the reset. The listener and idle keep-alive connections stay. `?reconcile=true` and
  `POST /admin/reload` cut nothing on the imposters they keep unchanged.
  `ImposterManager::restart_runtime_state` does the cut, so an embedder calling it gets it too.

- **`ImposterManager::restart_runtime_state` is now `async`** (#1803), since it takes the persist lock.
  New `ImposterManager::clear_recorded_requests` and `retain_recorded_requests` hold the port while they
  clear; prefer them to the `Imposter` methods on a shared journal.

- **`LocalProxyStore::record` answers `Err(ProxyStoreError::StaleClaim)` for a stale token** (#1777),
  where it answered `Ok(())`. This is a new variant of a `#[non_exhaustive]` error. A custom store that
  keeps answering `Ok` keeps working, with that request's stub stacking as before.

### Removed

- **`rift_mock_core::scripting::{ScriptPool, CompiledScript, ScriptPoolConfig}`** (#1750): public but
  never used by the engine (scripts run on `MbPool` and `spawn_blocking`). An embedder that named them
  must drop them.

### Added

- **Read a kept wasm instance's state: `GET /imposters/{port}/wasm/snapshot`** (#1794). With
  `instance: "imposter"` a twin's state is its guest memory, which nothing outside it could read. A
  component may now export the optional `rift:mock/introspect` interface (`snapshot: func() ->
  result<string, string>`) and the route answers its JSON text byte for byte, with
  `X-Rift-Fuel-Used`; `?instance=<id>` picks one of the ids `GET …/wasm/instances` lists. A
  snapshot does not perturb the run: it waits for the instance as a request does, `state` is
  read-only for the call, `wasi:random` draws from a throwaway stream, and it is neither recorded
  nor counted as a call. The route never instantiates. A trap drops the instance and counts in
  `rift_wasm_instance_drops_total{reason="snapshot-trap"}`.

- **`_rift.script.instance: "imposter"` keeps one wasm instance across requests** (#1793), so a
  twin's guest memory is its state. An instance is keyed by the component's SHA-256, its `export`
  and its `knobs`: it survives stub edits that keep it referenced (a fault-window stub added in
  front and removed, a move, a replace with new predicates, a reload), and two stubs with the same
  key share one. A call runs on a task of its own, so a client that hangs up does not cut the guest
  mid-change; a trap or a deadline miss drops the instance. Each call reads its own request's flow,
  random stream (`rngKey` included) and clock. `GET /imposters/:port/wasm/instances` lists them;
  `rift_wasm_instances` and `rift_wasm_instance_drops_total` count them; `rift wasm check --instance
  imposter` replays against one.

- **`_rift.script.export: "http"` serves a standard `wasi:http/proxy` component** (#1758): a
  component built by `componentize-js`, `componentize-py`, TinyGo or the `wasip2` crate answers the
  whole response, with binary bodies and repeated headers kept. Knobs arrive as the `RIFT_KNOBS`
  environment variable. Without `export`, a component exporting only `wasi:http/incoming-handler`
  runs as `http`. `rift wasm check --export http` replays a corpus against one, binary recordings
  included. See `examples/wasm/http-twin`.

- **`_rift.scriptEngine.rngKey`: request-keyed random streams** (#1795). With a `seed`, each
  request whose key parts (`header:<name>`, `query:<name>`, `method`, `path`, `body:<pointer>`) are
  present draws from its own stream, picked by the seed, the key and how many earlier requests had
  that key. A seeded replay therefore holds under concurrent requests, for `wasi:random`,
  `_rift.fault`, template `randomInt`/`uuid` and JavaScript `Math.random`. A bad key or a missing
  seed is refused at admission (`400 bad data`), never on decode. `rift wasm check` honours it.

- **A `-wasm` flavour of `librift_ffi` per platform** (#1798): `librift_ffi-<classifier>-wasm.<ext>`,
  the C-ABI library with the WebAssembly engine, so an embedder runs components in-process without a
  source build. Same `.sha256`, self-contained check and `ffi-manifest.json` entry (platform
  `<classifier>-wasm`, `"wasm": true`; every entry now carries `wasm`). `rift_build_info().features`
  says which one is loaded.

- **Recorded requests carry their imposter-clock instant** (#1796): `_clockMs` and `_clockSource`
  (`"frozen"` or `"header"`) when the request arrived while the imposter's clock was frozen or it
  named its own `X-Rift-Now`. `timestamp` stays wall time, and a request recorded on wall time
  prints exactly as before. In `savedRequests`, the imposter view and both SSE streams.

- **`rift wasm check`: replay a saved recording against a component, offline** (#1759). The corpus
  is the saved imposter (`rift save`): its stubs replay in document order through `rift-verify`'s
  request generator (now a shared library module), against the component run in-process with one
  flow store for the run, and every differing field is reported (`--fields status,body,body.$…,
  headers.<name>`; `--json`). Exit `0`/`1` drift/`2` error. Proxy-recorded stubs now carry
  `recordedAt` (epoch seconds), and the check freezes the clock there for each stub.

- **A content-addressed component registry** (#1757). `POST /components` uploads a wasm component
  (`application/wasm`, validated as admission validates one), `GET /components[/{sha256}]` lists
  them with the imposters that reference them, and `DELETE /components/{sha256}` removes one (`409`
  while referenced). A `_rift.script` runs one with `component: "sha256:<hex>"`, so a remote Rift
  runs a component without a file on its host. With `--datadir`, uploads persist under
  `components/` and reload at startup with their hash re-checked. A config naming a component the
  server lacks still loads from `--configfile`/`--datadir` (a script error when served) and is
  refused with `400` at the admin API. **`--strict-wasm <file>`** (`RIFT_STRICT_WASM`, rcfile
  `strictWasm`, FFI `strictWasm`) admits only listed hashes, at upload and at every write that
  admits a stub. rift-lint: `E064` (malformed `component`), `E065` (`component` under a non-wasm
  engine).

- **`_rift.scriptEngine.seed`: seeded randomness per imposter** (#1755). One SplitMix64 stream per
  imposter feeds `_rift.fault` rolls, the template `randomInt` and `uuid`, and a wasm component's
  `wasi:random` (`random`, `insecure`, `insecure-seed`). With a seed it restarts from that seed at
  every create, recreate and `restart`, so requests sent one after another replay byte for byte
  (with a frozen imposter clock where time appears in a response). Without one it is
  seeded from OS entropy, the same code either way. A seed that is not an unsigned 64-bit integer
  still decodes (a stored config replays), runs unseeded and is logged.

- **`rift:mock` is a published, versioned contract** (#1797). `docs/features/wasm-wit.md` specifies
  every `state` and `handler` function (missing keys, `cas` with `expected = none`, TTLs, flows,
  error strings, `init`), what a host must virtualise and what it must not link. Each release
  attaches `rift-mock-wit-<version>.tar.gz`: the WIT, a conformance guest with its script of
  `state` calls and expected results, and the guest built. Compatibility policy: an additive change
  (a new interface or optional export) bumps `0.1.x` and never alters an existing interface; a
  breaking change bumps to `0.2.0`, and Rift keeps linking `0.1.x` for one release.

- **`script_engine_bench`: what a `_rift.script` call costs in Rhai, JavaScript and wasm** (#1760).
  Cold compile, warm instantiation, a trivial call and a flow-store round trip, recorded in
  `docs/performance/index.md` and `docs/features/wasm-scripting.md`. A warm wasm call measures
  about a tenth of the JavaScript path. CI runs each benchmark once against the counter-twin
  example.

- **Each imposter has its own clock** (#1754): `GET/PUT/DELETE /imposters/{port}/clock` freeze it
  at an instant (`{"nowMs": …}`), step it (`{"advanceMs": …}`) and put it back on wall time, and with
  `_rift.scriptEngine.clock: "header"` a request's `X-Rift-Now` is its own instant (a malformed one
  is `400 bad data`). The built-in flow store's TTLs and a wasm component's `wasi:clocks` read it, so
  a 24-hour window no longer takes 24 hours to test. Runtime state: never persisted, wall again on
  restart and recreate. Deliberately not readers: `Last-Modified`, journal timestamps, scenario
  stamps, proxy latency, a guest's `sleep`, and a `FlowStoreProvider`'s store. Rhai, JavaScript and
  templates read it in #1756.

- **The `wasm` feature's cost is measured, and its split recorded** (#1753): the `rift` binary and
  images ship with the engine, and `librift_ffi` does not by default (stripped release, macOS arm64:
  binary 24.9 → 38.6 MB, cdylib 22.4 → 35.0 MB with `--features wasm`). `rift_build_info().features`
  reports `wasm` only when built in. CI now lints `rift-http-proxy` without `wasm`, and builds and
  checks a wasm-flavour musl cdylib for self-containment; the `Decision Sweeps` workflow gains a
  `wasm-sizes` run. See [Build features](docs/embedding/ffi.md#build-features).

- **`--allowWasm` admits sandboxed wasm components apart from `--allowInjection`** (#1752): a
  `_rift.script` with `engine: "wasm"` no longer needs `--allowInjection`, which means host code
  execution; it is admitted by the new `--allow-wasm <BOOL>` (alias `--allowWasm`, env
  `RIFT_ALLOW_WASM`, rcfile `allowWasm`, FFI `serveOptions` `allowWasm`), **on by default**.
  `--allow-wasm false` refuses components at every door (`400 invalid wasm`, a `--configfile` startup
  error, a skipped `--datadir` file, a `NULL` FFI serve). A document with both a component and host
  code needs both flags, and the refusal names the missing one. `GET /config` reports
  `options.allowWasm` and a new top-level `features` list (`javascript`, `quamina-matching`,
  `wasm`); `rift_build_info().features` gains `wasm`. Behaviour change: a wasm script that was
  refused without `--allowInjection` since #1751 is now admitted.

- **`_rift.script` runs WebAssembly components: `"engine": "wasm"`** (#1751): a component built for
  `wasm32-wasip2` against the new `rift:mock` world (`crates/rift-mock-core/wit/rift-mock.wit`)
  answers requests under wasmtime, in a sandbox: it may import the standard WASI interfaces, which
  are linked with nothing behind them (no files, no environment), and a component importing
  `wasi:sockets` or `wasi:http` is refused with `400` when the imposter is created. Each call is
  interrupted at `timeoutMs`, and gives its thread back every 10 ms while it runs. New limits under
  `_rift.scriptEngine.wasm`: `fuel` (unlimited by default), `maxMemoryMiB` (64), `maxTables` (4),
  `maxTableElements` (100000). New script keys `export` and `knobs` (JSON passed to the component's
  `init`). The component reads and writes the imposter's flow store through a `state` import, and
  its stdout/stderr are logged as `ctx.logger` lines. A `.wasm` `file` is stored in `code` as
  base64, so a saved or `--datadir` imposter carries its component. New metric
  `rift_wasm_traps_total{kind}`; the debug trace gains `fuelUsed` and `trap`; `rift script
  check/run` take a `.wasm` file; rift-lint gains `E062` (inline `code` with engine wasm), `E063`
  (a core module, not a component) and `W026` (`export`/`knobs` without it). On in every `rift` release binary and image; `librift_ffi`
  needs its new `wasm` feature. Admitted by `--allowWasm` (#1752). See
  [WebAssembly scripting](docs/features/wasm-scripting.md) and `examples/wasm/counter-twin`.

- **`ProxyRecordingStore::forget_recorded_by`** (#1776): forget a recording only if a given token settled
  it, which is what the engine now calls. A custom store compiles unchanged. The default forgets by
  signature, so it keeps the race this closes for `LocalProxyStore`, and it gains one behaviour change:
  deleting an older copy of a recording now forgets the signature even though a newer stub holds it,
  so override it if the store does not publish stubs.

- **`rift_http_proxy::admin_api::admin_path` is public** (#1746): the normalisation the admin
  listener applies before it routes (one trailing `/` dropped, route words spelled as in
  `ADMIN_ROUTES`), so an embedder that classifies admin paths itself, such as rift-cluster's admin
  front, routes what the listener would.

## [0.24.0] - 2026-10-26

### Added

- **A `proxy` response presents a client certificate to an upstream that requires mutual TLS**
  (#1609): `cert`, `key` and `passphrase` on `proxy`, as Mountebank's proxy takes them. The key may
  be unencrypted PKCS#8, PKCS#1 or SEC1, or encrypted PKCS#8 decrypted with `passphrase`; an X.509
  v1 certificate is accepted; an encrypted key whose parameters ask for more than 64 MiB of scrypt
  or 1,000,000 PBKDF2 iterations is refused before it is derived, and one admin request may ask
  for 2,000,000 in all across its distinct keys. Upstream verification is unchanged (`--upstream-ca-file`,
  `--upstream-tls-skip-verify`). As in Mountebank, `GET /imposters` and the `--datadir` file show
  the three keys as posted, so protect the admin API and datadir; they are never logged. Embedders
  set the trust policy these clients are built under with `ImposterManager::with_outbound_tls` /
  `set_outbound_tls` (beside `with_upstream_client`); without it they use the default policy.
- **`--configfile` EJS accepts Mountebank's `<%- include('f') -%>`, `stringify(filename, 'f', data)`,
  `inject(...)`, and nested includes and stringifies** (#1604), so mbTest's `imposters.ejs`,
  `templates`, `nestedStringify` and `dataStringify` config trees load as they do in Mountebank.
  Includes resolve against the including file and stringifies against the root config file, as
  Mountebank's EJS 2.7.4 renderer resolves them; `-%>` drops the following line break; a data
  argument's values are read in the stringified file as `<%- data.key %>`. A file that renders
  itself, or nesting deeper than 16 files, is an error naming the chain instead of a crash.
  `stringify('f', {...})`, which crashes Mountebank, is refused with the working form.
- **Mountebank's short flags** (#1586): `-p`, `-d`, `-i`, `-l`, `-m`, `-w` and `-o` are accepted as
  `--port`, `--debug`, `--allow-injection`, `--local-only`, `--mock`, `--ip-whitelist` and
  `--origin`, before or after a subcommand, and `save -r` is `save --remove-proxies`. These follow
  `mb`'s `cli.js` (`-r` is `removeProxies`, `-o` is `origin`), not the `-r`→`--rcfile` /
  `-o`→`--pidfile` mapping the issue's triage first proposed. `-h` stays `--help` (Mountebank's
  `-h` is `--host`).

- **`rift_serve_admin` takes `scriptsDir`** (#1617), the embedded admin plane's `--scripts-dir`:
  the only directory an imposter posted through it may read `file:` scripts, `require()` modules
  and `lookup` CSV files from. `serveOptions` advertises it.

- **`GET /config` reports `mock` and `debug`, and `--rcfile` accepts both** (#1569): `options.mock`
  and `options.debug` echo the flags, as Mountebank's do, and an rcfile `mock`/`debug` is no longer
  skipped as an unsupported key (the CLI flag still wins). `mock` is always present, where
  Mountebank omits it when unset.
- **Embedders can bind a front door the way `--front-door` does**: `front_door::bind_front_door_at`
  and `server::parse_front_door_addr` are now public (#1561). A bare port is `ListenAddr::Any`,
  `[::]` dual-stack with an IPv4 fallback, which the `SocketAddr` entry points cannot express.
  Both are additive; `bind_front_door` and `bind_front_door_with_observer` are unchanged.

- **`ServerBuilder::reported_host`** sets the `options.host` that `GET /config` reports, for an
  embedder that re-points `--host` for its own listener (#1560). Report-only, like
  `reported_admin_port`; the default is still the CLI's `--host`.

- **Mountebank's CLI spellings `--logfile`, `--localOnly`, `--ipWhitelist` and `save --removeProxies`
  are accepted** as aliases of `--log`, `--local-only`, `--ip-whitelist` and `--remove-proxies`
  (#1559). `--logfile` has no default file, and `--ipWhitelist` stays the #879 no-op.

- **The admin API accepts the `--api-key` token in Mountebank's `x-api-key` header**, as well as in
  `Authorization` (#1565), and `--apikey` is accepted as an alias of `--api-key`. A Mountebank client
  sending `x-api-key` got `401` from Rift with a key that worked against `mb`. When a request sends
  both headers, `Authorization` decides alone and `x-api-key` is ignored, so a wrong
  `Authorization` is never rescued by a right `x-api-key`. The comparison is the same constant-time
  one and still fails closed on a blank key; the `/__rift/` gateway needs neither header; `rift
  healthcheck`, `save` and `replay` still send `Authorization`.

### Changed

- **A Mountebank-style `inject` or `async` decorate waiting on a timer or a promise no longer holds
  its imposter or a script worker** (#1678). As in Mountebank, an imposter's requests interleave
  while one waits, and sleeping scripts can no longer starve the script pool (4–16 workers shared by
  every imposter and, in rift-cluster, every tenant). An imposter's runs share one live `state`
  object, as Mountebank's `imposterState` is shared: a write is visible to a waiting run at its next
  `await`, a synchronous section never interleaves with another run, and a write made before a
  function throws is now kept (it was discarded). A run whose caller stopped waiting (its timeout, a
  delete) is dropped at once rather than at its script timeout. Every run of one imposter executes
  on one worker, so a CPU-bound script delays the imposters sharing that worker until it ends or the
  loop-iteration cap stops it.
- **`POST /imposters/:port/stubs` no longer gives a stub without an `id` a generated UUID** (#1598),
  matching Mountebank and every other way of creating a stub. Set `id` on a stub you want to address
  by id. This also fixes `PUT /imposters?reconcile=true` resetting the response cycle of a stub added
  this way: its generated id was its reconcile key, which the config's copy never matched.
- **`_behaviors` beside `behaviors` (a `null` one included) or a top-level `repeat` is ignored, as in
  Mountebank** (#1709). Rift used to run `_behaviors` there and ignore `behaviors`. A
  `{"repeat": n, "_behaviors": {...}}` response now repeats and runs none of the block's behaviors.
  An ignored `_behaviors` is no longer type-checked (apart from an inverted `wait` range), no longer
  needs `--allowInjection` for a `decorate` or `shellTransform` in it, and is left out of
  `GET /imposters`. The reverse holds too: a `behaviors` block beside `_behaviors` is now the one
  checked, so a config that loaded with a malformed one can be refused. A stub without an `id`
  stored with both blocks keys differently once (rift-cluster). `rift-lint` reports an ignored block
  as `W025`. Releases up to 0.23.0 ran `_behaviors` there. SDKs that write a response-level `repeat`
  beside a `_behaviors` object (rift-java, rift-scala) need to write the `behaviors` array instead.
- **A proxy `predicateGenerators` `inject` that fails on a real request answers Mountebank's `500
  invalid predicateGenerator injection`** (#1708), with `source` and `data`, after the request is
  forwarded and its behaviors run, in every proxy mode. It used to serve the upstream response with
  `x-rift-generator-error`, which is kept as a marker on the `500`. `proxyTransparent` now runs its
  generator injects on every request, as Mountebank does, and discards what they generate. A
  script-pool failure or a panic answers a Rift `500 internal error`. An invalid generated predicate
  still serves the upstream with `x-rift-generator-error: invalid-predicate` and records nothing.
- **A response with `_rift.script` beside `is`, `proxy`, `inject`, `fault` or the flat
  `statusCode`/`headers`/`body` form is refused at a config door** (#1729), with `each response
  object must have only one response type`. The script never ran there: the `is` (or other type) was
  served, so a script's `pass()` never reached it. Write the success answer in the script with
  `http(...)`. A stored or `--datadir` config an earlier engine admitted still loads, with a
  `config_key_ignored` warning; `rift-lint` E056 reports the shape too.
- **Deleting or replacing an imposter cuts off every request it is still answering** (#1643): a
  slow proxy upstream, a running `shellTransform`, an `inject` waiting on a timer, not just a request
  in a `wait` (#1616), through every door including the `/__rift/:port/` gateway, as Mountebank
  destroys every socket of a deleted imposter. The delete no longer holds for up to 5 s while such a
  request finishes, and the client is no longer answered by the deleted imposter afterwards. A
  request that arrived just before the delete no longer slips through, and a late proxy answer no
  longer records into a shared proxy store's cleared port. A response already being written still
  finishes.
- **A `repeat` beside a behavior in a `behaviors` array element no longer repeats the response**
  (#1672); Mountebank ignores it there. Put `repeat` on the response. `{"behaviors": [{"wait": 1,
  "repeat": 3}]}` is now served once per cycle instead of three times, any value there is admitted
  (`2.0` and `"x"` were refused), and `GET /imposters`, `rift save` and `--datadir` write it back
  inside its element instead of as the response's `repeat`, as Mountebank does. A standalone
  `{"repeat": n}` element an older engine stored, and the `_behaviors` object form's `repeat`, still
  repeat. A stored config with this shape replays and now serves once per cycle; an id-less stub
  holding one gets a new `stub_key` once, because its written form changes, so its cursor restarts.
  `rift-lint` reports it as the new warning `W024` instead of checking it as `E035`.
- **A `behaviors` array element whose `copy`, `lookup` or `shellTransform` is a list is refused**
  (`400`, #1639), as Mountebank refuses it, with its first error (`shellTransform behavior
  "shellTransform" field must be a string, …`, `copy behavior "from" field required`, `lookup
  behavior "key" field required`); `rift-lint` reports it as `E061`. Write one element per item, or
  use the `_behaviors` object form, which still takes a list. A stored one (`--datadir`, a replayed
  embedder config) still loads, one step per item.
- **`rift_http_proxy::admin_api::replayable_value` returns an `OrderedJson`** (#1696), a new
  public JSON tree whose objects keep their key order, instead of a `serde_json::Value`. Embedders
  serialize it as before. The admin exports and the C-ABI views now print keys in struct order
  rather than alphabetically (a `?replayable=true` export in `ImposterConfig`'s field order, an
  https export's TLS keys after the config's own). The JSON shape is unchanged, but a consumer that
  diffs saved files against older ones will see keys move.

- **`proxy.cert`/`key`/`passphrase` are no longer dropped** (#1609). A config that carried them
  now presents them, and one with an invalid pair (half a pair, a wrong passphrase, a key that does
  not match, a legacy `Proc-Type` encrypted key) is refused at creation with `400` where it was
  accepted. A stored config replayed through `deserialize_replayed` still decodes. An id-less
  `proxy` stub whose stored bytes already carried these keys now serialises them, so its
  content-hash `stub_key` changes once on upgrade.
- **BREAKING: scripts see a repeated query key, form key or header as an array**, as Mountebank
  does (#1629). `inject`, predicate `inject`, `predicateGenerators` `inject`, `decorate` (JavaScript
  and Rhai), `shellTransform`'s `MB_REQUEST` and `_rift.script` (`ctx.request.query`,
  `ctx.request.headers`, `ctx.request.header(name)`) now get `["1", "2"]` for `?q=1&q=2`, where
  they got the comma-joined string `"1,2"`; a repeated header was its first value only. A key or
  header sent once is still a string. `${request.query.x}` templates still render `1,2`.
  **Migration:** a script that split a repeated key on commas should accept both shapes, e.g.
  `[].concat(request.query.q)` in JavaScript; Mountebank scripts need no change. **Embedders:**
  `ScriptRequest`'s `headers` / `query`, `MountebankRequest`'s `query` / `headers` / `form` and
  `RequestContext`'s `headers` / `form` are now `MultiValueMap` (every value, in order), and
  `RequestContext::query_joined` is removed (`util::comma_joined(&ctx.query)` gives the old view);
  `RequestContext::first_header` reads a header's first value.
- **`GET /logs` returns recent log entries** (#1615), as Mountebank's does:
  `{"logs":[{"level","message","timestamp"}]}` with `startIndex`/`endIndex` sliced as JavaScript's
  `slice(startIndex, endIndex + 1)`. Entries come from a bounded in-memory ring (the most recent
  10,000 entries / 4 MiB, each message cut at 4 KiB) fed by the same `--loglevel` filter as the
  console. The `_links` key is gone (Mountebank sends none); with `--nologfile`, or on an embedder
  that installed no ring, it answers `[{"level":"error","message":"No logfile"}]` as Mountebank
  does. Script `logger.*` output (target `rift::script`) is not recorded. The `--log` file no
  longer contains ANSI colour escapes.
- **Recorded request `timestamp` now uses Mountebank's format**, millisecond precision with a `Z`
  suffix (`2026-10-17T10:00:00.123Z`), instead of microseconds and `+00:00`. Older values are still
  accepted wherever a journal is read back (#1610).
- **Replayable exports, `DELETE /imposters`, the C-ABI export and `--datadir` files no longer
  print `"recordMatches": false`** (#1613). A default is not printed, and Mountebank never prints
  the key; `recordMatches: true` still prints so an export re-posts unchanged, and
  `recordRequests` stays always printed, as in Mountebank. Old bytes carrying the key still decode.
  rift-cluster bootstrap document digests change once on the vendor bump.

- **With `--datadir`, recorded requests survive a restart**, as in Mountebank (#1608). An imposter
  with `recordRequests: true` keeps them in `<port>.requests.jsonl`, written behind about once a
  second and on a graceful stop, so a crash can lose the last ~2 seconds (Mountebank's write is
  synchronous). A restart restores them under `--journal-max-bytes`; `numberOfRequests` still starts
  at 0, as Mountebank's does. `DELETE …/savedRequests` and deleting the imposter remove the file.
  Older datadirs, which have no such file, load as before.
- **Header maps are insertion-ordered for embedders** (#1606): `IsResponse.headers`,
  `IsResponse::new` and `RecordedRequest.headers` take `rift_mock_core::imposter::Headers`
  (`indexmap::IndexMap<String, Vec<String>>`) instead of a `HashMap`, `ProxyResponse.inject_headers`
  is a `Box<SingleHeaders>` (an `IndexMap<String, String>`, boxed to keep every stub response's
  size), and
  `rift_types::wire::{multi_value_headers, single_value_headers}` are generic over the map they
  build. The JSON shape is unchanged, and journals and stored configs decode as before.

- **A `--datadir` restart resumes each stub's response cycle where it stopped**, as Mountebank does
  (#1603). The positions are saved beside the imposter in `<port>.cursors`, written behind every
  second and on a graceful stop, so a crash can lose up to a second of advances. Deleting the
  imposter deletes the file; a file that cannot be read is ignored with a `WARN` and the cycles start
  over. Older datadirs, which have no such file, load as before.

- **`<%= process.env.X %>` HTML-escapes its value** (#1604), as Mountebank's EJS does (`&` becomes
  `&amp;`, and so on for `< > " '`); use `<%- process.env.X %>` for the raw value. Includes and
  stringifies inside included or stringified files are now rendered instead of refused.
- **HTTP/1.1 response header names are Title-Case** (#1597): imposter and front-door responses
  carry `Content-Type`, `X-Rift-Imposter` and the like, where they were lower case. A stub's own
  spelling is not reproduced (`lower-hdr` is sent as `Lower-Hdr`); HTTP/2 stays lower-case. See
  [Response header names](docs/mountebank/differences.md#response-header-names).

- **A `proxy` stub no longer follows upstream redirects** (#1594). It relays the `30x` and records it, as Mountebank does: the caller gets the redirect and its `Location` untouched, the redirect target is never contacted, and a `proxyOnce` recording holds the redirect rather than the target's answer. Anyone who relied on Rift following the redirect needs a second proxy stub for the `Location` target.

- **A throwing `inject` answers `500`, as in Mountebank** (#1581). A response or predicate `inject`
  that throws at request time used to answer `400`. It now answers `500` and carries Mountebank's
  `data`, the thrown error's message. The `--allowInjection` refusal is still `400`.
- **A `predicateGenerators` `inject` that throws or returns a non-array is refused when the imposter
  is created, as in Mountebank** (#1580). It is run once against an empty `GET /` with
  `config.request.isDryRun` set; guard on that to skip it. It used to be admitted and then fail at
  every recording. Every admin write door answers `400 invalid injection` (`message` `invalid
  predicateGenerator injection`, with `source` and `data`), and `--configfile`, `--imposters` and
  `POST /admin/reload` refuse it too; `--datadir` files are not dry-run again. Every proxy mode is
  checked, `proxyTransparent` included. `rift-mock-core` exports the check as
  `imposter::dry_run_predicate_generators` for embedders' own write doors, and
  `PredicateGeneratorError` gains a `Threw` variant carrying the thrown message.
- **gzip and brotli request bodies are decoded, as in Mountebank** (#1584). A request with
  `Content-Encoding: gzip` or `br` (exactly those values) is matched and recorded on its decoded
  body. One that does not decode has no body, which predicates, scripts and the journal see as
  missing: `exists: {body: false}` matches, an `inject` or `decorate` sees `request.body` as
  `undefined`, `MB_REQUEST` has no `body`, and the recorded request has no `body` key. A
  compressed body that decodes is now recorded as its text instead of base64, including what
  `proxyAlways` and `predicateGenerators` capture.
  The decoded size counts against `--max-body-size` and `--body-memory-budget`, so a small body
  that inflates past the ceiling is a `413`. A proxy still forwards the encoded bytes.

- **Behaviors are validated as Mountebank validates them** (#1582). `repeat: 0` or `null`, a
  `{"repeat": n}` or unknown-only `behaviors` element, an element with two behavior types, and a
  `copy`/`lookup` `from` object without exactly one key are now refused with `400`, in Mountebank's
  words, at every config door (`POST`/`PUT /imposters`, the stub routes, `--configfile`, the FFI). A
  pre-0.18.0 saved file with a `{"repeat": n}` element no longer loads through one, as it does not in
  Mountebank: move it to the response's `repeat`. Every #1582 rule is door-only, so stored configs
  are unaffected: a `--datadir` (startup and `POST /admin/reload`) is now decoded the way an embedder
  replays one, `deserialize_replayed` and then `admission_check`, and loads every shape an older
  release wrote. It is still held to every admission check; a door-only refusal from an earlier
  release (a response with two types or none, #1551) no longer skips a datadir file either. A `lookup` `key.index` that is not a non-negative integer is accepted, written back
  as written, and read as Mountebank reads it: `"1"` picks match 1, and `-1` or `1.5` finds no
  row. A key that is not a behavior is written back inside the element before it, so a saved file
  loads again. `rift-lint` reports each of these the same way (#1587).
- **https imposters print `ca`, `mutualAuth`, `rejectUnauthorized` and `ciphers` in every view,
  `?replayable=true` included** (#1576), as Mountebank does: `ca` is `null` when unset, a
  one-element `ca` array prints (and is stored) as an array instead of a bare string, and `ciphers`
  is now kept and printed upper-cased instead of silently dropped. `ciphers` is not applied, and
  the imposter reports it in `_rift.warnings` (`rift-lint` W017). On a non-https imposter it is
  dropped, not stored or printed, as Mountebank's http server drops it. The `--datadir` file and the
  stored config are unchanged for every existing input; the default certificate is still not
  printed.
- **A binary-mode imposter refuses `matches` predicates and `jsonpath`/`xpath` selectors** with
  `400`, as Mountebank does (#1578): `"mode": "binary"` in `POST`/`PUT /imposters` or a config
  file, at any depth under `not`/`and`/`or` (Mountebank's dry run skips a branch an earlier `and`/`or`
  branch decides; see the differences page). `mode` is read at creation and never stored or printed,
  so the stub routes still accept such a stub, as Mountebank's do. `rift-lint` reports it as `E058`.
  Embedders: `ImposterError` gains `InvalidConfig`, and `admission_check` runs the check when a
  decoded config carries `mode`; a replayed config never does, since `mode` is not serialized.

- **`--host` accepts a DNS name for the admin API**, as Mountebank does (#1575): the name is
  resolved once at startup and the admin API binds its first address. It used to refuse anything
  but an IP literal, although imposters already resolved names (#1137). The `--require-admin-auth`
  exposure check judges the resolved address, so a name that resolves off-host is still warned
  about or refused. A name that does not resolve is a startup error naming it. Embedders:
  `server::admin_bind_addr` and `admin_listen_addr` now resolve a name instead of returning an
  error for it.
- **A `--rcfile` path that does not exist now warns and starts**, as Mountebank does (#1574):
  `--rcfile <path> not found; starting without it`. #1114 had made it fatal. A file that exists but
  cannot be read, is not JSON, or has a wrong-typed key still aborts startup, where Mountebank
  warns and starts. New `bootstrap::rcfile_not_found` and `missing_rcfile_warning` for embedders.

- **Embedding API: `server::bind_metrics_listeners` takes a `PeerPolicy`** (#1568):
  `bind_metrics_listeners(addr, PeerPolicy::Any)` keeps the old behaviour. `AdminApiServer` gains
  `with_peer_policy(PeerPolicy)`, default `Any`. `bind_metrics_server` and `run_metrics_server` are
  unchanged and serve every client.

- **BREAKING: an admin-API, `--datadir` or `https:` imposter's `require()` of a path outside
  `--scripts-dir` now fails** (#1611), and every `require` in one fails when no `--scripts-dir` is
  set. **Migration:** set `--scripts-dir` and keep the modules under it; or load the imposter from
  a local `--configfile`. A stub added over the admin API to a running `--configfile` imposter
  confines that imposter's `require` too. A `require` is now available in `inject` and predicate
  `inject`, as in Mountebank, and `require('x.json')` returns the parsed object. **Embedders:**
  `ImposterManager` imposters get `ScriptFileAccess::Refused` unless the door chooses
  (`with_script_file_access`, `create_imposter_from`, `apply_config_from`,
  `DesiredImposter::script_files`); `ImposterSource` gains `authorship()`, `Network` by default,
  and `MergedSources::imposters` is now `Vec<SourcedImposter>`.
- **BREAKING: an admin-API, `--datadir` or `https:` imposter's `lookup` reads CSV files only under
  `--scripts-dir`** (#1617), a relative `path` from there instead of from the working directory,
  and none without `--scripts-dir`; a deliberate departure from Mountebank. The admin API refuses a
  `path` outside the root, or any `path` without one, with `400`; a stored `--datadir` file still
  loads and its lookup leaves the tokens in place with a warning. **Migration:** start the server
  with `--scripts-dir` pointing at the directory holding the CSV files, and write `path` relative
  to it (or absolute inside it); or load the imposter from a local `--configfile`, which reads any
  path as before. **Embedders:** a lookup reads under the imposter's `ScriptFileAccess`, so
  `ImposterManager`'s default `Refused` reads none; `CsvCache::get_or_load` and
  `apply_lookup_behaviors` take the access, and `check_lookup_paths` is the admin API's refusal.
- **BREAKING: `shellTransform` follows Mountebank's contract** (#1589). A command now receives the
  request and the response JSON as two arguments appended to its command line, as well as in
  `MB_REQUEST` / `MB_RESPONSE` (the arguments are left off when the line reaches 2048 characters);
  `MB_RESPONSE` now carries `headers`; and stdout is parsed as a JSON response that replaces the
  response, with what it leaves out taken from the imposter's `defaultResponse`. Stdout used to be
  served as the body text. **Migration:** a command that prints a plain body must print a JSON
  response instead, and a command that does not expect the two arguments should end with ` #`.
  `echo hello` is now a shellTransform failure, as in Mountebank (where it answers `500`): Rift
  serves the response as it was with `x-rift-shelltransform-error: true`, or `500` under
  `strictBehaviors`. Write `printf '{"body":"hello"}' #` instead. Commands written for Mountebank
  now work unchanged. `MB_RESPONSE.body` is an `is` body as written, so one written as JSON (an
  object, a number) reaches the first command as that value, as in Mountebank, until a step
  rewrites the body (#1639).

- A `wait` computed by a JavaScript function is no longer capped at 60 s, matching Mountebank and
  the numeric form (#1612).
- A `wait` function whose result is not a number, is negative, or is `NaN` or infinite now waits
  0 ms, as Node's `setTimeout` reads it in Mountebank. It used to take the 100 ms fallback (#1588);
  a function that throws now answers `500` (#1616).
- **A `decorate` that returns an object now replaces the response** (#1567), as in Mountebank. The
  return value used to be ignored, so `return { body: 'x' }` changed nothing. A field the returned
  object leaves out is taken from the imposter's `defaultResponse`, or is `200`, no headers and an
  empty body. Only a script that returned a truthy value other than the response it was given is
  affected; `return response;` is still a mutation.

- **A `lookup` CSV file's cells and headers are no longer trimmed** (#1566), as in Mountebank. A
  file with padded headers (`name, location`) that used to match now names the column ` location`,
  so `${row}[location]` is left in place; a padded cell (` Bob `) matches only a padded key. A
  malformed row (a different cell count than the header, including a blank line, or a stray quote)
  now ends the file at that row: rows after it are not found, and a warning names the file and
  line. Mountebank's parser stops at the same row.

- **JSON-body arrays match as in Mountebank** (#1579). `deepEquals` ignores array order;
  `equals`, `contains`, `startsWith`, `endsWith` and `matches` treat an expected array as a subset
  and match a scalar or object against any element of an array, including a top-level array of
  objects; `deepEquals` treats `null` as `"null"`; numbers compare as JavaScript prints them (`1.0`
  is `1`). Predicates that relied on the old behaviour can stop matching: `equals {"a": null}` no
  longer matches `""`, a string `contains` no longer matches across array elements, and `deepEquals`
  no longer reads a JSON string nested in the body as the object it encodes. A missing body field
  now reads as `""`, so `equals {"a": ""}` matches a body without `a`. A top-level expected array
  is compared by position, so `equals [1, 2]` matches `[1, 2, 3]`.

- **A repeated query or form key is matched value by value, as in Mountebank** (#1553):
  `equals {"key": "first"}` now matches `?key=first&key=second`, an array expectation needs each of
  its elements among the values (any order, other values allowed), `deepEquals` needs the same
  values as a multiset, and an array expectation on a repeated header works. A predicate written
  against the old comma-joined form (`"first,second"`) no longer matches repeated keys; write the
  array instead. Recorded requests (`GET /imposters/:port`, verify) show a repeated query key as an
  array, `predicateGenerators` record one, so a recorded stub replays to the same values in any
  order, and `copy` from a repeated query key takes its first value. A stub an older engine
  recorded from a repeated key holds the joined string, so it no longer replays to that request:
  re-record it, or replace the value with the array. Templates and scripts still see
  the values comma-joined. For embedders, `parse_query_string` now returns every value of each key
  (`MultiValueMap`), and `RecordedRequest.query` is `HashMap<String, Vec<String>>`; a journal
  written by an older engine still decodes.

- **An unrecognised `fault` is ignored, as in Mountebank** (#1556). It used to answer `500 Unknown
  fault`; it now serves an empty response completed by the imposter's `defaultResponse`, and
  `repeat` still applies. Rift warns at load, and rift-lint reports it as the warning `W022`.
  `CONNECTION_RESET_BY_PEER`, `RANDOM_DATA_THEN_CLOSE` and Rift's extra fault names are unchanged.

- **`allowCORS` answers a preflight as Mountebank does** (#1555): an `OPTIONS` carrying `Origin`,
  `Access-Control-Request-Method` and `Access-Control-Request-Headers` gets those values echoed
  back, on whatever the stub or `defaultResponse` answers. Other requests no longer get
  `Access-Control-Allow-*: *`. An `OPTIONS` request is now matched against stubs and recorded,
  instead of being answered `200` before either.

- **`rift stop` with no PID file now exits 0**, as `mb stop` does (#1559). Every other stop failure
  — a non-positive PID, a process `rift` may not signal, one still running after the wait — is still
  an error. For embedders, `bootstrap::stop_server` returns `Ok` for a missing PID file, and
  `bootstrap::stop_for_restart`, which existed only to make that exception, is removed: call
  `stop_server`.

- **A stub response with more than one of `is`, `proxy`, `inject` and `fault`, or with none, is now
  refused**, with Mountebank's messages (`each response object must have only one response type`,
  `unrecognized response type`), on every config door (#1551). Rift used to keep the first by
  precedence and drop the rest, and served a response with none (`{}`, a typo'd key, only
  `behaviors` or `repeat`, an empty `fault`) as an empty `200`. Write `{"is": {}, "behaviors": [...]}`
  for a delayed empty response, and put `_rift.fault` inside `is` to pair a status with a transport
  fault. The flat `statusCode`/`headers`/`body` form and a `_rift`-only response are still accepted.
  Configs an engine already stored load unchanged. `rift-lint` reports two types as the error
  `E056`, for every pair (`W003`, a warning for `is` + `proxy` only, is retired), and `E014` now
  counts an empty `inject`/`fault` as absent.
- **A `proxy.to` whose URL has a path is now refused** (`400` from the admin API, a startup error
  from `--configfile` and `--datadir`), as Mountebank refuses it (#1550), and so is a `to` that is
  not a URL. Rift used to store it and prepend the path to every forwarded request; use
  `pathRewrite` with `"from": ""` for a base path. A config an engine already stored with such a
  `to` still decodes for an embedder replaying it, and `admission_check` refuses it. `rift-lint`
  reports it as `E057`.

### Fixed

- **`imposter.schema.json` describes a `behaviors` array element as every config door reads it**
  (#1724): a new `$defs/BehaviorElement` refuses an element with two behaviors, one with only
  `repeat` or another non-behavior key, a list-valued `copy`/`lookup`/`shellTransform`, and an
  element-level `repeat` (ignored since #1672). It also refuses a `repeat` of `0` or `null` and a
  `from` object without exactly one key. The engine refused all of these already (#1582, #1639);
  the schema admitted them, so an SDK validating against it was told they were fine.
- **A flat response (`statusCode`/`headers`/`body`) carrying a `_rift` block without a `script` is
  served as that `is` response with its `_rift` effects** (#1722): a `503` with a latency fault
  answers `503` after the delay, `templated` renders its body and its behaviors run. It used to decode
  as a script-less `_rift` response, losing its flat fields and `_rift` effects: answered as a no-match
  (or, since #1685, an empty `200`), and dropped from `GET /imposters` and `--datadir`. A datadir an
  earlier engine saved has already lost them.
- **Concurrent `lookup` requests that miss on one CSV file read and parse it once** (#1715), and
  share the outcome. Each used to read and parse the file under its own share of
  `--body-memory-budget`, so under budget pressure all but one were answered `503` on a cold or
  just-edited file. A parse too large to cache is shared under its one share too.
- **An imposter re-created on the same port no longer starts with script `state` written by the
  imposter it replaced** (#1726). A response inject, decorate or predicate inject of the deleted
  imposter that ran after the delete, still queued on the script pool or on a predicate scan the
  delete did not stop, wrote into the new imposter's state. Script state now belongs to the imposter
  instance, as in Mountebank.
- **A second `proxyOnce` stub, or one whose recording was moved behind it, forwards and records**
  (#1705). With `predicateGenerators`, a request that reached it replayed the recording another
  proxy stub made, or the one now behind it, and forwarded nothing. It now forwards and records
  in front of itself, as Mountebank does. A recording in front of the answering stub (concurrent
  first requests) still replays, so the upstream still sees such a request once.
- **An `inject`'s `statusCode` and a status a behavior leaves on a `proxy` response are read as
  Mountebank reads them** (#1635). An `inject` that returns a non-numeric, negative or out-of-range
  `statusCode`, or `true`, answers `500` `ERR_HTTP_INVALID_STATUS_CODE` as in Mountebank, instead
  of falling back to the `defaultResponse` status or `200` (a number above 65535 is no longer
  saturated to `65535` in the message). A string status that a `decorate`/`shellTransform`/`copy`
  leaves on a `proxy` response is now served and recorded instead of ignored; one Node refuses
  answers `500` and records nothing. A decorate that leaves a falsy `statusCode` (`null`, `NaN`,
  deleted) gets the `defaultResponse` status, then `200`, instead of keeping the one it was given.
  An `inject`'s number or boolean header values are sent instead of dropped. An `inject` or
  `decorate` body that `JSON.stringify` cannot serialize (a cycle, a BigInt) now fails the script,
  answering `500` as Mountebank does; a cycle used to overflow the stack and abort the process, and a
  BigInt was served as `null`. An object body is now served as `JSON.stringify` writes it
  (compact, in the script's key order rather than key-sorted, functions and `undefined` dropped,
  `toJSON` honoured, a lone surrogate escaped as `\udXXX`), and one nested more than 128 levels
  deep answers `500` instead of overflowing the stack. A script state that cannot be saved (a
  cycle, nesting past 128 levels) is logged at error level, naming the imposter, instead of being
  dropped silently. For embedders: `MountebankInjectResponse.status_code` is now
  `Option<ResponseStatus>`, and `rift_types::schema::StatusCode`, unused since #1558, is deprecated.

- **A response holding only a `_rift` block without a `script` is served** (#1685): for example
  the documented `{"_rift": {"fault": {"tcp": "…"}}}` was matched and then answered as a no-match
  (`200`, `x-rift-no-match`), so its fault, `stateOps` and `conditional` never ran. It is now
  served as `is: {}` with those effects, completed by `defaultResponse`. Its behaviors other than
  `repeat` still do not run, and it reads back unchanged. The `state_ops_never_runs` and
  `conditional_never_runs` warnings and `rift-lint` W019 now flag only a script response
  (`_rift.script`); a script-less one is judged like an `is`.
- **A proxy's `predicateGenerators` `xpath` selector that fails to evaluate fails the request with
  `500` "malformed xpath predicate selector"** (#1668), as in Mountebank, instead of recording the
  body as `""` and answering `200`. It applies to an XML body only (a prefix `ns` does not bind, an
  unknown function), and in every proxy mode, `proxyTransparent` included. The request is still
  forwarded to the upstream first, and nothing is recorded.
- **`?replayable=true` exports, and so `rift save` / `mb save`, keep a stub's header order**
  (#1696), completing #1606: the export went through a sorted `serde_json::Value`, so `is.headers`
  saved alphabetically and a save → load served them in that order. Fixed with it: `GET
  /imposters?removeProxies=true`, the `DELETE /imposters` answer, the space-stub routes, the C-ABI
  `rift_get_imposter` (replayable and detail, recorded request headers included),
  `rift_list_imposters`, `rift_space_list_stubs`, `rift_apply_config` and `rift_serve_admin`'s
  inline `config`. `POST /imposters/{port}/spaces/{flowId}/stubs` now also decodes under the
  admission budget every other config door uses (#1609).

- **`--pidfile` is written only once the server and its startup imposters are listening** (#1657),
  so tools that wait for it (as Mountebank's do) no longer race the first request. It used to be
  written before the runtime started, ahead of the admin API and every `--configfile`, `--imposters`
  and `--datadir` imposter. A startup that fails now leaves no PID file at all.
- **`rift stop` no longer deletes a PID file another server has taken over.** When a `stop` and a
  `restart` waited on the same server, the `restart` wrote its own PID as soon as that server
  exited and the `stop` then removed the file, leaving the new server running with nothing able to
  stop it. mbTest's CLI suite hit this intermittently (a leaked server held its fixed ports for the
  rest of the run). The `stop` now removes the file only while it still names the process it
  stopped.
- **An installed `AdminAuthorizer` now receives the `x-api-key` value as `AuthzRequest.credential` when `Authorization` is absent**, the same credential the admin gate accepted (#1623). Previously such a request reached the hook as `credential: None`, indistinguishable from anonymous; an embedder treating `None` as anonymous will now see `Some(token)` for those requests. `Authorization` still wins when both are sent. Embedders fronting the admin API themselves can call `rift_http_proxy::admin_api::authz::credential`.
- **`+` in a query string or form body is a space, as in Mountebank** (#1607). `?q=x+y` and a form
  body `q=x+y` now give `"x y"` to predicates, recorded requests, templates and scripts. A predicate
  written as `"x+y"` to match that request must be rewritten as `"x y"`; send `%2B` for a literal
  plus.
- **Recorded requests carry `ip`, and `form` for a form body** (#1602), as Mountebank's do. Both are
  derived when the request is printed (`GET /imposters/:port`, `savedRequests`, the SSE stream, the
  FFI journal), so nothing is stored and the journal's byte budget is unchanged.
- **Header order is kept** (#1606): scripts, `MB_REQUEST` and `requests[].headers` list request
  headers in the order the client sent them, a repeated name at its first position, and responses
  send headers in the order the stub (or a decorate or inject) wrote them, as Mountebank does. A
  stub prints its headers back in document order, and a proxy records the origin's order. Both
  used to be arbitrary, and the request side changed on every request.

- **`RANDOM_DATA_THEN_CLOSE` on an https imposter sends its garbage inside TLS** (#1600), as
  Mountebank does: the client completes the handshake and fails to parse the decrypted bytes as
  HTTP. Rift wrote them on the socket beneath TLS, so the client saw a TLS record error. The
  malformed-chunk fault (`MALFORMED_RESPONSE_CHUNK`) had the same defect. A reset and an empty
  response still act on the socket.

- **Scripts and recorded requests see query and form keys in the order the client sent them**
  (#1596): `JSON.stringify(request.query)` in an inject, `MB_REQUEST` for a `shellTransform`, and
  `requests[].query` in `GET /imposters/:port` used to list keys in an arbitrary order that changed
  from request to request; they now match Mountebank. As in a JS object, integer-like keys (`?2=y`)
  come first, ascending. `MB_REQUEST`'s own keys are in Mountebank's order too, where they were
  sorted.
- **An imposter answers `CONNECT` with a tunnel back into itself** (#1595), as Mountebank does,
  instead of forwarding the CONNECT to its proxy origin. A client using an `http` or `https` imposter
  as its proxy now reaches the imposter's stubs. The CONNECT target is never contacted, and the
  CONNECT itself is not matched, recorded or counted.
- **A JSONPath predicate matches key names case-insensitively by default** (#1601), as Mountebank
  does: `$..TITLE` finds `title` and `$.book.title` finds `Book.Title`, for every operator. Unless
  `keyCaseSensitive` (which defaults to `caseSensitive`) is true, the selector is lowercased and selects from a view
  of the body whose keys (and, except under `matches`, string values) are lowercased; of two keys
  that differ only in case, the later wins. Behaviour change: a `matches` predicate whose filter
  literal has upper case (`$[?(@.n=='A')]`) no longer selects an upper-case value, as in
  Mountebank, and `exists: false` on a differently cased key no longer holds.

- **An `async` inject is awaited, and a callback from a promise or a timer is honoured** (#1593).
  An `async` inject served an empty `200` with no error, because the script engine never ran its
  promise jobs; `Promise.resolve().then(() => callback(...))` and `setTimeout(() => callback(...))`
  answered `400`. A hook's promise jobs and timers now run while its answer is awaited, within the
  imposter's script timeout: past it, the request gets the script timeout. A rejected inject
  promise fails like a throw. As in Mountebank, the first answer wins: a callback called before
  the function returns a value keeps its value (the return value used to win).
- **Scripts have `console` and timers** (#1593): `console.log`/`info`/`warn`/`error`/`debug` threw
  `console is not defined`; they now log at target `rift::script`, as `logger` does.
  `setTimeout`, `clearTimeout`, `setInterval` and `clearInterval` exist in `inject`, predicate
  `inject`, `decorate` and `wait`. An `async` decorate waits for its timers. There is still no
  `process`, `Buffer` or Node core module, by decision; see
  `docs/mountebank/differences.md#scripts-run-in-an-ecmascript-sandbox-not-node`.
- **X.509 v1 certificates** (#1599). An https imposter accepts a v1 `cert` with its `key`, as
  Mountebank does (its own default certificate and mbTest's fixtures are v1, and `openssl x509
  -req` still emits v1); creation used to answer `400 ... (cert/key mismatch?):
  UnsupportedCertVersion`. The key is still checked against the certificate, and the error now
  says "mismatch" only when the key really does not match. Under bare `mutualAuth` a client may
  present a v1 certificate; its handshake signature is still verified against the certificate's
  key. Under `rejectUnauthorized` a client certificate must still be v3 (see
  [Differences](docs/mountebank/differences.md#an-https-imposters-tls-keys)).

- **`rift-lint` agrees with the engine and Mountebank on behaviors** (#1587), following #1582.
  `E035` now flags a `null` `repeat` on the response or in an object-form block, as well as `0`. A
  `behaviors` element with two behavior types is the error `E059` (formerly the warning `W018`,
  which wrongly said Mountebank allows it), and one with no behavior in it, such as
  `{"repeat": 2}`, is the new error `E060` (`Unrecognized behavior`). A `copy.from` or lookup
  `key.from` object without exactly one key is `E051`. A lookup `key.index` that is not a
  non-negative integer is no longer `E051`: the engine accepts it. `W018` is retired.
- **An XPath selector that cannot be evaluated fails the request** (#1585). A selector that
  compiled but could not run (a namespace prefix `ns` does not bind, an unknown function or
  variable, a function given the wrong arguments) was read as empty, so `equals {body: ""}`,
  `exists {body: false}` and `not` behind it matched every request. In a predicate or a `copy` it now
  answers `500 malformed xpath predicate selector`, as Mountebank does; a `lookup` whose key
  selector fails is skipped and logged, as in Mountebank. A prefix must be bound in `ns` even when
  the document declares it, which Mountebank also requires: such a selector used to select nothing
  and now fails. A body that is not XML still never runs the selector. Embedders:
  `ExtractionMethod::extract`/`matches`, `LookupKey::extract`, `extract_xpath`,
  `extract_xpath_with_ns` and `apply_copy_behaviors` now return `Result<_, XPathSelectorError>`.
- **`GET /imposters?removeProxies=true` without `replayable` returns the full imposters, proxies
  removed** (#1614), as Mountebank does (`list: !(replayable || removeProxies)`), instead of the
  summary. The flag parsing the issue describes (exact names, case-insensitive `true`) landed with
  #1591; #1614 pins it for every route.
- **`DELETE /imposters` and `DELETE /imposters/:id` honour `replayable` and `removeProxies`** (#1591),
  with Mountebank's defaults: `DELETE /imposters` answers the replayable export unless
  `replayable=false`, `DELETE /imposters/:id` answers the detail unless `replayable=true`. The
  export `DELETE /imposters` prints now drops `_proxyResponseTime`, as `GET` does. Flag values are
  case-insensitive on every imposter route (`?replayable=TRUE`), and a name only matches whole
  (`notreplayable=true` no longer sets `replayable`).
- **`copy`/`lookup` `from` matches names case-insensitively and reaches `ip`, `requestFrom` and
  `form`** (#1590), as Mountebank's `getFrom` does: `"BODY"`, `"Path"` and `{"query": "Q"}` now
  resolve, and `"ip"`, `"requestFrom"` and `{"form": "<name>"}` copy instead of leaving the token.
  The object's own key (`query`, `headers`, `form`) stays exact.

- **`copy`/`lookup` from a missing field, and tokens in header names** (#1583). A regex `copy` or
  `lookup` whose request field is absent now reads the text `undefined`, as Mountebank does (`.*`
  copies `undefined`; a JSONPath or XPath selector still extracts nothing and leaves the token). A
  token in a response header *name* is substituted, and the renamed header replaces one already of
  that name, where Rift used to answer `500 Response build error`. A token left in a name still
  answers `500`, now naming the header. Text a copy inserts into a name is never expanded by a later
  `lookup` (#1203).

- **`--local-only` with `--intercept-port` listens on `[::1]` too, and the intercept proxy refuses
  non-loopback clients** (#1572). The admin API and `/metrics` bind `127.0.0.1` and `[::1]` under
  `--local-only` (#1528), but the intercept listener bound `127.0.0.1` only, so a `localhost` client
  that tries `::1` first was refused. It also had no peer check: like the admin API before #1568, a
  connection from another of the host's own addresses routed over loopback was served, and so was
  every off-host client of a listener started at runtime with `POST /intercept {"host": "0.0.0.0"}`.
  Under `--local-only` every intercept listener, however it was started, now closes such a client at
  accept and counts it in `rift_blocked_connections_total{listener="intercept"}`. An explicit
  config-file `intercept.host` or `POST /intercept` `host` still binds exactly that address.
  Embedders: `InterceptControl::with_peer_policy(PeerPolicy)` sets the policy, default `Any`.

- **A `wait` function that throws now answers `500` with Mountebank's `invalid wait injection`**
  (#1616), instead of serving the stub after 100 ms. The error's `code` and `type` are
  `invalid injection`, `data` is the thrown message, and the response carries
  `x-rift-wait-error: true`. A syntax error is found the same way, when the request is served. This
  happens with or without `strictBehaviors`, as in Mountebank. A config whose broken wait function
  was silently ignored now fails at serve time; a build without the `javascript` feature still
  takes the logged 100 ms fallback, since it cannot run the function.

- **Deleting an imposter now closes connections held by an in-flight `wait` at once** (#1616), as
  Mountebank does. They used to hold `DELETE` for its 5 s drain, and were then answered by the
  deleted imposter when the wait ended. The client sees the connection close with no response
  (over HTTP/2 the connection closes); other in-flight responses still finish. The same applies to
  a request that reached the imposter through the `/__rift/` gateway or the front door.

- **A `wait` string is read as Mountebank reads it** (#1588): with `parseInt` first, so `"1000"`
  waits 1000 ms and `"800ms"` 800 ms, and otherwise called as any function expression, so an arrow
  (`() => 1000`), an `async` function or a parenthesised function now runs. Rift ran only a string
  starting with `function`, and every other form waited 100 ms. `rift-lint` no longer warns `W009`
  for these forms; it still warns for a string that is neither a number nor callable.

- **A number or boolean `is` body no longer gets `Content-Type: application/json`** (#1589). The
  automatic header is documented for an object or array body only, and Mountebank adds none; a
  client that parses by content type read `"body": 3` as the number `3` from Rift and the text `3`
  from Mountebank. An object or array body still gets it.

- **A `decorate` runs on Mountebank's contract, whatever function form it is written in** (#1567).
  An arrow whose parameter is not named `config`, such as `(request, response) => { ... }`,
  `(req, res) => ...` or `request => { ... }`, ran as Rhai, failed, and served the undecorated
  response with `x-rift-decorate-error`; so did an `async` function. Every function form now runs
  as JavaScript, called as `fn(config, response, logger)` as in Mountebank, and `rift-lint` parses
  it as JavaScript. A header the function deletes (`delete response.headers['X-Old']`) is no
  longer sent: the headers were merged back over the originals.

- **An imposter can no longer be created on the server's own admin, metrics, front-door or
  intercept port on macOS** (#1557). Under `--local-only`, with `--host 127.0.0.1`, or with a
  loopback `--front-door`, the bind used to succeed beside that listener, and the two split the
  port's loopback clients. It is now `400` `already in use` on every platform, as it already was on
  Linux and is in Mountebank; auto-assign skips those ports too. The reverse is refused as well: a
  startup imposter keeps its port, and the metrics server, front door or intercept listener asked
  for that port fails to bind. An embedder can reserve its own listeners' ports with
  `ImposterManager::reserve_port` / `PortReservation`; a manager injected into `ServerBuilder`
  learns the server's ports, and under `with_serve_unbound` an imposter on one is registered without
  a listener rather than refused.

- **`copy` and `lookup` tokens in `statusCode` are substituted** (#1558). A stub whose
  `is.statusCode` (or `defaultResponse.statusCode`) is a string such as `"${code}"` used to be
  refused with `400 invalid status code string`. It is now stored as written, substituted by
  `copy`/`lookup`, and read at serve time as Mountebank reads it. A value that is not a status code
  answers `500` `ERR_HTTP_INVALID_STATUS_CODE`, and so does a number outside 100–999 such as `99`,
  which used to answer `500` `Response build error`. An empty string, or `0`, falls back to
  `defaultResponse.statusCode`, then `200`. `decorate` and `shellTransform` see a string status as a
  string. A numeric string still prints as a number, so stored imposters and their stub keys do not
  change. `rift-lint`'s `E016` is now only for a status that is neither an integer nor a string, and
  the new `W023` warns about a string that nothing rewrites and that always answers `500`.
- **A `lookup` reads quoted CSV cells as Mountebank does** (#1566). A cell in double quotes may
  hold the delimiter and line breaks, and `""` is one `"`; Rift used to split on every delimiter and
  line break and serve the quotes. `csv.delimiter` may now be several characters (`"||"`), which
  Mountebank accepts and Rift refused with `400`; an empty `delimiter` means `,`. `rift-lint` and the
  imposter JSON Schema accept any string delimiter.
- **Two lookups reading one CSV file with different `delimiter`s each get their own parse**
  (#1617, from #1566). The parsed-file cache was keyed by path alone, so the second lookup was
  served the first one's parse; Mountebank re-reads the file per lookup. The cache is now keyed by
  the canonical path and the delimiter.
- **A proxy forwards the request's own path and query to the upstream** whatever follows the host
  in `to`, as Mountebank does (#1550). A `to` ending in `/` used to send `//path`, one with `?query`
  folded the request into the query, and one with `#fragment` dropped the path. Userinfo in `to` no
  longer becomes an `Authorization` header, which Mountebank never sends either; use `injectHeaders`.
  `defaultForward` keeps its base path but no longer doubles a trailing `/`, and ignores a query or
  fragment on it.
- **A stub index that is not an existing position now answers Mountebank's JSON `404`**
  (`type: "bad data"`, "'stubIndex' must be a valid integer…") on `PUT`, `DELETE` and
  `GET /imposters/:port/stubs/:index` (#1552). A non-integer used to answer the HTML "Cannot PUT"
  page, `01` and `+1` were read as `1`, an out-of-range index answered `no such resource`, and a
  `PUT` checked its body before its index.
- **A `Content-Length` set on a response is corrected to the body's real length** (#1554). A stale
  value used to be sent as written, which hung the client when it was too large and truncated the
  body when it was too small, including after `decorate`, `copy`, `shellTransform` or a
  `defaultResponse`; a debug build panicked instead and sent nothing. Rift now recomputes it after
  behaviors as Mountebank does, on every listener and over HTTP/2 too, drops it beside
  `Transfer-Encoding` and on a `204`, and decodes a binary body that contains line breaks. `rift-lint`
  no longer warns W015 on such a body.
- **`PUT /imposters` answers with the imposters in request order**, as Mountebank does, each
  port-less imposter at its own position; it listed them by port (#1563). The answer now lists only
  the body's imposters, so one created concurrently by `POST /imposters` no longer appears in it.

### Security

- **The `lookup` CSV cache no longer grows without bound** (#1654). It is bounded by
  `--max-body-size` with least-recently-used eviction, so an admin client can no longer grow it
  with one parse per distinct `delimiter`. A CSV file is read under the body memory budget (a
  `503` with `Retry-After` while it is used up), a file larger than `--max-body-size` is not read
  (a warning, the tokens left in place), and the read and parse run off the async worker. Every
  cache entry is charged its key and a fixed overhead as well as its parse, so even a file whose
  header fails counts. A parse too large to cache is warned about once and holds its share of the
  budget while it is served. A `--configfile` lookup no longer blocks on a FIFO or device: only a
  regular file is read. An edited or replaced CSV file is read again on its next use, as
  Mountebank, which re-reads it per request, sees the edit. A file whose parse is larger than the
  whole budget is refused once, with one warning, until it changes. For embedders of
  `rift-mock-core`: `CsvCache::get_or_load` and `get_fresh` return a `CsvHandle` (which derefs to
  `CsvData`) instead of `Arc<CsvData>`, `get_or_load` takes the imposter's `BodyGuard` and returns a
  `Result`, and `load_csv` / `LoadedCsv` are gone (use `CsvCache::load`).
- **`--local-only` admin API and `/metrics` refuse a non-loopback client** (#1568). Both were
  protected only by their loopback bind, and a loopback listener still accepts a connection whose
  source is another of the host's own addresses (`curl --interface 192.168.x.y
  http://127.0.0.1:2525/imposters`): the kernel routes it over loopback, so a local process using a
  non-loopback source, or traffic forwarded onto loopback, got `200`. Mountebank's `--localOnly`
  refuses it on the admin port. Rift now closes it at accept, as it does on the imposters and front
  door (#1523), and counts it in `rift_blocked_connections_total{listener="admin"|"metrics"}`. The
  loopback bind stays.

- **`require()` in a network-written imposter reads only under `--scripts-dir`** (#1611). A
  `decorate` (or any Mountebank-style hook) in an imposter created over the admin API, loaded from
  `--datadir` or fetched from an `https:` source could `require()` any file on the host, and the
  error for a non-JavaScript file echoed its content (a `.env` value as a `ReferenceError`, a token
  as a `SyntaxError`) into the inject `400` body and the decorate WARN log. Such a `require` now
  loads only files under `--scripts-dir`, is refused without one, and refuses a path outside the
  root (absolute, `..`, or a link out) with one fixed message, `outside --scripts-dir`, without
  looking at the filesystem outside it, so whether a file exists never shows. A local
  `--configfile` imposter and the C-ABI host calls keep the unconfined `require`.
- **Each hook run gets its own `require`** (#1611). One `decorate` left a live `require` on its
  script worker, carrying its module cache, so a later `inject` or predicate `inject` of *another*
  imposter could load a module the first had cached, even after the file was gone. Every
  Mountebank-style hook (`inject`, predicate `inject`, `predicateGenerators.inject`, `decorate`)
  now gets a fresh `require` bound to its own imposter, nested requires resolve from the module's
  own directory, and a `require` kept in a global stops working when its run ends.
- **Rhai `import` is disabled** (#1611). Rhai's default resolver loaded any `.rhai` file on the
  host from a `_rift.script`. `import` was never documented and now resolves no module, on every
  door.
- **A network-written script can no longer borrow another imposter's `require`** (#1645). Hooks
  shared one JavaScript realm per script worker, and `require` was a global of it. An admin-API
  `inject` could queue a promise job, or patch a builtin such as `JSON.stringify`, that later ran
  inside a `--configfile` imposter's hook and called *its* unconfined `require`. Now `require` is a
  binding of each hook's own scope, as in Node (`globalThis.require` is `undefined`), a worker keeps
  a separate realm for each script access, so code from one never runs in another's, and the
  promise jobs a hook leaves queued are dropped before the next run instead of running in it.
- **An admin stub write can no longer race a reload into running trusted** (#1645). The admin stub
  routes made a `--configfile` imposter confined and then wrote the stub as two steps, and
  `POST /admin/reload` made it trusted again before patching its stubs, so a reload between the two
  left the posted stub running with the unconfined `require`. The stub and the access are now
  written in one step, and a write in place only ever narrows an imposter's access. A reload that
  would widen it (a `--configfile` imposter an admin stub was posted to) replaces the imposter,
  which resets its response cycles and recorded requests. **Embedders:** a door that writes stubs
  into a running imposter should use the new `add_stub_from`, `replace_stubs_from`,
  `replace_stub_from` and `replace_stub_by_id_from`, not `set_script_file_access` before a write.
- **Dynamic `import()` loads no module** (#1645). Boa's default module loader resolved `import()`
  from the server's working directory, so an `async` `decorate` in any imposter, confined or not,
  could read any JavaScript or JSON file under it (`await import('x.json', { with: { type: 'json'
  } })`). Every JavaScript context Rift builds now has the module system off, and `import()`
  rejects. `require()` is the way a script loads a module.
- **A `POST /imposters/:port/verify` `inject` predicate runs with the admin door's access**
  (#1645). It ran with the access of the imposter it verified, so against a `--configfile`
  imposter an admin client's predicate could `require()` any file on the host and answer, through
  the match count, what it held. It now gets only what both the imposter and the admin door
  allow: files under `--scripts-dir`, or nothing without one. **Embedders:** `Imposter::verify`
  keeps the imposter's own access; a door that takes predicates from someone else calls the new
  `Imposter::verify_from(&opts, &door)`. `rift_verify` is a host call and keeps the imposter's
  access.
- **A `lookup` reads CSV files only under `--scripts-dir` in a network-written imposter** (#1617).
  Its `fromDataSource.csv.path` read any host file, even with `--allowInjection` off, so any admin
  client could serve itself a host file whose lines look like CSV rows (`/etc/shells`, a `.env`).
  Mountebank does the same; Rift departs from it on purpose. An imposter written over the admin
  API, loaded from `--datadir` or fetched from an `https:` source reads only under `--scripts-dir`,
  a relative path from there, and nothing without one. The admin API refuses a path outside the
  root (absolute, `..`, or a link out) with one fixed message, `lookup CSV path '<path>' is outside
  --scripts-dir`, without looking at the filesystem outside it. The path is resolved again each
  time the lookup runs, and the file is checked once it is open to be the one that was resolved,
  so a link changed after admission or during the read is refused rather than followed. Only a
  regular file is read, and the open does not block, so a FIFO or device under the root cannot
  hold a worker. A local
  `--configfile` imposter and the C-ABI host calls still read any path. A confined `require()`
  (#1611) now makes the same check when it opens a module.
- `--allowInjection` admits code that runs with Rift's privileges, `shellTransform` included; the
  docs now say so, and that `--scripts-dir` is defence in depth, not a sandbox.

### Documentation

- **The two flow-state examples in `docs/mountebank/responses.md`** (per-user retry, quota) now
  answer success from the script with `http(200, ...)` (#1729). They put the success answer in an
  `is` beside `_rift.script` and relied on `pass()` reaching it, which never happened: the `is` was
  always served.
- **An `async` decorate that returns nothing is documented as differing from Mountebank** (#1679):
  Rift serves the mutated response, as for a synchronous decorate; Mountebank answers `500` for
  `undefined` and an empty response for `0`, `''` or `false`. A differential case pins both.
- **Numbers in printed imposters keep serde_json's spelling, and `contains`/`startsWith`/`endsWith`
  against a JSON number or boolean match by text** (#1631): `1.0` prints as `1.0` and `1e2` as
  `100.0`, where Mountebank prints `1` and `100`; matching is unaffected. `{"contains": {"body":
  {"n": "5"}}}` matches `{"n": 15}`, where Mountebank answers `500` whenever the selected request
  value is not a string. Both are listed in `docs/mountebank/differences.md`.

- **A number or boolean header value prints, and reaches scripts, as a string** (#1626): Rift
  coerces it to text when the imposter is decoded, so `"Content-Length": 852` prints as `"852"` in
  `GET /imposters` and `?replayable=true`, and a `decorate` or `shellTransform` sees the string;
  Mountebank keeps the number. The header sent is the same. Listed in
  `docs/mountebank/differences.md` under "Printed imposters are normalized".

- **Imposter connections stay open** (#1592): Mountebank adds `Connection: close` to imposter
  responses that do not set it; Rift keeps the connection alive. `docs/mountebank/differences.md`
  explains how to opt in with `Connection: close` in `defaultResponse.headers` or a stub's headers.

- **Proxy upstream certificate verification is listed as a Mountebank difference** (#1577):
  Mountebank never verifies a `proxy` upstream's certificate, Rift does; `--upstream-tls-skip-verify`
  gives Mountebank's behaviour. `--upstream-ca-file` cannot help for an upstream using Mountebank's
  default https certificate, which is X.509 v1; `tls.md` now says so.

- **`--debug` and Mountebank's per-stub `matches`** (#1573): documented as a difference. Rift's
  `--debug` does not record matches per stub; the request journal's `matchOutcome.stubIndex` is the
  equivalent. Also corrects `differences.md`: a recorded request has no `ip` field.

### Testing

- **mbTest's CLI phase runs each test file in its own process** (#1714) and stops any server a
  failing file left in `test.pid`, reporting it in `cli.out`. A failure in one file, such as
  `cli/replayTest.js` on Rift, no longer fails the next file's start. `cli/saveTest.js`'s 'saving
  replayable format' is no longer listed as a flaky expected failure.
- **The differential suite measures how much of Mountebank it exercises** (#1548):
  `scripts/mb-coverage.sh` runs the oracle under V8 coverage and holds the covered line, branch and
  function counts of 28 in-scope Mountebank files against `conformance/differential/mb-coverage.json`
  on every pull request, and 27 new `coverage:` cases (HTTPS imposters among them, via a
  `"scheme": "https"` send) raise in-scope line coverage from 87.7% to 90.2%.
- **Mountebank 2.9.5's own functional suite (mbTest), including its docs examples, now runs against
  Rift weekly** (#1547). `conformance/mbtest/run.sh` runs mbTest's API, CLI and per-scenario docs
  tests against Mountebank (the baseline) and then Rift. Every Rift failure is classified in
  `conformance/mbtest/expected.json` as a bug with its issue, a documented difference or a harness
  limit, and a listed test that starts passing fails the run, so the list can only shrink.
- **Generated cases against Mountebank** (#1549): `conformance/differential/tests/generative.rs`
  draws random imposters and request/admin sequences from the model test's generators, runs each
  on Mountebank and Rift, and shrinks any unexplained difference to a minimal case file ready for
  `cases/generated.json`. Every pull request runs 32 cases on a fixed seed; a nightly job in
  `model-tests.yml` runs 20 minutes on a fresh seed and files each new divergence once, keyed by a
  signature of where it occurs. Against v0.22.0 it shrinks to a one-operation `PUT /imposters` case
  within a second.

## [0.23.0] - 2026-10-16

### Added

- **Recorded proxy responses carry `_proxyResponseTime`** (ms), as Mountebank's do, and an imported
  one is kept instead of dropped (#1519). `?replayable=true` and `rift save` leave it out, as
  Mountebank's replayable form does.

### Changed

- **`DELETE /imposters/:port/savedProxyResponses` now also removes responses a `proxyAlways` proxy
  added to existing stubs, and restarts every remaining stub's response cycle**, as Mountebank does
  (#1519). Any `is` response carrying a numeric `_proxyResponseTime` is removed, whoever wrote it,
  and a stub left with no responses goes. Recorded requests are kept.
- **`PUT /imposters` now resets the runtime state of every imposter in the body, as Mountebank's
  delete-and-recreate does** (#1518): response cycles, recorded requests and `numberOfRequests`,
  injection state, scenario and flow state, and saved `proxyOnce` responses. The reset is in place,
  after the reconcile, so listeners stay bound and a port that fails still leaves the rest applied.
  Pass `?reconcile=true` to keep the previous behaviour, which leaves unchanged imposters' state
  alone; older engines ignore the parameter and reconcile, so a client can send it unconditionally.
  `POST /admin/reload` and `rift_apply_config` are unchanged.

- **An imposter without `host` now listens dual-stack on `::`, as Mountebank does** (#1514),
  falling back to `0.0.0.0` on a host without IPv6. It answers on `::1` too, so a `localhost`
  client that resolves `::1` first reaches it, and a port an IPv6-only listener holds is now a
  conflict (400) rather than a silent IPv4-only bind. It reports an IPv4 client as
  `::ffff:127.0.0.1`, as Mountebank does: an `ip` predicate written `127.0.0.1` against such an
  imposter must become `::ffff:127.0.0.1`, or the imposter must set `"host": "0.0.0.0"` (still IPv4
  only). The printed and stored imposter still carries no `host`.

- **Replacing a stub by index restarts its response cycle, as Mountebank does** (#1515), even when
  the new stub is identical (`PUT /imposters/:port/stubs/:index`, `rift_update_stub` with
  `{"index"}`, `ImposterManager::replace_stub`), and resets a `ResponseSequencer`'s cursor for it.
  Replacing by id still keeps the cycle.

- **An XPath selector that selects an element now reads its first child node, as Mountebank does**
  (#1495), rather than all of the element's text. `//a` on `<a>x<b/>y</a>` reads `x`; an element
  that is empty or starts with an element reads as the string `undefined`, so `exists: true` now
  holds for `<a/>`; a pretty-printed container reads its leading whitespace. This applies to
  predicates, `copy`, `lookup` and `predicateGenerators`, so recordings now match Mountebank's. A run
  of text and references (`x&amp;y`) is one text node and an empty CDATA section none, so `text()`
  and `count()` see Mountebank's nodes. To match an element's whole text, use `string(//a)` (Rift
  only; Mountebank fails the request).

- **The admin API's own 404 is Express's HTML page, as in Mountebank** (#1493). A request no route
  takes (an unknown path, or a known path with a method it lacks, such as `POST /config`) used to
  answer the JSON error envelope; it now answers `finalhandler`'s `Cannot POST /config` page with
  its `Content-Security-Policy` and `X-Content-Type-Options` headers. The status is unchanged, and
  a handler's own 404 (`GET /imposters/9999`) stays JSON.

- **An auto-assigned imposter port is now picked by the operating system, as in Mountebank**
  (#1501), rather than the lowest free port from 49152. The listener that learned the port serves
  it. On Linux the port comes from `ip_local_port_range` (32768–60999 by default), so it can be
  below 49152.

- **With no `--host`, the admin API, `/metrics` and a bare-port `--front-door` now listen on every
  IPv6 and IPv4 interface (`[::]` dual-stack), as Mountebank does** (#1528), falling back to
  `0.0.0.0` on a host without IPv6. Rift now works on IPv6 and dual-stack Kubernetes clusters
  without flags. `--local-only` listens on `::1` as well as `127.0.0.1`. An explicit `--host` binds
  exactly that address, and an IPv6 `--host` is now dual-stack on every OS. The container images no
  longer set `MB_HOST=0.0.0.0`. `GET /config` reports the `--host` flag as `options.host` (`null`
  when unset), and an rcfile `host` no longer overrides an explicit `--host 0.0.0.0`. For embedders,
  `Cli::host` is now `Option<String>` and `admin_bind_addr` returns `[::]:port` when it is unset;
  `ListenAddr`, `admin_listen_addr`, `AdminApiServer::listen` and `RunningAdminApi::local_addrs` are
  new.

- **Imposters created without a `host` now bind the server's `--host` (`MB_HOST`), as Mountebank
  does** (#1517). This is a behaviour and security change: `--host 127.0.0.1` now confines
  imposters to loopback too, where before they listened on every interface even when the admin API
  was confined. It applies to every door: `POST`/`PUT /imposters`, auto-assigned ports,
  `--configfile` and `--datadir` startup. An imposter's own `host` still wins, and the inherited host
  is never printed or stored, so a datadir imposter follows the `--host` of the server that loads it.
  `--local-only` does not narrow imposter binds. A test rig that confines the admin API with
  `--host 127.0.0.1` but reaches imposters from another machine or a container
  (`host.docker.internal`) must give those imposters `"host": "0.0.0.0"` or drop `--host`. For
  embedders, `ImposterManager::with_default_host` is new; a manager injected through
  `ServerBuilder::manager` does not inherit `--host`.

### Fixed

- **An explicit `"host": "::"` is dual-stack on every platform** (#1514), including Windows and
  Linux with `net.ipv6.bindv6only=1`, where it used to accept IPv6 clients only.

- **`--intercept-ca-cert-pem` and `--intercept-ca-key-pem` accept the PEM as a separate argument**
  (#1506). `--intercept-ca-cert-pem "$(cat ca.pem)"` was refused with exit 2, because the value
  starts with `-----` and was read as a flag; only `--flag=value` and the environment variables
  worked.

- **On macOS an auto-assigned imposter could share its port with another process's loopback
  listener and lose its traffic to it** (#1501). The old scan probed each port with
  `SO_REUSEADDR`, which macOS lets succeed next to a `127.0.0.1` listener that then keeps every
  loopback connection. An auto-assigned port is also never one an IPv6-only listener holds, which
  `localhost` clients would reach. Under per-core accept fan-out the probe listener now joins the
  `SO_REUSEPORT` group instead of being dropped and rebound.

- **Flow-state and scenario writes to a plain imposter were silently discarded** (#1504). An
  imposter with no `_rift.flowState` and no scenario, script or `stateOps` stub sat on a no-op
  store, so `PUT .../flow-state/...`, scenario set-state and reset, and `rift_flow_state_put` all
  answered success and kept nothing; the same happened to scenario stubs added later through an
  in-place `PUT/POST /imposters/:port/stubs`. Every imposter now gets a default in-memory store
  (300 s TTL). #514 had fixed only the scenario-route case of this.
- **A `proxyAlways` recording appended to a stub in the middle of its response cycle is served
  where Mountebank serves it** (#1513): at the end of the stub's rotating queue, rather than at its
  list position. The stub's `responses` list still shows append order. Embedders get the same
  order through the new `ImposterManager::append_stub_responses_by_id`; a `ResponseSequencer` is
  handed cycle positions after such an append (see `docs/embedding/spi.md`).
- **Creating an imposter on an address another process holds answered 500; it now answers 400**
  (#1500), as Mountebank does. `POST /imposters` and `PUT /imposters` return `400` / `bad data` when
  the requested port is held by another process, the `host` is not a local address, the process
  may not bind it, or the host does not resolve. `PUT` keeps its `created` / `failed` report and
  stays `500` if any failure is an engine fault. `/admin/reload`, `--configfile` startup and the FFI
  are unchanged.

### Security

- **`--local-only` (`MB_LOCAL_ONLY`) now refuses non-loopback clients on every imposter port and on
  the front door, as Mountebank does** (#1523). Before, it only confined the admin API and
  `/metrics`, so imposters stayed reachable from other hosts. A refused client's connection is
  closed at accept, before TLS, and the request is not recorded; `rift_blocked_connections_total`
  counts refusals. Loopback means `127.0.0.0/8`, `::1` and their IPv4-mapped forms. Clients in Linux
  Docker containers that reach the host through the bridge gateway (`172.17.0.1`) are now refused.
  Docker Desktop delivers container traffic from loopback, so it is still admitted, as in
  Mountebank. Imposter binds are unchanged. An `ImposterManager` injected through
  `ServerBuilder::manager` is unaffected; call `ImposterManager::with_peer_policy` on it to opt in.

## [0.22.0] - 2026-10-16

### Added

- **A Rust Plane A runner** (#1346 to #1350). `conformance/runner/` (`rift-conformance-runner`,
  cucumber-rs) runs every Plane A feature against real binaries with nothing but Rust:
  `RIFT_BUILD_DIR=<staged build> cargo test -p rift-conformance-runner --test plane_a`, with the
  Scala runner's step text, in `external` mode (spawn the staged `rift`), `embedded` mode (rift-ffi
  in-process) or `container` mode (`docker run` the image `RIFT_IMAGE`). CI runs all three on every
  pull request, and the release workflow runs container mode against the image it has just
  published. It replaces the rift-conformance Scala runner, whose CI job is gone; the required
  `conformance-plane-a` check now reports the Rust runner. Feature 12 (intercept) also runs in
  embedded and container mode, including the caller-provided CA and the HTTP-only intercept admin
  routes the Scala runner left out there. Feature 01's corpus defaults to `sdk-conformance/corpus`.
  See `conformance/README.md`.
- **The Plane A conformance specification lives in this repository** (#1339). The Gherkin
  features, fixtures, rift-lint fixtures and scripts the rift-conformance runner executes moved
  from that repository to `conformance/`, so a behaviour change and the scenario pinning it land in
  one pull request. Each release now publishes `rift-conformance-<version>.tar.gz` (and `.sha256`)
  holding the specification of exactly that release; point the runner at it with
  `RIFT_FEATURES_DIR`. See `conformance/README.md`.
- **Predicate generators record `requestFrom`, `ip` and `form`** (#1446), as Mountebank's
  `predicatesFor` does. `requestFrom` and `ip` come from the client's socket, as the matcher reads
  them; a recorded `requestFrom` includes the client's port, so it matches that connection only.
  `form` is recorded like `query`, whole or by listed keys, with `ignore`; a request without a
  non-empty urlencoded body records no `form` predicate, as Mountebank's `deepEquals: {}`
  constrains nothing. Asking for any of them used to fail the recording.
- **Script request objects carry `requestFrom`, `ip` and `form`** (#1451), as Mountebank's
  `httpRequest.transform` builds them, on every script surface: response `inject`, predicate
  `inject`, a predicate generator's `inject`, `decorate` (both conventions) and `shellTransform`'s
  `MB_REQUEST`. `requestFrom` is the client's `address:port` and `ip` its address, the values the
  `requestFrom` and `ip` predicates match; `form` is the parsed urlencoded body, present only for a
  non-empty `application/x-www-form-urlencoded` body. A script reading them used to get
  `undefined`. On the default bind address an IPv4 client is `127.0.0.1`, not Mountebank's
  `::ffff:127.0.0.1` ([differences](docs/mountebank/differences.md#client-address)).

- **`copy` indexed tokens** (#1407). `<into>[n]` is replaced with the n-th extracted value, as in
  Mountebank: for a regex, `[0]` is the whole match and `[n]` is capture group n; for JSONPath and
  XPath, the n-th selected node. A group that did not take part in the match is `""`
  ([differences](docs/mountebank/differences.md#copy-indexed-tokens)).

- **A model-based state-machine test of the stateful core** (#1344). Random sequences of stub
  edits, scenario and flow-state writes, reloads, re-created imposters and proxied requests run
  against a live engine and a reference model that follows Mountebank, compared after every step
  (responses, the stub list and its recordings, flow state, upstream calls, `Last-Modified`). 64
  cases per `cargo test`, 2048 nightly (`model-tests.yml`), failing seeds checked in. Reverting
  the fixes for #1303 or #1333 fails it; it found the flow-state stamping gap below and two
  proxy-store divergences from Mountebank, filed as #1386 and #1387.

- **The imposter grammar ships as a JSON Schema** (#1342). `sdk-conformance/schema/imposter.schema.json`
  (draft 2020-12) is generated from the engine's own config types — the raw wire shapes, aliases
  and spellings included — and packaged in `sdk-conformance-<version>.tar.gz`. Every object is
  closed (`additionalProperties: false`) except the two provider maps an embedder reads, so an SDK
  can validate what its DSL emits and learn which keys the engine never reads; `x-rift-*`
  extensions carry the key lists a consumer would otherwise keep by hand. `rift-lint schema`
  (builds with the `schema` feature) regenerates it, CI fails when the checked-in copy drifts, and
  every corpus fixture and docs example validates against it. `rift-lint`'s predicate operator,
  parameter and generator-key lists now come from `rift-types`, and its remaining hand lists are
  tested against the schema.

- **`copy` and `lookup` XPath selectors take Mountebank's `ns` namespace map** (#1326):
  `"using": {"method": "xpath", "selector": "//mb:name", "ns": {"mb": "http://example.com/mb"}}`
  now binds the prefix, as Mountebank does. Rift accepted `ns` and dropped it, so a prefixed
  selector extracted nothing on a namespaced document. An `ns` that is not an object of strings, or
  one on a `regex`/`jsonpath` `using`, is refused at load (`rift-lint` `E051`); stored configs that
  carry one still decode on replay.

- **Embedded hosts can clear a whole flow** (#1328). `rift_flow_state_clear(h, port, flow_id)`
  is the C-ABI form of `DELETE /admin/imposters/{port}/flow-state/{flowId}`: it drops every key in
  the flow in one call and is idempotent (an absent flow returns `0`). Before this an embedder had
  to loop over keys it already knew. Additive symbol; detect it by presence.

- **Proxy `predicateGenerators` read Mountebank's `jsonpath`, `xpath` and `ignore`** (#1327).
  `jsonpath`/`xpath` capture only the selected part of the request body and scope the recorded
  predicate with the same selector, so a replay matches on that value alone; `ignore` drops keys
  from the captured `query` and `headers`. Before this the three keys were accepted and dropped,
  and a recorded stub matched the whole body.

### Fixed

- **A case-insensitive XPath predicate ignores the case of names, as in Mountebank** (#1478).
  With `caseSensitive` false (the default), `equals`, `deepEquals`, `contains`, `startsWith`,
  `endsWith` and `exists` select from a lowercased view of the body with a lowercased selector and
  `ns` map, as Mountebank does, so `//b` now selects `<B>` and `//a/@id` selects `Id="7"`; they used
  to select nothing. `matches`, `copy`, `lookup` and `caseSensitive: true` select from the body as
  written. Mountebank's lowercasing makes a CDATA or DOCTYPE body unreadable to it; Rift keeps those
  markers and still reads them, and also lowercases `ns` prefixes, as listed in
  [Differences from Mountebank](docs/mountebank/differences.md#case-insensitive-xpath).
- **XPath reads seven more kinds of malformed XML the way Mountebank's xmldom recovers them**
  (#1479). Text before the root element is ignored, as is one stray end tag naming the root after
  it; a `<` that opens no tag (`1 < 2`) and a `]]>` read as text; a character reference pair to a
  surrogate pair (`&#55357;&#56832;`) reads as the one character it encodes, and a reference to a
  lone surrogate or past U+10FFFF as U+FFFD; and a comment or PI inside a DOCTYPE's internal subset
  no longer ends the DOCTYPE early. Each used to mean no document, so no `xpath` predicate matched
  and no `copy` substituted. A second DOCTYPE after a comment is now refused, as Mountebank does; it
  used to parse, as did an unterminated comment or PI inside a DOCTYPE's internal subset. The
  recoveries Rift does not copy are listed in
  [Differences from Mountebank](docs/mountebank/differences.md#malformed-xml-for-xpath).
- **A trailing `/` on an admin route is ignored, as Mountebank's Express does** (#1481).
  `/imposters/`, `/imposters/4545/`, `/imposters/4545/stubs/0/`, `/config/` and every other admin
  route with one trailing `/` answer exactly as without it, on every method; they used to be `404`.
  Exactly one `/` is dropped and repeated slashes are not collapsed, so `/imposters//` is still
  `404`. The `/__rift/` gateway keeps its trailing slash, which is the stub's own path. The path is
  normalized before authentication, authorization and routing, so `DELETE /imposters/` is
  authorized as the delete-all it is; `authz::classify` normalizes its input the same way, so an
  embedder's authorizer now gets a real action for a trailing-slash path instead of `None`.
- **Admin route names are case-insensitive, as Mountebank's Express does** (#1484). `/IMPOSTERS`,
  `/Imposters/4545/Stubs/0`, `/CONFIG` and `/imposters/4545/SavedRequests/Stream` answer exactly as
  their table spelling, on every method; they used to be `404`. Only the route's own names fold: an
  imposter id, stub id, space or scenario name or flow-state key is data and keeps its case, so the
  space `Alpha` is not the space `alpha`. The `/__rift/` gateway prefix is Rift's own and stays
  exact-case. The path is respelled before authentication, authorization and routing, so `DELETE
  /IMPOSTERS` is authorized as the delete-all it is; `authz::classify` respells its input the same
  way, so an embedder's authorizer now gets a real action for a mixed-case path instead of `None`.
- **A body over `--max-body-size` (or the memory budget) now reliably gets its `413`/`503`**
  (#1460). The refusal is written while the client is still sending the body (before any of it is
  read when the length is declared, mid-body for a chunked one), and closing the connection on
  that unread body made the kernel send a reset: about 40% of HTTP/1.1 clients still writing the body
  saw "connection reset by peer" instead of the status. Rift now closes with a lingering close: it
  sends the refusal, shuts its side, and discards the rest of the body for at most 2 s (1 s of
  silence, 64 MiB) before closing. This covers imposters (plain and HTTPS), the admin API, its
  `/__rift/` gateway, the front door and the intercept listener, which also refuses a declared
  length over its 1 MiB cap without reading the body again and now closes the tunnel after a
  `413`. Embedders wrapping their own listener in `FaultIo` get it by calling
  `arm_linger_if_requested` on each response; responses that ask for it carry `LingerOnClose`.
- **The admin API answers `HEAD` and `OPTIONS` on every route** (#1456), as Mountebank 2.9.5's
  Express 5 server does; both answered `404`. `HEAD` is the `GET` with every header, including
  its `Content-Length`, and no body; on an event stream it answers the stream's headers without
  opening one. `OPTIONS` is `200` with the route's methods sorted in `Allow` and as a `text/plain`
  body. Both pass the api key and an installed authorizer like any request, `OPTIONS` as a read.
  The `/__rift/` gateway still hands both to the imposter. An imposter id that is not a port
  (`/imposters/abc`, `/imposters/70000`) is now answered as an absent imposter on every
  `/imposters/:id` route (`GET` `404`, `DELETE` `200 {}`) instead of `400 Invalid port number`.

- **XPath reads XML the way Mountebank's xmldom 0.9 does** (#1455). A body with a leading BOM,
  text after the root element, or an entity XML does not define (`&nbsp;`, `&copy;`) was refused
  whole, so every XPath predicate (including `exists: false`) and `copy` treated it as no
  document. The BOM (unless an XML declaration follows it, as in Mountebank) and trailing text
  are now ignored and the entity is kept as literal text (`x&nbsp;y`), as in Mountebank; fatal
  errors (an unclosed tag, an undeclared prefix, a second element after the root) still mean no
  document. A DOCTYPE opening the body no longer fails the
  parse either.

- **Script log capture no longer drops lines in an embedder without a `tracing` subscriber**
  (#1447). The debug-mode `x-rift-script-trace` captures `ctx.logger` with a thread-scoped
  subscriber. With no other subscriber installed, a logger line first reached on another thread
  made `tracing` cache "nobody listens" for it, and the capture missed it from then on. The `rift`
  binary always installs a global subscriber first, so `rift script run` was not affected.

- **`lookup` replaces quoted column tokens** (#1402). `${row}["name"]` and `${row}['name']` are
  replaced like `${row}[name]`, as in Mountebank; they were served verbatim.

- **A stub's `name` is kept and printed** (#1362), as Mountebank does. It was dropped on decode, so
  it was missing from every printed form (`GET /imposters`, `?replayable=true`, `GET …/stubs/:index`,
  the `POST` reply) and erased from `--datadir` files on persist. It is a label only and is never
  matched on. **An id-less stub that has a `name` gets a new `stub_key`**; unnamed stubs keep
  theirs. An empty `behaviors` and `proxy: null` are still accepted and not printed back; see
  [Differences from Mountebank](docs/mountebank/differences.md#printed-imposters-are-normalized).

- **`lookup` serves the first CSV row whose `keyColumn` matches, in file order, as Mountebank
  does** (#1384). Before, a repeated first-column key served the last such row, and a repeated key
  in any other column served an arbitrary one that could change between process starts. This
  includes a `_rift.dataset` binding, which runs the same lookup.

- **Proxy-recorded header names are Title-Cased** (`Content-Type`, not hyper's `content-type`), as
  Mountebank records a typical upstream's (#1366). A name a proxy behavior wrote with an upper-case
  letter is kept, and spellings that differ only in case share one entry. Saved recordings diff once
  on re-save; replay is unaffected, since Rift serves every header name lower-case on the wire.
  (Recordings already carry `_mode: "text"` since #1369.)

- **`DELETE /imposters/:port` answers the imposter as it was, as `GET` prints it** (#1399). It
  printed `name: null`, omitted `defaultResponse`, and reported `numberOfRequests: 0` and no
  recorded requests whatever the imposter had served. `ImposterManager::delete_imposter_returning`
  is the additive core method behind it; `delete_imposter` is unchanged.

- **`defaultResponse.proxy` is kept in printed and persisted imposters** (it was erased, and a
  `--datadir` file lost the key) and is reported as ignored in `_rift.warnings`. Neither Mountebank
  nor Rift proxies from `defaultResponse`; use `defaultForward` (#1369).

- **`inject`, `decorate` and predicate scripts find a request header under any spelling** (#1368).
  `request.headers` stays Title-Cased when enumerated, but `headers['content-type']` now finds
  `Content-Type`. Mountebank passes names as the client sent them, which Rift's HTTP stack cannot
  see; see [Differences from Mountebank](docs/mountebank/differences.md#request-header-names). Docs
  that claimed names arrive as sent, or lowercased, are corrected.

- **A request without a body is `""`, as in Mountebank** (#1365). It is now recorded with
  `"body": ""` (the key was absent), and inject, decorate, predicate-inject and
  predicateGenerator-inject scripts see `request.body === ""` (was `undefined`); `shellTransform`'s
  `MB_REQUEST` carries `"body": ""` (was `null`). **A script that tested `request.body ===
  undefined` must test for `""`, or `!request.body`.** Declarative `exists` on `body` is unchanged.

- **`rift-lint` agrees with the engine on header values** (#1358). Number and boolean header values,
  and arrays mixing them with strings, are coerced by the engine as in Mountebank, and no longer
  lint as errors. A `null` or object value, which the engine refuses, is now an error (`E054`,
  formerly the `W005` warning for `null`; an object was not reported at all), and
  `defaultResponse.headers` is now checked. `--fix` no longer rewrites numbers and booleans.

- **An integral float header value is served without a fraction** (#1358): `"Content-Length": 124.0`
  sends `124`, as Mountebank does, not `124.0`.

- **A proxy no longer records a predicate the engine would not admit** (#1353). A generated predicate
  that did not decode was dropped with a warning; when every one was dropped (an unknown
  `predicateOperator` does that to all of them), the recording matched every later request and
  answered it with the first response. An `inject` generator returning a misspelled operator did the
  same, and `"predicateOperator": "matches"` could record a regex the engine refuses on re-import.
  Any such generation now records nothing and the response carries
  `x-rift-generator-error: invalid-predicate`.

- **A proxy forwards the request's own method** (#1380). OPTIONS, TRACE and extension methods such
  as PROPFIND reached the upstream as GET, and the GET answer was recorded under the original
  method. The method is now forwarded as sent, as Mountebank does; a lowercase extension method is
  no longer upcased. `rift-verify` likewise probed such stubs with GET and reported a mismatch.

- **`defaultResponse.statusCode` accepts a numeric string** (#1377). `"404"` was refused with a 400
  ("expected u16"); it now reads like `is.statusCode` and Mountebank do. It still prints as a
  number, and the shipped JSON Schema now types it as a status code.

- **A proxy recording is placed by the proxy stub that answered, as in Mountebank** (#1389).
  - **Placement.** Rift placed it relative to the first stub proxying to the same upstream. With
    two proxy stubs, or a stub between them, a `proxyOnce` recording could land in front of the
    wrong proxy and answer requests meant for another stub.
  - **`proxyAlways` order.** A `proxyAlways` recording with no equal-predicate stub after the proxy
    now goes at the **end** of the stub list instead of right behind the proxy. Exported and
    printed imposters list recordings in the order they were made.
  - **Empty predicates.** `proxyAlways` recordings with no predicates (`addWaitBehavior` or
    `addDecorateBehavior` without `predicateGenerators`) merge into one stub instead of stacking a
    catch-all stub per request. As in Mountebank, that can be a predicate-less stub you wrote after
    the proxy.
  - **Embedders.** `Imposter::insert_or_append_proxy_stub` takes the answering stub's slot as a
    new last argument (`None` keeps the old first-proxy anchor), and `StubPublication` gains
    `anchor_index`.

- **Each proxy stub records and replays by its own `mode`** (#1387). The proxy store took its mode
  from the first proxy stub when the imposter was built, so a `proxyOnce` stub added later (by
  `POST`/`PUT .../stubs`) to an imposter created without a proxy never gated, and a `proxyAlways`
  stub on an imposter whose first proxy was `proxyOnce` replayed its first recording instead of
  forwarding. Embedders: `ProxyRecordingStore` gains `try_claim_as(port, sig, mode)`, which the
  engine now calls; its default defers to `try_claim`, so an existing store is unchanged until it
  overrides it.

- **Clearing or editing a flow's scenario state through the flow-state API moves `Last-Modified`**
  (#1344). A scenario's state is a key in its flow, so `DELETE /admin/imposters/{port}/flow-state/
  {flowId}` (and a `PUT` or `DELETE` of that key) changes which stub answers, but it was not
  stamped as a transition the way `PUT .../scenarios/{name}/state` is (#1307): a conditional stub's
  changed answer was served under the previous `Last-Modified`, and a client revalidating with
  `If-Modified-Since` got `304` and kept the stale one. `_rift.stateOps` and script `ctx.state`
  writes still have the gap (#1388).

- **`rift-lint` no longer reports `E014` on a flat response** (#1343). A response that sets
  `statusCode`, `headers` or `body` with no `is` wrapper is served as an `is` response (#304), but
  the linter called it a response with no type, so `docs/mountebank/responses.md`'s own example
  linted red.
- **`POST /imposters` answers `201` with a `Location` header** naming the new imposter
  (`http://<host>/imposters/<port>`), as Mountebank does (#1341). Rift sent none.
- **`allowCORS` is written as Mountebank spells it** (#1341). `?replayable=true` exports and
  `--datadir` files wrote `allowCors`, which Mountebank does not read, so an export re-imported into
  Mountebank lost CORS. Both spellings still load.
- **Docs: Mountebank's JSON body text** (#1341). `docs/mountebank/responses.md` said Mountebank serves
  `JSON.stringify(body)`; it serves `JSON.stringify(body, null, 4)`, indented. The new
  [Differences from Mountebank](docs/mountebank/differences.md) page lists every deliberate
  deviation, each pinned by the new Mountebank-differential CI job.
- **`rift-lint` no longer reports `keyCaseSensitive` as an unknown operator (E009)** (#1325): the engine decodes and honours the predicate modifier, but the linter's modifier set omitted it, so valid configs failed lint.
- **An XPath with an unbound namespace prefix no longer fails the request** (#1326). A predicate,
  `copy` or `lookup` selector such as `//mb:name` without an `ns` binding for `mb` panicked inside
  the XPath evaluator and the connection closed with no response; the prefix now selects nothing.
- **Proxy recordings made with a `predicateGenerators` `except` match again** (#1329). The
  generator stripped the regex from the captured value and dropped the pattern, so the recorded stub
  compared `/users/` against an unstripped `/users/456` and missed — under `proxyOnce` every such
  request re-proxied and stacked another dead stub. The pattern is now copied onto each recorded
  predicate with the raw value, and the matcher strips `except` from the predicate's value as well
  as the request's (not under `matches`, whose value is a pattern), as Mountebank does. The
  `except` regex also ignores case unless the predicate sets `caseSensitive: true` (under
  `matches` it stays case sensitive), as in Mountebank. Both affect hand-written predicates that
  use `except` too: `{"equals": {"path": "/api/users"}, "except": "/api"}` now matches
  `/api/users`.
- **The imposter JSON prints `defaultResponse` in every form, as Mountebank does** (#1334). The
  `POST /imposters` 201 body, `GET /imposters/{port}`, and each entry of `GET /imposters` and
  `GET /imposters?list=true` now carry the imposter's `defaultResponse` when it has one; before
  this only `?replayable=true` did, so a client mirroring an imposter from the detail lost it. An
  `https` imposter's detail (and 201 body) also prints its TLS metadata — `mutualAuth` and
  `rejectUnauthorized` always, `cert`, `key` and `ca` when configured — the same values
  `?replayable=true` exports. Rift-only keys (`defaultForward`, `allowCORS`, `strictBehaviors`,
  `recordMatches`, `serviceName`, `serviceInfo`, config `_rift`) stay replayable-only. The C-ABI
  views match: `rift_list_imposters` entries and `rift_get_imposter` print `defaultResponse`, and
  the https detail its TLS keys, so embedded and HTTP transports see one shape.
- **`rift-verify --verify-dynamic` recreates a `_verify` imposter from its full config** (#1334).
  It re-created the imposter from the plain `GET /imposters/{port}` body, which dropped
  `defaultResponse`, `defaultForward`, `_rift` and TLS, so a `_verify` step depending on any of
  them failed; it now reads `?replayable=true` (dropping `host`, since steps are driven at
  `127.0.0.1`). A per-imposter fetch that answers an HTTP error is now a FAIL instead of an
  imposter with no dynamic checks, and so is a listed imposter whose `GET /imposters/{port}`
  errors in the main pass — it was dropped from the run without a word.
- **`proxyOnce` with `predicateGenerators` forwards and records a request no recorded stub
  matches** (#1333), as Mountebank's `proxyAndRecord` does. The proxy store keyed a generator's
  recording on method, path and query only, so a second body under a `body`/`jsonpath`/`xpath`
  generator, or a second tenant under a `headers` generator, was answered with the first
  recording: never forwarded, never recorded. The claim now keys on the generated predicates, so
  each identity is forwarded and recorded exactly once. A concurrent loser for an identity no
  longer inserts its own duplicate stub, and a request whose generation fails (tagged
  `x-rift-generator-error`, issue #498) is always forwarded instead of replaying another failed
  request's response. Embedders: `RequestSignature` gains `predicates_hash: Option<u64>` (omitted
  from the serialized form when `None`) and `with_predicates`; a store that serializes the
  signature as its key misses generator recordings made before the upgrade once, and until every
  node of a cluster is upgraded an old node keys a new node's claim the old way. Predicates are now
  generated before the claim, so a `predicateGenerators.inject` script no longer runs while the
  claim is held, but does run before a replay from the store.

- **Deleting a `proxyOnce` recording records the identity again** (#1386). A recording lived both
  as the stub in front of the proxy and as a claim in the proxy store. Deleting the stub, or
  replacing the stubs without it (`DELETE …/stubs/:i`, `PUT …/stubs`, a reload), left the claim, so
  the next request for that identity got the old upstream response replayed: never forwarded, never
  recorded again, and the stub never came back. The claim now goes with its stub, as in Mountebank,
  where the stub is the recording. Embedders: `ProxyRecordingStore` gains
  `forget_recorded(port, sig)` (default no-op), and `Imposter::insert_or_append_proxy_stub` takes
  the settled claim's signature as a new last argument.

- **A response that writes a scenario's state moves `Last-Modified`** (#1388). `_rift.stateOps`
  (`set`, `increment`, `delete`, `clearFlow`) and a script's `ctx.state` (`set`, `cas`, `incr`,
  `delete`, `clear`, and a TTL of zero, which deletes) wrote a scenario's key without stamping a
  transition, so a conditional stub's changed answer was served under the old `Last-Modified` and
  a client revalidating with `If-Modified-Since` got `304`. They now stamp exactly like
  `newScenarioState` and the admin API; writing the state a scenario already has, or a key that
  gates nothing, still does not. A positive TTL running out on a scenario's key is not seen.

### Changed

- **The Mountebank compatibility target and the differential oracle are now
  `@mbtest/mountebank@2.9.5`** (#1454), npm's newest stable release; they were `mountebank@2.9.1`,
  the last release under the old package name. CI's `differential` job, the published benchmark's
  default and every install line use the new package. The full differential corpus passes against
  2.9.5, and the three allow-list entries for `allowCORS` printing are gone because Mountebank now
  prints it too. A weekly `mountebank-release-watch` workflow opens an issue when a newer stable
  Mountebank ships; it never moves the pin itself.

- **`allowCORS` is printed in every imposter view, and any truthy value is accepted** (#1453), as
  Mountebank 2.9.2+ does. `allowCORS` takes any JSON value, read by JavaScript truthiness (`"yes"`
  and `1` turn CORS on, `0` and `""` leave it off; a non-boolean used to be a `400`), and when truthy
  it is printed exactly as configured in the create response, `GET /imposters/:port`,
  `?replayable=true`, the `GET /imposters` list (also `?list=true`) and the C-ABI imposter views. A
  stored `true` keeps its bytes. For embedders of `rift-mock-core`: `ImposterConfig::allow_cors` is
  now an `AllowCors` (read it with `.enabled()`, build it with `true.into()`), and the imposter JSON
  Schema types `allowCORS` as any value.

- **Script request types carry the client fields** (#1451). For embedders of `rift-mock-core`:
  `RequestContext::from_request` takes a `client_addr: Option<SocketAddr>` parameter, and
  `MountebankRequest` and `RequestContext` gain the public fields `request_from`, `ip` and `form`
  (source-breaking for struct literals, which need the new fields or `..Default::default()`;
  `MountebankRequest` now derives `Default`).

- **The request journal is bounded by bytes, not 10,000 entries** (#1441). Each imposter keeps up
  to `--journal-max-bytes` / `RIFT_JOURNAL_MAX_BYTES` / `journalMaxBytes` (default 768 MiB) of
  recorded requests, oldest evicted first; the count cap is gone, as in Mountebank. A request whose
  body is larger than the whole budget is recorded without the body and flagged
  `"_bodyOmitted": true`. `x-rift-truncated` now reports byte-budget eviction. Embedders:
  `RecordedRequest` gains a `body_omitted` field (source-breaking for struct literals), and
  `MAX_RECORDED_REQUESTS` is replaced by `DEFAULT_JOURNAL_MAX_BYTES` and
  `ImposterManager::with_journal_max_bytes`.

- **Body limits rise to Mountebank's ceiling, behind a shared memory budget** (#1439). The largest
  imposter request, proxied upstream response and admin body accepted goes from 10 MiB (64 MiB for
  admin) to 512 MiB, the point past which Mountebank crashes; over it is still `413`. A new
  in-flight budget (default 1 GiB) is shared by every body buffered at once; when it is used up a
  request gets `503` with `Retry-After: 1` instead of exhausting memory. Both are configurable:
  `--max-body-size` / `RIFT_MAX_BODY_SIZE` and `--body-memory-budget` / `RIFT_BODY_MEMORY_BUDGET`,
  `maxBodySize` / `bodyMemoryBudget` in `ServeOptions`, `ImposterManager::with_body_limits` for
  embedders. The 413 and 503 responses close the connection. **Embedders that relied on the old
  10 MiB cap (rift-cluster) should set limits for their memory.**

- **An unreadable `predicateGenerators` entry is refused at create** (#1413). An entry that is not
  an object, has neither `matches` nor `inject`, has a non-string `inject`, a `matches` that is not
  an object of request fields, a non-boolean `caseSensitive` or a non-string `except` is refused
  with 400 by every config door (`rift-lint` `E055`). It used to be skipped, so the recording was
  wider than asked for, or matched every request. A replayed config that skipped the check fails
  the recording with `x-rift-generator-error: invalid-predicate`. `caseSensitive` and `except` are
  not checked on an `inject` generator, which does not read them.

- **`except` applies before `exists`** (#1408). A value that `except` strips to empty is absent,
  as in Mountebank: `{"exists": {"query": {"q": true}}, "except": "^x+$"}` no longer matches
  `?q=xxx`, and the same holds for headers, form fields, JSON values, the path and the body.
  `except` was ignored by `exists`.

- **`exists` reads an empty value as absent, as Mountebank does** (#1403). `?flag`, `?q=`, an empty
  header, an empty form field and a `""` JSON value now fail `exists: true` and satisfy
  `exists: false`; they used to count as present. An object expectation fails when its container
  is missing: an empty body, a request without a form, or a `""`/`null`/`0`/`false` parent. The
  expectation is read for truthiness, so `0` and `""` mean absent. Body keys compare ignoring case
  by default. An object expectation over a JSON array holds when some element satisfies it (a
  documented deviation; Mountebank holds it for any array). Stubs matched on a bare `?flag` with
  `exists: true` no longer match; use `equals: {"query": {"flag": ""}}`.

- **A stub that wrote `$C[1]` after a `copy` into `$C` now receives the indexed value** (#1407).
  It used to receive the bare value followed by `[1]` (`ab[1]`).

- **A `copy` that extracts nothing leaves its token in the response** (#1402). A regex that does
  not match, a JSONPath or XPath selector that selects nothing, or an absent source now leaves the
  `into` token as authored in the body and headers, as Mountebank does; it was replaced with an
  empty string. Clients see the change: `[abc][$C]` is served where `[abc][]` was. This includes
  an unbound XPath `ns` prefix (#1326 above). An absent source with a regex such as `.*` is a
  documented deviation: Mountebank copies the word `undefined`
  ([differences](docs/mountebank/differences.md#copy-from-an-absent-source)).

- **A stub must have at least one response** (#1372, **breaking**). A stub whose `responses` is
  absent or `[]` is refused with `400 'responses' must be a non-empty array` on every admin door
  (`POST`/`PUT /imposters`, the stub routes, the space-stub route), by `--configfile` and
  `POST /admin/reload`, and by the FFI create/replace calls (`-1`); `--datadir` skips the file at
  startup and names it in the error summary. Mountebank refuses both the same way. Such a stub used
  to match and serve the imposter's `defaultResponse`; write `"responses": [{"is": {}}]` to keep
  that (an empty `is` inherits `defaultResponse` since #1369). Configs replayed through
  `deserialize_replayed` still decode; `admission_check` reports them. An explicit
  `"responses": null` was already refused and still is. `rift-lint`'s `W002` (an empty
  `responses`) is folded into `E006`, and the JSON Schema marks a stub's `responses` required with
  `minItems: 1`.

- **Printed imposters are normalized** (#1361). `is.statusCode` prints as a JSON number; it printed
  as a string, while `defaultResponse.statusCode` already printed a number. Empty `predicates`, an
  empty `defaultResponse.headers` and a proxy's default options (`mode`, `predicateGenerators`,
  `addWaitBehavior`, `injectHeaders`) are no longer printed; each reads back to the same value, so
  stored configs decode unchanged on old and new engines. A `headers: {}` written in a stub's `is`
  is still printed. This applies to `GET /imposters`, `?replayable=true`, `rift save` and
  `--datadir` files; see
  [Differences from Mountebank](docs/mountebank/differences.md#printed-imposters-are-normalized).
  **The `stub_key` of an id-less stub changes once** (with #1362) when it has an `is` that writes
  `statusCode`, empty `predicates` or a `proxy` response, since the key hashes the printed form:
  rift-cluster's response cursors for those stubs restart.

- **Admin API JSON responses carry `Content-Type: application/json; charset=utf-8`** (#1400), as
  Mountebank's do, on success and error alike (including the `401`/`403` refusals). Responses an
  imposter serves, directly or through the `/__rift/` gateway, are unchanged.

- **`DELETE /imposters/:port` for a port with no imposter answers `200` with `{}`** (#1371), Mountebank's
  idempotent teardown, instead of `404`. Clients that treated the 404 as "already gone" keep working;
  clients that relied on it to detect absence should use `GET /imposters/:port`. The C-ABI
  `rift_delete_imposter` still returns `-1` for a missing port.

- **`defaultResponse` now supplies the `statusCode`, `headers`, `body` and `_mode` that an `is` or
  `inject` response omits**, as in Mountebank (#1369). An imposter with a `defaultResponse` whose
  stubs omit those fields answers differently. `headers` is replaced whole, a `proxy` response is
  never completed, and it is merged before behaviors run. A field that is written, including
  `"body": ""` and `"headers": {}`, is served as written (Mountebank replaces a falsy body; listed
  in `docs/mountebank/differences.md`). Printed and persisted imposters no longer invent an omitted
  `statusCode`, `headers` or `_mode` on an `is` or `defaultResponse`: they read as written.
  `--datadir` stores that re-serialized form, so a restart keeps what was written. rift-cluster
  replays stored config bytes, which may hold a field omitted from the original request, so such
  stubs change behaviour on upgrade, and the content hash behind an id-less stub's `stub_key` moves
  for them (response cursors restart once). A mixed-version cluster answers differently per node
  during a rolling upgrade.
  Embedders: `IsResponse` now has `pub(crate)` fields, so build it with `IsResponse::new`;
  `IsResponse::default()` has status `200` (it was `0`); `MountebankInjectResponse`'s
  `status_code`, `headers` and `body` are now `Option`. A recorded empty upstream body prints
  `"body": ""` and a recording prints `"_mode": "text"`, as Mountebank's recorder does; both move
  `stub_key` for recordings.

- **Docs: how Rift's generated predicates differ from Mountebank 2.9.1's** (#1364): order, selector
  scope, selected-value type and header-name lookup, and the claim that the order is Mountebank's is
  corrected. A test pins that Rift replays Mountebank's typed recordings. No behaviour change.

- **Docs: a proxy without `predicateGenerators` records into a store, not a stub** (#1363), so
  printed and exported imposters do not show its recordings. Mountebank records an empty-predicate
  stub that answers every later request with the first response. Documented as a deliberate
  deviation (#1317, #1386). No behaviour change.

- **Docs: `DELETE /imposters/:port/requests` clears recorded requests** (#1370), where Mountebank's
  deprecated alias clears saved proxy responses. Documented as a deliberate deviation; the rift-cluster
  console's "Clear requests" depends on it. No behaviour change.

- **Docs: `keyCaseSensitive` is a documented deviation from Mountebank** (#1367). Rift honours
  `keyCaseSensitive: true` on its own and under `matches`; Mountebank applies the setting only to turn
  key matching off under `caseSensitive: true`. No behaviour change.

- **Docs: Differences from Mountebank lists that `decorate` always gets a `headers` object** (#1373),
  and how a failing decorate is reported (Mountebank 2.9.1 answers `500` with a stack trace; Rift
  serves the undecorated response with `x-rift-decorate-error: true`). No behaviour change.

- **rift-lint codes `E019`, `E020` and `W005` are retired; `E054` is new** (#1358). CI filters that
  key on codes need to know this.

- **An unknown proxy `predicateOperator` is refused** (#1353) at every config door (400, or a
  startup error), and `rift-lint` reports it as E053. Such an imposter used to load; every recording
  it made matched every request. Mountebank admits it and answers `500` after the first recording.

- **Conformance corpus fixture `02-predicates.json` gains three `keyCaseSensitive` stubs** (#1325), pinning the key and its inherit-from-`caseSensitive` default. SDK corpus replays must regenerate fixture 02.
- **Fixture `02-predicates.json` restores the negative `_verify` steps on `/kcs-nomatch-lower` and
  `/kcs-override`** (#1334), which expect the fixture's `defaultResponse` 400 and could not run
  before `rift-verify` recreated from the replayable form.
- **Breaking for Rust embedders** (#1326): `behaviors::ExtractionMethod::XPath` gains a
  `namespaces: Option<HashMap<String, String>>` field, so a pattern or literal naming only
  `selector` must add `..` / `namespaces: None`.
- **Unread `predicateGenerators` keys are reported** (#1327): a generator key the engine does not
  read (a typo such as `matchs`) appears as `config_key_ignored` in `_rift.warnings`, and
  `rift-lint` reports it as `W020` and a malformed `jsonpath`/`xpath`/`ignore` as `W021`. The
  imposter still loads.
- **Behaviour change — proxy recordings take Mountebank's shape** (#1329). A `predicateGenerators`
  entry now records one predicate per field in `matches` (in the order method, path, query,
  headers, body) instead of one `equals` over all of them: `deepEquals` for a whole field,
  `equals` over the listed `query`/`headers` names, `exists` and explicit operators per field. A
  recording from `/x?a=1` therefore no longer serves `/x?a=1&b=2`; Mountebank re-proxies it too.
  `caseSensitive` is copied only when the generator sets it, so a recording without it now ignores
  case (it used to be written as `true`). Only new recordings change shape; stored recordings
  load and match as before (they never carried `except`). Documented deviations: an explicit operator stores the field's value, not the whole
  request, and an `ignore`d whole field is recorded with `equals`. See
  [What Gets Recorded](docs/mountebank/proxy.md#what-gets-recorded).

- **Behaviour change: `_rift.flowState.backend: "redis"` is now refused at admission** (#1337).
  Creating or applying an imposter that names it returns `400` (`ImposterError::FlowStoreConfig`)
  with `flowState backend "redis" was removed in 0.22.0; state shared across processes is a
  rift-cluster deployment`, from the admin API and the C-ABI.
  It is an admission refusal, not a decode one: a stored config that still names `redis` (and
  carries a `redis` block) keeps deserializing, including through `deserialize_replayed`, so a
  rift-cluster replay of old bytes is unaffected. State shared across processes is a rift-cluster
  deployment; see `docs/deployment/kubernetes.md`.

### Performance

- **Request bodies are parsed as JSON only when a stub compares their structure** (#1442).
  Matching used to parse every request body up front, so a large JSON body cost its whole parse
  tree, often several times its size, even against stubs that only look at the path or match the
  body as text. The parse now happens on first use — an object/array body predicate, `exists` on
  the body, a jsonpath selector — still at most once per request (#290).

### Removed

- **The Redis flow-state backend** (#1337): the `rift-store-redis` crate (no longer published; its
  old versions stay on crates.io), the `redis-backend` cargo feature on `rift-http-proxy` and
  `rift-ffi` (`"redis-backend"` leaves `rift_build_info().features`), the typed
  `_rift.flowState.redis` block (`RiftRedisConfig`, and `RedisConfig` on the server-level
  `FlowStateConfig`), the `redis` capability from the SDK-conformance `requires` set, and the Redis
  CI job, compose service and docs. `FlowStore`, `FlowStoreProvider` and `FlowStoreBackendFactory`
  stay: an embedder can still bring any store.
- **`_rift.flowState.backend` and the named-backend registry** (#1463). `inmemory` was the only
  value left, and it was the default. A config that still carries `backend` is not refused: the key
  is ignored and lands in the `flowState` `extra` passthrough, so stored configs keep decoding. The
  Rust APIs `FlowStoreBackendFactory`, `FlowStoreBackends`, `ImposterManager::with_flow_store_backends`,
  `Imposter::new_with_hooks_journal_and_backends`, `rift_http_proxy::default_flow_store_backends`,
  `extensions::flow_state::create_flow_store` and the server-level `config::FlowStateConfig` are gone.
  Embedders install a store through `FlowStoreProvider` (`with_flow_store_provider`), which is the
  only flow-store seam. `GET /imposters` no longer reports `flowState.backend`, and the `test-backend`
  cargo feature of `rift-mock-core` is removed.

## [0.21.0] - 2026-10-07

### Added

- **Server flags are accepted after a subcommand** (#1316): `rift start --port 2525 --configfile imposters.json`, `rift save --port …` and `rift restart …` now parse, matching Mountebank's command line; the flags are also still accepted before the subcommand. `rift replay` and `rift script check` no longer carry their own `--configfile` / `--no-parse`: they take the global ones, and `rift replay` without a config file exits with `rift replay needs --configfile <file>`.

### Changed

- **Breaking for Rust embedders** (#1317): `recording::RequestSignature` gains `body_hash: Option<u64>` and is now `#[non_exhaustive]`, so it cannot be built with a struct literal outside `rift-mock-core`; use `RequestSignature::new` and the new `with_body`.
- **Breaking for Rust embedders of `rift-http-proxy`** (#1316): `server::Commands::Replay` is now a unit variant (it took `configfile`), `server::ScriptAction::Check` no longer has a `no_parse` field, and `script_cli::dispatch` takes the global `no_parse` as a second argument. The command line itself is unchanged except as described above.

- **A proxy that omits `mode` now records and replays as `proxyOnce`, Mountebank's default**
  (#1314). It used to forward every request when it had no `predicateGenerators`, while the same
  omitted `mode` recorded stubs as `proxyOnce` when it had them. Set `"mode": "proxyTransparent"`
  to keep forwarding every request. `mode` is now read case-insensitively and trimmed in one place,
  and an unknown value (`"bogus"`) is refused — `400` from `POST`/`PUT /imposters` and the stub
  routes, a startup error from `--configfile` or `--datadir` — instead of
  silently becoming pass-through (Mountebank treats it as `proxyOnce`); `rift-lint` reports it as **E052**, and **W007** now only nudges a
  non-canonical spelling (`proxyalways`) toward the canonical name. Configs an older engine admitted
  still replay (rift-cluster). `recording::ProxyMode::default()` is now `ProxyOnce`.

- **YAML parsing moved from the archived `serde_yaml` to `serde_norway`** (#1315): `serde_yaml` is deprecated and unmaintained upstream. `serde_norway` is a rename fork with the same API, backed by `unsafe-libyaml-norway` (replacing `unsafe-libyaml` in the lock). No parsing change: a golden corpus generated with the old crate (`crates/rift-lint/tests/fixtures/yaml-parity/`, 100 cases: the top-level YAML blocks in `docs/`, the inline YAML in the tests, the demo compose files, and hand-written float, anchor, duplicate-key and multi-document cases) parses to the same values and fails on the same inputs. **Rust embedders of `rift-lint`:** `parse_yaml_document` now returns the new `rift_lint::YamlError` (implements `Display` and `std::error::Error`, does not expose the YAML crate's type) instead of `serde_yaml::Error`, so the backend can change again without another break. `rift-mock-core` now uses the YAML crate in tests only (dev-dependency).

### Fixed

- **A binary (non-UTF-8) request body reached the proxy upstream base64-encoded** (#1321): the
  forward path reused the request journal's string form (#636), so a protobuf, gzip or image
  `POST` through a `proxy` response or `defaultForward` arrived as ASCII base64 with a matching,
  wrong `content-length`. The upstream now gets the client's bytes. The no-generator `proxyOnce`
  replay key (#1317) hashes the bytes too, so a text body that spells out a binary body's base64
  no longer replays the binary body's response.
- **A proxy without `predicateGenerators`, `addWaitBehavior` or `addDecorateBehavior` replayed one
  response for every body sent to the same path** (#1317): the replay store keyed on method, path and query only, so under `proxyOnce` a
  second `POST /orders` with a different body got the first body's response. The key now includes
  the request body; headers still do not (use `predicateGenerators` to key on one). With
  generators the key is unchanged. A store that serializes the signature as its key misses
  pre-upgrade recordings of requests with a body once.
- **`proxyAlways` written in another case placed its recorded stub before the proxy stub**
  (#1314), so the proxy never ran again: the replay store read the mode case-insensitively but the
  stub placement compared it case-sensitively.
- **`defaultForward`, and a stub that is itself `proxyTransparent`, could replay a response another
  stub's `proxyOnce` had recorded** (#1314): the replay store's mode is imposter-wide, taken from
  the first proxy stub, and both paths consulted it. They now forward every request.
- **`rift-verify` skipped its recorded-stub check for `proxyalways`** and other non-canonical
  spellings; it now reads `mode` as the engine does.


## [0.20.0] - 2026-10-07

### Added

- **`PUT /imposters` returns the apply report, and `toggled` is reported everywhere** (#1304): a successful `PUT /imposters` still answers `200 {"imposters":[...]}`, now with `created`, `replaced`, `stubPatched`, `toggled` and `deleted` port arrays beside it (the same lists `POST /admin/reload` reports). `toggled` (ports whose only change was `enabled`) was computed but never serialized; it is now present on every reload reply, the `PUT /imposters` replies and `rift_apply_config`. No ABI bump.

- **W019 and `conditional_never_runs` for a `_rift.conditional` that can never fire** (#1296): `rift-lint` and the engine's `_rift.warnings` now flag it on a script-only response, or on an `is` response behind a top-level `method` predicate that excludes GET and HEAD.

- **A config-file `intercept` block can take its CA from environment variables** (#1293):
  `"caCertPemEnv": "INTERCEPT_CA_CERT", "caKeyPemEnv": "INTERCEPT_CA_KEY"` names two variables
  holding the PEMs, read when the listener starts (also accepted by `POST /intercept` and
  `rift_start_intercept`). ECS/Fargate delivers secrets only as environment variables, and the
  `RIFT_INTERCEPT_CA_*_PEM` variables count as flags that a block refuses to share the listener with,
  so a task had to write the secret to a file in a shell entrypoint first. An unset variable fails
  the start, naming it.

- **Docs: intercept proxy in containers** (#1275): a new [ECS / Fargate deployment page](docs/deployment/ecs-fargate.md) (a reference task definition), plus intercept sections in the Docker and Kubernetes guides, the `RIFT_INTERCEPT_*` variables in the deployment table and the image's `Dockerfile` comments.

- **A runnable standalone intercept demo** (#1276): `docs/demo/docker-compose-intercept.yml` puts a
  SUT container behind `HTTPS_PROXY`, with a CA made by `rift intercept-ca generate` and a datafile
  imposter that a reload swaps. The SUT's healthcheck fetches the datafile through the MITM, so the
  demo-compose CI gate now fails if the standalone intercept path breaks — nothing in CI exercised
  it in the published image before.

- **Declarative conditional GET on `is` responses** (#1280). `_rift.conditional` adds a strong
  `ETag` (FNV-1a over the served bytes) and `Last-Modified` (stub load time or a fixed date) and
  answers `304` to a matching `If-None-Match` / `If-Modified-Since`, so datafile-style pollers
  (Optimizely, LaunchDarkly…) need no hand-synced validators. `GET`/`HEAD` with a 2xx only;
  `If-None-Match` takes precedence; a `304` consumes a cycle position, runs `wait`, and is
  journaled as `304`. A fixed `lastModified` that is not an HTTP-date is refused at admission, not
  at decode, so `deserialize_replayed` still reads it.

- **Vendor-mock templates** (#1281). `templates/optimizely/` stands in for Optimizely's datafile
  CDN, event ingest and ODP (direct and TLS-intercept modes), with a smoke test and real-SDK checks;
  `rift-templates-<ver>.tar.gz` is published with each release. CI boots every template under
  `templates/` and runs its smoke test (`scripts/verify-templates.sh`). Catalog and rules in
  `templates/README.md`; documented in `docs/templates/index.md`.

- **An intercept `forward` rule can name its target's `host` and `scheme`** (#1273):
  `{"forward": {"host": "mock-svc", "port": 4600, "scheme": "https"}}`. It could only reach
  `http://127.0.0.1:{port}`, so an imposter in another container, a rift-cluster node or a TLS-only
  vendor mock was out of reach. `https` targets use the listener's outbound trust
  (`--upstream-ca-file`, `--upstream-tls-skip-verify`). Existing rules read back unchanged. An
  unknown key in `forward` (a typo such as `hots`) is now refused with `400` instead of being
  ignored, as is a target that cannot be dialled; rule errors over the admin API and FFI now name
  the offending field rather than "data did not match any variant".

- **`POST /admin/reload` re-applies the config file's `intercept.rules`** (#1271). A standalone rig
  that keeps its whole mock in one file had to call the admin API to change a rule, though an edit
  to an imposter in the same file reloaded. The block's rules now replace the rules the file
  installed, atomically, keeping runtime rules after them, and the response reports
  `"intercept": {"rulesSeeded": n, "rulesRuntime": m}`. The listener stays boot-only: a block that
  changes `host`, `port`, `auth` or the CA source, a stopped listener, or one started by the flags
  or at runtime is reported in `warnings` instead. A scripted rule without `--allowInjection`
  refuses the whole reload. An HTTP imposter source answering `304` now serves its cached
  `intercept` and `routes` blocks; it answered none, so a reload where another source changed
  emptied the front door's routes.

- **`rift intercept-ca` makes a persistent intercept CA and its truststores offline** (#1274).
  `generate` writes `ca-cert.pem` and `ca-key.pem` (key mode `0600`, a validity window from now
  rather than rcgen's 1975–4096 default), and `export` writes a JKS or PKCS#12 truststore from the
  certificate alone, optionally merged with a PEM root bundle (`--merge-system-cas`) so a JVM keeps
  the public roots. A SUT in its own container needs the CA before either side starts, and a
  running listener was the only thing that could mint one, so every consumer rebuilt it with
  `keytool` or `openssl`.

- **Intercept rules can be replaced atomically** (#1272). `PUT /intercept/rules` and
  `rift_intercept_replace_rules` swap the whole rule set in one step and answer with the stored set.
  Rules match first-to-last, so appending never overrides an installed rule, and `DELETE` then
  `POST` left a window in which every host fell through to the no-rule response. A refused body
  (bad JSON, a scripted rule without `--allowInjection`, more than 10,000 rules) keeps the old set.

- **Embedders can decode configs the engine already admitted without re-admitting them**
  (#1267). The admission checks (predicate selectors and `matches` patterns, behaviors blocks that
  must parse, `copy`/`lookup` selectors) run inside `Deserialize`, so an embedder replaying configs
  from its own log or tables could not decode one that a newer engine refuses: rift-cluster nodes
  holding such an entry stopped starting or stopped serving. `rift_mock_core::imposter::deserialize_replayed`
  decodes with exactly those checks switched off, and `admission_check` / `admission_check_stub`
  run them separately: a config a door admits passes, and a refused one reports the first failure a
  door would have named, except around a top-level `repeat` (#1268, see the docs). This release is the **replay floor**: a config an engine at or after
  it admitted decodes with `deserialize_replayed` on every later engine, and the refusals replay
  still makes are fixed as part of the stored format. No config door changes. Documented in
  `docs/embedding/server.md`.

- **`ImposterManager::apply_one` reconciles a single imposter** (#1253). `apply_config` takes the
  whole imposter set, so an embedder that knew one port changed had to pass every imposter and pay
  for checking all of them, or call `create_imposter`/`replace_stubs` and lose the in-place stub
  patching that keeps response cycles. `apply_one(config)` runs `apply_config`'s decisions for that
  port alone and returns the same `ApplyReport`; `apply_one_desired` also carries the persistence
  store. Both refuse a config without an explicit port with the new
  `ImposterError::ExplicitPortRequired`, a new variant of that public enum, and neither deletes.
  `apply_config` now runs the same per-port code. Documented in `docs/embedding/server.md`.

### Changed

- **Minimum supported Rust is now 1.99** (was 1.92). Building from source, or depending on any
  `rift-*` crate, needs a 1.99 toolchain; CI already ran on latest stable.

- **A float with a positive exponent is now served as `7e+23`, not `7e23`.** serde_json 1.0.146
  replaced its float formatter (ryu → zmij), and boa_engine 0.22 requires serde_json ≥ 1.0.151, so
  the old spelling cannot be kept by holding serde_json back. The digits are unchanged (issue #1085
  still holds) and both spellings are the same JSON number; only a client comparing body *text*
  sees a difference. Negative exponents (`1.23e-30`) and plain decimals are unaffected. `rift-lint`'s
  W012 / `--fix` messages quote the new spelling too.

- **Breaking for Rust embedders: reqwest 0.12 → 0.13.** `ImposterManager::with_upstream_client`
  and `set_upstream_client` take an `Arc<reqwest::Client>`, so an embedder that builds its own
  upstream client must build it with reqwest 0.13; a 0.12 `Client` no longer type-checks. reqwest
  0.13 has no ring-backed TLS feature; Rift enables `rustls-no-provider`, under which a default
  `Client` takes the process-default rustls provider and panics at `build()` if none is installed
  (unless the embedder's own reqwest features add `rustls`/aws-lc-rs). An embedder that builds
  clients before starting Rift should call `rift_http_proxy::install_default_crypto_provider()`
  (or install its own provider) first. Clients built
  from `OutboundTls` carry their provider and are unaffected. The C-ABI and the binaries do not
  change. Outbound TLS trust is unchanged: imposter traffic still trusts the OS store plus
  `--upstream-ca-file` (#974), and the CLI clients (`rift healthcheck`, `rift save`,
  `rift-verify`, `rift-tui`) keep reqwest 0.12's OS-store/webpki policy rather than 0.13's
  platform verifier, so they still start on a host with no CA bundle. No `http2`, `charset`,
  decompression or system-proxy support was added; `HTTP(S)_PROXY`/`NO_PROXY` are honoured as
  before.

- **Dependency majors.** boa_engine 0.20 → 0.22 (the `inject`/JS engine; its new default
  features — Temporal, float16 — stay off, so the script environment is unchanged), redis 0.26 →
  1.x (`rift-store-redis`; a wildcard host such as `redis://0.0.0.0:6379` is now refused at
  connect), rcgen 0.13 → 0.14 (intercept CA and leaves are minted as before), rand 0.10, base64
  0.23, prometheus 0.14, quamina 0.7, socket2 0.6, x509-parser 0.18, crossterm 0.29, dirs 7,
  similar 3, tikv-jemallocator 0.7, and test/bench tooling (criterion 0.8, testcontainers 0.28,
  tokio-tungstenite 0.30, serial_test 4, port_check 0.3). `lazy_static`, `fake` and several unused
  direct dependencies are gone.

- **templates/optimizely: the datafile CDN now uses `_rift.conditional`** (#1295): `Last-Modified` is the stub's load time and an `ETag` is served; a reload that changes `fixtures/datafile.json` invalidates pollers without touching `imposters.json`. Wire-visible: the fixed `Sat, 03 Oct 2026 12:00:00 GMT` stamp is gone, so a test that copied it as an `If-Modified-Since` will now get a 200 or a different 304 timing.

### Performance

- **Re-applying an unchanged imposter set costs a fraction of creating it** (#1254). Every
  `apply_config` (and so `PUT /imposters`, `POST /admin/reload` and `rift_apply_config`) serialized
  and hashed every live and desired stub of every running imposter, cloned every stub twice, and
  rebuilt each imposter's match index even when nothing had changed. A stub's content hash is now
  cached on the running stub, an unchanged or wholesale-replaced imposter keeps its current match
  index, and the desired config is compared without cloning its stubs. On a 200-imposter,
  1000-stub set an identical re-apply went from about twice the cost of creating the set from
  nothing to about half of it (8.5 ms to 2.1 ms on the new `apply_config_bench`), and a one-stub
  change costs the same. What remains is one canonical serialization per desired stub. The response
  sequencer also stops serializing the matched stub on every response decision.

### Fixed

- **`proxyTransparent` no longer records a stub when the proxy declares `predicateGenerators`**
  (or `addWaitBehavior` / `addDecorateBehavior`). The recording branch never checked the mode, so
  a transparent proxy with generators recorded the first response and replayed it, and the
  upstream saw only the first request. It now forwards every request and records nothing, as
  documented and as Mountebank does.
- **Smaller corrections found by the docs audit:** the error for a `routes` block in a
  single-imposter document now shows the real wrapper shape (`"routes": {"routes": [...]}`), and
  `rift --help` no longer claims `--log` defaults to `mb.log` (it is off unless set).

- **Stub analysis honours scenario and space gates** (#1308): two stubs with identical predicates but different `requiredScenarioState` (or `space`), such as the `Started`/`paid` pair in the scenarios guide, are no longer reported as `exact_duplicate` or `potentially_shadowed` in `_rift.warnings` and the add-stub preview. An ungated stub ahead of a gated one still is. The engine's `matches_alike` (#1303) and the analysis now share one `Gate` notion.

- **A scenario transition no longer leaves a `_rift.conditional` poller on the old body** (#1307).
  A transition changes which stub answers without changing any stub, so a stub behind the one that
  stopped matching answered with its own, often identical `Last-Modified` (a `Started`/`Flipped`
  pair loaded together shares one stamp), and an `If-Modified-Since` client was told `304`. The
  served stamp now also covers the last transition of every scenario gating the answering stub or a
  stub ahead of it.

- **Deleting, moving or narrowing a `_rift.conditional` stub no longer exposes an older stamp**
  (#1303). The first stub that matches answers, so removing or moving one — or changing its
  predicates — let a stub behind it answer the same URL with its own, older `Last-Modified`, and an
  `If-Modified-Since` client was told `304` for a different body. The stubs that may now answer
  differently are re-stamped (admin delete, `PUT /imposters/{port}/stubs` reorders, predicate
  changes, reloads, a correlation-space teardown); a reorder through `PUT /imposters/{port}/stubs` no longer keeps a moved stub's
  old stamp.

- **A failed `enabled` toggle is no longer reported as toggled** (#1304): when pausing or resuming an imposter during an apply or reload failed to persist, the port was listed in both `failed` and `toggled`; it is now in `failed` only.

- **A `_rift.conditional` change within the previous one's second is no longer answered `304`**
  (#1301). `Last-Modified: load` and `If-Modified-Since` are whole seconds, so two changes inside
  one second shared a stamp, and a client that revalidates with `If-Modified-Since` alone (the
  Optimizely Java and Python SDKs) kept the old body until the content changed again. An admin or
  reload change in the same second is now stamped one second later, also across a reload that
  restarts the imposter and a delete and re-create on the same port.

- **An admin stub replace that changes nothing no longer moves `Last-Modified: load`** (#1294).
  `PUT /imposters/{port}/stubs/{index}`, `…/stubs/by-id/{id}` and `PUT /imposters/{port}/stubs`
  re-stamped every stub they touched, so `_rift.conditional` pollers re-downloaded a body that had
  not changed. A byte-identical stub now keeps its stamp (for the bulk `PUT …/stubs`, when it also
  keeps its position and nothing ahead of it changes — see #1303); the bulk `PUT …/stubs` still
  restarts every response cycle, as before.

- **A config file that fails to parse after a `stringify` now says why** (#1279). Written without
  quotes, `"body": <%- stringify('datafile.json') %>` failed with only serde's
  `key must be a string at line 40 column 26`, a position in text the author never saw. The error
  now keeps that message, says the line and column are in the rendered document, names the tag
  and where it is, and shows the quoted form; the rendered document is logged at `debug`.
  `stringify` also now trims the file as Mountebank's does — **wire-visible**: a stringified string
  body no longer ends with the file's trailing newline.

- **Intercept leaf certificates now carry an Authority Key Identifier** (#1277). Python 3.13+
  (strict X.509 verification by default) and any `openssl verify -x509_strict` client rejected the
  forged leaf with "Missing Authority Key Identifier", so `requests`/`urllib3` calls through the
  intercept proxy failed the handshake even with the CA trusted. Leaves now carry an AKI matching
  the CA's SKI, their own SKI and `CA:FALSE`, and name the host in their subject instead of
  `rcgen self signed cert`.

- **An intercept `forward` rule now delivers the SUT's original `Host` to the imposter** (#1278).
  It arrived as `127.0.0.1:<port>`, so one imposter could not serve several intercepted hosts with
  host-keyed stubs, and recorded requests lost which host the SUT dialed. The imposter now sees the
  `Host` the client sent (the `:authority` under HTTP/2, else the `CONNECT` authority), as the
  WebSocket relay, gateway and front door already did. Wire-visible to the imposter: a stub that
  predicated on `Host: 127.0.0.1:<port>` no longer matches. `Proxy-Authorization` is no longer
  forwarded to the imposter.

- **A `copy` or `lookup` behavior whose selector does not compile is refused at load** (#1258). A
  `using` regex, JSONPath or XPath selector with a syntax error was accepted, and on every request
  the behavior extracted nothing: the token was replaced with an empty string, or the lookup found no
  row, with nothing logged. The predicate doors have refused such selectors since 0.18.1; the
  behavior doors now do the same. `POST`/`PUT /imposters`, the stub endpoints, `--configfile` and
  `POST /admin/reload` answer `400` or fail the load, naming the behavior, the method and the
  selector, and a `--datadir` file holding one is skipped at startup and listed in the startup error
  summary. As before, a step that a later `null` removes is not checked. `rift-lint` reports a regex
  selector that does not compile as `E051`.

- **A `jsonpath` or `xpath` predicate holds when any selected value satisfies it, as in Mountebank**
  (#1257). A selector that picked several values, such as `$.items[*].name`, was compared using only
  the first one, so `{"equals": {"body": "second"}}` never matched the second item and
  `{"deepEquals": {"body": "first"}}` matched a selection of two. The scalar operators and `exists`
  now hold when any selected value satisfies them, an expected array needs each element matched,
  `deepEquals` compares the sorted list, and a single selected array stands for its elements. XPath
  selected an arbitrary node as the "first" one, because the DOM's node set is unordered; predicates,
  `copy` and `lookup` now take XPath values in document order.

- **An imposter whose `jsonpath` selector uses Mountebank's jsonpath-plus shorthands loads and
  selects what Mountebank selects** (#1255). A selector with a dot before a bracket, such as
  `$.x.y.[:0].z`, was refused at creation, so the whole imposter failed to load. jsonpath-plus reads
  `.[` as a descendant segment and a slice end or step of `0` as open-ended, so `[:0]` is the whole
  array. Rift now rewrites both to the standard form that means the same (`..[`, `[:]`) before
  parsing a selector, in predicates and in `copy`/`lookup` alike. A `[:0]` that already loaded was
  read as an empty slice and now selects the whole array, as in Mountebank. `rift-lint`'s `I001`
  now flags exactly these spellings; it used to flag every `[:N]` slice and say Rift supported it as
  Mountebank does, which was wrong for `[:0]`.

- **Re-applying an unchanged config no longer replaces imposters whose stubs have multi-key maps**
  (#1256). A stub without an `id` is matched across a reconcile by a hash of its content, and that
  hash was taken over bytes whose order depended on how the stub's predicate and response-header
  maps happened to be built. Two parses of the same JSON hashed differently, so `PUT /imposters`,
  `POST /admin/reload`, `rift_apply_config` and embedders calling `apply_config` saw every stub with
  a two-key `equals` or two response headers as removed and re-added, and replaced the imposter
  wholesale: response cycles reset, the listener was rebound and a `Replaced` event fired. The hash
  now covers a canonical form, so an identical re-apply leaves the imposter untouched. The content
  key of every stub without an `id` changes once on upgrade, so a response sequencer that keys
  cursors by it across processes restarts those cursors once, and processes on the old and new
  versions disagree on the key until all are upgraded. Stubs with an `id` are unaffected.

## [0.19.0] - 2026-09-29

### Fixed

- **`rift-lint` no longer reports `W004` for a body that is JSON only once rendered** (#1245). The
  rule judged an `is.body` string under a JSON `Content-Type` as written, so a `_rift.templated`
  body such as `{ "visits": {{ state.visits }} }`, which the engine serves as valid JSON, was
  reported as invalid, and under `--strict` a correct file failed CI. `W004` now stands down, as
  `W015` already did, when templating or a `copy`/`lookup`/`decorate`/`shellTransform` behavior
  rewrites the body before it is served. The same body with nothing rendering it still warns, and
  the public `validate_is_response`, which has no response context, is unchanged.

- **The `rift-verify` docs describe `--skip-dynamic` as the opt-in it is** (#1244). The binary's
  README gave `--skip-dynamic` a default of `true` and offered `--skip-dynamic=false`, and
  `docs/configuration/cli.md`, `docs/features/stub-analysis.md` and the `--verify-dynamic` help said
  dynamic stubs are skipped by default. Since the flag's broken `default_value = "true"` was removed
  early on, a plain `rift-verify` has requested a dynamic stub (inject, proxy, script, cycling,
  faults, body-rewriting behaviors) and passed it on any `2xx` status, plus the headers and body of
  its first `is` response; `--skip-dynamic` reports such stubs as `SKIP`, takes no value, and
  `--skip-dynamic=false` is refused. The pages and the help text now say so, so a script stub that
  deliberately answers a non-`2xx` status is expected to `FAIL` without the flag. The CLI is
  unchanged: `rift-verify --skip-dynamic --verify-dynamic` behaves as before, and a unit test now
  pins the flag's contract.

- **The docs say an object `is.body` is served with its keys sorted** (#1241). Rift serves
  `{"f": 0.1, "big": 7e23}` as `{"big":7e23,"f":0.1}`; Mountebank serves `JSON.stringify(body)`,
  which keeps the declared order, so a client comparing the body *text* sees a different document.
  `docs/mountebank/responses.md` said nothing about key order. It now documents sorted keys as a
  deliberate divergence (JSON values are key-sorted throughout the engine, and the stable stub
  identity used by incremental reload relies on it) and that a string body is served verbatim when
  the exact bytes matter. The engine is unchanged.

- **A `lookup` key's `index` is honoured, and `_rift.dataset.key` keeps it** (#1240). Mountebank's
  `lookup` key takes an `index` beside `from`/`using` that picks which element of the selector's
  match array keys the CSV row (for a regex, `0` is the whole match and `n` the `n`th capture group).
  Rift's `LookupKey` had no such field, so the value was dropped: an executed `lookup` silently keyed
  on the first capture group, and a `_rift.dataset` block lost `index` from the `GET /imposters`
  export, so the binding a cluster read back was not the one the operator wrote. `index` now selects
  the `n`th regex group (`0` the whole match) or the `n`th JSONPath/XPath value; an index past the
  last match finds no row, as in Mountebank. Without `index` the key is unchanged (the first capture
  group, or the whole match when the pattern has none), which still differs from Mountebank's
  whole-match default; `docs/mountebank/behaviors.md` says to write `"index": 0` for that. A
  negative or non-integer `index` is refused at create and by `rift-lint` `E051`.

  **Breaking (embedders only):** `LookupKey` gained a public `index` field, which breaks a
  `LookupKey {}` struct literal; use `..Default::default()` or the constructor instead. This is
  the reason this release is 0.19.0 rather than 0.18.2 — Rift is pre-1.0, and its convention treats
  a source-breaking public-API change as a minor bump, not a patch.

- **`DELETE /imposters/{port}/savedProxyResponses` removes the stubs a proxy recorded** (#1239). A
  `proxyOnce`/`proxyAlways` proxy that records through `predicateGenerators`, `addWaitBehavior` or
  `addDecorateBehavior` records a *stub* (marked `recordedFrom`), not an entry in the proxy store,
  and the route cleared only the store. It answered `200` and left the recorded stub in place, so
  the imposter kept replaying it and never reached the upstream again. The route now also removes
  every stub carrying `recordedFrom`, as Mountebank's `deleteSavedProxyResponses` removes recorded
  responses; the stubs you declared are kept. The change is announced as `stubsChanged` and
  persisted to `--datadir` like any other stub mutation. `rift_clear_proxy_recordings` (FFI) does
  the same. For embedders, `Imposter::clear_proxy_responses` now returns the removed stubs, and
  `ImposterManager::clear_proxy_responses(port)` is the entry point that also announces and persists.

- **`rift-lint --fix` repairs a `{"imposters": [...]}` wrapper and a bare array** (#1238). The
  fixer walked only a single imposter object at the document root, so for the other two shapes
  `--configfile` loads (the wrapper is what `rift save` writes) it reported the E018/E019/E020
  finding, printed `Applied 0 fixes` and left the file unchanged with no reason given. It now
  repairs every imposter in all three shapes and keeps the file's shape. The rewrite refusals (a
  repeated key, a template, a number the rewrite would change) apply to the wrapper and array as
  they do to a single imposter. `docs/features/linting.md` names the three shapes.

- **`POST /admin/reload` reports `created`/`replaced`/`stubPatched`/`deleted` as port arrays when
  nothing changed** (#1237). When every `--imposters` source proved itself unchanged (an `http(s):`
  source answering `304 Not Modified`) and there was no `--datadir`, the reply typed the four fields
  as the integer `0`; every other reload reply, the `--configfile` no-change reply included, types
  them as arrays of ports. A client decoding the report against one schema (`created: Vec<u16>`,
  `List[Int]`) failed on the no-change reply. It now carries four empty arrays beside the same
  `message`. `docs/features/hot-reload.md` and `docs/configuration/cli.md`, which documented the
  integer shape, are corrected. A client that compared a field to `0` should test for an empty array.

- **A TCP fault reached through the `/__rift/` gateway or the front door aborts the connection**
  (#1234). `_rift.fault.tcp`, a top-level `fault` and a script `reset()` abort the socket on the
  imposter's own port, but the admin API's `/__rift/{port}/…` gateway and the front door (routes and
  its `/__rift/` fallback) framed the fault's placeholder as an HTTP `502` with an empty body, so a
  resilience test routed through one port exercised the client's `502` handling instead of its
  connection-failure handling. Over HTTP/1 both listeners now give exactly what the imposter port
  gives: a reset, an empty reply, garbage bytes, or a `200` head then a broken chunk. Both also
  negotiate HTTP/2, which an imposter with a TCP fault never does on its own port; there every fault
  kind resets only that request's stream (`RST_STREAM`, `INTERNAL_ERROR`) and the connection's other
  streams keep working. The front door logs an injected fault at `debug`, not as an `ERROR`
  connection error. The journal is unchanged (no `status`, #1227). A client that matched on the
  gateway's `502` will now see a transport error, as it would on the imposter's port.
  `docs/features/fault-injection.md`, `gateway.md` and `front-door.md` describe the behaviour and
  the HTTP/2 rule, replacing the `502` caveat.

  **For embedders:** `dispatch_to_port` still returns the carrier untouched, for
  `tcp_fault_carrier` to classify. A listener of your own can now apply it as the real fault with
  the seam the built-in listeners use, exported from both `rift_mock_core` and `rift_http_proxy`:
  `FaultCell`, `FaultIo::new` (wrap the accepted `TcpStream` in it), `InjectedFault` (the error
  that resets an HTTP/2 stream), and `is_injected_fault` (recognises that fault in a connection
  error's source chain). `rift_http_proxy::gateway::apply_tcp_fault(response, version, &cell)`
  makes the per-response decision. See `docs/embedding/spi.md`.

- **The docs no longer say `POST /imposters/{port}/spaces/{flowId}/stubs` accepts `{}`** (#1230).
  Since #932 the route refuses any body that names no stub field, `{}` included, with `400`
  `bad data`: that body is exactly the no-predicate, no-response stub the rule exists to keep out.
  `docs/api/index.md` claimed `{}` was still accepted as a space-wide default; it now says to name the
  field (`{"predicates": [], "responses": [...]}`), which is accepted. The engine is unchanged; the
  refusal of `{}` is now pinned by a test.

- **`DELETE /imposters` and `DELETE /imposters/{port}` return the stubs the imposter served at delete
  time** (#1229). Both answered with the stubs the imposter was *created* with, so a stub added
  through `POST /imposters/{port}/stubs`, swapped in with `PUT /imposters/{port}/stubs`, or recorded
  by a proxy was missing, and a client using the delete-all body as a save-before-reset export (the
  Mountebank idiom) lost it. The delete-all body is now the same document
  `GET /imposters?replayable=true` lists just before, and an embedder calling
  `ImposterManager::delete_imposter`/`delete_all` gets the same. #1219 fixed the replayable views; the
  delete path read the creation-time config separately.

- **`docs/mountebank/imposters.md` no longer says `recordMatches` records the matched stub**
  (#1228). The engine accepts the key, ignores it and reports `config_key_ignored`, as
  `docs/configuration/mountebank.md` already said; the imposter table now says the same and points
  to `recordRequests` and `matchOutcome`. Its `_rift` row no longer lists `metrics` as an extension,
  since `_rift.metrics` (like `_rift.proxy`) has no effect either.

- **A journal entry records `status`/`latencyMs` only for an answer the client received** (#1227).
  An `X-Rift-Debug` request was journaled with the debug report's `200`, and a TCP fault
  (`_rift.fault.tcp`, a top-level `fault`, a script `reset()`) with the `502` of the placeholder
  response the serve loop discards before aborting the connection. Both now leave the two fields
  out, as the docs said for the debug path; `matchOutcome` is unchanged (absent on the debug path,
  present on a fault). The docs also claimed a request that "errored before responding" leaves them
  out: an error the client receives is an answer and was, and still is, recorded with its status.
  Entries already persisted in a `--datadir` keep what they recorded.

- **`GET /events` and `GET /imposters/{port}/savedRequests/stream` refuse in the `errors` envelope**
  (#1226). A bad `types` value, a `port` that is not a port number, an unsupported `match` clause and an unknown
  port were answered with a bare `{"error": "…"}` object, the last admin doors still serving that
  shape after 0.18.0 removed it everywhere else. They now answer
  `{"errors":[{"code","type","message"}]}` with `type` `bad data` (`400`) or `no such resource`
  (`404`), built by the same helpers as the rest of the admin API. A client reading `.error` on
  these two doors must read `errors[0]` instead. The unknown-port message is now the one
  `GET /imposters/{port}` gives (`Imposter not found on port N`).

## [0.18.1] - 2026-09-29

### Fixed

- **`GET /imposters/{port}?replayable=true` returns the replayable config, and both replayable
  routes export the stubs the imposter serves now** (#1219). The single-imposter route ignored
  `replayable` and returned the detail view (`numberOfRequests`, `requests`, `_links`, `_rift`),
  while `GET /imposters?replayable=true` and `rift_get_imposter(port, {"replayable":true})` returned
  the imposter's config; Mountebank serves the same document from both routes. Pinning the two
  together showed that every replayable view was built from the config the imposter was *created*
  with, so a stub added later through the stub routes, or recorded by a proxy, was missing from the
  export, including the file `rift save` writes. One `replayable_config` projection now serves both
  admin routes and both FFI calls from the live stubs, and `removeProxies` filters it the same way.
  Without `replayable` the route still returns the detail view.

- **A `matches` predicate whose regex does not compile is refused at load** (#1221).
  `{"matches":{"path":"(["}}` was accepted with `201`; the engine logged a `stub_index` warning and
  the matcher then read the unparseable pattern as "no match", so the stub never matched and the
  client that created it had been told it worked. `Stub` now compiles every `matches` pattern as it
  is parsed, beside the #1220 selector check and with the same case flag the matcher uses: a field's
  own value (`path`), a keyed value (`query.q`, `headers.x`), and every leaf of a JSON `body`
  object, through `not`/`and`/`or`. Every door that parses a stub therefore refuses it with `400`
  `bad data` naming the field and the pattern: `POST`/`PUT /imposters`, the stub routes,
  `--configfile`/`--datadir` (the load fails), and `POST /admin/reload` (refused, running imposters
  unchanged). `rift-lint` already reported `E013` for a top-level string pattern; it now walks the
  same nested values the engine checks and reports each invalid one at its own location.

- **A `jsonpath`/`xpath` predicate selector that does not compile is refused at load** (#1220,
  and the original #181). `{"equals":{"body":""},"jsonpath":{"selector":"$[[[bad"}}` was accepted
  with `201`, and every request then read the failed extraction as the empty string, so the stub
  matched everything; an `xpath` selector such as `//*[[` did the same. #181 described this in June
  and was closed by #186, but #186's `closes #181` line belonged to its `DELETE /imposters/:port`
  404 change and the selector fix never landed, so no test existed to notice. `Stub` now compiles
  every predicate selector as it is parsed, with the same rooting and parser the matcher uses, and
  walks `not`/`and`/`or` so a nested selector is checked too. Every door that parses a stub
  therefore refuses it with `400` `bad data` naming the selector: `POST`/`PUT /imposters`, the
  stub routes, `--configfile`/`--datadir` (the load fails), and `POST /admin/reload` (refused,
  running imposters unchanged). Well-formed selectors, including bare Mountebank-style paths such as
  `user.name`, load as before. A selector that compiles but finds nothing is unchanged.

- **`rift-lint examples/` passes on the shipped examples again** (#1217). Since #1094/#1156 a
  directory lint reports `E002` for a port shared across files, and four standalone examples
  (`basic-api`, `error-testing`, `latency-testing`, `task-management-api`) all declared port 4545,
  so the command `examples/README.md` documents exited 1. `basic-api` keeps 4545; `error-testing`
  now uses 4548, `latency-testing` 4549 and `task-management-api` 4550, so every example has its
  own port and the whole folder can be loaded side by side. The README's claim that CI lints the
  examples was only true per file: the existing check linted each file on its own and only for
  `E028`, so a cross-file conflict could not show up. A new `rift-lint` CLI test now runs the
  binary over `examples/` exactly as documented and requires zero errors.

## [0.18.0] - 2026-09-22

### Added

- **`bench_direct.py` can compare two Rift builds in one run** (#1211). `--rounds N` launches
  every arm once, runs a discarded warm-up round, then measures each scenario on every arm back to
  back for N rounds, rotating which arm goes first. `--rift-bin` is now repeatable as `label=path`.
  Two sequential runs could not do this: the host drifts by about 8% over one pass, so the build
  that ran first read faster and the sign of the difference followed the run order. The new
  `DIRECT_AB_REPORT.md` gives per-scenario medians, spread and each arm's delta against the first.
  Each round is also written as a `_repK` CSV, so `--aggregate-reps` and `--aggregate-comparison`
  read it like a `--rep` loop. Extra Rift arms bind their own metrics port. Two arms without
  `--rounds` are refused. A run without `--rounds` launches the same commands and writes the same
  files as before.

- **Behaviors run on `proxy` responses, and the transformed response is what gets recorded**
  (#1189, closes #1184). Mountebank runs a proxy response's `_behaviors` on the upstream's response
  before recording it; Rift ran none, so a migrated `{"proxy": …, "_behaviors": {"wait": 500}}`
  served without the delay. The client, the proxy recording and the stub `predicateGenerators`
  generates now all get the transformed response. The generated stub holds the result, not the
  behaviors, and a `proxyOnce` replay is not transformed again, so nothing runs twice. A `wait` is not
  counted in the latency `addWaitBehavior` records. If a behavior fails, nothing is recorded and the
  next request goes upstream again. `config_key_ignored` and `rift-lint` `W017` no longer report a
  proxy response's block. The proxy docs also no longer claim `addDecorateBehavior` transforms the
  response before recording: it runs when the generated stub replays.

- **Behaviors run on `inject` responses, and `repeat` on every response type** (#1188, part of
  #1184). Mountebank applies a response's `_behaviors` to what an `inject` function returns, and
  honours `repeat` on `proxy`, `fault` and every other response; Rift applied both to `is` responses
  only, so a migrated `{"inject": …, "_behaviors": {"decorate": …}}` served undecorated and a
  `repeat` on anything but `is` served once. A function that throws still runs no behavior, as in
  Mountebank. `config_key_ignored` and `rift-lint` `W017` no longer report an `inject` response's
  block, or a block that sets only `repeat`.

- **`bootstrap::stop_server_within(pidfile, ceiling)`** (#1178) — `stop_server` with the exit wait chosen by
  the caller. Since #1155 `stop_server` waits a fixed five seconds for the process to exit and fails
  otherwise, which is right for this server but made `stop` report failure — and `restart` never
  start — for an embedder whose server drains or leaves a cluster on SIGTERM for longer than that.
  `stop_server` is unchanged and delegates with its five seconds.

- **The admin listener's route table is public** (#1145). `rift_http_proxy::admin_api::ADMIN_ROUTES`
  lists every `(method, path)` the admin API dispatches, with a `RouteFamily` per entry, so an
  embedder fronting the admin API can account for every route without re-parsing the router. See
  `docs/embedding/spi.md`.

- **An embedder can set the port `GET /config` reports**, via
  `AdminApiServer::with_reported_admin_port` / `ServerBuilder::reported_admin_port` (#1135).
  `/config` reported `options.port` from the bound listener, which #879 made truthful for the CLI —
  but a host that fronts the admin API with its own public listener binds the core to an ephemeral
  loopback port, so `/config` told the operator the admin plane was on `54321` while every client
  reached it on `2525`, and Mountebank-compat clients that read `options.port` to build URLs got an
  unreachable address. This is the port's version of the existing `with_local_only`, and for the same
  reason: the value must be the operator's configuration, not "what happened to bind". Unset — the
  default, and the CLI's path — still reports the bound port, so #879's behaviour is unchanged.

- **`server::admin_bind_addr` is public**, so an embedder that composes its own admin listener on
  top of `ServerBuilder` judges and binds the same address the CLI does (#1131). The rule
  (`--local-only` pins loopback, otherwise `--host`, on `--port`) was private, so such a binary had
  to copy it — and a copy can disagree with `check_admin_exposure` about which address is being
  judged, across binaries, in exactly the way one definition exists to prevent. `ServerBuilder::start`
  calls it too. A non-literal `--host` now fails with a message naming the flag and the value
  instead of a bare `invalid socket address syntax`.

- **A `noParse` serve option lets an embedded host load a `configFile` that contains a literal `<%`**
  (#1107). Since #1095 a tag the config loader does not evaluate fails the load, and `--no-parse` was
  the only escape, which `rift_serve_admin` could not pass. `noParse: true` skips EJS preprocessing of
  `configFile` and of the `POST /admin/reload` that re-reads it, and is listed in
  `rift_build_info().serveOptions` and `GET /config` for feature detection — an SDK should check for
  `noParse` there before sending it, since an engine at 0.17.0 or older does not know the key. Sending it without a
  `configFile` is refused. `rift script check` gains `--no-parse`, and the rcfile accepts
  `noParse`.

- **`rift-lint` warns about a number the engine cannot keep as written: `W012`** (#1083). The engine
  holds a JSON number as a 64-bit integer when it fits exactly and as the nearest double otherwise,
  so a literal wider than that, or with more significant digits than a double distinguishes, is read
  rounded — in a response body `123456789012345678901234567890` goes out as `1.2345678901234568e29`,
  and in a predicate it is compared as that value — with nothing reporting it. `W012` names each
  such literal with its line and column and the value the engine reads. It is a warning, so it does
  not fail a run without `--strict`. A `.yaml`/`.yml` file is not checked, even one holding JSON text.

- **`rift-lint` reads YAML, not just JSON** (#1071). `rift-lint config.yaml` printed
  `No JSON files found` and exited **0** having checked nothing — on a file `--configfile` loads
  happily, and which the scripting docs ship as the recommended way to author a config. Both the
  file argument and the directory walk now accept `.yaml` and `.yml`, and every existing rule
  applies to them.
  - **New rule `E046` — a YAML document root that is not a sequence of imposters.** The engine's
    YAML path is `serde_yaml::from_str::<Vec<ImposterConfig>>`, so only a top-level sequence loads;
    the single-imposter and `{"imposters": [...]}` forms are JSON-only. Without this they linted
    clean and failed at startup, which is the ordering this crate exists to prevent.
  - **New public API:** `parse_yaml_document` and `lint_yaml`, mirroring `parse_document` and
    `lint_json`. `parse_document`'s signature is unchanged — it returns a `serde_json::Error`, which
    cannot carry a YAML failure. `E001` now names the format it failed to parse.
  - **`--fix` never rewrites a YAML file** and says so. It re-serializes with
    `serde_json::to_string_pretty`, so rewriting one would leave JSON text under a `.yaml` name —
    which the engine would then silently read back as JSON, because it begins with `[`.

- **`rift-lint` E044 and E045 — the two shapes the engine rejects that lint still passed** (#1069).
  #1062 closed the case-variant half of the "lint passes, deploy fails with 400" ordering for
  `proxy.injectHeaders` and `_rift.fault.error.headers`. These close the rest.
  - **E044 — a single-valued header object names one header twice, byte-identically.** No rule
    could see this before: every entry point parsed to a `serde_json::Value` first, and
    `serde_json::Map` is last-wins, so the second key was gone before validation ran. `rift-lint`
    now scans the raw document text for repeated keys.
  - The rule is confined to `proxy.injectHeaders` and `_rift.fault.error.headers`, the two fields
    the engine actually rejects a repeat in. **`is.headers` is excluded on purpose**: it is
    multi-valued, and a repeated name there is *merged* into two header lines — that is how a stub
    sends two `Set-Cookie`s, not a defect. Free-form regions such as `is.body` are excluded for the
    same reason: the engine accepts them last-wins. A repeated *known struct field*
    (`{"port": 3000, "port": 3001}`) is rejected by the engine but needs the schema to recognise,
    and is not covered.
  - The CLI was the path that mattered: it parsed each file to a `Value` and linted that, so a
    text-reading rule added to the library alone would never have fired for anyone running
    `rift-lint`. It now uses the new `parse_document` / `lint_document` API.
  - **New public API:** `Document`, `parse_document` and `lint_document`. `lint_json` and
    `lint_file` route through them and report E044 too. `lint_value` is unchanged and **cannot**
    report E044 — it is handed an already-collapsed value — which its documentation now says.
  - **E045 — a non-string value in a single-valued header object.** Engine-side both fields are
    `HashMap<String, String>`, so `{"X-Id": 1}` is a hard `400`; a recorded document carrying a
    numeric `Content-Length` in `proxy.injectHeaders` linted green and failed to deploy. Numbers,
    booleans, nulls, arrays and objects are all reported, each named in the message. `is.headers`
    is untouched: it is multi-valued, where a string array is legal (#238) and a number is E019.

- **`rift-lint` E043 — a single-valued header object that names one header twice** (#1062). #1050
  made the engine *reject* such a document in `proxy.injectHeaders` and `_rift.fault.error.headers`
  (a `400` from `POST /imposters`, a startup error from `--configfile`), but lint never inspected
  either field. Lint passed and deployment failed — the worst possible ordering for a documented
  pre-flight check, and the one `rift-conformance` drives as Plane A.
  - The rule reports the **case-variant** shape (`X-Id` beside `x-id`), which is the shape that
    survives into a parsed `serde_json::Value`. The byte-identical shape is reported by E045's
    sibling E044 above, which reads the raw text.
  - `is.headers` is deliberately **not** flagged: it is multi-valued, and the engine folds a
    case-variant pair there (#1039) rather than rejecting it.

- **WebSocket traffic passes through the intercept tunnel** (#997). A `Connection: Upgrade` /
  `Upgrade: websocket` request used to get an ordinary HTTP response, so the handshake failed — any
  system under test whose traffic includes a WebSocket (socket.io, GraphQL subscriptions, a
  dev-server's live reload) had that connection silently broken simply by being routed through the
  proxy. The tunnel's contract is that traffic no rule claims reaches the origin unchanged, and this
  was the one case where it did not.
  - A handshake no rule matches is now relayed to the real origin and the upgraded connection is
    pumped both ways until either side closes or the listener shuts down. A rule that *does* match
    the handshake still serves its response and no upgrade happens — which is how you simulate the
    endpoint being down or refusing.
  - **Frames are never inspected, matched or recorded.** WebSocket *mocking* — terminating the
    upgrade and scripting frames — remains out of scope: it would be a new imposter protocol with
    its own grammar.
  - Only `websocket` takes this path; any other `Upgrade` value, `h2c` included, is unchanged.
  - This is the first outbound connection the intercept listener makes, so it uses the process-wide
    outbound TLS trust (`--upstream-ca-file` and friends) rather than deriving its own — an origin
    behind a private CA works, and trust does not diverge per client the way #974 was filed to
    prevent. `InterceptListener::bind` therefore takes an `OutboundTls`; embedders calling it
    directly need the new argument.

- **`rift_preface_failures_total`, so preface drops can be told apart** (#1045). A connection that
  never resolves to HTTP/1 or HTTP/2 is dropped and logged at `debug!` — deliberately, since the
  trigger is entirely client-controlled and a per-connection warning would hand a hostile client an
  unbounded log-volume lever (#718). That left no way to distinguish ordinary client behaviour from
  a systemic fault without raising verbosity, which the same rule forbids.
  - The new counter carries `listener` (`imposter`, `admin`, `metrics`, `front-door`, `intercept`)
    and `kind`: `timeout` (the client completed the transport handshake and then sent nothing in
    time), `eof` (it hung up first), or `io` (the read itself failed). `timeout` and `eof` are
    expected; a rising `io` rate is the systemic signal — a bad certificate, a resolver rollout —
    and is what to alert on.
  - Present at `0` from every running listener's start, so an alert reads "no failures" rather than
    "no data" on a healthy fresh instance.

- **The intercept tunnel negotiates HTTP/2** (#996). ALPN was pinned to `http/1.1`, so a system
  under test that speaks h2 to the real origin was silently downgraded the moment it was routed
  through the intercept proxy — it stopped exercising the protocol it uses in production, and an
  h2-only client got nothing at all. The listener now advertises `h2, http/1.1` and serves whichever
  is negotiated, matching the imposter listeners (#295); an HTTP/1.1-only client is unaffected, and
  rule matching is protocol-agnostic. `RIFT_DISABLE_HTTP2=1` forces HTTP/1.1 here too, so the
  existing escape hatch now covers every listener rather than all but one. Prior-knowledge h2c
  through the tunnel is still not supported.
  - A tunnel serves at most **32 concurrent h2 streams**. HTTP/2 multiplexes where HTTP/1.1 does
    not, so without a bound the documented 1 MiB request-body cap would have become 1 MiB *per
    stream* — hyper's default of 200 streams turns a stated per-connection limit into 200× that.
    32 keeps the worst case at 32 MiB per tunnel.
  - A rule predicating on the `host` **header** fires over h2 as well as h1. HTTP/2 carries the
    authority in `:authority` and hyper does not synthesize a `host` header from it, so such a
    rule would otherwise have matched over h1 and silently stopped matching over h2.

- **A proxy-recording store can refuse a claim instead of being degraded around** (#990).
  `ProxyStoreError` gains `Refused(BackendUnavailable)` and becomes `#[non_exhaustive]`. The
  existing `Unavailable` is unchanged and still means *degrade*: the engine forwards upstream
  without recording, which is right when the store is a persistence aid and the engine enforces
  exactly-once itself. `Refused` is for the other case — a store that **is** the exactly-once
  arbiter (a shared or clustered backend) and could not decide. There, forwarding is the bug: with
  nothing serializing claims, every request for the duration of the outage reaches the upstream, so
  the duplicate is bounded by the outage rather than by one racing window. On `Refused` the engine
  fails the request without calling the upstream, and both proxy-leg response arms (the stub proxy
  and `defaultForward`) answer it `503` through the existing `backend_error_response` door, naming
  the backend in `feature`/`detail`. A genuine upstream failure keeps its `502`, and the refusal is
  not logged as an upstream failure — no upstream was called. `ClaimOutcome::InFlight` is
  unaffected: a claim *was* serialized there, so that forward stays by design.

- **In-process embedders can detect a TCP fault — `tcp_fault_carrier`** (#965). A TCP fault never
  reaches the wire: Rift builds a placeholder *carrier* response and the serve loop aborts the
  socket instead of sending it. A program embedding the engine and calling
  `handle_imposter_request` directly receives that carrier, and had no reliable way to recognise
  it — the only signal was the `x-rift-fault` header, which echoes the raw configured alias, is
  also set by `_rift.fault.error` on a response the client genuinely receives, and was **absent
  entirely** on the carrier a script's `reset()` produces. Classifying on it therefore both missed
  a real fault and reported one that was not there.
  - `rift_mock_core::tcp_fault_carrier(&response)` returns the fault's canonical name
    (`CONNECTION_RESET_BY_PEER`, …) for all three carrier sites, or `None` for an ordinary
    response. It reads the extension the serve loop itself acts on, not the header.
  - `TcpFaultKind` is now public (and `#[non_exhaustive]`) for embedders that branch per fault.
  - Both are re-exported from `rift-http-proxy` as well.
  - The script-`reset()` carrier now also stamps `x-rift-fault: reset`, so all three carrier sites
    carry the same marker for consumers written before this API existed.

- **HTTPS imposters can require a client certificate — `mutualAuth`, `rejectUnauthorized`, `ca`**
  (#977). `docs/features/tls.md` has documented `mutualAuth` since before this engine implemented
  anything: `ImposterConfig` has no `deny_unknown_fields`, so the key was **silently dropped**. A
  user following our own documentation to require client certificates got a listener that accepted
  every client, with no error, no warning, and a config that read back unchanged — a security
  control the docs promised and the code did not provide.
  - `mutualAuth: true` requests **and requires** a client certificate; a client presenting none
    fails the TLS handshake. Without `rejectUnauthorized` the chain is not validated, but the
    signature still is — "any certificate" means "any certificate whose key you hold", not any
    bytes copied off the wire.
  - `rejectUnauthorized: true` + `ca` validates the chain against the supplied anchors.
  - `ca` takes a single PEM string or an array, as Mountebank does.
  - Both work on the self-signed fallback, so no `cert`/`key` is needed to test mTLS.
  - **Every** combination that cannot take effect is refused at creation (400), not half-honoured:
    `rejectUnauthorized`/`ca` without `mutualAuth`; `ca` without `rejectUnauthorized`;
    `rejectUnauthorized` without `ca` (including `ca: []`); a `ca` holding no certificate; and
    `mutualAuth: true` on `protocol: "http"`. `"mutualAuth": false` on http stays valid — it
    appears in our own documented example.

    Refused rather than logged, deliberately: a warning reaches the server log and never the
    `POST /imposters` response, so the author who wrote the setting is the one person who would
    not learn it does nothing — which is precisely the failure this issue exists to remove.

    **Migration.** These keys were previously *dropped on parse*, so two kinds of existing config
    change behaviour on upgrade:
    - An HTTPS imposter with `mutualAuth: true` — which used to accept every client — now
      **requires a client certificate**, and a client that presents none fails the TLS handshake.
      Give the test clients a certificate, or remove `mutualAuth` to keep the behaviour you were
      actually getting.
    - A config carrying one of the refused combinations — most plausibly `rejectUnauthorized`
      without `mutualAuth`, which is valid in Mountebank — used to create an imposter and now
      is refused at creation with a 400. Either add `mutualAuth: true` (to get the
      behaviour the config was asking for) or remove the key.
  - Defaults are omitted from serialization, so an imposter that never mentions client auth
    round-trips byte-identically through `GET /imposters`.

  **Deliberate divergence from Mountebank**, in both directions. Mountebank's `mutualAuth` only
  *requests* a certificate and never rejects one — and since its implementation gates the request on
  `rejectUnauthorized`, a bare `mutualAuth: true` is a no-op there. Requiring the certificate is the
  point of the feature for a mock standing in for an mTLS gateway. And where Mountebank silently
  falls back to the public CA bundle when `ca` is missing, Rift errors: validating a *client*
  certificate against public roots verifies nothing, and a silent fallback is the defect class this
  issue was filed under.

- **`_rift.dataset`: a `lookup` named by dataset rather than by file path** (#973) — a **carrier
  field only; nothing in the engine reads it.** A `lookup` behavior needs a filesystem path, and a path is
  node-local, so a clustered deployment has no way to put one in a config that replicates. The
  config schema now carries the declarative form — `name`, optional `version`, `key`, `keyColumn`,
  `into`, and the `digest` the binder pins — so a cluster can resolve it to a content-addressed file
  on each node and rewrite it into a real `behaviors.lookup` at apply time. Standalone Rift serves a
  response carrying one exactly as if it were absent. Without this field the block was dropped on
  parse, so the binding could not be stored at all.

- **`_rift.stateOps`: declarative post-response flow-state writes, no script required** (issue
  #969). An `is` response's `_rift` block can now carry a `stateOps` array —
  `set`/`increment`/`delete`/`clearFlow` against the request's resolved flow id, run in order right
  before the response is written — for the common "bump a counter" / "remember a value" cases that
  previously needed a full `_rift.script` response. `set` renders its value through the same
  `{{ }}` templating grammar plus one extra head, `previousValue`, which turns a `set` that reads
  its own key into a bounded compare-and-set loop so concurrent read-modify-writes never lose an
  update; `increment` is atomic on every backend that has one. An imposter with `stateOps` but no
  `_rift.flowState` configured now auto-provisions an in-memory store, the same convenience a
  `_rift.script` stub already got, rather than silently discarding every write on the no-op store.
  See [Flow State](docs/features/flow-state.md#riftstateops--declarative-writes-no-script).

- **An intercept `serve` rule now accepts a numeric-string `statusCode` and multi-value `headers`**
  (issue #936), completing the parity #933 started for `body`. `"statusCode": "418"` and
  `"set-cookie": ["a=1", "b=2"]` are the forms Mountebank accepts and the imposter stub path has
  always handled; on the intercept path they were refused, and because rules parse through an
  untagged enum the caller saw only `data did not match any variant`. Non-string scalar header
  values (`"x-retry": 3`) coerce to strings, matching what recorders emit. Each value of a
  multi-value header becomes its own line on the wire — never comma-joined, which is what
  `set-cookie` requires — and the CR/LF response-splitting guard applies per value.
  The helpers behind this moved from `rift-mock-core`'s crate-private module into the shared
  `rift-types::wire`, so the two paths cannot drift apart again; no crate gained a dependency.
  Strictly widening: previously-valid rules deserialize identically and
  `GET /intercept/rules` still lists a single-value header as a plain string and a status as a
  number. See [Intercept proxy](docs/features/intercept-proxy.md#serve-an-inline-stub).

- **An intercept `serve` rule's `body` now accepts any JSON value**, not just a string (issue
  #933). `body` was `Option<String>` while the imposter stub path's `is.body` has always taken any
  value, so an object body — legal Mountebank semantics — was refused by serde, and because rules
  parse through an untagged enum the caller saw only `data did not match any variant of untagged
  enum RuleOrRules` with no hint that `body` was at fault. A non-string body is rendered once, at
  rule-insert time, with compact `serde_json::to_string` (the same render-once shape as `is.body`,
  issue #479), so the intercept request path never re-serializes it. Strictly widening: a string
  body is still served byte-identically, `null`/absent still means an empty body, and
  `GET /intercept/rules` gives the body back in its original JSON shape. See
  [Intercept proxy](docs/features/intercept-proxy.md#serve-an-inline-stub).

- **Journal entries record the status and latency a request was answered with** (#364).
  A recorded request (`GET /imposters/:port` `requests`, `savedRequests`, the SSE request stream)
  said when a request arrived and which stub answered it, but not what went back or how long it
  took. `RecordedRequest` gains `status` and `latencyMs`, attached after the response is built the
  same way `matchOutcome` is; latency is measured before CORS header injection. A third field,
  `node`, is carried for an embedder whose journal spans nodes and is never set by single-node
  Rift.
  - All three are optional and omitted when not recorded, so an entry without an outcome — an
    `X-Rift-Debug` request, a request that failed before the response, or a recording written by an
    older release — serializes exactly as before. A present `latencyMs` of `0` is ordinary.
  - The pushed SSE copy is emitted at record time, so it does not carry `status` or `latencyMs`.
  - **Embedders:** `RequestJournal` gains a defaulted `attach_response`, so an existing journal
    implementation keeps compiling and simply records no outcomes.

- **Embedders: an `ExchangeInspector` seam for policy on live exchanges** (#966). A synchronous
  per-imposter hook pair, installed through `ImposterManager::with_exchange_inspector_provider`
  (mirroring `FlowStoreProvider`), for request linting, contract validation, compliance capture or
  a chaos veto. The request-side hook runs after journaling and before matching, so a rejection
  never advances a cycler, a scenario FSM or a match counter; the response-side hook runs before the
  decorator and CORS, so the journal and the client agree on what was served. With nothing
  installed behaviour is unchanged.

- **Embedders: a `FlowStore` can enumerate its flows** (#962). `FlowStore` gains defaulted
  `flow_ids` and `entry_count`, both returning `Option` — `None` means the store cannot enumerate,
  `Some(vec![])` means it can and there are none. The in-memory backend implements both and honours
  expiry; the Redis backend deliberately returns `None` rather than walk the keyspace. Existing
  `FlowStore` implementations keep compiling.

- **Embedders: a `RouteObserver` seam on the front door** (#961). `bind_front_door_with_observer`
  notifies an observer with the route id of every request a route claims (including one whose
  imposter is gone and answers `404`), so an embedder can keep per-route hit counts.
  `bind_front_door` keeps its signature. The `/__rift/:port` gateway fallback and the no-route
  `404` are not reported.

- **Embedders: the space-stub shape guard is public** (#1012). `admin_api::not_a_stub_reason`
  returns why a `POST /imposters/:port/spaces/:flowId/stubs` body is not a stub (the rule #932, under
  Changed, added), so a host that terminates that route itself applies the same rule instead of copying the
  stub field list. The built-in handler's behaviour is unchanged.

- **`_rift.sequencing` is carried through the config schema** (#978) — a **carrier field only;
  nothing in the engine reads it.** `mode` plus an `extra` passthrough give an embedder's
  `ResponseSequencer` (#313) per-imposter options. The block used to be dropped on parse; it now
  round-trips through `GET /imposters`. The built-in per-stub cycler behaves identically whether it
  is present or absent. Same shape as `_rift.dataset` (#973).

### Changed

- **The published admin create/read benchmark is re-measured, and its rows are now generated**
  (#1208). The table in `tests/benchmark/README.md` was transcribed by hand from a run report,
  which is how a header rewrite once re-dated figures it had not re-measured and sent a "~2x
  regression" investigation (#1157) off a wrong baseline. `bench_admin.py` now emits a
  `## README rows` section in the README's own format whenever a run has Mountebank and exactly
  one Rift arm, so the table is pasted rather than copied by eye; it is omitted for a Rift-only
  A/B, where there is no single build the row would speak for. The figures are republished from a
  `--rep 9` run on a quiet host after #1206 and #1209, with a caption that says which column is
  deterministic: Rift now creates 1,000 overlapping stubs in 8.2 ms against Mountebank's 66.2 ms
  and grows RSS by 9.3 MB against 66.9 MB.

- **Per-imposter memory: a stub's response is 248 bytes, down from 720** (#1206, #1209). Four
  rarely-written `_rift` payloads were stored inline, and because an enum is as large as its largest
  variant, every response paid for them — including the plain `is` responses that never carry one.
  The admin create path materializes each stub several times over, so this measured as +10.7 MB of
  RSS per 4,000 stubs and ~20% on create latency since July; boxing them gives most of it back.
  #1206 boxed `_rift.dataset` and the blocks the proxy/inject/fault responses keep only to report
  (720 → 448 bytes); #1209 boxed the two that remained — the `is` response's own `_rift` and the
  script-only response's — which is what had been sizing the enum since (448 → 248 bytes, measured
  at −1.8 MB of RSS per 1,000 stubs on both the overlapping and the distinct shape, medians of 9
  interleaved rounds). Every `_rift` payload a response can carry is now behind a pointer, so the
  next field added to one costs its own size and nothing per response. The serving fast path never
  reads the block, and create latency and `GET /imposters` are unchanged. The JSON is unchanged in
  both directions. **Library API:** `RiftResponseExtension.dataset` is now
  `Option<Box<DatasetBinding>>`, `StubResponse::{Proxy,Inject,Fault}`'s `ignored_rift` is
  `Option<Box<RiftResponseExtension>>`, `StubResponse::Is`'s `rift` is
  `Option<Box<RiftResponseExtension>>` and `StubResponse::RiftScript`'s `rift` is
  `Box<RiftResponseExtension>`, so an embedder that *constructs* one writes `Some(Box::new(ext))`
  or `Box::new(ext)`; reads are unaffected (`Box` derefs) and patterns that match `Some(_)` or use
  `..` need no change.

- **A `copy`, `lookup` or `shellTransform` holding several items is written one element per item**
  (#1199): `GET /imposters`, `rift save` and `--datadir` now write `[{"copy": a}, {"copy": b}]`
  instead of `[{"copy": [a, b]}]`, which Mountebank refused (`copy behavior "from" field required`).
  Saved files with such lists now load in Mountebank. Rift reads both spellings. **SDK note:**
  rift-java up to 0.2.3 writes behaviors back as one object, keeping only the last of repeated keys,
  so a GET → modify → PUT of such a response through it keeps only the last item until
  achird-labs/rift-java#217 ships.

- **Breaking: the object form (`_behaviors`) runs in Mountebank's order** (#1198) — wait, lookup,
  copy, shellTransform, decorate, which is how Mountebank upcasts it. Rift ran copy before lookup and
  decorate before shellTransform while documenting that as Mountebank's order. Two combinations
  change: a `decorate` and a `shellTransform` on one response (the command now sees the body before
  the decoration, and the decoration sees the command's output), and a `copy` whose inserted text
  contains a `lookup` token (it is no longer expanded; before, a client could put `${row}[anyColumn]`
  in a copied field and be served any other column of the matched CSV row — other routes by which
  request text reaches a lookup are tracked separately). To keep
  the old order, write the array form, one behavior per element, in the order you want. `GET` and
  `rift save` write the object form's behaviors in the new order.

- **A `behaviors` array runs as an ordered program, as in Mountebank** (#1198). Every element now
  runs, in array order: two `decorate` elements both run, two `wait` elements both delay, and a
  `decorate` written before a `copy` runs first. Before, the array was folded into one block — a
  repeated `wait` or `decorate` ran once and the order was Rift's fixed one. A `null` still removes
  the earlier steps of its behavior, and `repeat` is still last-wins. Consequences: an earlier
  element with a malformed value is now refused instead of silently overridden by a later one; a
  script `wait` followed by a numeric one now needs `--allowInjection` (the fold used to hide it
  from the check while it would now run); and `GET /imposters` / `rift save` write the array back in
  its order. Every array that sets each behavior once, in the order Rift ran them before (wait, copy,
  lookup, decorate, shellTransform), serves and saves as before; the object form's order changes, see
  the entry above. New `rift-lint` warning `W018`: an element that sets several behaviors, whose
  order is Rift's rather than the one written.

- **A `behaviors` array runs every `copy`, `lookup` and `shellTransform` element, as Mountebank
  does** (#1195). Mountebank spells two copies as two elements, `[{"copy": a}, {"copy": b}]`, and
  runs both; Rift kept only the last element for each key, so the first copy silently did nothing.
  These three keys now accumulate across elements in element order (a list inside one element
  contributes every item); `wait`, `decorate` and `repeat` are still taken from the last element
  that sets them. A later `null` still clears a key, but an empty list (`{"copy": []}`) no longer
  clears the ones before it. A malformed `copy`, `lookup` or `shellTransform` in an earlier element
  is no longer shadowed by a later one: the engine refuses the response (`400` at the admin API, a
  load failure for a config file) and `rift-lint` reports it at that element.

- **`GET /imposters`, `rift save` and `--datadir` write behaviors in Mountebank's grammar** (#1191).
  `repeat` is written on the response (`{"repeat": 3, "behaviors": […], "is": …}`) instead of as a
  `{"repeat": 3}` element; elements come in execution order (`wait`, `copy`, `lookup`, `decorate`,
  `shellTransform`) instead of alphabetically; a one-item `copy`/`lookup`/`shellTransform` list is
  written bare; `null`, empty and `repeat: 0` entries are not written. Rift reads both forms, so its
  own files round-trip. A reader of the saved JSON that looked for `repeat` inside `behaviors` must
  also read the response's `repeat` — `rift-verify` does. **Downgrade:** a `--datadir` written by
  this release and loaded by v0.17.0 or older loses `repeat` (those releases ignore the
  response-level key). A stub with no `id` and such a block also gets a new sequencing key, since the
  key hashes the written stub, so during a rolling upgrade of a shared-state fleet its cycle position
  restarts once.

- **A scripted behaviors block on a `proxy`, `inject`, `fault` or `_rift`-only response now needs
  `--allowInjection`** (#1181). Rift does not run behaviors on those responses yet, so the gate did
  not look at them — but Mountebank runs them on `proxy` and `inject`, and a gate that is open on
  the day Rift starts to would be a hole. A `decorate`, a `shellTransform` or a function `wait` there
  is now refused without the flag, as it is on an `is` response; a plain `wait`, `repeat`, `copy` or
  `lookup` needs none. A response that is *only* a behaviors block (`{"_behaviors": {…}}`) now runs
  it, as an empty `is` response: a scripted one there needs `--allowInjection` too, and a `repeat`
  there now takes effect. **Library API:** `StubResponse::Proxy`, `Inject`, `Fault` and `RiftScript`
  gain an `ignored_behaviors` field.

- **A behaviors block the engine cannot read now fails the config instead of being ignored**
  (#1162). A `wait` with numeric-string bounds (`{"min": "100", "max": "200"}`), a fractional or
  negative `wait`, `"repeat": 2.0`, a `copy` with no `using` and similar shapes used to load, and
  the stub then served with every behavior except `repeat` missing and only a server-side log line
  to say so. With `--allowInjection` off, a non-numeric `wait` was refused instead, but with an
  *injection* error. Now `POST`/`PUT /imposters`, the stub endpoints, `--configfile` and
  `POST /admin/reload` refuse the config with a `400` or a load error naming the key, on any
  response type. At startup a `--datadir` file holding such a block is **skipped** and listed in the
  startup error summary, as any unparseable datadir file is — so that imposter no longer comes up.
  Only the block the engine uses is checked: a value a later `behaviors` array element overrides, or
  a `behaviors` shadowed by `_behaviors`, still loads. Run `rift-lint` first — it reports these as
  E025, E035 and the new **E051** (a `copy` or `lookup` value the engine cannot read: a missing or
  malformed `using`, a `from` that is neither a field name nor a name map, a malformed
  `fromDataSource`, a non-string `into`, a non-object item; a non-string `decorate`; a malformed
  `shellTransform`). E035 now also flags a `repeat` above 4294967295, and the single-object `copy`
  and array `lookup` forms are now checked.

- **Keys and flags the engine accepts but ignores now say so** (#1152). They used to read back
  unchanged with nothing said anywhere, so nothing distinguished honoured from dropped.
  - `_rift.metrics`, `_rift.proxy`, `recordMatches: true`, and a `_rift` block on a `proxy`,
    `inject` or `fault` response each add a `config_key_ignored` entry to the imposter's
    `_rift.warnings`, which is returned on create and GET. Stub-level entries collapse to one per
    shape, so they stay within the stub-analysis bound. The keys present at creation are logged
    once at `WARN`, for `--configfile`, `--datadir` and C-ABI users; that line replaces #999's
    metrics-only one. The keys are kept, not refused, because the SDKs emit them. A `_rift` block
    on those three response shapes now round-trips through `GET /imposters` instead of vanishing
    at parse. **Library API:** `StubResponse::Proxy`, `Inject` and `Fault` gain an `ignored_rift`
    field, so a pattern that names every field needs a `..`.
  - `--origin` and `--mock` log a warning at startup, as `--ip-whitelist` already did. Their help
    text said "CORS allowed origin" and "run in mock mode", and neither flag has ever done either.
  - `intercept.returnCaKey: true` in a config file is now refused, naming the key. The generated
    CA key was minted with no response to return it in, and dropped. `false` or absent still loads.
  - `rift-lint`: **`W017`** for the ignored keys (a test keeps it in step with the engine's list),
    **`I005`** for the carrier fields `_rift.dataset` and `_rift.sequencing`, and **`E050`** for
    `returnCaKey: true` in a config file.

- **`rift stop` (and so `rift restart`) waits for the server to exit** (#1155), up to 5 seconds. It
  used to send `SIGTERM` and return at once, reporting success while the server was still running —
  which made `restart` race its own rebind into `EADDRINUSE` once shutdown became graceful. A process
  still running after 5 seconds is now an error and its PID file is kept, so a stop against an older
  server that ignores `SIGTERM` reports the truth instead of assuming it worked. A PID file the
  server already removed is not an error. `bootstrap::stop_server` behaves the same, and detects an
  exited process even when the caller is its parent and has not reaped it yet — without reaping it,
  so the caller's own `wait` still gets the exit status.
- **`rift-lint` code `E042` is now `W014`** (#1156). It had always been reported with warning
  severity, so a consumer filtering on the `E` prefix and one filtering on severity saw different
  rules. It could not be raised to an error instead: flow state is auto-provisioned in memory, so
  the config works — that is the documented design. `E042` is retired and never reused, like `E012`,
  and a new test holds every code's letter to its severity.
- **`rift-lint`'s `javascript` feature is on by default** (#1156), so `cargo install rift-lint`, the
  source image and the release matrix all agree without each remembering a flag. The binary grows
  from 2.3 MB to 7.8 MB; `boa_engine` was already in the release graph through the main `rift`
  binary, so the dependency surface does not change. `rift-tui` depends with
  `default-features = false` and does not grow. A build that opts out reports **`I004`** once per
  run, so a clean result is never mistaken for a checked one. A `decorate` is parsed as JavaScript
  only when the engine would run it as JavaScript — a `function…` or the Mountebank `config`
  convention; a Rhai decorate is left alone, since Boa cannot parse valid Rhai.
- **`rift-lint` library additions** (#1156): `PortUses` (the run-wide port collector),
  `lint_document_in_run` (lint one document of a multi-document run without its own `E002`),
  `LintResult::absorb` (merge without counting files), `RUN_SCOPED_CODES`, and
  `is_javascript_decorate` (the engine's JavaScript-or-Rhai routing for `decorate`, pinned against
  the engine by a test).

- **`bootstrap::save_imposters` and `save_imposters_async` take an `api_key: Option<&str>`** (#1154),
  so an embedder saving from a keyed server can present the key. Pass `None` for an unkeyed server.
  A signature change on 0.x, treated like the earlier pre-1.0 API edits.

- **`extensions::template::RequestData.query` is a `FastMap`** instead of a std `HashMap` (#1153),
  so the shared query parser's map is used directly without a re-hash. Nothing outside the workspace
  constructs or reads `RequestData`; this rides the same minor bump as the removal above.

- **A `--datadir` file must be named `<port>.json` after the port it declares** (#1128). A file named
  anything else, `foo.json`, a copied-in `imposter-4545.json` export, or a `4545-orders.json` from
  `rift-tui`'s folder export, used to be served and then written again as `4545.json` beside the
  original. From the next start both files declared port 4545: one was skipped with `Port 4545 is
  already in use`, and every `POST /admin/reload` failed on the duplicate. Startup now skips such a file and names it with the name it needs, and a reload
  refuses with a `500` saying the same; the file is never modified.
  - **Migration:** look at the directory, not at whether the server has run before. If a
    `<port>.json` for the same port sits beside the misnamed file, keep whichever holds the content you
    want and delete the other: the copy was written when the imposter was created, so it lacks any
    later edit to the original. If there is no `<port>.json`, rename the misnamed file; deleting it
    would delete the only definition.
  - `rift-tui`'s folder export (`E`) now writes every imposter as `<port>.json`, so an exported
    folder can be used as a data directory. It used to append the imposter's name.

- **A `--datadir` file that declares no `port` is now refused** (#1125). An absent `port`, or `0`, used
  to be created on an auto-assigned port and written to the directory again under that port, and the
  original was left beside it, so every restart or reload added one more file and one more served
  imposter. Startup now skips such a file and names it in the skip summary, and `POST /admin/reload`
  refuses with a `500` that names it; the file itself is never modified. Rift only ever writes
  `<port>.json` files with an explicit port, so only a hand-written or copied-in file is affected.
  - **Migration:** if a port-less file already accumulated `<port>.json` copies, those copies still
    load. Keep one copy and delete the others along with the original, or give the original a
    `port` and delete all the copies.

- **Embedders: `ImposterManager::delete_all` returns a `DeleteAllReport`** (#1124) with the `deleted`
  configs and the `failed` ports, instead of the deleted configs alone. When anything failed it emits
  a `Deleted` event per deleted port instead of `AllDeleted`. `rift_delete_all` returns `-1` in that
  case, and the deprecated `ImposterManager::reload` returns the error instead of creating the new
  set beside the imposter that is still serving.

- **Imposters loaded from `--configfile` or `--imposters` are no longer written to `--datadir`**
  (#1122). The data directory now holds only what the admin API created and the files an operator
  put there; a config-file imposter is re-read from its file, and a copy of it in the directory
  loaded as a second imposter. Runtime changes to a config-file imposter, through the stub endpoints
  or a `PUT /imposters` that repeats it, are not persisted either. A malformed datadir file named in
  a refused reload is now identified by its path.
  - **Migration:** a server that ran both flags on an earlier release has a `<port>.json` copy of
    every config-file imposter in its data directory. Delete them. A copy with an explicit port now
    refuses every `POST /admin/reload`, and a copy of a port-less imposter is served beside the
    original.
  - Embedders: `AdminApiServer::with_imposter_sources` takes the datadir as a second argument,
    `ReloadSource::Sources` is a struct variant carrying it, and `ImposterManager` gains
    `create_imposter_as` and `apply_desired` with a `Persistence` tag. `create_imposter` and
    `apply_config` keep their signatures. `create_imposter` persists; `apply_config` persists the
    imposters it creates and leaves a running imposter in the store it is in, so a config-file
    imposter it changes is not written.

- **An EJS tag that `--configfile`, `--imposters file:` and `https:` sources do not evaluate now
  fails the load, naming the tag and its line** (#1095). It used to be blanked or stripped with only
  a log line, so the config that loaded silently differed from the file: an empty `port`, a body with
  its content missing, an empty TLS key. That is how three EJS examples in the docs stopped working
  unnoticed (#1092).
  - Evaluated as before: `<%= process.env.VAR %>`, `<%= process.env.VAR || 'default' %>`,
    `<% include 'file' %>` and `<%- stringify('file') %>`. Refused: any other `<%= … %>`, `<% … %>`,
    `<%- … %>` or `<%# … %>` tag, an include inside an included or stringified file, a stringify
    inside a stringified file (Mountebank evaluates that one), and a `<%` with no closing `%>`. That last case, for example in a `contains` predicate, used to load unchanged.
  - An included file is checked like the document, and the error names its file and line and the
    line that included it.
  - A stringified file is now rendered before it is escaped, as Mountebank's formatter does: its
    env tags are substituted and any other tag is refused. It used to have `<% … %>` text stripped
    out, and a stray `<%=` in it could stop a later env tag in the document from being substituted.
  - Startup aborts, `POST /admin/reload` returns `500` with the running imposters left unchanged, and
    an embedded `configFile` load returns the error.
  - A file whose `<%` is meant literally loads with `--no-parse`. An `https:` source always
    preprocesses, so a literal `<%` is refused there; an embedded `configFile` and `rift script check`
    gained their own no-parse switch in #1107 (under Added).
  - **Migration:** a config that loaded before with an unsupported tag was being served with that
    tag blanked. Rewrite the tag to one of the evaluated forms above, remove it, or start with
    `--no-parse` if the `<%` is literal text. Run `rift-lint` on the file first: since #1108 it
    reports the refused tag as `E049` before a deploy does.

- `rift_mock_core::behaviors::apply_copy_behaviors` and `apply_lookup_behaviors` take one additional
  argument, a `StubRef` identifying the stub for log attribution (#1075). Source-breaking for a
  direct caller of those two functions; no wire, admin-API or SDK surface changes.

- **A `_rift.templated` response with a control character written literally into a header now fails
  with a `500` instead of being silently repaired** (#1073). The `{{ }}` renderer had repaired every
  header value *whole* since #359 B3, so a stray byte the author typed was stripped and the warning
  blamed the client for it ("a CR or LF here would have terminated the header line"). #1067 drew the
  opposite boundary for the `${request.*}` pass and the `copy`/`lookup` behaviors — repair the
  substituted text, leave the author's literal text to fail loudly — and the two disagreed.
  - The `{{ }}` pass now repairs per substitution too, so all four paths agree. A control character
    arriving *through* a token is removed exactly as before, and the injection defence is unchanged;
    tabs and non-ASCII still survive byte-exact (#1058).
  - Only a stub that writes a control character literally into a header of a templated response is
    affected, and only that response. Bodies are still never filtered, and `_rift.stateOps` values
    are unchanged — a stored value read back into a header is repaired at that read.
  - **Migration:** a templated stub that types a control character (other than a tab) directly into
    a header value now answers `500`; remove the character from the stub.

- **The templated-header repair warning now says which stub produced it** (#1075). When a repair
  removed characters from a header value it logged the value and the removed characters and nothing
  else, so on a server running many imposters an operator could see a mangled header and have no way
  back to the config that caused it. The `rift::template` warning now also carries `port`, `stub`
  (the stub's index) and `stub_id`, with the same names and rendering as the fields a `rift::script`
  event already uses, so one grep finds a stub's lines on both targets. A stub with no `id` logs
  `stub_id=` empty rather than omitting the field.
  - Deliberately **not** a `tracing` span. `render_template_parts` can run on a `spawn_blocking`
    pool thread when the flow store blocks, and a span's thread-local is empty there — so a span
    would have gone missing on exactly the Redis + `{{ state.* }}`-in-a-header path. The identity
    travels as a plain argument instead, which cannot be lost that way.
  - The request path and query are deliberately **not** logged: both are client-controlled, and the
    existing `value` field already shows the operator the offending client data.

- **A repeated request header now matches on any of its values at an imposter, and a non-UTF-8
  header value is dropped instead of becoming `""`** (#1025). The imposter listener built a
  single-value header map by `collect()`-ing, which is last-wins, so a client sending
  `X-Test: first` and `X-Test: second` could never be matched on `first`. The same line did
  `v.to_str().unwrap_or("")`, so a header value that is not valid UTF-8 was offered to predicates
  as an empty string — `{"equals":{"headers":{"x-bin":""}}}` matched a request that sent raw
  bytes, and `savedRequests` claimed the client had sent an empty header. Both listeners now build
  their header map with one shared collector, so the imposter and intercept paths agree by
  construction rather than by being kept in sync.
  - **Three behaviour changes to know about.** A predicate on a previously-shadowed value now
    matches. **`not` flips**: `{"not":{"equals":{"headers":{"x-test":"first"}}}}` no longer
    matches a request carrying both values. And single-valued contexts — `inject`, `_rift.script`,
    `predicateGenerators`, the debug endpoint, and the `flowIdSource` header — now take the
    **first** value of a repeated header where the live path previously took the last (the recorded
    path has taken the first since #238, so the two no longer disagree). `decorate` is deliberately
    NOT in that list: it reads `RequestContext`, which this change does not touch.
  - **On upgrade, with a persistent (Redis) flow store:** if your `flowIdSource` header is one a
    client actually repeats, scenario state written by an older build lives under the last value's
    key and will be read back under the first value's key. State keyed on a non-repeated header —
    the normal case — is unaffected.
  - A `proxy` response forwards every value of a repeated header, in order, rather than only the
    one that survived the collapse.
  - The `copy`/`lookup`/`decorate`/`shellTransform` behaviors, left uncovered here because they read
    a separate request view, were brought onto the same rule in **#1040** below.
  - Cost: one `Vec` per distinct header name per request. With `recordRequests` on this is net
    zero — one map now replaces the two that were built before.
  - Together with #1026 this closes the last of the header-matching disagreement: verify, intercept
    rules, `savedRequests` filtering and live stub matching now give the same answer.

- **`stub_matches` and `predicate_matches` are now generic over their `headers` argument** (#994),
  so the one predicate engine can serve both the imposter's single-value header map and the
  intercept listener's multi-value one without either paying for the other's shape. Passing a
  `HashMap<String, String>` still compiles and behaves identically. The one source-level catch for
  an embedder: a `HashMap::new()` whose type was previously inferred *from* the call now needs an
  explicit annotation, because more than one map shape satisfies the bound.

- **A `CONNECT` tunnel now carries many requests** (#993). Every intercepted response used to set
  `connection: close`, so a system under test paid a TCP connect, a `CONNECT` round-trip, a TLS
  handshake and a per-SNI leaf certificate for *every single request* — connection pooling in the
  SUT's HTTP client was defeated entirely. The tunnel is keep-alive now, which is hyper's HTTP/1.1
  default and so is simply the removal of the explicit opt-out #991 carried.
  - The pre-tunnel refusals still close: `405` for a non-`CONNECT` request and `407` for failed
    proxy auth are answered before a tunnel exists, so there is nothing to reuse.
  - The unread remainder of a body refused with `413` for exceeding the 1 MiB cap is never framed
    as the following request. The server makes one attempt to discard it; if that does not consume
    all of it, the connection's read side is closed instead, so a small overshoot usually leaves
    the tunnel usable while a large upload ends it. That property is why the cap had to become a
    refusal (#995) before keep-alive could be enabled, and both branches are pinned by tests that
    place a well-formed forged request in the over-cap body and assert it is never answered.

- **`rift-lint` reports the same meaning for `E001`/`E002` from every entry point** (#1008). The CLI
  and the published rules table agree that `E001` is an unreadable or unparsable file and `E002` is
  a port conflict. The library API (`lint_file`, `lint_json`) and the TUI's stub validator had the
  two the other way round, so a caller who got `E002` for a JSON syntax error and looked it up read
  "port conflict". Both now emit `E001`, matching the CLI and the docs.
  - **Library/TUI callers matching on `E002` for invalid JSON must match `E001` instead.** CLI
    output is unchanged, so `rift-lint` invocations and anything parsing its JSON report are
    unaffected.
  - The error table now documents all 41 codes rather than 9, and the coverage test added in #942
    was widened to error codes — scanning `lib.rs` and `main.rs` as well as `validator.rs`, since
    `E001`/`E002` are emitted only by the entry points.

- **The HTTPS intercept tunnel is served by hyper** (#991). After the `CONNECT` tunnel is
  TLS-terminated, the decrypted stream is now handed to `hyper::server::conn::http1` with a
  `service_fn`, the same way every imposter connection is served — replacing the hand-written
  HTTP/1.1 head parsing and response serialization the listener used to carry. The refactor
  itself is invisible, but three things it removes are not:
  - **Chunked request bodies are decoded.** A `transfer-encoding: chunked` request used to be
    treated as bodyless for both rule matching and forwarding; its body now reaches both. A body
    predicate that could never fire against a chunked upload will now fire.
  - **An over-cap request body is refused with `413 Payload Too Large`.** Previously a body over
    1 MiB was silently truncated at the cap and forwarded *as if complete*, so an imposter could
    be handed a fragment and never know. It is now refused outright and neither matched nor
    forwarded. A body that is exactly at the cap is still served.
  - **Header values that are not UTF-8 are handled honestly.** Request header values that are not
    valid UTF-8 are skipped rather than run through `from_utf8_lossy`, which used to evaluate
    predicates against U+FFFD text the client never sent; response header values relay verbatim
    instead of being dropped.

  The refactor itself kept `connection: close` on every response and last-wins for repeated request
  headers; both changed later in this release (#993 keep-alive, #994 every value of a repeated
  header).

- **Flow-store work is offloaded only when it can reach the store** (#986). `run_flow_blocking`
  moves a closure to a blocking thread whenever the backend reports `is_blocking()`, without
  knowing whether that closure will touch the store — it cannot know, since it receives an opaque
  `FnOnce`. Two call sites can tell in advance, and now do:
  - **The scenario-FSM transition.** `apply_scenario_transition` returns immediately when the
    matched stub has no `newScenarioState` — the common case. On a Redis-backed imposter that meant
    a `spawn_blocking` round trip on *every matched request* to run a function that does nothing.
    The guard is the identical check that function makes as its own first statement, so the skipped
    case is provably a no-op.
  - **The `_rift.templated` render.** `{{ state.<key> }}` is the only expression head that reads the
    store, so a template built from `{{ request.* }}` / `{{ now }}` / `{{ uuid }}` has nothing to
    look up. The new `reads_flow_state` predicate answers this from the template grammar
    (`template_heads`), behind a cheap `state.` substring reject, and deliberately over-approximates:
    reporting a read that will not happen costs an unnecessary offload, whereas missing one would put
    a blocking read back on the worker and reintroduce the deadlock #971 fixed.
  - It judges the **date-expanded** text, as the evaluator does, not the raw input. The legacy date
    pass never emits `{{`, but it does delete braces, so it can turn text that matched nothing into
    a live expression — raw `{{ state.x {{NOW}} }}` shows only the head `NOW`, yet after expansion
    its head is `state.x` and it reads the store. Judging the raw text called that a no-op, which
    would have stranded a blocking read on the worker. That case is now pinned by a test.

  Rendered output, FSM behaviour, and the default in-memory path are unchanged.

- **`POST /imposters/:port/spaces/:flowId/stubs` refuses a body that is not a stub** (#932). The
  route answered `201` for any JSON object, so a body of unrecognised keys — most often the
  `{"stub": {...}}` envelope that the sibling `POST /imposters/:port/stubs` requires — created a stub
  with no predicates, no responses and no id: it matched everything in its space, served a default
  nobody wrote, and could not be deleted except by tearing the space down. An object carrying none
  of the stub field names is now a `400`, and the message names the envelope mistake when the body
  has a `stub` key. `{}` and `{"predicates": []}` are still accepted as a space-wide default. The
  imposter-level stub routes are unchanged.
  - **Migration:** a client that posts `{"stub": {...}}` to the space route gets a `400`; post the
    bare stub instead. That request never did what it asked.

### Removed

- **`rift_mock_core::predicate`, and its re-export `rift_http_proxy::predicate`** (#1153). The
  module was the matcher for the Rift-native reverse-proxy rule schema; it lost every consumer when
  #979 removed that mode and could not evaluate a request at all (`CompiledRequestPredicate` has
  `compile()` and no `matches()`). It survived because rustc's `dead_code` lint never fires on a
  library's public API. No consumer was found across the consumer repos, searched by every exported
  type name. Public-API removal on 0.x is a minor bump, per the #975 / #1048 precedent. The one
  function anything used, `parse_query_string`, now lives in `rift_mock_core::util` — the public path
  `rift_mock_core::imposter::parse_query_string` is unchanged. This subsumes #1048, which earlier
  in this cycle removed only the module's header half (it decoded header values with
  `to_str().unwrap_or("")`, the blanking #1025 removed from the served path); the whole module now
  goes, so there is no partial type to migrate to. `{"deepEquals": …}` in a config is unaffected —
  the live predicate never used this module.

- **Neither library crate silences the dead-code detector any more** (#1000). A crate-wide
  `#![allow(dead_code)]` is why #975 could leave thousands of unreachable lines for nine months
  without a single warning. All four blanket allows are gone — the two crate-wide ones in
  `rift-mock-core` and `rift-http-proxy`, **and two module-wide ones the issue did not list**, in
  `behaviors/mod.rs` and `predicate/mod.rs`, whose stated reasons ("designed for future
  integration", "while the predicate system is being fully integrated") stopped being true long
  ago. Those two modules are where this issue's own evidence came from, so leaving them would have
  made the headline claim false exactly where it was measured. `cargo clippy -- -D warnings` is now
  a permanent tripwire, and a test fails if any blanket allow comes back.
  - **Removed** (each verified to have no production reference): the whole `extensions::fault`
    module, `config::rules` (`FaultConfig`, `TcpFault`, `LatencyFault`, `ErrorFault`),
    `behaviors::ResponseCycler`, `util::merge_headers_to_map`,
    `imposter::core::proxy::insert_generated_stub`, `admin_api::types::imposter_not_found`,
    `proxy::tls::create_tls_acceptor`, and the `scripting::execute_rhai_with_engine` re-export.
    Public-API removal on 0.x → minor bump, same as #975.
  - **`extensions::fault` went entirely, including its `FaultDecision`.** Two enums share that
    name; the live one is `scripting::FaultDecision`, which the imposter script hook uses and which
    is untouched. The `extensions` one — the reverse proxy's, carrying a `TcpFault` variant nothing
    constructed — had no consumer at all. `config::rules` existed only to feed it, and its own
    module doc said it was "retained as public API pending its own decision". This is that decision.
  - **Kept:** `behaviors::RuleCycler` and `HasRepeatBehavior` (live on the imposter path), and
    `StubIndex::len` / `StubSnapshot::candidates`, which their own unit tests use and which are now
    marked `#[cfg(test)]` rather than silenced — they are dead in the lib target only, which is what
    `--all-targets` reports and what makes a blind delete tempting.

- **`respond(ctx)` is the whole of the `ctx` scripting API** (#1001). The docs advertised four
  entrypoints against a unified `ctx` — `respond`, `matches`, `transform` and `delay` — prefaced by
  "`ctx` is built the same way ... at every hook placement". Only `respond` was ever dispatched.
  #357 landed the vocabulary (the `entrypoints` constants, the static checker, three Rhai
  dispatchers) but nothing wired the other three in either engine, so a script defining
  `fn matches(ctx)` passed `rift script check --hook matches` with **zero errors and zero warnings**
  and then silently never matched.
  - **`rift script check --hook` now accepts only `respond`**, matching `rift script run --hook`,
    which has rejected the others since #360. The `--hook` flag itself is unchanged; only its
    accepted value set shrinks. This turns a silent no-op into a clean error at check time.
  - The rejection is a **whitelist**: an unknown or misspelled hook is refused too, rather than
    passed through and "validated" against a name the runtime will never call.
  - **The capabilities themselves are not going anywhere** — they were simply documented under the
    wrong shape. Predicate scripting is Mountebank `inject` (`request`/`state`/`logger`/`config`
    scope); response rewriting is the `decorate`/`shellTransform` behaviors; waiting is
    `_behaviors.wait`, which takes a value, not a script. The scripting page now says so, with links.
  - **Embedders (0.x minor bump):** `rift_mock_core::scripting::ScriptResponseContext`,
    `ScriptCtxInput::with_response` and its `response` field are removed, along with the Rhai
    `call_matches`/`call_transform`/`call_delay` dispatchers and `entrypoints::{MATCHES, TRANSFORM,
    DELAY}`. `ctx.response` was reachable only from a hook that never ran, so no serve path changes.
    `check_entrypoint` keeps its signature and gains an `UnsupportedHook` error variant.
  - **Migration:** `respond(ctx)` is the only script entrypoint. A CI step running
    `rift script check --hook matches|transform|delay` now fails; those hooks never ran, so move the
    logic to Mountebank `inject` (predicates), `decorate`/`shellTransform` (response rewriting) or
    `_behaviors.wait` (delays), and drop the `--hook` value.

- **The script decision cache is gone** (#998), discharging the follow-up #975 named. It memoised
  `FaultDecision`s for the reverse-proxy `script_rules` hook, and when that mode was removed in
  #975 nothing was left that could construct one — the module and its Criterion bench had no caller
  on any serve path for the whole of the interim.
  - It is removed rather than revived on the imposter path, even though the payoff was real and
    measured: *memo hit ~2.4 µs vs ~171 µs Boa / ~27 µs Rhai execution (#665); removed because no
    runtime path can use it — the imposter script hook is stateful by design and a purity opt-in
    would be unverifiable.* Memoising a hook that writes `ctx.state` and emits `ctx.logger` lines
    silently drops both from the second identical request onward, and an engine cannot check a
    purity contract a user merely asserts.
  - **Embedders:** `rift_mock_core::scripting::{CacheKey, CacheKeyBody, DecisionCache,
    DecisionCacheConfig}` are removed — a public-API removal on 0.x, so a minor bump, same as #975.
    `CacheMetrics` was never *nameable* outside the crate (it was `pub` inside a private module),
    though its fields were reachable through `DecisionCache::metrics()`; any such caller is covered
    by the removal of `DecisionCache` itself.
  - `ScriptTraceEntry.cache` goes with it: after #975 it could only ever be `None`, and it was
    `skip_serializing_if = "Option::is_none"`, so the `x-rift-script-trace` header never carried
    the key. Removing it is **wire-invisible**, and a test now pins the trace payload's exact key
    set so that stays true.
  - The `lru` dependency stays (`proxy::intercept_ca` uses it); `foldhash` stays and its manifest
    comment now names its actual consumers — `util::FastMap`/`FastSet`, the predicate regex cache
    and the JSON body index — rather than the deleted module.

- **The reverse-proxy / sidecar `Config` mode is gone** (#975). `rift_mock_core::config::Config` —
  the YAML surface with `upstreams`, `routing`, `rules` and `recording` — and the `ProxyServer` that
  consumed it are the tail of a removal that began in **ada6f30 (2025-11-30)**, whose own message
  reads: *"Remove native YAML config mode (`--rift-config` option removed) — All advanced features
  now available through Mountebank JSON format."* That commit deleted the entry point and migrated
  the features into the `_rift` namespace on imposter JSON; the implementation behind it was never
  cleaned up. This finishes the job.

  Since then it has been unreachable from the binary (`--rift-config` no longer exists;
  `ProxyServer::new`'s only caller was its own unit test) and without a consumer anywhere: not in
  this repo, not in `rift-conformance` or `rift-demo`, and not in the private embedder, whose crates
  use only the imposter-path recording trait, the intercept CA, the truststore export and
  `HttpTuning`. On crates.io it has zero reverse dependencies.

  One documentation page did still describe it: `docs/performance/index.md`'s "For Script Fault
  Injection" section explained how to tune the script-decision cache through this config file
  (`listen:` / `script_rules:` / `decision_cache:`), a format the binary has not accepted since
  ada6f30. That section is removed here. The "sidecar" and "reverse proxy" deployment patterns in
  `docs/deployment/` are unaffected — they are built from imposters (`--configfile imposters.json`)
  and the front door, neither of which this touches.

  `scripting::decision_cache` (and its bench) was reachable **only** from this proxy path; it was
  removed separately in #998 (above).

  Nine months of maintenance went into that dead path regardless — #543, #545, #555 and #834 all
  fixed bugs in code nobody could run. Removing it retires ~6.4k lines.

  This resolves the defect the issue was filed over. `Config.recording` accepted
  `persistence`, `addWaitBehavior` and `predicateGenerators` `method`/`path`/`query` matchers and
  **silently ignored** them — a known field that does nothing is worse than an unknown one, because
  `deny_unknown_fields` cannot catch it. Those keys stop being ignored by ceasing to exist. (Same
  reasoning as #879, where `--ip-whitelist` was accepted and never enforced and the fix was to stop
  advertising it.)

  **To be clear about what did *not* change:** `addWaitBehavior` and `predicateGenerators` are
  fully implemented on the imposter `proxy` response and are untouched — see
  [proxy responses](docs/mountebank/proxy.md). Only the duplicate, unreachable copies on
  `Config.recording` are gone. `recording.persistence` is the one key with no surviving
  counterpart.

  Removed from `rift-mock-core`'s public API: `config::{Config, DeploymentMode, Protocol,
  ListenConfig, MetricsConfig, TlsConfig, RecordingConfig, RecordingPersistence, PredicateGenerator,
  PredicateGeneratorMatches, Route, RouteMatch, HostMatch, HeaderMatch, Rule, MatchConfig,
  PathMatch, ScriptRule, ScriptEngineConfig, ScriptPoolConfigFile, DecisionCacheConfigFile,
  Upstream, UpstreamConfig, ConnectionPoolConfig, HealthCheckConfig}`; `proxy::{ProxyServer,
  error_response, rule_applies_to_upstream}`; `recording::{RecordingStore, generate_stub,
  record_with_timing}`; `extensions::matcher` (`CompiledRule`, `CompiledMatch`) and
  `extensions::routing::Router`.

  **Kept:** `config::{FlowStateConfig, RedisConfig}` and all of `recording::{ProxyMode,
  LocalProxyStore, ProxyRecordingStore, RecordedResponse, RequestSignature}`, which the imposter
  path genuinely reads; and `extensions::routing::is_subdomain_of`, because the front door matches
  hosts by the same rule.

  `config::{FaultConfig, TcpFault, LatencyFault, ErrorFault}` and the `extensions::fault` helpers
  over them had no in-tree reader either; they were kept by this change and removed later in the
  release by #1000 (above).

  Two top-level re-export paths also disappear: `rift_mock_core::matcher` and
  `rift_mock_core::routing`. `is_subdomain_of` survives at its real path,
  `rift_mock_core::extensions::routing::is_subdomain_of`.

  A public-API removal on a 0.x crate, so a minor bump. `hyper-rustls` also leaves
  `rift-mock-core`'s dependencies — `proxy/client.rs` was its only consumer.

  **Migration:** the `rift` binary is unaffected — it has not accepted this format since ada6f30.
  An embedder that constructed `Config` or `ProxyServer` must move to imposters (`_rift` namespace
  on imposter JSON) and the front door. `recording.persistence` has no replacement.

- **The deprecated top-level `error` / `feature` / `detail` keys on backend-error responses**
  (issue #801). Deprecated in 0.16.0 and retained through 0.17.0, the pre-envelope duplicates are
  now gone: the Mountebank `errors` envelope is the only shape this door serves. Branch on
  `errors[0].type == "backend unavailable"`; `errors[0].feature` / `errors[0].detail` carry the
  same information the top-level keys did (#922).
  - **Migration:** a client that reads the top-level `error`, `feature` or `detail` of a `503`
    backend-error body gets nothing now; read `errors[0].type`, `errors[0].feature` and
    `errors[0].detail` instead.

### Fixed

- **A `proxyOnce` request abandoned mid-flight was never recorded again** (#1193). The recording claim
  was given back only on paths that returned; a client that disconnected (or timed out), or an
  imposter stopped, while the upstream call or a proxy behavior was in progress dropped the request
  with the claim still held, and the built-in store never expires claims. Every later identical
  request was then proxied upstream and none was recorded, for the life of the imposter. The claim is now released whenever
  the request ends without recording — including when it is dropped. Custom `ProxyRecordingStore`
  implementations: `release_claim` may now be called from a destructor (see `docs/embedding/spi.md`).

- **A saved imposter with a `repeat`, `copy`/`lookup` or `shellTransform` was refused by Mountebank**
  (#1191). Rift wrote `repeat` as a behaviors element, which Mountebank 2.9.1 rejects outright
  (`Unrecognized behavior: "repeat"`), and wrote one-item lists Mountebank's validator refuses — so the
  whole file failed to load, not just the behavior. It also wrote the elements alphabetically, so a
  file that did load ran `decorate` before `lookup`, the reverse of Rift. See "Changed" for the new
  shape.

- **A top-level `repeat` was silently ignored** (#1188). Mountebank stores `repeat` on the response
  (`{"is": …, "repeat": 3}`) — the form `mb save` writes — and Rift read it only inside
  `_behaviors`, so such a response served once and cycled on. It is now read on every response type,
  wins over a `repeat` in the block as in Mountebank, and is validated like one: a value that is not
  a whole number within 32 bits is refused, and `rift-lint` reports it as `E035`.

- **Creating an imposter or adding a stub no longer runs its `inject` script** (#1183). The admin API's check of an
  `inject` response evaluated it, inline on the request task and with no loop or time budget, so an
  inject written as an expression that runs at top level (`(function(){ while (true) {} })()`) hung
  the create request for good. The check now only parses, like every other script validator and
  like `rift-lint` E028. An inject that parses but is not a function and throws when evaluated
  (`undefinedIdentifier`) is now accepted at creation and fails per request instead, as `42` always
  did; genuine syntax errors are still refused with `Syntax error: …`.

- **A behaviors block on a `proxy`, `inject`, `fault` or `_rift`-only response is no longer erased**
  (#1181). It was validated, then dropped: `GET /imposters/:port`, `rift save` and the `--datadir`
  file came back without it, so a restart lost config the author wrote, and nothing said the block
  was not applied. It is now kept and returned (as Mountebank's `behaviors` array), is reported per shape as `config_key_ignored` in
  `_rift.warnings` (and logged at load), and `rift-lint` reports it as `W017`. Applying it, as
  Mountebank does for `proxy` and `inject`, is #1184. A response that is only a behaviors block
  (`{"_behaviors": {"wait": 500}}`) now serves its empty `200` with the block applied, instead of
  without it.

- **`rift-lint` now syntax-checks JavaScript in `inject`** (#1170) — an `inject` response, an
  `inject` predicate (at any depth under `and`/`or`/`not`) and a `proxy.predicateGenerators[].inject`,
  reported as E028. The linter checked `decorate` and function `wait` scripts only, so a malformed
  inject linted clean. A config that linted clean can now report E028, but any such config already
  failed on Rift: the admin API refuses a malformed inject response with a `400`, and through
  `--configfile`, `--datadir` or reload the stub answered every request with `400 invalid injection`
  — or, for a predicate, silently never matched. The script is parsed as the engine wraps it, so an
  arrow, `async` or named function is accepted and does not draw W009. A build without the
  `javascript` feature reports I004 for an inject as it does for other JavaScript. Predicates
  spelled `rules` (the engine's alias for `predicates`) are now linted too; they were skipped.

- **`rift-lint` no longer reports E026/E027 for a `{` or `(` inside a JavaScript string or comment**
  (#1170). The bracket counts ran alongside the parser, so a valid script such as
  `indexOf('{')` failed with an error the engine did not share. They are now only the fallback where
  nothing is parsed — a build without the `javascript` feature, or a Rhai `decorate`.

- **`POST /admin/reload` re-applies an edited `routes` block** (#1160). The reload parsed and
  validated the config file's route table and then dropped it: the front door kept serving the old
  table, and the `200` response said nothing. The reloaded table now replaces the old one in one
  step once the imposters have applied, and an absent block reloads to the empty table, as a
  restart would. A failed reload leaves the old table serving. A `routes` block on a server started
  without `--front-door`, which was discarded silently at startup, is now reported in the startup
  log and in the reload response's `warnings`. `AdminApiServer::with_front_door_routes` hands an
  embedder's front door table to the reload.

- **`_rift.scriptEngine.defaultEngine` is honoured** (#1159). It was parsed, documented and sent by
  rift-java and rift-scala, but nothing read it: an inline `_rift.script` with no `engine` always ran
  as Rhai, so `"defaultEngine": "javascript"` handed JavaScript to the Rhai compiler and failed. A
  script's engine is now its own `engine`, else its `file` extension, else the imposter's
  `defaultEngine`, else `rhai`. The rule is the same at every door: whole-imposter create, the stub
  endpoints (where the stub carries no `_rift` block, so the running imposter's default is used), and
  the C-ABI create, which does not resolve scripts. The only configs that change are those setting
  a non-default value with an engine-less inline script, and those failed to compile before. An
  unknown value (a stale `"lua"`) still loads and fails only a script that needs it, with the
  existing #450 error. `rift-lint` checks an engine-less script in the imposter's default engine,
  and reports **`W016`** for a `defaultEngine` that is not `rhai`, `javascript` or `js`.

- **A `--datadir` file can no longer be truncated by the write that updates it** (#1158). Every admin
  mutation rewrote `<port>.json` in place — truncate, then write — so the file was empty or partial
  for the length of the write. A full disk left it that way with a `503` that reported only the lost
  change, not the lost imposter. A `POST /admin/reload` racing a stub mutation read the partial file
  and refused the whole reload. A kill mid-write left it for the next start to skip. The file is now
  written to `<port>.json.tmp`, synced, and renamed over the old one, so a reader or a crash sees one
  complete document or the other. A failed write leaves the previous file as it was.
  - The next start removes a leftover `<port>.json.tmp` with a `WARN` line; neither loader ever reads
    one. A reload leaves it alone, since it can run beside a live write.
  - A create whose write fails no longer unlinks `<port>.json`. That unlink existed to clear a
    truncated file. It also deleted a reload's own input file when the re-create could not be
    persisted, and could delete a concurrent create's newly written file. The rollback after a
    failed apply re-create now checks under the persist lock that no other imposter has taken the
    port before it unlinks. The persist lock is now held until a write's rename completes, even when
    the admin client disconnects mid-write.
  - Each persisted mutation costs one `fsync` of the file, about 5 ms on macOS (`F_FULLFSYNC`), on
    the admin path only. `<port>.json` gets a new inode on every write, so a hand-set mode or owner,
    or a hard link, does not survive the next write. These files are rift's own output.

- **`SIGTERM` and `SIGINT` shut the server down gracefully** (#1155). The `rift` binary installed no
  signal handler, so both took their default disposition: outside a container the process died at
  once with no cleanup, and as a container's **PID 1** — where the kernel discards an unhandled
  `SIGTERM` — `docker stop` waited out its whole timeout and then killed it, exit `137`. The CLI docs
  have always promised a graceful shutdown.
  - The binary now stops accepting on the admin API, metrics and front door, gives in-flight
    connections a bounded grace of about three seconds at most, closes imposter connections (as
    Mountebank does), and exits `0`. `docker stop` and pod termination are prompt; `--init` /
    `init: true` are no longer needed. A CI step now proves it against the scratch image.
  - **Persisted imposters are left alone.** The issue proposed driving the embedder shutdown path,
    but the C-ABI's `rift_stop` also deletes every imposter and unlinks its `--datadir` file — wired
    to `SIGTERM`, every `docker stop` would have wiped the datadir. The binary uses the server's own
    shutdown, which never touches imposters, and a test pins that the datadir survives.
  - **A script that never finishes cannot hold the exit hostage.** A `decorate` runs on a blocking
    thread that cannot be interrupted, and tokio's runtime teardown waits for blocking threads with
    no limit — so one spinning script would have turned `SIGTERM` into a hang. Teardown now waits at
    most 500ms for them, then exits regardless.
  - The server removes the `--pidfile` it wrote on the way out, success and error alike — but only
    while the file still names this process, so a second server that took the file over keeps it.
    It never removed it, so any stop but `rift stop` left a stale file.
  - The `--log` writer is flushed on exit. Its guard was leaked, so lines still queued when the
    process ended could be lost.
- **`rift-lint` reports port conflicts from every entry point, and checks JavaScript in released
  builds** (#1156).
  - **E002 was computed only by the CLI.** No library entry point had an equivalent, so every
    `lint_directory` caller — including the sdk-conformance corpus gate — and every caller handing a
    multi-imposter document to `lint_json` / `lint_yaml` / `lint_value` / `lint_file` silently lost
    the check. One collector, `PortUses`, now serves the library and the CLI: single-document entry
    points report a port repeated inside the document, and `lint_directory` reports ports shared
    across its files. `lint_directory` now walks its files in sorted order, so a conflict is always
    reported against the same file; before, `read_dir` order made that vary from run to run.
  - **Released artifacts had no JavaScript syntax checking.** They were built without the
    `javascript` feature, so `E028` fell back to brace counting and **`E040` had no fallback at all**:
    a JavaScript `_rift.script` got no syntax check whatsoever in any release binary, Docker image or
    brew install, and nothing said so. The feature is now on by default (see **Changed**).

- **`rift healthcheck` and `rift save` present the admin API key** (#1154). A server started with
  `--api-key` / `MB_APIKEY` answers every admin path, `/health` included, with `401` until the key is
  sent — and neither client ever sent it. So a container that set `MB_APIKEY`, the configuration the
  images document for a locked-down deployment, reported **unhealthy forever** (orchestrators
  restarted it, rolling deploys stalled), and `rift save` against a keyed server always failed.
  - Both now send the key the process already holds. `api_key` is a top-level option bound to
    `MB_APIKEY`, so every subcommand has it, and an rcfile `apiKey` is applied before either runs.
    No new flag: one on the subcommand would duplicate the top-level option and invite putting a
    secret in argv, where `docker inspect` shows it. No image change either.
  - The healthcheck sends the key **only** to the address derived from `--host`/`--port`, never to
    an explicit `--url`, which is an arbitrary target and commonly the unauthenticated metrics
    listener. A `401` with no key configured now names the setting to add.
  - The header is the raw token the admin API compares, marked sensitive so a debug log never prints
    it. The documented workaround — probing the metrics port instead — is retired from the Docker
    and CLI docs; the Kubernetes page now shows an `exec` probe, which keeps the key out of the
    manifest.

- **A template renders a repeated query key the way a predicate matched it** (#1153).
  `${request.query.color}` and `{{ request.query.color }}` parsed the query with an orphaned copy of
  the parser that kept the **last** value, while predicates, the recorded request, scripts and the
  proxy used the live parser, which comma-joins every value in order (Mountebank's `stringify`). So
  on `?color=red&color=green` a stub could match `color = "red,green"` and then echo `green`. There
  is now one query parser for every surface, and a template renders `red,green`. A template reading a
  key that appears **once** is unaffected.

- **A binary `defaultResponse` that fails to decode is flagged instead of served silently** (#1151).
  `defaultResponse` with `_mode: "binary"` and a body that is not valid base64 was served as the raw
  text of that body behind only a `warn!` — a `200` carrying bytes nobody asked for, with no signal
  a client could see. A stub `is` body in the same state has carried `x-rift-binary-error: true`
  since #323 and answered `500` under `strictBehaviors` since #375; `defaultResponse` re-implemented
  the decode inline and had picked up neither.
  - Both sites now share one decode, so the default response gets the same contract: the header in
    lenient mode, a `500` under `strictBehaviors` / `RIFT_STRICT_BEHAVIORS`. The `is` path is
    unchanged — the three tests pinning #323/#375 still pass untouched.
  - The fix is deliberately parity, not a refusal at the config door: no binary body is validated
    there, the `is` contract is documented and pinned, and refusing only `defaultResponse` would
    make the two inconsistent.
  - A non-string `body` in binary mode is serialized to JSON text first and so can never decode; it
    was served as that JSON text with no signal, and is now flagged the same way.
  - `rift-lint` reports an undecodable or non-string binary body as **W015**, on `is` responses and
    — its first rule there — on `defaultResponse`, using the engine's own decoder.

- **A `wait` range with `min` greater than `max` is refused instead of panicking the worker**
  (#1148). The draw is `gen_range(min..=max)`, which asserts a non-empty range; it runs on the
  request task with no `catch_unwind`, so an inverted range killed the worker on **every** request
  to that stub — the client got no response at all and the connection was dropped, permanently,
  while the server stayed up and reported healthy. Creation had returned `201`.
  - Refused at the parse door, so every entry point reports it without per-door code: `POST`/`PUT
    /imposters`, the stub endpoints, `--configfile`, `--datadir`, `POST /admin/reload` and the FFI.
    The message names both bounds.
  - Both spellings are covered. The stub-level **`delayRange`** is rewritten into a `{min,max}`
    wait after parse, so it reached the identical draw; it is now validated at parse too, in every
    entry rather than only the first one the engine uses.
  - The draw itself is total regardless, clamping to `min` — `WaitBehavior` is a public enum with
    public fields, so an embedder can build a `Range` without passing the door. Clamping, not
    swapping: swapping would quietly honour a config the door rejects.
  - `rift-lint` reports both spellings as **E025**, so the file says so before the engine runs.
    The linter did not read `delayRange` at all before this. The range check deliberately ignores
    the linter's usual last-value-wins merge rule, because the engine does: an inverted range in a
    losing `behaviors` element, or in a block shadowed by `_behaviors`, is refused by the engine and
    so is reported by the linter. A rule whose claim is "the engine refuses this" has to agree with
    the engine, or a file lints clean in CI and then fails the deploy.
  - An adjacent unchecked `u64` add in the regex fallback for a JavaScript wait
    (`Math.floor(Math.random() * N) + M`) now saturates; it panicked in debug and wrapped to an
    empty range — then panicked — in release.
  - **Upgrade note:** a `--datadir` or `--configfile` that already holds an inverted range now
    fails to load, where before it loaded a stub that dropped every connection. `min == max` stays
    valid and unchanged.

- **The admin event streams answer `GET` only** (#1145). `/events` and
  `/imposters/{port}/savedRequests/stream` opened a stream for any method; any method other than
  `GET` now gets the admin API's ordinary `404`, as the API reference already described.

- **A bare IPv6 bind host works on every door** (#1137). The admin plane, the intercept listener and
  the C-ABI built their bind address by parsing `"{host}:{port}"`, and `"::1:2525"` reads the port as
  one more hextet — so `--host ::1` (or `MB_HOST=::1`) could never start, and the refusal wrongly
  called `::1` "not a literal address". Every door now parses the host to an IP and attaches the port,
  accepting IPv4 and IPv6 in both spellings (`::1`, `[::1]`):
  - `--host` / `MB_HOST` / rcfile `host`, including with `--intercept-port` under
    `--require-admin-auth`, which failed with a bare `invalid socket address syntax`;
  - `POST /intercept` `host`, a config-file `intercept.host`, and `rift_start_intercept`;
  - an SDK's `serve({host})` (`rift_serve_admin`), for the admin and metrics addresses;
  - `rift save --host ::1`, which built the unparseable URL `http://::1:2525/…`;
  - an imposter's `host`, which had the mirror-image defect: `::1` worked and `[::1]` failed with a
    DNS lookup error. A DNS name (`localhost`) still resolves there, as in Mountebank, and is now
    looked up without blocking the async runtime.
  - A scoped link-local literal (`[fe80::1%2]`) keeps its scope id on every door. The startup log no
    longer prints a malformed metrics URL built from `--host`; the metrics listener already logs the
    address it bound.
  - Three doors derived one address from another by rebuilding it from `.ip()`, which drops the
    scope id and flowinfo — they live on `SocketAddrV6`, not `Ipv6Addr` — so a scoped `--host` was
    accepted and then reached them unscoped (#1150). The C-ABI metrics listener got a scope-0
    address, and since a metrics bind failure is fatal, `rift_serve_admin` returned `NULL` for a
    host it had just accepted; `--intercept-port` inherited the admin host as an unscoped *string*
    and aborted startup when its listener could not bind. All three now move the port on a copy of
    the address, and the string door renders the host with `proxy::bind_host`, the inverse of
    `bind_addr`.
  - `adminUrl` and `interceptUrl` deliberately keep std's socket-address spelling for a scoped
    bind (`http://[fe80::1%2]:2525`) rather than percent-encoding the zone: no spelling parses in
    Go, Java and Node alike, and encoding it breaks the one runtime where the field works today.
    `docs/embedding/ffi.md` says so, and points at `adminPort` plus the caller's own host.

- **An unrecognised `--loglevel` and an unparseable `RUST_LOG` are refused instead of silently
  downgraded** (#1134). Two reads in `main.rs` discarded a failure and fell back to a level nobody
  chose: the level match's catch-all turned **`trace`** — a real `tracing` level — and any typo alike
  into `info`, and `EnvFilter::try_from_default_env().unwrap_or_else(…)` could not tell `RUST_LOG`
  *unset* from `RUST_LOG` *set and invalid*, so an operator's filter was replaced with nothing said.
  Since #1114 the pair was inconsistent in a way that was hard to explain: a wrong-**typed**
  `logLevel` in an rcfile refused the whole file, while a wrong-**valued** one started the server at
  `info`.
  - `trace` is now accepted; an unrecognised level names the value and lists the accepted ones; a
    `RUST_LOG` that is set and does not parse (or is not valid UTF-8) is refused. An **unset**
    `RUST_LOG` remains an absence, not a failure, and `RUST_LOG=` keeps its current meaning.
    Precedence is unchanged: `RUST_LOG` > `--debug` > `--loglevel`.
  - An **empty** level (`--loglevel ""`, or `MB_LOGLEVEL=${LOG_LEVEL}` with `LOG_LEVEL` unset — clap
    prefers a present environment variable over the default even when it is empty) still means "not
    supplied" and yields `info`. Refusing it would abort deployments that work today to report a
    typo nobody made.
  - The rules live in `bootstrap::log_filter` (with `log_filter_with`, which takes the `RUST_LOG`
    value rather than reading it), so an alternative binary calls them instead of copying them —
    the same treatment #807 gave the rcfile and pidfile helpers.
  - **Migration:** a level that was never valid — `--loglevel verbose`, a typo, anything outside the
    accepted set — used to start the server at `info` and now stops it. If a deployment has been
    passing one, it has been running at `info` all along; set a real level (or drop the flag) before
    upgrading.

- **`healthcheck` now applies `--rcfile` before computing what to probe** (#1133). The subcommand
  was dispatched ahead of the rcfile, so a deployment that set the admin port in a file — `{"port":
  4321}` — ran a server on 4321 and a container probe that computed its URL from the unmodified
  default, 2525, and reported unhealthy forever with nothing in the output mentioning the rcfile.
  The early dispatch is still right about skipping the *server* bootstrap (the crypto provider and
  the tracing subscriber); reading one small JSON file is not what that protects, and it is the one
  step whose output the probe depends on. `script` still runs ahead of the rcfile, since it reads no
  host or port.
  - A refused rcfile now refuses the probe, consistent with #1114: a server started with that file
    would not start either, so *unhealthy* is the true answer. Pass the probe the same `--rcfile`
    the server was given.

- **An `--rcfile` may now set `apiKey`, instead of dropping the credential with an advisory**
  (#1132). `apiKey` was the one Mountebank option the rcfile did not recognise, so a file carrying
  the admin credential produced `unsupported key 'apiKey' (ignored)` and a server with **no key
  set**. Ignoring an unknown key is right; ignoring a credential the same way is the one case where
  that advisory reads as reassurance. The pairing that mattered most was
  `{"apiKey": "…", "requireAdminAuth": true}`: the file applied the gate, dropped the key, and
  startup then refused with a message telling the operator to set `--api-key` — from a file that
  plainly had. Both spellings (`apiKey`, `api_key`) are accepted, the value must be a JSON string or
  the whole rcfile is refused, an explicit `--api-key`/`MB_APIKEY` still wins, and a blank value is
  refused at startup exactly as a blank `--api-key` is. A wrong-typed `apiKey` names the key and the
  type the value had — never the value itself, since an unquoted token is exactly the mistake that
  refusal catches, and the message reaches stderr and CI output. Every other key still echoes its
  value.

- **A delete whose `--datadir` file could not be removed reported success, and the imposter came back
  on restart** (#1124). The unlink failure was only logged, and `DELETE /imposters/:port`,
  `DELETE /imposters` and a reload's sweep all reported the imposter as deleted. The file is now
  removed before the imposter is torn down. If that fails, the delete returns `503` naming the file,
  the imposter keeps serving, and a reload lists the port under `failed`. `DELETE /imposters`
  returns `503` naming each such port, with the imposters that were deleted.

- **With `--configfile` or `--imposters` and `--datadir` together, a port-less config-file imposter
  could take the port of a data-directory file at startup, and that file's imposter was not served**
  (#1120). Startup created every source imposter before reading the data directory, and an
  auto-assigned port is the lowest free one from 49152, so the data-directory imposter on that port
  was skipped with `PortInUse` until the next reload. Before #1122 the config-file imposter was also
  written over that file. Both stores are now created in one pass, every imposter with an explicit
  port first, which also covers a port-less file inside the data directory. Every refusal while
  loading imposters, including a data directory that cannot be listed, now comes before the first
  imposter is created.

- **`POST /admin/reload` with both `--configfile` and `--datadir` deleted every datadir imposter and
  its file** (#1122). Reload re-applied the config file alone, so its sweep deleted each imposter
  only the data directory declared, including every one created through the admin API, and unlinked
  its `<port>.json`, so the imposter did not come back on restart either. Reload now re-reads both
  stores and applies them as one set; a port declared by both refuses the reload with the running
  imposters unchanged.

- **A wholesale replace on a `--datadir` server removed `<port>.json` before re-creating the
  imposter** (#1122). When the re-create failed, for example on an unreadable certificate, the file
  was lost along with the imposter; on a `--datadir` reload that file is the operator's own. A replace
  now leaves the file for the re-create to overwrite, and removes it only when the re-create fails
  on an apply whose file was a copy of runtime state (`PUT /imposters`, `apply_config`). Separately, a delete removed the file on a
  detached task, so a create on the same port straight after could have its new file deleted; the
  removal is now awaited.

- **An EJS `<%= process.env.VAR %>` whose variable is unset rendered empty with nothing logged** (#1116).
  A typo in a variable name, or a deployment missing one, loaded a config that silently differed from
  the file; for a `port` the load then failed with a JSON error at a line and column that did not
  mention the variable. The engine now logs a warning per variable at load and reload, naming it and
  the tag's line, and a parse error after rendering names the variables that rendered empty. A
  variable set to a value that is not valid Unicode is reported as such, even when the tag has a
  default, instead of as unset. `rift-lint`'s `W013` uses the same wording.

- **A port-less imposter could take a port another imposter in the same set names, and one of the two
  was lost** (#1112). An auto-assigned port is the lowest free one from 49152, and imposters were
  created in the order the set listed them. `PUT /imposters`, `POST /admin/reload`, `rift_apply_config`
  and the embedded `configFile` or inline `config` then replaced, patched or kept the auto-assigned
  imposter as if it were the explicit one and reported success; `--configfile` and `--imposters`
  startup logged `PortInUse` and skipped the explicit one. Imposters with an explicit port are now
  created first, so an auto-assigned port never takes a port an explicit imposter in the set is
  serving.

- **`rift-lint` reported `E001` for a templated config the engine loads, and passed ones it refuses**
  (#1108). It parsed a file's raw text, so the documented `"port": <%= process.env.PORT || '4545' %>`
  was invalid JSON to it, a tag inside a string was validated as literal text, and a tag the loader
  refuses (since #1095) went unreported.
  - The EJS preprocessor moved from `rift-http-proxy` into a new `rift-ejs` crate, and `rift-lint`
    renders a file with it before linting, as `--configfile` does. The engine's behaviour is unchanged,
    and `config_loader::EjsFileAccess` still resolves.
  - A tag the engine refuses, or an unreadable `include`/`stringify` file, is the new error `E049`,
    carrying the engine's message. A `process.env` tag with no default whose variable is unset is the
    new warning `W013`.
  - `rift-lint --no-parse` lints the text verbatim, and `--fix` refuses to rewrite a templated file.
    A line and column in `E001`/`W012` for a templated file are marked as counting in the rendered
    document. The TUI still validates an import verbatim, as `POST /imposters` reads it.
  - `LintOptions` gained a public `no_parse` field, which breaks a `LintOptions {}` struct literal;
    `LintOptions::default()` is unaffected.

- **`rift-verify` treated a stub as dynamic when its `copy`, `lookup` or `shellTransform` was an empty
  list** (#1103). The engine runs nothing for an empty list, so the response is static. Such a stub was
  skipped under `--skip-dynamic` and `--verify-dynamic`, and otherwise accepted any `2xx` status, so a
  stub serving `404` failed and one serving `201` passed on a `200`. Its status is now asserted exactly.

- **Two imposters on `port: 0` were refused as a duplicate port `0`, although `POST /imposters`
  auto-assigns a `0`** (#1104). `--configfile`, `--imposters` and `--datadir` startup aborted with
  "both declare port 0", even for two imposters in one file, and `POST /admin/reload`,
  `PUT /imposters`, `rift_apply_config` and the embedded `configFile` returned `PortInUse(0)`. `0` now
  means auto-assign at every door, exactly like an absent port: such an imposter is re-created on each
  apply rather than reconciled. `rift-lint` still reports `port: 0` as `E005`, now explaining that a
  config file must pin its ports.

- **An explicit `null` for a `_behaviors` key was treated three different ways** (#1093). Writing
  `"wait": null` (or `null` for `decorate`, `shellTransform`, `copy`, `lookup` or `repeat`) now means
  the key is absent everywhere, the way `null` already works for `port` and `statusCode`.
  - Without `--allowInjection`, `wait`, `decorate` or `shellTransform` set to `null` was refused as a
    scripting surface: `--configfile` aborted, `--datadir` skipped the file and `POST /imposters`
    returned 400. A `null` runs nothing, so these are now admitted.
  - `copy` or `lookup` set to `null` (or `shellTransform`, with `--allowInjection`) failed to parse,
    and the response lost every behavior in the block except `repeat`, with only an error log line.
  - A stub-level `delayRange` did not fill a response's `"wait": null`, so the delay was dropped.
  - `rift-verify` skipped a stub as dynamic when a `copy`, `lookup`, `decorate`, `shellTransform` or
    `repeat` key was present but `null`.
  - `rift-lint` reported `E025` for `"wait": null` and `E035` for `"repeat": null`.
  - **Migration:** only widening. A config that relied on a `null` `wait`/`decorate`/`shellTransform`
    being refused without `--allowInjection` now loads, and runs nothing for that key.

- **`rift-lint` checked a response's `behaviors` differently from how the engine reads them**
  (#1099). The lint now validates the one block the engine builds.
  - `"_behaviors": null` hid a `behaviors` array from the lint, while the engine reads the `null` as
    absent and uses the array. `{"_behaviors": null, "behaviors": [{"wait": true}]}` linted clean, and
    the engine then dropped the block's behaviors with only an error log line.
  - The engine merges a `behaviors` array into one object, and the last element to set a key wins.
    The lint checked each element on its own, so `[{"wait": true}, {"wait": 5}]` reported `E025` for a
    block that serves a 5 ms wait. A finding now names the element whose value the engine uses.
  - A `behaviors` object, rather than an array, was not checked at all.

- **`rift-lint` passed a `port` the engine refuses to load** (#1088). The port check only ran when
  the value was an unsigned integer, so `"port": "3000"`, `3000.5`, `-1` or `true` linted clean and
  then failed at startup with `invalid type` (or, for `-1`, `invalid value`) `…, expected u16`.
  `3000.0` is refused too: serde reads any literal with a decimal point or exponent as a float, and
  a `u16` accepts no float.
  - A present `port` that is not a non-negative integer is now error `E047`. This also covers the `3000.00000000000000001`
    case where `W012` (#1083) was the only issue reported.
  - `null` for `port`, `protocol` or `stubs` is now `E003`, as if the field were missing. The engine
    treats a `null` port as absent and auto-assigns one, and it refuses a `null` protocol or stubs.
  - A `wait` of `500.5` or `-1` is now `E025`. The engine does not refuse the file for it. The block
    fails to parse, and with an error log line the response loses its `wait`, `copy`, `lookup`,
    `decorate` and `shellTransform`. Only `repeat`, which is read separately, still applies.

- **EJS examples on five docs pages could not work as written** (#1092). The config loader evaluates
  only `process.env` expressions and the `include` and `stringify` tags. It used to strip every
  other tag, so each example loaded with an empty field; since #1095 it refuses them instead.
  - `docs/mountebank/imposters.md` set `"port": "<%= port || 4545 %>"`, which became `"port": ""`
    and was refused at load. It now reads `"port": <%= process.env.PORT || '4545' %>`, without quotes.
  - `docs/mountebank/responses.md` built a response body from `<%- request.path %>`. The loader
    strips it, since EJS runs at load time and has no request. It now uses `${request.path}` and
    points to date templates.
  - `docs/features/tls.md` (twice), `docs/configuration/mountebank.md` and
    `docs/deployment/kubernetes.md` loaded a TLS key and certificate with `<%- include('…') %>`, a
    spelling the loader does not recognize, so both loaded empty. They now use `<%- stringify('…') %>`.

- **A float in a stub body was served with different digits than it was written with** (#1085).
  `serde_json`'s default float parser is not correctly rounded: outside a narrow fast path it can
  land one representable double away, so a body written as `{"n": 7e23}` was served as
  `{"n":6.999999999999999e23}`, and `1e-23` as `1.0000000000000001e-23`. Ordinary 17-digit doubles —
  the form JavaScript, Python and recorded proxy bodies use — were affected too
  (`0.10018513143495411` came back as `0.10018513143495412`), as was every other place rift parses
  JSON: request bodies matched by predicates, `rift-verify`, and `rift-lint`.
  - `serde_json`'s `float_roundtrip` feature is now on workspace-wide, which makes the parse exact.
    It costs roughly 2x on parsing a float; integers and strings are unaffected.
  - Only a number wider than a 64-bit integer, or with more significant digits than a double can
    hold, is still served rounded.

- **`rift-lint` reported a port conflict between files that do not share a port, and suggested a
  port that does not exist for a real conflict at 65535** (#1091). The E002 check narrowed each port with an unchecked cast, so an
  out-of-range `70000` was read as `4464` and conflicted with a file on `4464`, and `0` conflicted
  with `65536`. Ports outside 1-65535 are now left to `E005` alone. A conflict on port `65535` also
  overflowed while suggesting the next free port: a panic in a debug build, "Consider using ports
  0+" in a release build. It now reports E002 without that suggestion.

- **`rift-lint` never reported a port used twice inside one file, or by a file in the
  `{"imposters": [...]}` or bare `[...]` form** (#1094). The E002 check read only a document's
  top-level `port`, so those two shapes added nothing to the conflict map. A duplicate there loads
  with one imposter silently missing under `--configfile`, and `POST /admin/reload` refuses the whole
  set. Every imposter in a document is now compared, within the file and across files. The finding
  names the first imposter's slot as its location (`imposters[0].port`, `[0].port`, or `port`), and
  the message counts imposters rather than files: `Port 4545 is used by 2 imposters: a.json
  (imposters[0], imposters[1])`.

- **`rift-lint --fix` no longer rewrites a file whose parse dropped a repeated key** (#1076).
  `--fix` re-serializes the whole document from its parsed form, where a byte-identical repeated key
  is already gone (`serde_json::Map` is last-wins), so repairing an unrelated numeric header could
  silently write that loss to disk. It now skips such a file and names the key it would have
  dropped.
  - The case that mattered is the one the linter reports **nothing** about: a repeated name in
    `is.headers` is how a stub sends two `Set-Cookie` lines, and the engine merges it deliberately
    (`E044` does not fire there). Running `--fix` to quote a `Content-Length` in the same file would
    have halved the cookies with no finding anywhere.
  - `Document::duplicate_keys()` exposes the list the check reads. It is document-wide rather than
    limited to `E044`'s two fields, because a whole-file rewrite loses all of them.

- **`rift-lint --fix` no longer rewrites a file whose number literal it cannot write back** (#1080).
  A literal wider than `u64` or with more digits than `f64` carries is held as the nearest `f64`
  once parsed, so `--fix` wrote `123456789012345678901234567890` back as `1.2345678901234568e29` and
  `0.1000000000000000055511151231257827` as `0.1` while repairing an unrelated header. It now skips
  such a file and names each literal, its line and column, and what it would have become.
  - The engine parses a config file the same way, so it already serves the rounded value for such a
    literal; `--fix` was destroying the only place the original digits still existed.
  - A number that only changes spelling (`0.10` → `0.1`, `1e2` → `100.0`) is formatting, not loss,
    and does not stop the rewrite. `Document::lossy_numbers()` exposes the list the check reads.

- **A `${request.*}`, `copy` or `lookup` header value carrying a client-supplied control character
  failed the whole response instead of being repaired** (#1067). Response header values pass through
  two templating stages: the `{{ }}` stage has stripped characters a header value cannot carry since
  #359 B3, and the `${request.*}` stage — which runs *after* it, on the same values — stripped
  nothing. `request.query` is percent-decoded and `request.body` is the raw body, so
  `GET /x?x=a%0Db` against a stub with `"X-Echo": "${request.query.x}"` put a CR into the header,
  which `Builder::header` rejected and the response surfaced as a `500`. The same stub written with
  `{{ }}` answered `200`. A client could therefore fail an otherwise-valid stub with a query string,
  and the author could neither see it nor fix it.
  - The repair now also runs on the `${request.*}` substitution and on the text the `copy` and
    `lookup` behaviors splice into a header — the other two places request-derived data reaches a
    header value. It is the same filter, so tabs and non-ASCII obs-text are still kept byte-exact
    (#1058), and it is idempotent: a value the `{{ }}` stage already repaired passes through
    unchanged and is not warned about twice.
  - On these three paths the repair covers **only the substituted text**, never the literal text
    around it. A control character written literally into a header stays an authoring bug and still
    fails that response with a `500`, even when the same header value also contains a token.
    Response bodies are never filtered. `decorate` and script-authored headers are unchanged.

- **A templated header value carrying a tab or legal non-ASCII was silently truncated and reported
  as an injection attempt** (#1058). The header-injection filter for `{{ }}`-templated response
  headers (#359 B3) tested `char::is_control`, which is Unicode category Cc — so it also removed
  HTAB and everything in U+0080–U+009F, all of which a header value may legally carry. A templated
  `X-Name` echoing `José` came back mangled, and the log accused the client of attempting header
  injection. #1048 made this newly reachable through `request.header`; `request.query` and
  `request.json` could always carry it.
  - The filter is now the `http` crate's own validity rule (`b >= 32 && b != 127 || b == b'\t'`),
    so exactly the characters a header value cannot hold are removed and nothing else. **CR, LF and
    NUL are still stripped** — the injection defence is unchanged.
  - The warning no longer writes the offending value through `Display`. It was the one place a
    client-supplied CR/LF reached a log line unescaped, which let it forge a second log entry. The
    value is now escaped and length-capped, and the warning names which characters it removed — so
    an operator can tell a real CR/LF injection attempt from a stray NUL, which is what the single
    "possible header-injection attempt" wording could not express.

- **The dev/CI tools took a single-valued header map that #1050 missed** (#1061). `rift-verify`'s
  `_verify` request block and `rift script run --request` both parse `headers` into a one-value-per-name
  map from a user-written document, which #1050 fixed everywhere else but not here.
  - A `_verify` request spelling one name twice put **two** case-variant lines on the wire, ordered by
    `HashMap` iteration. Stub *selection* survived that, since the engine folds both spellings into one
    name with two values — but every first-value consumer downstream (flow-id resolution, `copy`/`lookup`,
    scripts, `${request.headers.*}`) read whichever happened to land first, so a `_verify` sequence that
    keyed state on the header changed outcome between runs of the same document.
  - A `--request` fixture doing the same never reached the wire, but scripts read headers by
    case-insensitive find-first, so `request.header('x-trace')` returned a different value per run.
  - Both are now **rejected** at parse time with a message naming both spellings — a malformed `_verify`
    for the first, a fixture-parse error for the second. As in #1050, rejecting beats folding: picking a
    winner silently is the behaviour that made this hard to see in the first place.
  - **Migration:** a `_verify` block or `--request` fixture that names one header twice (in any
    case) now fails; keep one spelling.

- **A single-valued header object that named one header twice sent two header lines** (#1050).
  `proxy.injectHeaders` and `_rift.fault.error.headers` hold one value per name, but nothing
  enforced that: `injectHeaders: {"x-trace": "a", "X-Trace": "b"}` deserialized into two distinct
  keys, and because `RequestBuilder::header` and `http::response::Builder::header` **append**
  rather than replace, both lines were emitted — ordered by `HashMap` iteration, so differently
  from one process to the next. #1039 fixed the equivalent for multi-valued header objects by
  merging; these two were missed, and merging is not available to them.
  - Such a document is now **rejected** at parse time — a `400` from `POST /imposters`, a startup
    error from `--configfile` — with a message naming both spellings. Rejecting rather than folding
    is deliberate: two different values for one slot have no correct combination, so any fold
    silently discards one, which is the swallow rather than the fix for it. Nor could a tie-break
    be made deterministic, since which spelling the deserializer sees first depends on whether the
    document was streamed from text or routed through a `serde_json::Value`.
  - A document that spelled one of these names twice loaded before and is refused now. Nothing that
    worked stops working: what it was doing was emitting two nondeterministically ordered header
    lines. Every fixture in the SDK conformance corpus spells each name once and is unaffected.
  - **A deliberate Mountebank divergence, on `injectHeaders` only.** Node applies an options
    `headers` object through case-insensitive `setHeader`, so Mountebank emits one header,
    deterministically last-in-insertion-order, for a document Rift now refuses. Rift cannot
    reproduce that: its `--configfile` wrapper form parses to a `serde_json::Value`, which is
    key-sorted, so insertion order is not available to it. The real choice was between a
    nondeterministic winner and a loud refusal. (`_rift.fault.error.headers` is a Rift extension
    and carries no such constraint.)
  - **Migration:** a `proxy.injectHeaders` or `_rift.fault.error.headers` object that names one
    header twice — byte-identically or in two cases — now fails to load (`400` from
    `POST /imposters`, a startup error from `--configfile`). Keep one entry per name. `rift-lint`
    reports both shapes before deploy (`E043`, `E044`). `is.headers` is unaffected: a repeat there is
    merged (#1039).

- **Valid non-ASCII header values were dropped and reported as "non-UTF-8"** (#1048). The request
  collector decoded with `HeaderValue::to_str`, which accepts only *visible ASCII*
  (`b >= 32 && b < 127 || b == b'\t'`). Every byte above `0x7F` therefore failed it, so a header a
  client can legally send — `X-User-Name: José`, `Content-Disposition: attachment;
  filename="résumé.pdf"` — was discarded before matching, forwarding, the journal, behaviors and
  templating ever saw it, and the server logged that a perfectly valid UTF-8 value was not UTF-8.
  The documentation promised that *invalid* UTF-8 is dropped; the code dropped a strict superset of
  that, so the promise was false for every non-ASCII header.
  - The check is now UTF-8 validity. Such values are kept byte-exact — the round trip was always
    lossless, since `httparse` admits obs-text in a request header value and `HeaderValue::from_str`
    accepts the same bytes back. Genuinely invalid UTF-8 is still dropped, with the same one warning
    per request, which now says something true.
  - This is the same rule #1041 applied to upstream *response* headers, so the two collectors no
    longer disagree: a non-ASCII header is now matched, forwarded and recorded consistently rather
    than relayed by the proxy but invisible to a predicate.
  - The dead header half of `predicate::deep_equals` was removed with it; the whole module has since
    gone (#1153) — see **Removed** above.

- **An HTTP/2 connection that went silent after the preface was pinned indefinitely** (#1044).
  #1030 bounded the protocol-detection window, and `RIFT_HTTP_HEADER_TIMEOUT` bounds an HTTP/1
  request head — but a client that sent the full 24-byte HTTP/2 preface *completed* detection, and
  HTTP/2 has no equivalent of HTTP/1's header timer. Such a peer held a task, a file descriptor and
  (over TLS) a `TlsStream` for as long as it cared to stay quiet, unauthenticated. So did one that
  completed the whole handshake and then never opened a stream, which the issue did not mention.
  - hyper's HTTP/2 keep-alive ping is the only mechanism that reaches this, and it was simply never
    configured — it does not arm unless an interval is set. All five listeners now set it, reusing
    `RIFT_HTTP_HEADER_TIMEOUT` rather than adding a knob: that variable already means "how long a
    client may hold a connection without producing a request head". A silent peer is closed within
    two intervals.
  - **Idle HTTP/2 connections are now pinged** every `RIFT_HTTP_HEADER_TIMEOUT` (30s by default). A
    live client answers and is unaffected.
  - Note for anyone extending this: hyper panics (`Time::Empty`) if an HTTP/2 timeout is set without
    an HTTP/2 timer, and every listener previously set a timer on the HTTP/1 leg only — so a missed
    `.http2().timer(...)` would surface only on real HTTP/2 traffic. A prior-knowledge h2 request
    test guards each site against exactly that.

- **The upstream proxy blanked response header values it could not decode** (#1041). Relaying a
  `proxy` response ran `v.to_str().unwrap_or("")` over the upstream's headers, so a value that did
  not decode was replaced by an empty string the origin never sent — a data-path swallow, which the
  repo's own error-handling rules classify as never acceptable. That one list feeds three places, so
  the blank went to all of them: the client's response, the `RecordedResponse`, and the stub
  `proxyOnce`/`proxyAlways` generates. The stub is the one that lasts — it kept serving the empty
  header on every later request, long after the upstream was out of the picture.
  - Such values are now **dropped**, with one warning per response naming the affected headers, so
    the header is simply absent rather than present-and-wrong. Repeated headers keep their
    multiplicity, `Set-Cookie` included.
  - **More upstream headers now relay than before.** The check is UTF-8 validity, not
    `HeaderValue::to_str`, which accepts only *visible ASCII* and therefore rejected valid UTF-8
    such as `Content-Disposition: attachment; filename="résumé.pdf"`. Rift's serving side always
    accepted those bytes, so blanking them was never necessary; they now relay, record and replay
    byte-exact.
  - The **request**-side collector had the same over-strict check; that is now fixed too, in #1048
    below, so both directions decode identically.

- **Behaviors and template substitution disagreed with predicates about the same request** (#1040).
  `copy`, `lookup`, `decorate`, `shellTransform` and `${request.headers.*}` built their own view of
  the request headers — a second pass over the raw header map, with a different rule from the one
  everything else uses. A header the client sent twice exposed its **last** value to a behavior
  while predicates, `proxy` forwarding, the journal and `inject` all took the first; a header value
  that was not valid UTF-8 arrived at a behavior as `""` — an empty string the client never sent —
  where every other surface had already dropped it with a warning. One request could therefore
  answer two ways depending on which surface asked.
  - Both now project the map the request was already collected into, so a repeated header
    contributes its **first** value and an undecodable one is **absent**, in behaviors and
    templating exactly as in predicates. `${request.headers.*}` also stops dropping undecodable
    values *silently* — that drop is now covered by the collector's existing single warning per
    request.
  - Visible to a stub only when a request repeats a header (last → first) or sends a header value
    that is not valid UTF-8 (`""` → absent). `MB_REQUEST.headers` and the JS/Rhai `request.headers`
    object are unchanged in shape: still one string per name.
  - `RequestContext::from_request` and `RequestData::new` take the collected map rather than a
    `hyper::HeaderMap`. Both are `pub`, so an embedder calling them directly needs the new argument;
    the C ABI and the language SDKs are unaffected.

- **A header object that spelled one name two ways became two headers** (#1039). HTTP header names
  are case-insensitive, but the shared wire deserializer keyed its map by the literal spelling, so
  `{"content-type": …, "Content-Type": …}` in a recorded request, a stub, a flat response or an
  intercept rule loaded as two separate entries. Every case-insensitive lookup downstream — form
  parsing, predicate fields, `copy`, the JS and Rhai engines, the verify CLI — resolves such a name
  by scanning for the first case-matching key, so with two entries present the answer depended on
  hash iteration order: the same stored request could parse its form one way on one run and another
  way on the next. `deepEquals` on headers was worse than nondeterministic, comparing the expected
  object's name count against a map that held one name twice, so it failed consistently and
  wrongly.
  - Such entries are now merged as they are parsed into a single entry carrying every value. Which
    spelling survives, and the resulting order of the values, is deterministic but **unspecified**:
    it depends on how the document reached Rift, and a single `--configfile` document can go either
    way depending only on whether it uses the `{"imposters": [...]}` wrapper or a bare array. Depend
    on there being one entry, not on which spelling wins. The spelling you write is still the
    spelling Rift serves — the fix does not lowercase or title-case anything — and a document that
    spells each name once is byte-for-byte unaffected in every respect.
  - A name repeated with **identical** spelling now keeps both values instead of silently keeping
    only the last. This diverges from Mountebank, which is Node and inherits `JSON.parse`'s
    last-wins rule for a duplicate key. It affects only documents already relying on duplicate keys
    within one JSON object — no fixture in the SDK conformance corpus, the examples or the test
    suite has one — but the divergence is real and intentional: silently discarding a value the
    document contains is the behaviour that made this class of bug hard to see in the first place.

- **HTTPS imposters advertised HTTP/2 they would not speak** (#1029). The TLS handshake offered
  `h2, http/1.1` unconditionally, while the server serves HTTP/1-only whenever the imposter can fire
  a TCP fault, carries a `_rift.script` response, or `RIFT_DISABLE_HTTP2` is set. Advertising a
  protocol the server will not speak is worse than not advertising it: ALPN is negotiated during the
  handshake, so a client that selects `h2` has already committed by the time the server answers in
  HTTP/1, and has no way back. `RIFT_DISABLE_HTTP2` — a kill switch whose whole purpose is to force
  HTTP/1.1 — produced exactly this mismatch.
  - The offer now follows the same per-connection decision as the server. That matters more than it
    sounds: the TLS acceptor is built once per imposter, but whether the server is HTTP/1-only
    depends on the *live* stub set, which changes through the admin API without rebuilding the
    acceptor. Deciding once at construction would have been correct only until the first stub
    mutation. Each HTTPS imposter now holds two acceptors built from one `ServerConfig` — sharing a
    single session cache and ticketer, so resumption survives a stub change — and picks between them
    per connection.
  - This also closes a latent TOCTOU: the handshake used to complete and only *then* have the
    protocol decision re-evaluated, so a stub mutation in between flipped it after the client had
    already committed. One evaluation now drives both the advertisement and the server.
  - Plaintext imposters are unaffected: they have no ALPN, and h2c prior-knowledge negotiation is
    unchanged.

- **A connection that completed the handshake and then said nothing was never timed out**
  (#1030). Every listener that serves with `hyper_util`'s `auto::Builder` sniffs the connection
  preface to choose HTTP/1 or HTTP/2 *before* it builds either protocol's connection — and
  `header_read_timeout` lives on that connection, so it could not arm until the sniff resolved.
  A client that finished the TCP (and TLS) handshake and then sent nothing held a task, a file
  descriptor and, over TLS, a whole `TlsStream`, for as long as it cared to, unauthenticated.
  Each listener now runs that detection itself under `RIFT_HTTP_HEADER_TIMEOUT` and replays the
  sniffed bytes, so the detection window is bounded like every other phase of a request.
  - Two things the issue's own framing understated. It is **not** "until the first byte": the
    detection loop only exits on a complete 24-byte preface or a byte that diverges from it, so a
    client sending `P` and stopping was equally stuck — a fix keyed on "has the client sent
    anything?" would have left that open. And it is **not** TLS-specific: the three plaintext
    listeners had the identical hole; TLS only makes the parked connection more expensive.
  - Keep-alive and HTTP/2 connections are deliberately untouched. Bounding the whole connection
    (rather than just its detection window) would have closed every long-lived connection at the
    deadline, which is why the obvious `timeout(serve_connection)` was not the fix.
  - Worst-case silence before a close is now up to **2×** `RIFT_HTTP_HEADER_TIMEOUT` — once for
    detection, then once for HTTP/1's own header timer, which can only start afterwards. Documented
    rather than netted: subtracting elapsed time makes a very small timeout behave erratically.

- **The intercept listener ignored `RIFT_MAX_CONNECTIONS`** (#1030). It read the tuning at bind
  time but never applied the cap, so it was the one listener with no bound on concurrently-accepted
  connections. It now takes a permit before accepting, exactly as the imposter and front-door
  listeners do, holding excess in the kernel backlog instead of accepting and then failing.

- **`/verify` and rule matching disagreed about a repeated request header** (#1026). Since #994 the
  predicate engine matches if *any* value of a repeated header satisfies the predicate, but
  `POST /imposters/{port}/verify` still collapsed a recorded request's headers to one value per name
  — the **last** — before handing them over. The same predicate against the same recorded request
  therefore gave two answers depending on which path evaluated it: an intercept rule matched while
  verify reported `matched: 0`. Verify now passes the multi-value map straight to the shared engine.
  Two behaviour flips follow: a predicate on a shadowed value (the first of a repeated header) now
  matches, and `not` on such a value now fails rather than succeeding. Repeated `Content-Type` on a
  form body now takes the first value (single-valued per RFC 9110) instead of letting a stray second
  one suppress the form parse.
  - Landed alongside #1025, which fixes the live imposter path the same way, so the two agree in
    this release rather than the disagreement merely moving between them.

- **Nine documented Prometheus metrics are now actually written** (#999). `docs/features/metrics.md`
  documented thirteen families on `:9090`; nine had no writer on any code path. Because the
  `lazy_static!` families register on first *touch*, nothing touching them meant they were **absent
  from the scrape entirely** rather than zero — so `absent()` alerts fired and `rate()` queries
  returned nothing. The recorders lost their only callers when #975 removed the reverse-proxy mode;
  the imposter path, which does inject faults, run scripts and drive the flow store, never reported
  any of it.
  - **Wired seven**: `rift_faults_injected_total`, `rift_latency_injected_ms`,
    `rift_error_status_total`, `rift_script_execution_duration_ms`, `rift_script_errors_total`,
    `rift_upstream_request_duration_ms` and `rift_flow_state_ops_total`. Faults are counted where
    the fault *fires*, not where its probability roll succeeds — a roll that passes with a zero
    delay injects nothing, and the metric's name promises faults injected.
  - **Removed two**, rather than leave a documented series nothing can populate: `rift_active_flows`
    (a gauge only the in-memory backend can maintain cheaply — a backend-partial gauge would be this
    same defect reborn) and `rift_proxy_request_duration_ms` (it measured the removed reverse-proxy
    hop; reusing the name for the imposter path would silently change its meaning). Both doc rows go
    with them.
  - **Label semantics, previously undocumented, are now stated**: `rule_id` is the imposter's port
    as a string (the imposter path has no named rules), and `source` is `rift` for a `_rift.fault`
    decision or `script` for one a `_rift.script` returned.
  - Flow-store operations are counted by a delegating `MeteredFlowStore` wrapped once around the
    store each imposter resolves, so the provider path, `inmemory`, registered backends such as
    `redis`, and the NoOp fallback are all covered without touching a call site. It forwards *every*
    trait method, including the defaulted ones: inheriting `is_blocking` would reclassify a blocking
    backend as non-blocking and break the `spawn_blocking` routing from #985/#988/#989, and
    inheriting `increment_by` would discard the backend's atomic implementation.
  - **`_rift.metrics` now says it does nothing.** The per-imposter block parsed but had no reader,
    while the docs claimed it "controls per-imposter metric emission". The field still parses —
    `RiftConfig` has no `deny_unknown_fields`, so deleting it would turn a known-ignored key into an
    unknown-ignored one — but an imposter carrying it now logs a warning, and the false claim is
    gone from the docs.
  - The regression guard that was missing: an integration test parses the family names out of the
    published table and asserts each appears in a real scrape after real traffic. Adding a doc row
    without wiring it now fails CI, which is what would have caught this nine months ago.

- **A repeated intercept request header now matches and forwards every value, not just the last**
  (#994). `collect_request_headers` built a plain `name -> value` map with `insert`, so a header
  sent more than once (e.g. two `X-Test:` lines) silently collapsed to whichever value hyper handed
  it last, before a rule predicate or the imposter forwarder ever saw the others. A predicate on
  the first of two values could never match, and forwarding to an imposter dropped every value but
  one. Both now see the full set: a header predicate matches if **any** value for that name
  satisfies it, and every value of a repeated header is forwarded, in the order the client sent
  them. A header value that is not valid UTF-8 is still dropped rather than passed through
  `from_utf8_lossy`, but that drop is now logged at `WARN` (previously `DEBUG`) since it makes the
  value invisible to both matching and forwarding. See
  [Intercept proxy](docs/features/intercept-proxy.md#configuring-rules-admin-api).
  - **A `not` predicate on a repeated header changes answer**, which follows from the fix rather
    than being separate from it: `{"not":{"equals":{"headers":{"x-test":"first"}}}}` used to match
    a request carrying both `first` and `second` (last-wins hid `first` from it) and now does not,
    because `first` is visible. This affects intercept rules only.
  - An `inject` predicate still sees one value per header name — the scripting request object is a
    fixed single-value shape — so a script now reads a repeated header's **first** value where it
    previously read its last.

- **A tuning env var that is set but unusable now says so** (#1009). `HttpTuning::from_env` and
  `SocketTuning::from_env` fell back to their defaults on any value they could not use — a
  suffixed `RIFT_HTTP_MAX_BUF=1MB`, a `RIFT_HTTP_HEADER_TIMEOUT=0`, a non-positive
  `RIFT_TCP_BACKLOG` — with nothing logged, so the only symptom was behaviour that did not match
  the configuration. Each now logs a `WARN` naming the variable, the value and the reason.
  - `RIFT_TCP_NODELAY` was the sharpest case: every unrecognised spelling counted as "enabled",
    so the typo `flase` silently left Nagle disabled, the opposite of what was written.
  - Behaviour is unchanged for every input — the values produced are exactly what they were, and
    `RIFT_MAX_CONNECTIONS=0` stays silent because "no cap" is what it asks for and what it gets.

- **Stopping the intercept listener now drains in-flight tunnels** (#1010). `shutdown()` signalled
  only the accept loop, so `DELETE /intercept` / `rift_stop_intercept` returned while decrypted
  tunnels were still open — a request mid-flight finished unsupervised, and a tunnel that had
  completed CONNECT and TLS but not yet sent a request lingered until its header-read timeout.
  - The stop signal is now a broadcast reaching every tunnel, which selects on it and calls
    hyper's `graceful_shutdown()` — the same shape the imposter path has used since #207. In-flight
    requests complete; idle tunnels close at once.
  - Dropping the listener without calling `shutdown()` drains the same way, because the listener
    holds the only sender.
  - This is a precondition for keep-alive across the tunnel (#993): with keep-alive and no signal,
    an idle tunnel would have outlived `stop()` indefinitely and kept serving new requests.

- **The redirect cap now names the URL it gave up on and the limit it hit** (#945). A config fetch
  that looped reported a bare `too many redirects`, so an operator running several sources could
  tell that one of them looped but not which hop it was bouncing on — nor that the 10-hop cap is
  Rift's own rather than reqwest's default, which the custom redirect policy replaces. The cap is
  now a named constant shared by the check and the message, so the two cannot drift apart.

- **rcfile failures now name the rcfile** (#946). `apply_rcfile_defaults` took the path and dropped
  it from every one of its failure paths, and neither `std::fs` nor `serde_json` puts the path in
  its own error — so an embedder calling this public seam directly (the reason it was promoted out
  of `main.rs` in #807) saw a bare `No such file or directory`, or a line and column in a document
  that was never identified. `--rcfile` is resolved from more than one place and a fleet can carry
  several, which is exactly when that matters.
  - The `rift` binary itself was already printing the path from the call site, so its warning now
    renders the whole chain (`{e:#}`) instead of only the outermost context — otherwise the added
    context would have displaced serde's `trailing comma at line 1 column 15`, which is the half
    an operator acts on.

- **A failing Redis backend's annotation now reaches the `ResponseDecorator`** (#987). Per-request
  operational metadata travels through a tokio **task-local** annotation scope (#318), and
  `spawn_blocking` runs its closure on a pool thread that carries no task-locals — so every
  `annotate()` made inside offloaded work hit the documented "no scope open" no-op and was silently
  dropped.
  - The two facts that made this invisible: `rift-store-redis` is the only production backend that
    annotates its failures, and it is also the only one reporting `is_blocking() == true` — so the
    only backend with something to say was the only one routed onto a thread where saying it did
    nothing. The `503` body stayed correct throughout (`BackendUnavailable` rides the `anyhow`
    chain, not the task-local), so the loss showed up only as an empty annotation list.
  - True since the first offload (#475), and inherited by `_rift.stateOps` (#969) and the templated
    render (#971). The one test of the contract used a store with `is_blocking() == false`, so it
    ran inline and passed.
  - Fixed at every request-path offload that can reach the store: the flow-store seam, the matcher,
    both script-execution paths (the worked example in `docs/embedding/spi.md`), and debug matching.
    The decorate-script and predicate-generator offloads provably cannot reach a store and are
    commented as such rather than changed.

- **`{{ state.<key> }}` no longer blocks the worker on a blocking flow-store backend** (#971).
  A `_rift.templated` response renders its `{{ }}` tokens on the request task, and
  `{{ state.<key> }}` reads the flow store — so on a backend that actually blocks (Redis, or an
  embedded store that parks on an owner RPC) the render held the tokio worker for the whole round
  trip. Every *other* store touch on the request path already avoided this: the scenario FSM since
  #475, `_rift.stateOps` since #969. The template render was the one that never got the treatment.
  - On a multi-threaded runtime the symptom was head-of-line blocking: one slow store read stalled
    every request multiplexed on that worker.
  - On a **current-thread** runtime whose store is served by that same runtime it deadlocked
    outright until the store timed out, and the token then rendered as an empty string — a wrong
    response rather than a slow one.
  - The render (body *and* header values) now goes through the same `run_flow_blocking` seam. The
    default in-memory store is untouched: the closure still runs inline, with no task hop, and the
    rendered output is byte-identical on both paths.

- **Outbound TLS now trusts the OS certificate store, and a private CA can be supplied** (#974).
  Every client Rift *initiates* TLS with used to decide trust for itself, and they disagreed: the
  imposter `proxy` stub client and the `--configfile` URL fetcher carried reqwest's compiled-in
  Mozilla roots with no knob at all, so an origin issued by an internal CA — a corporate API
  gateway — failed with `invalid peer certificate: UnknownIssuer` no matter how the host was
  configured, because that client never read the OS trust store where the CA lives. Installing the
  CA did nothing; `curl` to the same URL worked while Rift did not.
  - One shared policy (`rift_mock_core::proxy::OutboundTls`) now backs the proxy-stub client and
    the config-source fetcher (`--configfile https://…`). Native roots are the base, so
    `SSL_CERT_FILE` / `SSL_CERT_DIR` are honoured too — note those *replace* the trust store,
    where `--upstream-ca-file` appends to it.
  - `--upstream-ca-file` / `RIFT_UPSTREAM_CA_FILE` **appends** a PEM anchor to the OS store — unlike
    `SSL_CERT_FILE`, which replaces it, silently dropping every public root.
  - `--upstream-tls-skip-verify` / `RIFT_UPSTREAM_TLS_SKIP_VERIFY` accepts any certificate, with a
    warning. Development only: a recording proxy with verification off records MITM'd traffic
    faithfully.
  - Over the C-ABI: `upstreamCaFile`, `upstreamCaPem` and `upstreamTlsSkipVerify` serve options,
    advertised in `serveOptions` for feature detection (#877).
  - The proxy client's builder no longer `.expect()`s: a trust policy that cannot be realised is a
    returned error, matching the fix #543 made for the reverse-proxy client. It is resolved lazily,
    on the first request that actually proxies — creating an imposter never realises an outbound
    policy it may never use, so a host with no CA bundle can still serve static imposters.
  - `docs/features/tls.md` and `docs/mountebank/proxy.md` documented `"cert": null` and
    `verify: false` on a `proxy` response — inherited from Mountebank and never implemented here.
    Both now describe the flags that exist, and say plainly that `key`/`cert` on a proxy response
    are accepted and ignored.

- **A `--imposters` fetch that dies part-way through the body now names *which* source died**
  (issue #953). `HttpSource::read_capped` can fail three ways, and two of them — the size-cap
  refusal and the non-UTF-8 body — embed the source URI in their own message. The third, a
  transport failure mid-body, rode a bare `?`, so all that reached the operator was `error decoding
  response body`. With several `--imposters` sources configured that names none of them, which is
  exactly the situation where the only useful question is *which one*. The chunk read is wrapped
  with `.with_context(…)` now, matching the convention the send and parse paths in this file
  adopted in #951. The wrap sits inside `read_capped` rather than around its call site, so every exit
  path names the source exactly once — wrapping the call would have prefixed the cap and UTF-8
  messages with a second copy of the URI they already carry. As in that earlier fix, the
  `reqwest::Error` survives as a link in the chain rather than being rendered into text, so a
  body-phase timeout stays distinguishable from a reset via `is_timeout()`.

- **A failing `--imposters` fetch now tells you *why*** (#951). `HttpSource::fetch` wrapped its errors
  with `anyhow!("fetching imposter source {uri}: {e}")`, which renders the cause into a string and
  returns a fresh error with no `source()` — severing the chain at the wrap, not merely hiding it
  at render time. Since `reqwest`'s own `Display` prints only the kind (`error following redirect`,
  `error sending request`) and never its source, the actual reason was destroyed before anyone
  could read it: a hop-cap trip and a refused redirect scheme produced byte-identical messages, and
  the `too many redirects` / `refusing to follow a redirect to a non-http(s) URL` text this code
  takes care to write reached nobody. The wraps use `.with_context(…)` now, so a reload failure
  names the cause it was always meant to. A `reqwest::Error` also survives as a link in the chain,
  so callers can downcast to distinguish a timeout from a connection reset — the two are otherwise
  worded identically. **Response-body change:** `POST /admin/reload`'s `500` message now
  carries the whole chain, where it previously carried only the outermost context. This is the
  opposite of the call made for the proxy `502` in 0.14.0, and deliberately so: a cause chain can name internal
  hosts, which is why the *data* plane still gets only the outermost context — but `/admin/reload`
  is the operator's own control plane and the hosts it names are the imposter sources they
  configured. Operators who expose the admin plane should be running it behind `--api-key` /
  `--require-auth` regardless.

- **`--imposters` now dispatches on a bare `scheme:` URI instead of always reading it as a file
  path** (#926). `SourceRef::scheme` split on `://` and otherwise returned `file`, through two
  byte-identical `None` arms — the second of which made the first dead code, and with it the
  shorter `s3:key` / `registry:svc` spelling that a registered provider should answer. The
  fallback is restored behind an [RFC 3986 §3.1](https://www.rfc-editor.org/rfc/rfc3986#section-3.1)
  scheme grammar with a length-greater-than-one rule, so a Windows drive-letter path
  (`C:\mocks.json`) stays a path rather than becoming a scheme named `C`. **Behaviour change:** a
  path whose leading segment is scheme-shaped (`weird:path.json`) is now taken as a scheme and
  fails at startup naming the known schemes, where it was previously opened as a literal filename.
  **Migration:** spell it `file:weird:path.json` to keep the old reading. See
  [Imposter Sources](docs/configuration/cli.md#how-a-scheme-is-recognised).

- **`rift-verify --verify-dynamic` no longer fails intermittently with `Connection reset by
  peer`** (#982). Each throwaway imposter is created on `port: 0`, so successive ones land on
  recycled ports, and a pooled connection to a deleted imposter was reused for the next one; the
  lost request also skewed counters (`"count":1` where `2` was expected). Connection pooling is now
  off for `rift-verify`'s client.

- **The TUI help overlay lists every keybinding** (#944). Five handled keys were missing: `C`
  (server config) in the imposter list, `[` / `]` (reorder) and `D` (duplicate) in imposter
  detail, `D` in stub detail, and `Ctrl+L` (lint results) in the editor.

- **`rift-store-redis` is published to crates.io** (#917). It was split into its own crate in
  #853 but left out of the release's publish list, so the v0.17.0 publish failed at
  `rift-http-proxy`, which depends on it. The publish step's "already published" check also always
  failed (crates.io refuses requests without a User-Agent), so a re-run would have re-published
  instead of skipping. Both are fixed.

### Security

- **Text the engine substitutes into a response is never scanned for tokens again** (#1203). Every
  substitution pass searched the output of the pass before it, so a client that sent a complete
  token had it expanded:
  - With a `lookup` into `${R}`, a request carrying `${R}[secret]` was served the `secret` column of
    the matched CSV row when a config meant to expose only `name`. This happened through
    `${request.query.q}` in the body or a header value, through a `_rift.templated`
    `{{request.query.q}}`, or through a `copy` step that runs before the lookup.
  - With `_rift.templated` and no behaviors at all, `{{request.query.q}}` rendering
    `${request.headers.x-internal}` reflected that request header, including one an ingress or
    sidecar added that the client never saw.

  A token is now expanded only if the author wrote its first and last characters. A client can no
  longer finish a token with a closing `}` or `]` the author wrote. `${R}[${COL}]` around a `copy`
  into `${COL}` still lets the author hand the column choice to the client. A `decorate`,
  `shellTransform` or `inject` output and a proxied body count as authored. The serve-time date
  tokens (`{{NOW}}`) still expand in the finished body. A CSV cell holding
  another column's token is now served as written; before, the result depended on hash order.
  **Behavior change from Mountebank:** for `"behaviors": [{"copy": …}, {"lookup": …}]` Mountebank
  2.9.1 expands a lookup token the client put in the copied field; Rift serves it as sent.

- **A `{:?}` of the parsed command line no longer prints its credentials** (#1166). `Cli` derived
  `Debug`, so `--api-key`, `--intercept-auth` and `--intercept-ca-key-pem` would render verbatim in
  any log line or error that formatted it. Nothing did yet, but an embedder that flattens `Cli` into
  its own derived-`Debug` parser inherited the exposure with no way to fix it on its side. They now
  render as `"<redacted>"` when set and `None` when not, and every other flag is still shown. The impl
  names every field, so a new flag does not compile until it is given a rendering.

- **`requireAdminAuth` and the outbound TLS trust now reach the C-ABI's intercept listener**
  (#1149). `InterceptControl` carried both policies **by value**, settable only through consuming
  builders. The standalone binary can obey that because it parses the CLI before it builds the
  control; the C-ABI cannot — `rift_start()` builds the control and hands clones to the admin server
  long before `rift_serve_admin` learns the options. So an embedder who set `requireAdminAuth` got
  an intercept listener still on the default warn-only policy: `rift_start_intercept` on `0.0.0.0`
  with no `auth` logged a warning where the binary refuses. Every SDK reaches the engine through
  this door. The outbound trust (`upstreamCaFile` / `upstreamCaPem` / `upstreamTlsSkipVerify`) was
  dropped the same way, so the relay could not trust a private CA the embedder had configured.
  - Both policies are now shared state on the control, so configure-vs-clone order no longer
    matters, and the "clone-before-configure would lose it" caveat is gone from both builders.
  - `rift_serve_admin` sets the exposure policy on **every** call, so a serve that omits the option
    returns the handle to warn-only — the policy is the current configuration, not a high-water mark.
  - **Fail closed on a listener that is already up:** one started before the policy was stated was
    judged under warn-only, so serving with `requireAdminAuth` while it is exposed now returns `NULL`
    naming that listener, rather than reporting a strictness it is not delivering. The listener is
    left running — a serve only unwinds listeners it started itself.
  - Ordering: call `rift_serve_admin` before `rift_start_intercept`. The relay reads the outbound
    trust when it binds, so a listener already running keeps the trust it was born with; that half
    is documented rather than hot-swapped.
  - No new serve option and no new symbol — this makes the C-ABI honour keys it already accepted and
    already advertised in `rift_build_info().serveOptions`. `docs/features/intercept-proxy.md` had
    recorded the gap as a known limitation since #878; it no longer exists.

- **An `--rcfile` that cannot be read or applied now aborts startup** (#1114). It used to be
  skipped with a warning and the server started with none of its keys, so a mistyped
  `"requireAdminAuth": "true"` served the admin plane off-host with no authentication. A missing file,
  invalid JSON, a root that is not an object, and a recognised key with the wrong type are all fatal,
  and the error names the file.
  - Every recognised key is now type-checked before any is applied. A wrong-typed value used to be
    ignored or coerced: `"localOnly": "yes"` bound the admin plane on every interface, `"port": "4321"`
    kept the default port, and `"port": 70000` wrapped to `4464`.
  - An unsupported rcfile key is now printed as a warning on stderr. It was logged before the log
    subscriber existed, so it never appeared.
  - `bootstrap::apply_rcfile_defaults_reporting` returns the unsupported keys for an embedder that
    applies the rcfile before installing a subscriber.
  - **Migration:** a deployment whose rcfile is missing, malformed or carries a wrong-typed value
    used to start with defaults and now refuses to start. Fix the file (booleans and numbers unquoted:
    `"requireAdminAuth": true`, `"port": 4321`) or drop `--rcfile`. Keys that used to be ignored now
    take effect, so confirm the resulting port, bind address and auth are the ones you intend.

- **A `_behaviors` array ran a shell command or script without `--allowInjection`**
  (#1101). The engine read a JSON array into the behaviors block by position (`wait`, `repeat`,
  `copy`, `lookup`, `shellTransform`, `decorate`), so `"_behaviors": [null, null, null, null, "cmd"]`
  configured a `shellTransform`. The `--allowInjection` gate only looks at object keys and admitted
  it, and the command ran on every matching request.
  - A `_behaviors` that is not an object, and a `behaviors` that is neither an object nor an array,
    are now refused where the stub is parsed: `400` from `POST /imposters`, the stub endpoints and
    `PUT /imposters`; a failed load for `--configfile`, `--datadir`, `POST /admin/reload` and
    `configFile`; `NULL` from `rift_apply_config` and the other C-ABI calls. This holds with
    `--allowInjection` on, because an array `_behaviors` has no documented meaning. The array form is
    spelled `behaviors`. `null` still means absent.
  - A scalar `behaviors` used to be dropped silently; it is refused the same way.
  - The injection gate now treats any non-object block as scripted, so it no longer relies on the
    parser to stay closed.
  - `rift-lint` reports these shapes as `E048`, and also flags a non-object, non-null element of a
    `behaviors` array, which the engine skips.
  - **Migration:** a stub whose `_behaviors` is an array, or whose `behaviors` is a scalar, now fails
    to load (or answers `400`). Write `_behaviors` as an object, or use the `behaviors` array form.

## [0.17.0] - 2026-08-03

### Added

- **A `ProxyRecordingStore` can now settle a claim *after* the generated stub exists, and own stub
  publication outright** (issue #910). The trait's `record` is called before predicate generation,
  which is invisible for the in-process `LocalProxyStore` but inverts the guarantee for an embedder
  whose store publishes recordings to a shared or durable backend: it is asked to commit "this
  signature is Recorded" at a point where the stub it must publish does not exist yet, so a failed
  publication leaves the signature recorded with nothing to replay — and the trait offered no later
  opportunity to commit.

  Two defaulted additions close that: `complete(..., &StubPublication)` is called instead of
  `record` whenever a stub was generated, after generation and before publication, so a store can
  make "Recorded" strictly conditional on its own publication ack; and `publishes_stubs() -> bool`
  makes the engine skip its in-process insertion entirely so the store is the sole publisher. The
  `StubPublication` carries the stub plus the placement the engine resolved (`BeforeProxy` for
  `proxyOnce`, `AfterProxyMerging` for `proxyAlways`) and the `proxy.to` anchor it is relative to,
  so a publisher reproduces the engine's positions rather than re-deriving them and drifting.

  Both default to today's behaviour — `complete` delegates to `record`, `publishes_stubs` is
  `false` — so `LocalProxyStore` and every existing implementor are untouched and still compile.
  See [SPI: publishing stubs from the store](docs/embedding/spi.md).

- **Microcks is now a benchmark subject — `tests/benchmark/scripts/bench_microcks.py`** (issue #900).
  The stub-growth claim was only ever demonstrated against WireMock, a commercial alternative;
  Microcks is the Apache-2.0, CNCF-incubating one a buyer usually reaches first, and we had no data on
  how it behaves as stub count grows.

  Microcks is **spec-driven rather than stub-authored**, so the suite generates an OpenAPI 3.0.2
  document per imposter instead of stubs, translating "N stubs" as "N `path` × `verb` operations" —
  the nearest honest analogue, and a translation rather than an identity. **Only six of the thirteen
  scenarios are comparable**; the other seven are refused with a stated reason rather than
  approximated, because an approximation publishes a ratio between two different workloads, and a
  scenario added to the fixture now fails the run until it is classified either way. Response bodies
  are emitted as raw strings so Microcks' bytes stay identical to Rift's and the existing body-marker
  assertion keeps its strength.

  Most fairness deviations move the number in Microcks' favour and are repeated in the generated
  report: Tomcat's pool pinned above the offered concurrency (its 200 default sits below the published
  256), heap pinned so a runner and a laptop agree, one imposter per JVM so its resident corpus
  matches WireMock's, AsyncAPI off, logging at WARN (per #718), and an in-memory store. Nothing runs
  in a container at bench time — the measured process is a native JVM, like WireMock's.

  **One deviation runs the other way and so is handled explicitly.** Microcks defaults
  `mocks.enable-invocation-stats` to *on*, counting and persisting a record for every mock call — the
  direct analogue of WireMock's request journal, which is disabled in its leg, while Rift and
  Mountebank are both measured with recording off. Leaving it on would compare
  Microcks-with-recording against Rift-without, an error that flatters *Rift*. It is therefore off in
  the headline series, together with the CORS policy that adds four `Access-Control-*` headers Rift
  never emits — and both are published anyway in a secondary `microcks-stock` series (stats on, CORS
  on, stock Tomcat pool) so the out-of-the-box number sits beside the tuned one, exactly as
  `wiremock-stock` does for #865.

  Wired into `benchmark-publish.yml` behind `run_microcks` with a pinned `microcks_version`, plus
  `microcks_only` for a standalone Rift-vs-Microcks dispatch that skips the Mountebank, WireMock and
  sweep legs and measures its own Rift reps (~30min rather than ~2h; Rift is the only column that
  must come from the same dispatch, being the ratio's denominator).
  Benchmark-only: no engine, API or configuration change.

- **The Microcks comparison is now on the README, and "Why Is Rift Faster?" explains the actual
  architecture** (issue #900 follow-up). Two changes to how the performance story is told.

  The README carries the Rift-vs-Microcks table beside the Mountebank and WireMock ones. The multiple
  is larger than WireMock's (13.6x-54.6x), which is exactly why the section leads with the context
  rather than the number: Microcks is a spec-driven mocking *and contract testing* platform with a UI,
  a datastore and eight protocols, so stub-serving throughput is not what it was built for, and it
  does **not** pay per candidate stub — stub position costs it 0.6%. Where Microcks is better is
  stated in the same breath.

  `docs/performance/index.md` previously answered "why is Rift faster" almost entirely with the
  implementation stack — native code, no GC, async I/O — and described the matcher as "Stub matching:
  Optimized matching". That undersold the part that actually produces the flat curve. It now documents
  the real design: a two-stage matcher whose Stage-1 prefilter is the **Lucent bit-vector technique
  from packet classification**, six independent dimensions intersected as dense bitsets over
  declaration-ordered stub ids (so ascending iteration *is* first-match-wins order, making the
  optimization semantics-preserving by construction), the over-approximation soundness rule that
  keeps it safe, the data structure behind each dimension (fixed method slots, a folded-path hash map,
  one Aho-Corasick automaton for path literals, one multi-pattern automaton for path regexes, a
  structural body hash, a quamina field automaton), and the cheapest-first fold that short-circuits on
  an empty candidate set. Plus a "what this does not buy you" section, since an imposter that indexes
  on nothing falls back to the scan.

  The framing is that the two **compound**, rather than one explaining everything: the runtime is a
  large and real part of the answer, but it is the half that always gets said, and the architecture —
  which is what governs whether the curve stays flat — is the half that did not. Microcks makes the
  distinction visible: it is indexed too, so it is also flat by stub position, and the gap against it
  is mostly per-request cost rather than scaling.

- **Published the measured comparison — `docs/comparisons/microcks.md`** (issue #900). AMD EPYC 7763,
  16 vCPU, 256 connections, median of 3 reps (spread ≤3.3% Microcks / ≤2.7% Rift). Rift is
  **13.6x–54.6x** Microcks on the HTTP matching path, with a p99 of ~2.4 ms against 75–250 ms.

  The result worth reading is the *mechanism*, not the multiple. Over the trivial-stub → 310-stub
  interval Microcks loses **60%** and Rift **3%**, so the flat-under-stub-growth claim does
  generalise — but Microcks' three API points sit within **0.6%** of each other, meaning stub
  *position* costs it nothing. WireMock loses 69% on that same within-corpus interval. So Microcks
  does **not** pay per candidate the way Mountebank and WireMock do, and the page says so: against
  Microcks the advantage is absolute throughput and tail latency, not scan behaviour. The page also
  states what the data does *not* support — including that the 60% mixes corpus size with payload,
  and that the cited WireMock column came from a different physical CPU in the same runner pool, so
  each column is sound read downwards but the cross-column absolutes are not.

  Also records that turning Microcks' invocation-stats and CORS defaults off — the fairness change
  above — was worth **nothing measurable** (−4% to +2%, scattered both ways), which is published
  rather than dropped now that it is no longer a dramatic number.

- **Serve options are now feature-detectable — `serveOptions` on `rift_build_info` and `GET /config`**
  (issue #877). `ServeOptions` fields have no symbol for an SDK to probe, so the "additive symbols are
  discovered by presence" convention `rift_abi_version` documents could not reach them: an SDK sending
  a new option to an older engine got a normal success and an option that silently did nothing. For
  `requireAdminAuth` (#863) that silence was *fail-open*.

  Both surfaces now publish the accepted keys, from one shared constant. **Absence of the key is the
  signal**: an engine older than 0.17.0 reports no `serveOptions` at all, so an SDK reading it knows to
  treat every option as unsupported. That is what makes this work against already-released engines —
  detection by provoking an error cannot, because the engine doing the ignoring is the old one.
  `serveOptions` is deliberately separate from `features`, which lists compiled cargo features.

- **`--intercept-auth` — require `Proxy-Authorization` on the TLS intercept proxy** (issue #878).
  The intercept listener took its bind host from the admin host (default `0.0.0.0`) and had no
  authentication of any kind, so `--require-admin-auth --api-key … --intercept-port 8888` gave an
  authenticated admin plane beside an open MITM proxy. `--intercept-auth user:pass`
  (`RIFT_INTERCEPT_AUTH`, the config block's `auth`, `POST /intercept`'s `auth`, and
  `rift_start_intercept`'s `auth`) requires `Proxy-Authorization: Basic …` on every `CONNECT`;
  anything else is `407` **before** the TLS handshake, so an unauthenticated caller never causes a
  leaf certificate to be minted.

  It is a separate credential from `--api-key` deliberately: `Proxy-Authorization` is hop-by-hop and
  consumed by the proxy, while `Authorization` is end-to-end and would be forwarded to every
  intercepted origin.

  `--require-admin-auth` now also covers this listener, at every door on the standalone binary — the
  flag, the config block, and a listener started at runtime over `POST /intercept`, which answers
  `403` rather than binding an exposed keyless one. (Checking only at boot would have left the
  runtime door open, which is the same hole one layer along.) Embedders using the C-ABI get the
  warning but not the refusal, since the policy travels on the process's `InterceptControl`.
  `--intercept-auth` without `--intercept-port` is now a startup error too — a credential guarding
  nothing reads as protection while providing none.

- **`--require-admin-auth` — opt in to refusing a keyless off-host admin plane** (issue #863).
  `--host` defaults to `0.0.0.0`, so a bare keyless `rift` already serves the full admin API — which
  can create imposters and drive the TLS intercept proxy — on every interface with no
  authentication. Rift now says so at startup (see *Changed*), and `--require-admin-auth`
  (`RIFT_REQUIRE_ADMIN_AUTH`, rcfile `requireAdminAuth`) turns that warning into a startup failure
  for fleets that want fail-closed.

  The flag gates on *authentication*, not on the address: a real `--api-key` satisfies it on any
  bind, and loopback (`127.0.0.0/8`, `::1`) satisfies it with no key. `0.0.0.0` and `::` are
  unspecified addresses — not loopback — so they are flagged, as is any specific off-host interface.
  The check runs before anything binds, so a refusal never orphans a listener.

  The same rule applies at all three doors onto the admin plane, so an embedded host inherits it
  rather than reimplementing it: the C-ABI takes `"requireAdminAuth": true` in `rift_serve_admin`'s
  options (an optional field — omitting it is the previous behaviour exactly, so existing SDKs are
  unaffected), and `AdminApiServer::with_require_admin_auth(true)` is the in-process spelling.

- **`AdminAuthorizer` — pluggable per-request admin-API authorization** (issue #854). The
  `--api-key` gate grants *access*, not an identity, so an embedder with its own identity system
  had to reverse-proxy the admin API and re-parse routes to decide anything.
  `ServerBuilder::admin_authorizer` installs a hook that is consulted **after** authentication and
  **after** the route is parsed, receiving a stable action string, the port, the space and the
  already-extracted path params. Install nothing and nothing changes.

  Authentication still runs first and unconditionally, so an unauthenticated request answers `401`
  whatever the path — unknown paths never become a route-existence oracle. A `Deny` on an
  authenticated request is a `403`. Requests may carry an `x-rift-scope` header, passed through
  verbatim as the authorizer's `scope`; it is caller-asserted and must be cross-checked against the
  credential rather than trusted as identity. See `docs/embedding/spi.md`.

- **`EventContext` on `ImposterEventListener` — change events now say *who*, not just *what***
  (issue #855). Audit logging was a listed motivation for the change-event seam (#316), but an
  event named the change and not the actor, so anyone building an audit trail had to correlate
  events against request logs out of band — guesswork under concurrency. `on_event` now receives an
  `EventContext` carrying `principal`, populated from `AuthzDecision::Allow { principal }` when an
  `AdminAuthorizer` (#854) is installed.

  **Breaking for embedders who implement `ImposterEventListener`:** the trait method gains a second
  parameter, so existing implementations need `fn on_event(&self, event: &ImposterEvent, ctx:
  &EventContext)`. Add `_ctx` and ignore it to restore the previous behaviour exactly. The
  `ImposterEvent` **enum is deliberately untouched** — attribution rides on the listener signature
  precisely so that every downstream `match` over the enum keeps compiling. `EventContext` itself is
  `#[non_exhaustive]` so that adding a second attribution field later is not a third break; build
  one in your own tests with `EventContext::default()` and assign the fields you need.

  `principal` is `None` whenever nobody can honestly be named — no authorizer installed, an
  authorizer that allowed without identifying anyone, or a change with no request behind it (the
  startup config read, or an embedder driving `ImposterManager` directly). It is never guessed.
  Two stated bounds: `AllDeleted` carries no port, so a fleet-wide delete records the actor but no
  per-resource target; and the principal is scoped to the admin request task, so a mutation driven
  from your own `tokio::spawn`ed task reports `None`. The admin SSE bus (`/events`) is **not**
  attributed — only the in-process listener is. See `docs/embedding/spi.md`.

- **Admin route classification is now public — `admin_api::authz::{classify, AuthzTarget,
  SCOPE_HEADER}`** (issue #887). The `AdminAuthorizer` hook (#854) is only usable when upstream
  parses your routes, so an embedder that terminates some admin routes itself and proxies the rest —
  a shape `ServerBuilder`/`RunningServer` already invite — had to assemble the
  action/port/space/params tuple by hand. That means a second route parser, and this codebase has
  already shipped the bug that follows: a classifier that filtered empty path segments (hyper does
  not normalise `//`) saw a different route from the one dispatched, so
  `PUT /imposters/:port/scenarios//state` mutated a scenario it had never classified.

  `classify` is the same pure `(method, path) -> Option<AuthzTarget>` upstream calls, sharing the
  router's own parser; `SCOPE_HEADER` replaces a copied `"x-rift-scope"` literal. `AuthzTarget` is
  `#[non_exhaustive]` for the same reason `EventContext` is — you only ever read one back from
  `classify`, so the next piece of route metadata worth handing an authorizer must not be a second
  break to the same seam. Export only — no behaviour change, and nothing changes for an embedder
  whose requests flow through upstream's request loop. See `docs/embedding/spi.md`.

- **The request journal now records *why* each request matched or did not** (issue #909). A
  `matchOutcome` is captured at request time alongside each entry: for a miss, the candidate stubs
  actually evaluated and the reason each was rejected (`failedPredicate` with the failing
  predicate's index, `skippedScenarioState`, …); for a hit, the winning `stubIndex`/`stubId` plus
  any candidates visited before it. `tried` is capped at 25 with `triedOmitted` counting the
  remainder rather than truncating silently. The field is optional and `skip_serializing_if`, so an
  entry without an outcome serializes byte-identically to before and every pre-upgrade entry stays
  valid. This answers "why did this request 404?" from recorded traffic, which the journal could
  not previously do — `X-Rift-Debug` evaluates a hypothetical match rather than reporting a real
  one.

- **`ImposterManager::with_serve_unbound(bool)` — register an imposter whose port bind failed**
  (issue #903), **default off**. For an embedder replicating one config set across many nodes, a
  squatted port on a single node meant no port-map entry at all, so that node answered `404` for an
  imposter the rest of the fleet was serving — even though nothing on the in-process request path
  needs the listener. With the flag on, an **apply-path** create whose **explicit-port** bind fails
  with a socket-level `BindError` constructs the imposter and claims the port without a listener;
  the port is reported under `ApplyReport::failed` and never `created`, so existing degraded-state
  tracking keeps working. `create_imposter` stays all-or-nothing regardless of the flag.

- **Language SDK documentation — `docs/sdk/`** (issue #462). A landing page per official SDK
  (Java, Scala 3, Node/TypeScript, Go) with install snippets and hello-worlds, plus the transport
  matrix and the SDK-to-engine version-compatibility table. Scala previously had no page on the
  docs site at all. A scheduled cross-SDK matrix now replays each SDK's conformance lane against
  the newest engine release, so compatibility drift surfaces here rather than in a user's build.

### Changed

- **An unknown key in the C-ABI serve-options JSON is now a hard error** (issue #877). `ServeOptions`
  gained `deny_unknown_fields`, so `rift_serve_admin` answers `NULL` with the offending key named in
  `rift_last_error` instead of silently dropping it and returning success. **If you pass extra keys
  today** — a forward-compatibility habit, or a serializer emitting nulls for unknown members — that
  call now fails; send only the keys `rift_build_info().serveOptions` advertises.

  This catches typos going forward; it is **not** the feature-detection mechanism, and cannot be. An
  engine released before this change still silently ignores unknown keys, so an SDK must read the
  capability list rather than infer support from the absence of an error.

- **`--ip-whitelist` now says out loud that it does nothing** (issue #879). The flag was declared and
  read nowhere — it has **never** applied IP filtering in any release — while four places said it
  worked: the CLI reference table, a "Restrict access" example promising CIDR syntax that was never
  implemented, the Node getting-started page, and the Mountebank compatibility matrix, which marked
  it ✅ Complete. **If you believed you had IP filtering from this flag, you did not**; add it at the
  network layer.

  It stays accepted (removing it would break Mountebank drop-in compatibility for anyone passing it)
  and now logs a warning naming what to use instead, joining `--formatter` and `--protofile` in the
  accepted-but-inert group. Implementing it was considered and rejected: `COMPATIBILITY_COVERAGE.md`
  already recorded "use Kubernetes NetworkPolicy instead", and behind a proxy or container NAT this
  process sees the hop rather than the client — so an ACL here would admit everyone unless it trusted
  `X-Forwarded-For`, which is a vulnerability rather than a feature. A silently-inert security flag
  is worse than an absent one; the docs are corrected to match.

- **`GET /config` stops reporting hardcoded literals for `port` and `localOnly`** (issue #879). It
  answered questions about the running configuration with fixed values: `port` was always `2525`
  even under `--port 3000` (or the ephemeral `:0` embedders use), and `localOnly` was always `false`.
  `port` is now the port actually bound, and `localOnly` reports whether `--local-only` was supplied.

  `localOnly` deliberately reflects **the flag, not the admin plane's bind address**. Deriving it
  from the bound address reads as more truthful and is worse: `--host 127.0.0.1` narrows only the
  admin plane while `/metrics` and every imposter port stay on `0.0.0.0`, so a bind-derived `true`
  would tell an operator nothing is reachable off-host while two listener families are. The old
  literal understated; that would overstate, which is the direction that gets someone hurt. It also
  keeps the field meaning what Mountebank's `/config` means. `ipWhitelist` still reports `["*"]`,
  which is accurate: nothing is filtered.

- **`--local-only` now restricts the metrics listener too** (issue #880). The metrics server
  hardcoded `0.0.0.0`, so a flag documented as "only accept connections from localhost" narrowed the
  admin plane while leaving `/metrics` reachable on every interface. It now binds `127.0.0.1` under
  `--local-only`. **If you scrape `/metrics` from another host while passing `--local-only`**, that
  scrape now fails — drop the flag, or bind the admin plane with `--host 127.0.0.1` instead, which
  leaves metrics where it was. `--host` on its own still does not move the metrics listener.

- **Startup now states the admin API's authentication posture either way** (issue #863). The
  `Admin API authentication enabled (--apikey)` line only ever fired when a key *was* set, so the
  riskier configuration was the silent one. An unauthenticated admin plane now logs that it is
  unauthenticated, and one bound to a non-loopback address with no key additionally logs a warning
  naming the address and every remedy (`--api-key`, `--local-only`, `--host 127.0.0.1`, and
  `--require-admin-auth` to make it fatal).

  This is a **warning, not a refusal**: `--host 0.0.0.0` is the documented default and containers
  require it — binding loopback inside Docker makes the published port unreachable — so refusing
  would break the no-argument invocation, every keyless quickstart and every CI sandbox. Nothing
  that started before starts differently now; opt in with `--require-admin-auth` if you want the
  hard failure. Log-scraping CI that asserts on exact startup output may need updating.

- **The Redis flow store moved to its own opt-in crate, `rift-store-redis`** (issue #853).
  `rift-mock-core` now carries **no `redis`/`r2d2` dependency under any feature combination**, so
  anyone embedding the engine — including `rift-ffi` and downstream SDKs — stops pulling a Redis
  client and connection pool they may never use. The store reattaches through a new
  `FlowStoreBackendFactory` seam, which adds a `_rift.flowState.backend` name and, unlike
  `FlowStoreProvider`, has an error channel so a misconfigured backend fails imposter creation
  instead of silently declining.

  **This is behaviour-neutral for users.** The `rift` binary, the Docker images and the FFI
  `cdylib`s all keep `redis-backend` on by default, so `_rift.flowState.backend: "redis"` works
  exactly as before, with the same config schema and wire format. What changed is the dependency
  graph and the error text: an unregistered backend now names the ones this build *can* serve
  (`flowState.backend is "redis" but no such backend is registered (available: "inmemory")`), and
  the redis case adds a `--features redis-backend` rebuild hint. `rift-mock-core` lost its
  `redis-backend` feature entirely; the feature name survives on `rift-http-proxy` and `rift-ffi`,
  where it now means "register the Redis backend".

  Embedders assembling an `ImposterManager` by hand and wanting Redis should register it with
  `.with_flow_store_backends(rift_http_proxy::default_flow_store_backends())` — see
  [Embedding → SPI](docs/embedding/spi.md).

### Fixed

- **The published benchmark tables labelled the flagship row with the wrong stub count** (issue #906).
  Every comparison table called the deep-path-match scenario "410 stubs", and the latency table called
  it "last of 500"; `api_stubs()` in the shared fixture produces **310**
  (10 resources × (1 collection + 10 items × 3 verbs)), and has done since before those numbers were
  published. 13 occurrences across `README.md`, `docs/performance/index.md` and
  `docs/comparisons/wiremock.md`, all now 310.

  The measured RPS and latency figures were never in question — only the label. But it overstated the
  corpus by a third on the row that carries Rift's central performance claim, on pages that
  explicitly invite adversarial re-checking, where a reader who reproduces the harness counts 310 and
  concludes the headline was inflated. Found while deriving the stub-count ladder for #900.

- **The README's headline regex figure was stale** — it advertised "up to ~450x on large regex
  predicate sets" while the table three lines below it reported **1,857x** on the same laptop. This
  one *understated* the measured result rather than inflating it, but a summary that disagrees with
  its own table is a correctness problem either way. Now ~1,850x, with the provenance stated (these
  are the conservative laptop figures; the 16-vCPU column is higher).

- **Server-level `flowState.ttlSeconds` below 1 is now rejected** (issue #860). The per-imposter
  path has refused a non-positive TTL at construction since #530, but the server-level
  `flowState` block had no such check: `ttlSeconds: 0` was accepted and then misbehaved late and
  backend-dependently — the in-memory store expired every write instantly, Redis failed on the
  first `SETEX`. A static config error surfaced as a runtime mystery, which is the exact failure
  #530 set out to remove.

  Both paths now share one guard, so they cannot drift on the rule or the message. The error
  surface stays deliberately different: the per-imposter path answers `400`, while the
  server-level path fails startup, which is correct for an embedder configuring the server rather
  than a client creating an imposter. **If you were setting `ttlSeconds: 0` at server level**, it
  was never doing what it looked like — set a real TTL, or omit the key for the default.

- **Reverse-proxy `*.` host routes matched hosts they should not have.** A wildcard route's host
  check was `host.ends_with("example.com")` after stripping `*.`, which has no label boundary: a
  route for `*.example.com` also matched `evilexample.com` and the bare `example.com`. The first is
  the one that matters — an attacker who controls a lookalike domain, or anything that can set the
  `Host` header, reached the upstream that route names. A wildcard now requires a real subdomain:
  at least one non-empty label ending at a literal `.`. Host comparison also became
  case-insensitive, matching RFC 4343 and the intercept-rule matcher, which has always compared
  with `eq_ignore_ascii_case` — the same `Host` could previously get two different verdicts
  depending on which matcher saw it.

- **Every hand-written cross-reference on the docs site 404'd** (issue #898). `docs/_config.yml`
  emitted `features/spaces.html` while all 183 authored links pointed at `features/spaces/` — 156
  of them dead, including the WireMock comparison linked from the README. It stayed invisible
  because just-the-docs builds its navigation from `page.url`, so the theme's own links were fine
  and only human-authored ones broke. Fixed with `permalink: pretty`, plus a CI gate that builds
  the site and resolves every internal link the way GitHub Pages does.

### Security

- **The TLS intercept proxy was reachable off-host with no authentication** (issue #878). Every
  release that shipped `--intercept-port` bound the listener to the admin host — `0.0.0.0` by
  default — with no credential and no way to add one. Anyone who could reach the port could route
  traffic through it and receive certificates forged by Rift's CA, which are trusted wherever that
  CA has been installed; installing it in the system or JVM truststore is the documented way to use
  the feature, so the trusted case is the normal one.

  **If you run `--intercept-port` on anything but loopback**, set `--intercept-auth user:pass` (see
  *Added*), or restrict the bind with `--local-only` / `--host 127.0.0.1`. The default is unchanged
  and still open — turning auth on by default would break every existing intercept user — so this
  needs an explicit action from you. Setting `--require-admin-auth` makes the exposed case a startup
  failure instead.

- **An empty `--api-key` enabled the admin auth gate and then authenticated everyone** (issue #844).
  `Some("")` is `Some`, so the gate switched on; a request with no `Authorization` header degrades
  to `""`, and comparing two empty strings matched. The admin API — which can create imposters and
  drive the TLS intercept proxy — reported as protected while being fully open, on the configuration
  that most looks like it should fail closed.

  A blank key (empty or whitespace) is now refused where it is configured: at CLI startup, before
  anything binds, and in `rift_serve_admin`, which is the boundary every language SDK reaches the
  admin plane through — so this is fixed once for the CLI and all SDKs rather than in four guards
  that can each drift. Rejecting rather than silently downgrading to "no auth" is deliberate: a
  downgrade would leave the operator believing a key is in force. As defence in depth, the key
  comparison itself now fails closed on a blank configured key.

  The realistic trigger was ordinary plumbing — an unset-but-defaulted `MB_APIKEY`, a Helm value
  that renders empty, or an SDK passing `apiKey(getProperty("rift.apikey", ""))`. **If you were
  relying on `--api-key ""` to mean "no authentication", omit the flag instead**; that has always
  been the supported spelling and is unchanged. A key containing spaces is still a valid key and is
  compared byte for byte, untrimmed.

## [0.16.0] - 2026-07-22

### Added

- **Accept-error metrics and a re-announcing outage log** (issue #838). Since #750/#826/#834 the
  accept loops survive accept errors by classifying and retrying — which means a wedged listener
  now stays *bound* while serving nothing, instead of closing its socket and refusing connections.
  That is better to survive but harder to notice: probes hang until their own timeout rather than
  failing fast, and the only local evidence was a single `error!` emitted whenever the outage began.
  Two additions close that gap: `rift_accept_errors_total{listener, class}` and
  `rift_accept_error_outage{listener}` (the gauge to alert on) expose the state through `/metrics`,
  and a sustained outage now re-announces itself in the log roughly every 10 minutes instead of only
  at onset. The reminder cadence is counted in suppressed errors, not wall-clock, so the accept-error
  bookkeeping stays clock-free and unit-testable. The log re-emit and the metrics cover each other:
  metrics are unreachable when the *metrics* listener is the wedged one, and logs rotate away. The
  gauge counts how many loops are wedged rather than tracking whichever wrote last (one label covers
  many loops — one per imposter, and one per accept runtime under per-core fan-out) and is released
  when a loop ends mid-outage, so it can neither under-report nor stick at 1.

- **`test-util` feature: fault-injectable `RunningServer` / `RunningAdminApi` constructors**
  (issue #825). `RunningAdminApi::wait()` has exactly-once error delivery backed by a drop guard
  that reports the accept loop dying however it dies — but the only way to *reach* that `Err` path
  was an in-crate `#[cfg(test)]` helper, so an embedder that propagates a `RunningServer` outcome to
  process exit could not write a regression test for it. `RunningServer::with_admin_accept_task` and
  `RunningAdminApi::with_accept_task` build a handle whose accept loop is an arbitrary future, so a
  downstream test can inject a failure (or a panic) and assert its reaction. Both are gated behind
  the new `test-util` feature and bind no listener — test scaffolding, never a production
  constructor. The in-crate test helper now delegates to the same seam, so what is tested and what
  embedders get cannot drift.

- **`NoMatchInterceptor` — a last-chance hook on the no-match path** (issue #819). There was no seam
  between "no stub matched" and the `defaultForward`/`defaultResponse`/empty-`200` fallthrough:
  `ImposterEventListener` observes config mutations only, and `ResponseDecorator` runs after the
  response exists and can touch just headers. An embedder whose replicated config is momentarily
  behind therefore had no way to wait for it and retry. `ImposterManager::with_no_match_interceptor`
  registers a hook that is consulted **only** on a genuine no-match and may answer `Proceed`
  (fall through unchanged) or `RetryMatch` (re-run matching exactly once; a hit is served as a normal
  match, a second miss falls through). It fires even when a default is configured — under lag the
  right stub may be missing and forwarding would misdirect the request. Registering no interceptor
  leaves behaviour byte-identical on both the serve loop and the `/__rift/` gateway.

- **`rift_http_proxy::bootstrap::save_imposters_async` — a non-panicking async form of `save_imposters`**
  (issue #815). `save_imposters` builds its own tokio runtime and `block_on`s it, so an async
  embedder calling it directly from an async worker thread panics with "Cannot start a runtime from
  within a runtime". The async body is now public as `save_imposters_async`, which awaits instead of
  nesting a runtime — call it from an embedder's own runtime. The blocking `save_imposters` is
  unchanged (it now wraps the async form), so the `save` subcommand and existing sync callers are
  unaffected.

- **`RunningServer::wait(&self)` — await the embedded server without consuming it** (issue #806).
  `join(self)` and `shutdown(self)` both moved the server, so a host could await the server *or*
  await its own shutdown signal, never race them: the arm that won a `select!` against `join` could
  no longer reach `shutdown`. `wait` borrows instead, so the host owns the shutdown policy — it can
  run its own teardown between the signal and the server stopping, and still surface an admin-plane
  failure if the accept loop dies on its own first. `RunningAdminApi::wait(&self)` is the same seam
  one layer down.

  `RunningServer::shutdown` now takes `&self` (it was `self`), which also allows holding the server
  in an `Arc` and stopping it from another task. Method-call syntax is unchanged, so existing
  callers keep compiling. The accept loop's error goes to the first `wait`/`join` caller; later
  calls return `Ok(())`, since `anyhow::Error` is not `Clone`.

- **`rift_http_proxy::bootstrap` — the rcfile/stop/save helpers are now a public seam** (issue #807).
  Issue #317 moved server composition into the library, but three bootstrap concerns stayed private
  in the `rift` binary's `main.rs`: `apply_rcfile_defaults`, `stop_server`, and `save_imposters`. An
  alternative binary built on this crate therefore could not support `--rcfile` or the
  `stop`/`restart`/`save` subcommands without copy-pasting them — forking behaviour meant to stay
  identical across binaries (the "an explicit flag always beats the rcfile" rule is exactly the kind
  of contract that rots when duplicated).

  They are now public, unchanged, with `main.rs` as a thin caller. Two signature adjustments came
  with the move: paths are `&Path` rather than `&PathBuf`, and `save_imposters` takes `(host, port)`
  instead of the whole `Cli` — the only two fields it ever read. `restart` needs no new seam; it is
  `stop_server(pidfile)?` followed by the normal start path.

### Fixed

- **The metrics and proxy listeners no longer die on a transient accept error** (issue #834). #826
  fixed the admin API accept loop but left two siblings propagating any `listener.accept()` failure:
  the `/metrics` listener and `ProxyServer::run`. The metrics case was the quieter of the two — its
  task result is never joined, so a single `ECONNABORTED` killed `/metrics` with one log line and
  scrapes simply stopped. Both now apply the same policy: transient errors retry immediately,
  systemic ones back off (1 ms doubling to a 1 s cap) logging once per outage with a suppressed
  count on recovery, and a genuinely broken listener (`EBADF`/`ENOTSOCK`/`EINVAL`) still terminates
  so the owner can surface it. `is_fatal_listener_error` moved alongside the rest of the machinery
  into `rift_mock_core::proxy`, so all four accept loops now share one implementation and their
  policies cannot drift. The imposter serve loops keep their deliberate never-terminate behaviour —
  a dying imposter loop is recoverable through the still-live admin API.

- **A transient accept error no longer ends the admin API server** (issue #826). `accept_loop`
  propagated any `listener.accept()` failure straight out via `?`, so a single `ECONNABORTED` — or a
  momentary `EMFILE`/`ENFILE` under fd pressure — terminated the admin server. That was survivable
  when the only consumer was the single-node binary, but an embedder that races
  `RunningServer::wait()` turns it into a node leaving the cluster and exiting non-zero, making
  fleet-wide fd pressure a correlated restart storm. The admin listener now applies the same
  classify-and-retry policy the imposter serve loop has had since #750: transient errors retry
  immediately, systemic ones back off (1 ms doubling to a 1 s cap) and log once per outage with a
  suppressed-error count on recovery. The shared machinery moved from `imposter::manager` to
  `proxy::network` and is now public (`rift_mock_core::proxy::{AcceptErrorClass,
  classify_accept_error, AcceptBackoff, AcceptErrorLog}`) so both listeners cannot drift apart.

  Retrying is not unconditional: a *broken listener* (`EBADF`/`ENOTSOCK`/`EINVAL` — the descriptor
  is not a working socket) still ends the loop, so `RunningServer::wait()` keeps reporting a genuinely
  dead admin plane instead of the process lingering with a control plane that can never accept. That
  fatal class is admin-only; the shared classifier stays two-way, because a dying imposter serve loop
  is independently recoverable through the still-live admin API.

- **`rift restart` no longer makes the process SIGTERM itself** (issue #827). `--pidfile` existed as
  two separate clap bindings — a top-level `Option<PathBuf>` and a `pidfile` field on each of `stop`
  and `restart` — and the PID file was written *before* subcommand dispatch. So
  `rift --pidfile p restart` wrote its own PID to `p` and then signalled it (exit 143, no server
  started); `rift restart --pidfile p` stopped the old server but the new one wrote no PID file; and
  `rift --pidfile p save` overwrote a running server's PID with the short-lived save process's.
  `--pidfile` is now a single `global` flag that binds before or after the subcommand, and the PID
  file is written only on the serving path. `restart` also now treats a missing PID file as
  "nothing to stop, start fresh" (new `bootstrap::stop_for_restart`), while bare `stop` keeps its
  hard error. The `stop`/`restart` fallback is `bootstrap::DEFAULT_PIDFILE` (`rift.pid`), applied at
  dispatch — a plain `rift` start still writes no PID file unless asked.

- **`rift stop` refuses a pidfile with a non-positive PID** (issue #822). `stop_server` parsed the
  pidfile's PID without a range check, so a corrupt or crafted pidfile containing `0` or a negative
  number would reach `kill(pid, SIGTERM)` — where `kill(0, …)` signals the caller's entire process
  group and a negative PID broadcasts to a group. `rift stop` could thus SIGTERM itself and still
  report success. A non-positive PID is now rejected up front and the pidfile is left untouched.
  `rift restart` goes through the same path, so it now aborts on a corrupt pidfile instead of
  proceeding — previously it signalled its own process group and never actually restarted cleanly.

- **`rift save` and `rift stop` now fail loudly instead of lying about success** (issue #816).
  `rift save` fetched `GET /imposters` and wrote the response body without checking the status, so
  when the admin API answered `401`/`500` (e.g. a wrong `--apikey`) the error document was written
  verbatim to the savefile and logged as `Saved imposters to <path>` — a savefile that looks valid
  but is an error page. It now checks the status first and writes nothing on a non-2xx response.
  `rift stop` discarded `kill`'s return value, so any parseable pidfile reported success and had its
  pidfile removed even when no signal was delivered; it now distinguishes a stale pidfile (process
  already gone → cleaned up, `Ok`) from a denied or failed signal (error, pidfile kept). Note: both
  subcommands can now exit **non-zero** where they previously always exited `0` — that is the fix;
  scripts relying on the old always-success behavior were being misled.

- **`examples/task-management-api.json` no longer ships two dead stubs.** The document loaded
  cleanly and linted clean, but two of the behaviors it advertised never fired: matching is
  first-match-wins, and the bare `GET /tasks` stub was listed before the `?status=OPEN` one (so the
  filtered response was unreachable), as was `/tasks/task-\d+` before `/tasks/task-999` (so an
  unknown task id answered `200` with a real task instead of the `404`). The stubs are now ordered
  specific-before-general; no engine change was needed. Because `examples/` is what users copy, the
  file was teaching that a query predicate narrows an already-matching path stub, which is not how
  first-match-wins works. A new test drives the shipped example through the real matcher and asserts
  the four served responses, so a future reordering cannot silently kill a stub again. (#805)

- **The backend-error door now serves the standard error envelope.** An unavailable flow-store or
  proxy store — and any matcher failure that is not an injection error — used to answer with only
  its own pre-envelope shape (`{"error":"backendUnavailable","feature":…,"detail":…}`), with no
  `errors` array and no `type`. A client that followed 0.15.0's guidance and switched to reading
  `errors[0].type` got nothing here and silently fell through to its default error mapping. This is
  not an embedder-only path: it is reached from eight scenario handlers and the recorded-requests
  clear on the admin plane, several imposter-handler paths, and the matcher fall-through, so any
  Redis-backed flow-store outage hit it.

  It now serves the envelope with a dedicated `backend unavailable` slug (a generic `unavailable`
  would not tell a backend outage apart from any other 503), carrying `feature` and `detail` inside
  `errors[0]` so the *which backend failed* context stays machine-readable rather than flattened
  into prose. (#800)

  **Deprecation:** the **top-level** `error`/`feature`/`detail` keys are unchanged and still
  served, so nothing breaks — but they are deprecated and will be **removed in 0.17.0** (#801).
  Read `errors[0]` instead. *(Correction, 2026-08-04: the removal missed the 0.17.0 train and
  ships in 0.18.0 — see the `Removed` entry above.)*

## [0.15.0] - 2026-07-21

### Added

- **Every error response now carries a `type` field** — a stable symbolic slug identifying the
  error, on every door that serves the Mountebank `errors` envelope (issue #797):

  ```json
  {"errors":[{"code":"503","type":"imposter disabled","message":"Imposter is disabled"}]}
  ```

  Six of the slugs are Mountebank's own error types, copied verbatim from its `errors.js`
  (`bad data`, `invalid injection`, `resource conflict`, `insufficient access`, `no such resource`,
  `unauthorized`), so a client that already maps Mountebank error types keeps working. The rest name
  doors Mountebank has no equivalent for (`script error`, `script timeout`, `behavior error`,
  `imposter disabled`, `request too large`, `upstream failure`, `timeout`, …).

  **`code` is unchanged on every door** — this release adds a field and rewrites none. `code` stays
  what it has always been: the HTTP status as a string on most doors and a Mountebank slug on five
  (the four `inject` doors plus admin auth), which is precisely the inconsistency that made it
  unusable for branching. It is now documented as legacy; new consumers should read `type`.
  A per-door test asserts both halves — that `type` is the pinned slug *and* that `code` is
  byte-identical to 0.14.0 — so the non-breakage is enforced rather than asserted in prose.

- **Field-level `equals`-on-body predicates are now indexed by an automaton** (quamina), so
  "which of N field-equals-on-body stubs matches this request body" is one automaton pass
  instead of an `O(N)` scan of structural comparisons in the second matching stage. Measured in
  the shipped binary (#779) on stubs that share a path and differ only by a body field, where the
  dimension is what does the discriminating:

  | stubs sharing a path | without | with | Δ |
  |--:|--:|--:|--:|
  | 10 | 452,698 | 440,370 | −2.7% |
  | 100 | 317,912 | 436,007 | **+37.1%** |
  | 1000 | 84,210 | 404,809 | **+380.7%** |

  Without it throughput collapses as such stubs accumulate (453k → 84k); with it, it stays flat
  (440k → 405k). Matching results are unchanged — this is purely a prefilter (any predicate it
  cannot express — arrays, `null`, floats, `caseSensitive`/`keyCaseSensitive`, `except`/selector
  — safely falls through to full evaluation). It complements the `deepEquals`-on-body hash index.
  The capability is behind a default-on `quamina-matching` Cargo feature, droppable for minimal
  or FFI builds via `--no-default-features`; it costs ~0.49 MB of binary size. (#767, #777, #779)

- **Per-worker accept counters + runtime-topology bench support** (part of the RFC-712 gate,
  #746). `rift_accepted_connections_total{worker=…}` counts accepted connections per
  accept-loop slot — under `--runtime per-core` that is the worker index, so SO_REUSEPORT
  4-tuple skew is observable in production rather than inferred. The direct benchmark harness
  gained `--runtime {work-stealing,per-core}` with a topology self-report probe (a per-core
  request on macOS aborts instead of benching the fallback under a wrong label) and
  suffix-composed artefacts alongside `--allocator`.

- **Per-core topology now serves imposter traffic (experimental, RFC-712).** Under
  `--runtime per-core[=N]` every imposter port binds one SO_REUSEPORT listener per worker
  runtime and each accept loop runs pinned to its worker; the kernel spreads connections by
  4-tuple hash. All listeners for a port share one imposter, one connection tracker, one
  shutdown broadcast, and one backpressure semaphore — so delete/drain semantics and the
  global `RIFT_MAX_CONNECTIONS` cap are identical in both topologies, and creates are
  all-or-nothing (a port is never half-bound). Embedders get the same seam via
  `ServerBuilder::accept_runtimes` / `ImposterManager::with_accept_runtimes`. The default
  work-stealing topology is unchanged. (#745)

- **Opt-in per-core runtime topology (experimental, RFC-712).** `--runtime per-core[=N]` (or
  `RIFT_RUNTIME`) boots N single-threaded worker runtimes behind per-worker command channels,
  with the control plane (admin API, metrics, mutations) on a small multi-thread runtime, and
  `--runtime-affinity` optionally pins workers to cores. In this release the workers are
  topology plumbing only — imposter listener fan-out lands in a follow-up — and the default
  work-stealing runtime is completely unchanged. Linux-first by design: macOS falls back to
  work-stealing with a warning (its SO_REUSEPORT does not hash-balance accepts), Windows
  rejects the flag. The binary logs `Runtime topology: <mode>` at startup. (#744)

- **Opt-in `jemalloc` allocator feature for the server binary** (allocator bake-off, part of
  #717). `cargo build --release --no-default-features --features redis-backend,javascript,jemalloc`
  builds `rift-http-proxy` with tikv-jemallocator instead of the default mimalloc; when both
  allocator features are enabled (e.g. `--all-features`), mimalloc takes precedence. The binary
  logs `Global allocator: <name>` at startup, and the direct benchmark harness gained
  `--allocator {mimalloc,jemalloc,system}` — per-allocator builds, RSS sampling
  (`rss_mb_peak`/`rss_mb_end`), and suffixed result artefacts for three-way comparison. The
  default allocator is unchanged; any switch is gated on #717's pre-registered decision rule.

- **HTTP connection-builder tuning knobs and optional accept-side connection backpressure**
  (env-tunable, applied to the imposter, proxy, admin-API, and metrics listeners). The hyper
  connection builders previously ran on defaults: a ~400 KB per-connection buffer and no
  header-read timeout. `RIFT_HTTP_MAX_BUF` (default 64 KB) now caps the per-connection buffer —
  bounding memory at high connection counts without affecting normal small mock requests — and
  `RIFT_HTTP_HEADER_TIMEOUT` (default 30 s) sets an explicit header-read timeout so a
  slow-header (slowloris) client can no longer hold a connection open indefinitely. Both are
  conservative defense-in-depth tightenings, on by default. `RIFT_MAX_CONNECTIONS` (default
  unlimited — today's behavior) optionally bounds concurrently-served connections with a
  per-listener semaphore acquired *before* accept, so overload is absorbed by the kernel backlog
  rather than collapsing into unbounded queueing; it never RST-storms clients.

- **The `match=` filter grammar on recorded traffic gains `method=` and `path=` exact-equality
  clauses.** Alongside `header:<Name>=<Value>` and `flow_id=<Value>`, `GET`/`DELETE
  /imposters/{port}/savedRequests` and the SSE streams (`GET /events`,
  `GET /imposters/{port}/savedRequests/stream`) now accept `match=method=<Verb>` (case-sensitive)
  and `match=path=<Path>` (the bare path; the query string is not compared). Clauses AND together
  and compose with `since=`. This unblocks downstream SDKs filtering a cursor tail server-side by
  method/path (rift-java#148, rift-scala#37). The grammar stays closed and exact — query-param and
  body predicates remain out of scope. **Contract note:** the `400` body for an unknown clause now
  enumerates the new forms (`unsupported match clause '…' (expected header:<Name>=<Value>,
  flow_id=<Value>, method=<Verb> or path=<Path>)`). Older engines still fail closed with a clear
  `400` on the new clauses, so SDKs gate on a minimum engine version rather than sniffing.

### Changed

- **TLS session resumption is now configured explicitly on every serving listener**, including the
  intercept listener. Rift previously relied on rustls' defaults; it now installs a session cache
  and a ring-based ticketer with roughly six-hourly key rotation. Clients that support resumption
  skip a full handshake on reconnect — a visible latency win for HTTPS imposters under short-lived
  connections — and resumption remains transparent to clients that do not. No configuration
  surface: this is on by default with no way to opt out (#725).

- **`deepEquals`-on-body matching is now indexed by a structural body hash** instead of being
  compared stub-by-stub. For the classic contract-test workload — hundreds of stubs on one
  path/method, each asserting one exact JSON body — selecting the matching stub drops from an
  `O(stubs × body)` scan of structural comparisons to a single `O(body)` hash probe. Matching
  results are unchanged; this is purely a prefilter. The index applies to default-mode `deepEquals`
  whose `body` is a JSON object or array; `caseSensitive`/`keyCaseSensitive`, a `jsonpath`/`xpath`
  selector, an `except`, a scalar `body`, or an expected body containing a string that is itself
  JSON all fall back to the existing full comparison (correctness is never affected, only pruning).

- **The body-field matching automaton is now skipped when it cannot tell two stubs apart.** It is
  built per stub-snapshot only if some request could reach two field-`equals`-on-body stubs at once
  (their path *and* method sets intersect). On the very common shape where every stub owns a
  distinct path, the path dimension has already narrowed to one stub before the body is read, so the
  automaton was costing a flat ~6.5% throughput to re-derive a known answer. Matching results are
  unchanged either way — it is a pure over-approximating prefilter, and Stage-2 still decides.
  (#792)

### Fixed

- **Recording-path throughput collapse once the journal hit its 10,000-entry cap.** A full
  journal evicts on every recorded request, and the per-eviction warning emitted one log line
  per request (87k+ lines/sec under load), serializing the whole recording path on the tracing
  subscriber's writer lock — measured at −29% to −55% RPS versus recording-off, and flat
  (non-scaling) throughput from 10 to 200 connections. The cap warning now fires once per
  fill-up (re-armed by deliberate deletions: `DELETE .../requests`, scoped clears, retention),
  and recording overhead drops to ~2% of throughput at saturation. Cap and eviction semantics
  (10k entries, oldest-first, cursor truncation) are unchanged. (#718)

- **The quamina body-field dimension never reached the `rift` binary or the C-ABI.** It was
  default-on for `rift-mock-core`, but `rift-http-proxy` and `rift-ffi` take that crate with
  `default-features = false` and did not forward the feature — so the `#[cfg(not(...))]` no-op
  branch is what shipped, and every body predicate fell through to a full Stage-2 scan in the
  binary and in the C-ABI used by all four SDKs. CI stayed green throughout because the dimension's
  tests run inside `rift-mock-core`, the one crate where it *was* enabled. Both crates now forward
  it, and `scripts/verify-feature-propagation.sh` gates the invariant in CI: every default feature
  of `rift-mock-core` must be forwarded by, and default-on in, every crate that takes it with
  `default-features = false`. Matching **results** were never affected — the dimension is a pure
  prefilter — so this is a throughput fix, not a correctness one. The end-to-end win was
  subsequently measured in the shipped binary and is quoted under *Added* above (#779). (#777)

- **An imposter with a numeric or boolean header value was rejected with a `400`.** Mountebank
  tolerates non-string scalar header values — its own recorders routinely emit
  `"Content-Length": 124` and `"X-Flag": true` — and coerces them to their string form. Rift
  accepted neither, so a recorded Mountebank imposter replayed against Rift failed to load at all,
  with the whole document rejected rather than the one field. Numbers and booleans are now accepted
  and coerced to their string form, singly and inside multi-value arrays; `null`, objects, and
  nested arrays are still rejected (issue #754).

- **A systemic accept-loop failure could flood the log at the rate of the failure itself.** Every
  `accept()` error was logged at warn level, so a persistent condition — a process-wide fd
  exhaustion, for instance — produced one line per failed accept, drowning the log precisely when it
  was most needed and burning CPU on the write. Transient, per-connection errors
  (`ECONNABORTED`/`EINTR`/`ECONNRESET`) are now `debug!` — they are normal and the loop simply
  continues. A systemic error logs **once** on entry and once on recovery, reporting how many
  occurrences were suppressed in between, and the loop backs off exponentially (1 ms → 1 s) instead
  of spinning. No change to which connections are served (#768).

- **A stub whose configured `Content-Type` used a nonstandard casing (e.g. `CONTENT-TYPE`) with a
  JSON (non-string) body emitted two `Content-Type` headers.** The default-injection gate only
  checked the two literal casings `content-type` and `Content-Type`, so any other casing failed the
  check and Rift appended its own `Content-Type: application/json` alongside the configured header.
  The check is now case-insensitive (matching Mountebank, whose header handling is case-insensitive),
  so such stubs emit a single, configured `Content-Type`. Only stubs combining a nonstandard-cased
  `Content-Type` header with a JSON body were affected (issue #723).

- **A path-anchored stub could silently stop matching when its anchor contained non-ASCII text.**
  The Stage-1 path prefilter folded case with Unicode `to_lowercase`, while predicate evaluation
  folds with ASCII (`eq_ignore_ascii_case`). Unicode folding is length-changing and
  context-sensitive, so for `startsWith`/`contains` anchors the two disagreed: a stub with
  `startsWith: {"path": "/ΟΣ"}` was pruned from the candidate set for a request to `/ΟΣΑ` — which
  evaluation *would* have matched — and the request fell through to a later stub or to no match at
  all. The prefilter now folds exactly as the evaluator does, so the index and evaluation can no
  longer diverge. Only stubs whose path anchor contained non-ASCII characters were affected.

- **A request whose body fails mid-read now answers `400`, not `413`, and is no longer silent.** The
  imposter body reader funneled the size-cap breach and a genuine transport failure — a connection
  reset, a truncated chunked body — through one error arm that always answered `413` "Request body
  exceeds maximum size" and logged nothing. A dropped connection was reported to the client as a
  payload-size problem, with no server-side trace to correlate. The two are now distinguished: the
  cap breach is still `413` byte-identical, while a read failure is a `400` "Failed to read request
  body" (the client's transmission, not a server fault) and its cause is logged. Mirrors the
  admin-plane body reader (issue #546), which already drew this line.

- **The last imposter error doors that served plain text now serve the standard JSON envelope.** Nine
  doors — a debug-matching task panic and its timeout, plus the seven "Response build error"
  fallbacks that fire when a stub/inject/script/upstream header value is one the HTTP layer rejects —
  answered a bare string instead of the `{"errors":[{"code","message"}]}` envelope every other door
  uses (issues #682/#686/#687). They now serve the envelope with `Content-Type: application/json`,
  finishing that unification. **The debug-matching timeout also changes status from `500` to `504`**
  and gains the `x-rift-script-timeout` marker: it is a miss of the same `_rift.scriptEngine.timeoutMs`
  budget every other script deadline maps to `504` (issues #476/#499), so `500` contradicted that
  contract. Two doors stay plain text by design — the `Unknown fault` config diagnostic and the
  minimal internal-error last resort — since neither answers the envelope's audience.

## [0.14.0] - 2026-07-16

### Added

- **A `-static` image flavor: the same rift, on `FROM scratch`.** Published alongside the existing
  tags as `zainalpour/rift-proxy:<version>-static` and `:latest-static`, built from the musl release
  binaries the release workflow already produced. It contains the rift binary, a CA bundle and a
  passwd entry — nothing else. No package manager ever runs in it, so an image scanner finds no OS
  packages to report, which is the point: teams running rift in ephemeral test environments were
  patching a Debian userland that rift never uses. This is possible because rift's TLS is pure
  rustls pinned to `ring` with no OpenSSL anywhere, so the musl binaries are genuinely static. Two
  differences from the default flavor, both documented: there is no shell (use exec-form commands),
  and the musl builds omit the mimalloc allocator. Scripting and the Redis backend are present in
  both, and HTTPS upstream proxying works in both — the CA bundle is copied in.
- **`rift healthcheck`** — probes the admin API's `/health` and exits 0/1, reading `--host`/`--port`
  (so `MB_HOST`/`MB_PORT`) exactly as the server does. It exists so an image needs no shell and no
  curl to report its own health; `--url` probes something else, `--timeout` bounds it.
- **Published images now carry an SBOM and max-mode provenance, and are signed with cosign keyless.**
  The signing identity is the release workflow itself, so there is no key to distribute; `cosign
  verify` is documented under Deployment → Docker. Enterprise image-curation pipelines check exactly
  these, and an unattested image is what gets rejected at their gate.
- **The intercept listener and its rules can be declared in `--configfile`.** Imposters were
  declarative but intercept rules were not: they could only be installed at runtime over
  `POST /intercept/rules`, so every containerized intercept deployment needed a second "bootstrap"
  container to `curl` the admin API after boot. That sidecar exits `0` once it has posted the rule,
  which Kubernetes' `restartPolicy: Always` treats as a crash — the usual workaround is keeping a
  whole pod alive with `sleep` — and because `depends_on` ordering can't be gated on it, the system
  under test could start *before* the rule existed and hit the unmatched-host default. A config file
  may now carry an optional top-level `intercept` block (`{host?, port?, ca?, rules[]}`) alongside
  its `imposters`, so one declarative file brings up the listener with its rules already installed:
  `rift --configfile config.json`, no admin call and no sidecar. The rules are seeded *before* the
  listener binds, so there is no window in which it accepts traffic without them. The block reuses
  the `POST /intercept` body shape and the existing rule schema verbatim; `POST /intercept` and the
  FFI `rift_start_intercept` gain the same optional `rules` array, so any surface can start-and-seed
  in one call. Optional and additive: a config without the block, and any existing payload without
  `rules`, behave exactly as before. Supplying the block together with `--intercept-*` flags is a
  startup error rather than a silent precedence guess, and a rule using an `inject` predicate
  requires `--allowInjection` just as a config-file imposter's scripting surface does. The block is
  read from the `{"imposters": [...]}` wrapper form; writing one into a single-imposter document is
  a startup error naming the fix, never a block that silently does nothing. `POST /admin/reload`
  continues to apply imposters only, and now returns a `warnings` entry (and logs one) when the
  reloaded file carries an `intercept` block, so an edit to it never looks applied when it wasn't.

### Changed

- **The compiled-regex cache does lock-free reads and no longer flushes wholesale on overflow.** It
  was a `RwLock<HashMap>` taking a shared read lock on every cache hit — a lock on the matching hot
  path, per regex predicate per request — and on reaching its 1024-entry ceiling it `clear()`ed the
  entire cache, so a workload cycling just over the cap recompiled everything repeatedly. It is now
  a lock-free `papaya` map (hits are a wait-free guarded lookup, no lock) that evicts a bounded
  batch (~a quarter of the cap) on overflow instead of clearing, so the bulk of the working set
  stays hot across the boundary. Compile semantics and keying are unchanged.

- **The imposter port registry is now lock-free on every request-serving lookup.** It was a
  `RwLock<HashMap<u16, Arc<Imposter>>>`; the admin gateway (`/__rift/:port/...`) and embedded
  per-request dispatch resolved a port through that read lock on the hot path. Because the port
  keyspace is `u16`, it is now a fixed 65536-slot `ArcSwapOption` table (one slot per possible port,
  ~512 KB) — a lookup is a single wait-free atomic load, no hashing and no lock. Mutations
  (create/delete) are serialized by a small mutation mutex that preserves the previous
  check-then-insert duplicate-port semantics exactly. Admin listings (`GET /imposters`, metrics) now
  enumerate ports in deterministic ascending order (previously arbitrary hash order). No admin API
  shape changed.

- **XPath/JSONPath selectors are compiled once and the XML DOM is parsed once per request, not
  per predicate per stub.** Rift's slowest scenario was XPath, because every XPath predicate
  evaluation re-parsed the whole request body into a DOM and recompiled the XPath expression — so N
  XPath stubs sharing a path cost N DOM parses + N compilations per request; JSONPath likewise
  re-parsed both the body and the selector each time. Now the request body's XML DOM is parsed at
  most once per request and shared across every stub/predicate that evaluates it; compiled XPath
  expressions are cached per thread (the `sxd` XPath type is not shareable across threads) and
  compiled JSONPath selectors in a process-wide bounded cache; and JSONPath predicate matching
  reuses the request body already parsed once for `deepEquals` (#290). Matching semantics are
  unchanged — the same engines against cached artifacts. The parse-/compile-once guarantees are
  asserted directly by test counters.

- **Path `startsWith`/`contains`/`endsWith` stubs are matched in a single Aho-Corasick pass, and
  `endsWith` is now indexed at all.** The Stage-1 prefilter previously walked a linear bucket per
  distinct prefix/substring literal, so the prefilter's own cost grew with the number of literal
  stubs even when one matched; `endsWith` was never indexed and every such stub was evaluated in
  full. All three literal kinds on `path` are now compiled into two multi-pattern automata (one per
  case class), and one overlapping pass answers which literals match — `startsWith`/`endsWith` are
  distinguished by match position, so no separate automata are needed. On a corpus of
  `startsWith`-anchored stubs matching the last, per-request matching went from ~1.69 µs to ~197 ns
  at 1000 stubs (~8.5x); exact-path matching is unchanged. Matching *semantics* are unchanged: the
  index only ever over-approximates and full predicate evaluation remains the single source of
  truth. A pattern set the automaton build rejects falls back to full evaluation and warns.

- **Path-regex stubs are matched in a single pass, instead of one regex execution per stub.** A
  `matches` predicate on `path` was previously invisible to the Stage-1 prefilter, so every regex
  stub was a candidate for every request and each ran its own compiled regex — the cost grew
  linearly with the number of regex stubs. Those patterns are now compiled into two multi-pattern
  automata (one per case class), and one pass over the request path answers which of them match.
  On a corpus of regex-anchored stubs matching the last, per-request matching went from ~13.0 µs to
  ~211 ns at 100 stubs (~62x) and from ~211 µs to ~487 ns at 1000 stubs (~433x) — the cost is now
  effectively flat in regex-stub count rather than linear. Matching *semantics* are unchanged: the
  index only ever over-approximates and full predicate evaluation remains the single source of
  truth. Patterns the multi-pattern build rejects (an oversized or unparseable pattern) simply keep
  the previous per-stub behaviour, and say so in a `warn` naming the stub.

- **Stub matching prunes candidates on request *method*, not just path.** The Stage-1 prefilter is
  now a multi-dimensional candidate-bitset index (the Lucent Bit Vector technique from packet
  classification): each dimension answers which stubs a request attribute cannot rule out, and the
  per-dimension bitsets are intersected. A `POST`-anchored stub is therefore no longer a candidate
  for every `GET`. On a 1000-stub corpus sharing one path and partitioned 6 ways by method,
  matching went from ~33.4 µs to ~12.9 µs per request (~2.6x). Matching *semantics* are unchanged:
  the index only ever over-approximates, and full predicate evaluation remains the single source of
  truth (a randomized differential test asserts the indexed path returns exactly what an
  exhaustive linear scan does).

- **`Imposter::stubs` is no longer a public field.** It and the internal `stub_index` were merged
  into one atomically-swapped snapshot so the match hot path takes a single wait-free load and a
  torn (stubs *N*, index *N+1*) read is unrepresentable. The stub-reading API is unchanged —
  `get_stubs`, `get_stub`, `get_stub_by_id`, `stub_count` and the admin/FFI surfaces all behave
  exactly as before; only direct field access by an embedding Rust consumer is affected.

- **Every image base is now digest-pinned** (`image:tag@sha256:...`), with Dependabot owning the
  bumps. `rustlang/rust:nightly` floats daily, so builds of the same commit were not reproducible.

### Fixed

- **Two requests differing only in their query string no longer share one cached script decision.**
  The decision-cache key was built from `Uri::path()`, which excludes the query — but scripts read
  the query as `ctx.request.query`. So `?scenario=timeout` and `?scenario=none`, identical in every
  other respect, produced the same key, and the second request was served **the first one's fault
  decision**: silently, for up to the cache TTL. Query-driven scenarios are an ordinary way to drive
  a fault-injection proxy, and this affected the default configuration (cache on, 300s TTL) for any
  deployment not using flow state. This is the same defect as the non-JSON-body collision below, one
  component over: the key must cover every request-varying input the memoised script can observe —
  headers came under that rule earlier, the body did too, the query never had. The query now enters
  the key on its raw spelling, so `?a=1&b=2` and `?b=2&a=1` are two entries — deliberate, since the
  only cost is a cache miss, where keying on the parsed form could hand one request another's
  decision. **Breaking (embedders only):** `CacheKey::new` takes a `query: Option<&str>` after
  `path`.

- **Two requests with different non-JSON bodies no longer share one cached script decision.** The
  decision-cache key hashed only the *parsed* body, and every body that is not JSON — every
  protobuf, gzip or image upload, every text payload, every malformed body, and the empty body —
  parsed to `null`. So any two of them with the same method, path, keyed headers and rule produced
  an identical key, and the second request was served the **first one's fault decision**: silently,
  for up to the cache TTL, with nothing logged to correlate. Scripts read the body as
  `ctx.request.raw_body`, so this was the cache discarding an input the memoised script can branch
  on. The body now enters the key as its raw bytes whenever it is not JSON, in a separate hash
  domain from parsed JSON — so a JSON `null`, an empty body and a binary body are three distinct
  keys by construction. JSON bodies keep their structural key (formatting and key order still do
  not split it), identical payloads still hit the cache, and the non-JSON path is *cheaper* than
  before: hashing bytes beats walking a JSON tree. The script-visible contract is unchanged —
  `ctx.request.body` is still `null` for a non-JSON body, with the bytes on `raw_body`/`mode`.
  Affects the default configuration (cache on, 300s TTL) for any deployment not using flow state.
  **Breaking (embedders only):** `rift_mock_core`'s `CacheKey::new` now takes a `CacheKeyBody<'_>`
  (`Json(&Value)` / `Raw(&[u8])`) in place of `&serde_json::Value`. In-process callers building
  cache keys directly must wrap the argument; no configuration or wire format changes.

- **A failed proxy now logs *why*, instead of the same opaque line for every cause.** An imposter
  whose upstream could not be reached logged `Proxy request failed: Failed to send proxy request to
  <url>` — the outermost context and nothing else, because the error was formatted with `{}`, which
  renders only the top of an `anyhow` chain. A DNS failure, a TLS certificate rejection, a refused
  connection and a timeout were therefore indistinguishable in the log, on a 502 whose whole job is
  to say the upstream did not answer. The cause was never lost by the code — it rides on the error
  from the moment it is captured — only by the format specifier; the log now renders the whole chain
  (`dns error: failed to lookup address information: Name does not resolve`). The same fix applies
  to the `defaultForward` upstream error and to the `inject` and script-execution failures, which
  dropped their chains the same way. **The client-facing body deliberately does not change in this
  respect:** a cause chain can name internal hosts and resolver detail, so the 502 still carries
  only the outermost context — the chain's audience is the operator, who now has it.

- **Proxy and `defaultForward` 502 bodies are valid JSON, in the same envelope as every other proxy
  error.** Both hand-built their body by interpolating the error into a JSON string literal, so any
  message containing a `"` produced a body the client's decoder rejected — the defect class issue
  #611 swept elsewhere. They now go through the crate's canonical Mountebank error builder.
  **The body shape changes** from `{"error": "..."}` to the standard
  `{"errors":[{"code":"502","message":"..."}]}`, and now carries `Content-Type: application/json`,
  which it previously omitted. This completes the unification 0.13.6 claimed — that release moved
  the standalone proxy paths onto the one envelope but missed this imposter door, leaving the same
  failure answering in two shapes depending on which door the request came through. Status and the
  `x-rift-imposter` / `x-rift-proxy-error` / `x-rift-default-forward-error` markers are unchanged.

- **Every remaining imposter error body is valid JSON, in the one standard envelope.** A script that
  failed with a quote in its message — `throw new Error('expected "ready", got "pending"')`, which is
  how error messages ordinarily read — produced a **body the client could not decode**. Ten doors
  built their JSON by interpolating the message into a string literal, so the quote closed the string
  early: the reply was a 500 whose payload died in the caller's parser, replacing a legible script
  error with a JSON syntax error. They all now go through the same builder the rest of the crate
  uses, which escapes via serde. The doors: script execution (500) and its timeout (504), template
  rendering, the three `strictBehaviors` failures (decorate, shellTransform, binary decode), a
  disabled imposter (503), an over-size request body (413), an unresolved `file:`/`ref:` script, and
  the debug-response serialize fallback. **The body shape changes** from `{"error": "..."}` to
  `{"errors":[{"code":"<status>","message":"..."}]}` — the same move the previous entry made for the
  proxy doors, finishing the class: no imposter door hand-builds JSON now. Statuses and every marker
  header (`x-rift-script-error`, `x-rift-script-timeout`, `x-rift-decorate-error`,
  `x-rift-template-error`, `x-rift-imposter-disabled`) are untouched, and each envelope's `code` is
  its own response's status — including the decorate door, whose status varies with whether it timed
  out. As with the proxy doors, the client still gets only the error's outermost context; the cause
  chain stays in the server log.

- **Every imposter error door that serves the JSON envelope now declares `Content-Type:
  application/json`.** The previous two
  entries unified what these doors *say*; they left the same envelope typed on one path and untyped
  on another. The proxy doors and the admin plane announced `application/json`, while every imposter
  door omitted it — so a client branching on content-type, or a strict proxy or logging middleware
  that requires it, treated one shape as two depending on which door answered. The doors: the
  response and predicate `inject` errors (400) **and their timeouts (504)**, script execution (500)
  and its timeout (504), template rendering, the three `strictBehaviors` failures (decorate,
  shellTransform, binary decode), a disabled imposter (503), an over-size request body (413), and an
  unresolved `file:`/`ref:` script. Statuses, bodies and every marker header are unchanged — this
  adds a header and nothing else. Doors that do **not** serve the envelope keep their typing — the
  empty-body 502 fault passthrough, and the plain-text replies (`Unknown fault`, the debug-matching
  failures), are untouched, since labelling any of them `application/json` would be a lie a client
  would act on.

### Security

- **The container images no longer install `curl`** ([CVE-2025-10148]).
  curl was in the image for exactly one reason — to run the `HEALTHCHECK` line — and that line now
  execs the binary's own `rift healthcheck` instead. The image's intent was always "just the rift
  binary"; nothing else in it used curl. Downstream consumers were carrying a medium-severity
  advisory in their test infrastructure on account of a probe.

[CVE-2025-10148]: https://nvd.nist.gov/vuln/detail/cve-2025-10148

- **`POST /intercept/rules` now obeys `--allowInjection`.** An intercept rule's predicates are
  evaluated on every intercepted request, so an `inject` predicate is executable JavaScript — but
  this door never asked the `--allowInjection` gate. The identical predicate was refused with `400`
  by `POST /imposters` and executed by `POST /intercept/rules`, on a server started without the
  flag and on an admin port that is unauthenticated unless `--apikey` is set. Since admin access is
  deliberately *not* supposed to grant code execution — that is precisely what the flag gates —
  this was a privilege escalation past rift's own stated boundary. Issue #612 swept every door that
  admits config through one classifier; this is the door it missed. All rule doors now ask it:
  `POST /intercept/rules`, the `rules` array on `POST /intercept`, and the `--configfile`
  `intercept` block. The refusal is atomic and sees through `not`/`or`/`and` nesting — a batch
  containing one gated rule stores none of it, and a refused start binds no listener.
  **Behaviour change:** a rule with an `inject` predicate now needs `--allowInjection`, and gets the
  same `400` and remedy message every other door gives. `serve`/`forward` actions carry no script
  and are unaffected.

## [0.13.6] - 2026-07-15

### Fixed

- **Binary request bodies are no longer silently corrupted when recorded or handed to scripts.**
  Request bodies went through `String::from_utf8_lossy`, which replaces every invalid byte with
  U+FFFD — so a protobuf, gzip or image upload was recorded as something the client never sent,
  irreversibly and with no error. Rift records and replays real traffic, so reading a recording back
  or round-tripping it silently produced wrong bytes. A non-UTF-8 body is now base64-encoded and
  marked `"_mode": "binary"` on the recorded request, mirroring how binary *response* bodies have
  always been represented; scripts get the base64 body plus `isBinary` on `ctx.request`. This is
  additive: `_mode` is absent for text bodies, so existing recordings and all-text traffic are
  unchanged. The fault-injection proxy path had the same bug and is fixed too. Where rift genuinely
  cannot classify the body (the `decorate` and predicate-`inject` paths), `isBinary` is absent
  rather than `false` — a script can tell "text" from "unknown" instead of being told something
  untrue.

- **Intercept-rule body predicates no longer evaluate against corrupted binary payloads.** The
  TLS-intercept forward-proxy path ran the intercepted request body through
  `String::from_utf8_lossy` before rule matching, replacing every invalid byte with U+FFFD — so a
  body predicate on binary traffic (protobuf, gzip, an image upload) matched or failed to match
  against garbage the client never sent. A non-UTF-8 body is now matched against its standard
  base64 encoding, the same convention used for binary recorded requests and binary responses;
  write the predicate against the base64 string. Text/JSON bodies are matched as-is, unchanged.
  Forwarding was never affected — it always relayed the raw bytes. **Behavior change:** an
  intercept-rule body predicate that deliberately matched the U+FFFD-mangled form of a binary body
  must be rewritten against the base64 encoding.

- **Query-parameter *names* are now percent-decoded everywhere, so `?first%20name=bob` matches a
  predicate on `first name` on every path.** Rift has four query/form parsers, and two of them
  decoded only the value, leaving the key raw — so the same request got a different answer
  depending on which path evaluated it: the imposter's predicate matching saw the key `first name`
  while `deepEquals` predicates, rule matching (`_rift.match.query`), response templates, and the
  request context handed to behaviors all saw `first%20name` and failed to find it. Mountebank
  decodes both key and value (Node's `querystring.parse` unescapes keys), so the raw-key paths were
  also a compatibility divergence. An undecodable key (e.g. `%FF`) passes through raw, consistent
  with Rift's decode contract for values. **Behavior change:** a config that relied on matching the
  raw encoded key name (e.g. a matcher literally named `first%20name`) will no longer match; name
  the matcher with the decoded key instead. Two parameters whose names differ only by encoding
  (e.g. `a%2Bb` and `a+b`) now decode to the same key and merge under each path's existing
  duplicate-key rule, as they already did on the imposter's matching path.

- **`"wait": {"inject": "function(){...}"}` now works — it was silently doing nothing.** The
  object spelling of a function wait is what `docs/features/fault-injection.md`, the shipped
  `examples/latency-testing.json`, and the SDKs all use, but the engine's `WaitBehavior` had no
  variant for it. Worse than a load error: `_behaviors` is parsed once into a cache and the parse
  failure was swallowed, so such a config started cleanly and served requests with the **entire
  `_behaviors` block dropped** — no latency, no `repeat`, no error, no log. The shipped example's
  `/random-latency` stub has been answering with no delay. Both spellings are now accepted and
  execute identically (same sandbox, same 60s cap); Rift preserves whichever you wrote when you
  read the imposter back. The bare string remains the Mountebank-compatible form; the object form
  is a Rift superset like `{"min","max"}`. `rift-lint` accepts it too — it previously flagged
  Rift's own example as an error. A `_behaviors` block that still fails to parse is now logged at
  error level instead of vanishing.

- **A failed response build now answers `500`, not `200` with the words "Internal Server Error".**
  The shared terminal fallback behind every serving-path response builder used `Response::new`,
  which defaults to status **200** — so a builder failure (an invalid header name or value, e.g.
  from a proxied upstream, an inject, or a script) served an error string under a success status,
  and the client's decoder was the first thing to notice. The fallback now sets a real `500` and
  logs at error level. Six previously-silent builder fallbacks on the serving path now log the
  cause instead of swallowing it.

- **Proxy error responses are valid JSON and carry a correct status.** The proxy's error helper
  interpolated the message straight into a JSON string literal, so any message containing a quote
  produced a body that failed in the client's parser; it also took an unvalidated `u16` status, and
  a code HTTP cannot represent fell into a fallback that answered **200**. It now delegates to the
  same Mountebank-shaped error builder the rest of Rift uses (`{"errors":[{"code","message"}]}`),
  escaping the message properly, and an unrepresentable status is a logged `500`. Note the body
  shape of proxy-generated errors (e.g. `Bad Gateway`) changes from `{"error": "..."}` to the
  Mountebank envelope, matching Rift's other error responses. All proxy modes now emit that one
  envelope; previously the streaming and recording paths hand-built their own.

- **`proxyAlways` no longer records a duplicate stub when a predicate matches on several fields.**
  Stub dedup compared *serialized* predicates, but a predicate's operands are maps that serialize
  in iteration order, so two semantically identical predicate sets reliably produced different
  JSON strings. A `predicateGenerators: [{"matches": {"method": true, "path": true, "query":
  true}}]` therefore appended a new stub per recorded request instead of merging responses into
  the existing one. Dedup now compares the predicates structurally.

- **A query or form value that is not valid percent-encoding is passed through raw instead of
  being blanked.** Five decode sites — the behaviors request context, both `parse_query_string`
  helpers, and form-body parsing — turned an undecodable sequence into an **empty string**, so a
  predicate matched against `""` rather than the text the client actually sent, and an undecodable
  *key* collapsed distinct parameters into a single `""` entry that comma-joined unrelated values.
  They now pass the raw value through, which is what every other decode site in Rift already did.

- **Debug-mode responses report a serialization failure as `500`.** An `X-Rift-Debug: true`
  request answered `200` carrying an error string if the debug payload failed to serialize, with
  no log.

### Security

- **`allowInjection` is now enforced on the FFI's `configFile` door (`rift_serve_admin`).** The
  embedded admin plane honoured `allowInjection` for imposters submitted through it, but the
  `configFile` option loaded and executed a scripted imposter regardless — so an embedding host
  that passed `allowInjection: false` and pointed Rift at a config file it did not fully control
  (ops-provisioned, mounted, edited out-of-band) still ran `inject`/`decorate`/`shellTransform`/
  JS-function `wait`. This was the last door left open by the previous entry, which closed the
  CLI's `--configfile`/`--datadir`. A scripted `configFile` now fails the serve outright — `NULL`
  plus a `rift_last_error` naming the offending ports — so nothing is applied.

  **Unchanged, and deliberately so:** in-process config from the embedding host — the inline
  `config` option, `rift_apply_config`, `rift_create_imposter` — remains **ungated**. The gate's
  subject is a config *document that crossed a trust boundary*, not the host: a caller holding the
  C-ABI can already execute code in the process, so gating its own JSON would restrict nobody while
  breaking hosts that legitimately drive script imposters over the C-ABI. The trust boundary is now
  documented in `docs/embedding/ffi.md`.

- **A function `wait` requires `--allowInjection` in both spellings.** The `--allowInjection`
  admission gate classified only the bare-string function wait as a scripting surface, so the
  newly-accepted `{"inject": ...}` form would have executed JavaScript with injection disabled.
  Both spellings are one capability and now gate identically. The gate also **fails closed**: a
  `_behaviors` block it cannot parse is treated as scripted rather than admitted as
  "no script surface" — previously its safety depended on the executor's parser failing in
  lockstep, an unwritten coupling this release's new wait variant would have broken.

- **`--allowInjection` is now enforced on `--configfile`, `--datadir`, and `POST /admin/reload`.**
  The gate only ever guarded the admin API, so the same document got two different security
  answers depending on the door it came through: `examples/latency-testing.json` (a JS-function
  `wait`) was correctly refused when POSTed without `--allowInjection`, and loaded and executed
  when passed to `--configfile`. This mattered most for `--datadir`, which is **not**
  operator-authored — its `{port}.json` files are persisted from admin-API writes, so running once
  with `--allowInjection` and restarting without it kept executing the persisted scripts: the gate
  failed open across restarts. `POST /admin/reload` was ungated and network-reachable. All doors
  now ask the same classifier the admin API uses (`inject` response/predicate,
  `predicateGenerators.inject`, `decorate`, `shellTransform`, a non-numeric `wait`,
  `_rift.script`), with per-door semantics: `--configfile` **aborts startup**, naming the file and
  every offending port at once; a gated `--datadir` file is **skipped** and named in the existing
  startup skip summary, so one leftover file cannot brick the rest; `POST /admin/reload` returns
  **`400 invalid injection`** before applying anything, leaving running imposters untouched.
  Mountebank refuses injection in a config file too — see the divergence note in the compatibility
  matrix: mb logs the failed load and stays up, Rift fails fast on `--configfile`.

### Added

- **Admin SSE stream — push request tails instead of polling.** `GET /events` (and the
  handle-scoped alias `GET /imposters/{port}/savedRequests/stream`) streams recorded requests and
  imposter lifecycle changes as Server-Sent Events, so an SDK request tail (`ZStream`/`fs2.Stream`,
  Go channels, async iterators) gets pushed events instead of paying a poll interval. Filterable by
  `types=requests,lifecycle`, `port=`, and the same `match=` clauses as `savedRequests`; gated by
  the admin API key like every other admin route; heartbeat comments keep idle streams alive.
  Publishing is a no-op when nobody is subscribed, so the request hot path is untouched unless a
  client is connected. Lossy-but-loud under backpressure: a slow consumer gets a `lagged` event
  rather than stalling the engine. Each `request` event carries its journal `index`, so a client
  that lagged or reconnected reconciles with `savedRequests?since=<index>` instead of re-polling the
  whole journal. Older engines return `404`, which is the SDK's capability probe — polling remains
  the supported fallback and the source of truth (v1 does not replay).
- **`savedRequests` cursor — tail an imposter's recorded requests without re-fetching the journal.**
  `GET /imposters/{port}/savedRequests?since=<index>` now serves only the requests newer than a
  cursor, so an SDK request-tail costs O(new entries) per poll instead of O(journal) with
  client-side dedupe. Every recorded request gets a stable, 1-based, per-port index; the cursor
  rides in the `x-rift-next-index` response header (pass it back verbatim as the next `since`), and
  the response body stays the same bare JSON array, so existing clients and Mountebank compatibility
  are unaffected. `since` composes with the existing `match=` filters, and the cursor always
  advances past entries a filter rejected — a filtered tail never re-scans. Indices survive
  `DELETE savedRequests` and scoped clears (later entries simply get larger indices), so a cursor
  held across a clear stays valid. `x-rift-truncated: true` appears only when the 10k retention cap
  evicted entries you had not seen yet — the signal to re-baseline. Absence of `x-rift-next-index`
  is the capability probe: older engines and custom `RequestJournal` backends without stable indices
  serve the full list and are polled exactly as before. The `RequestJournal` trait gains
  `read_since`/`record_indexed` as default methods returning "unsupported", so existing embedder
  implementations compile and behave unchanged.

## [0.13.5] - 2026-07-12

### Fixed

- **Deleting an imposter now fully tears it down before the call returns.** `DELETE /imposters[/{port}]`
  (and the FFI `rift_delete_imposter`/`rift_delete_all`, `PUT /imposters` reload, and `apply_config`
  deletes) previously signalled shutdown fire-and-forget and returned immediately, so the old
  imposter's listener could linger and its established keep-alive connections keep answering from the
  previous generation's state. Combined with `SO_REUSEPORT` (Linux) and client connection pools, an
  immediate same-port re-create could be served the deleted imposter's mid-cycle response (observed as
  a flaky first-request status on embedded conformance runs). Delete now awaits full teardown — the
  accept loop ends (listener unbound) and in-flight connections drain within a bounded window — so
  once it returns the old generation can no longer serve a byte and a re-create on the same port is
  race-free.

## [0.13.4] - 2026-07-12

### Added

- **Intercept CA: inline PEM input and a generate-and-return bootstrap mode.** `POST /intercept`
  (and the FFI `rift_start_intercept`) now accept the CA as inline PEM bytes — `caCertPem` /
  `caKeyPem` — in addition to the existing `caCertPath` / `caKeyPath` file pair, so an SDK can hand a
  containerized engine its CA over the admin API without a filesystem mount. The two source pairs are
  each both-or-neither and mutually exclusive. Setting `"returnCaKey": true` (valid only when no CA
  source is supplied) has Rift mint a fresh CA and return **both** its cert and key once in the `201`
  response, so a caller can persist and redistribute a shareable trust anchor instead of pre-making
  one with `openssl`. The CLI/env gains inline `RIFT_INTERCEPT_CA_CERT_PEM` / `RIFT_INTERCEPT_CA_KEY_PEM`
  (mutually exclusive with the file flags). **Security:** the returned `caKeyPem` is CA private-key
  material — it is returned once (never by `GET /intercept`), only when Rift generated the CA
  (combining `returnCaKey` with a supplied CA is a `400`, closing a filesystem-exfiltration path),
  and should be transported over the `--apikey`-gated admin plane and treated as a secret. Additive
  and feature-detectable (an older engine's `deny_unknown_fields` rejects the new fields with a
  `400`); the C-ABI contract version is unchanged.
- **`rift_abi_version()` — a queryable C-ABI contract version for SDK compatibility gating.** The
  new FFI symbol returns the C-ABI contract version (`uint32_t`, currently `2`), bumped only on a
  breaking ABI change and never on additive or bugfix releases. SDKs can now gate on the ABI
  contract they bind against instead of `rift_build_info`'s release/marketing `version`, which reads
  as the workspace placeholder (`0.1.0`) on locally-built engines and made compatibility floor
  checks misfire. Adopted behind feature detection: gate on the symbol when present, fall back to
  probing the symbol set when absent.

## [0.13.3] - 2026-07-12

### Fixed

- **The TUI imposter-list recording indicator now reflects real state.** The default
  `GET /imposters` list summary omitted `recordRequests`, so the TUI (which deserializes a missing
  field to `false`) always drew the indicator as not-recording regardless of the imposter's actual
  configuration. The list summary now carries `recordRequests`, sourced from each imposter's config,
  alongside the existing `stubCount`/`enabled` fields.
- **Response cycling (`repeat`) no longer serves a stale branch to a zero-latency next request.**
  The per-imposter response cursor advanced with `Relaxed` atomic ordering, so a strictly-sequential
  client that issued its next request with near-zero latency — reached via a different worker thread
  on a loaded in-process (embedded) runtime — could observe the pre-advance cursor and be served the
  previous response (e.g. a third `503` where a `repeat: 2` stub should have crossed to `200`). The
  cursor now advances with `SeqCst`, matching the ordering the sibling per-imposter cross-request
  state already uses, so the advance is published before the response is returned.
- **`PUT /imposters` no longer loses imposters on a partial failure.** The handler deleted every
  running imposter and then recreated the payload's set, merely logging any create failure — so a
  single bad imposter (or a transiently-held port) returned `200` with a silently smaller set, the
  previous imposters already gone. It now reconciles toward the payload with the same engine as
  `POST /admin/reload`: the whole set is validated before anything is touched (an invalid payload is
  a `400` with the running imposters unchanged), and residual per-port apply failures return a `500`
  whose body reports what failed and what did apply. (Behavior note: an imposter whose config is
  unchanged now keeps its runtime state — recorded requests, response cycling — instead of being
  torn down and recreated; `DELETE /imposters` first if a full reset is wanted.)
- **The TUI imposter list refreshes with one request instead of N+1, and no longer mis-renders a
  transiently-failing imposter as "Disabled / 0 stubs".** Every ~1s refresh listed the imposters and
  then fetched each one's detail sequentially just to fill in its stub count — 51 serial round-trips
  per tick with 50 imposters — silently dropping any per-imposter failure. `GET /imposters` now
  carries `stubCount` per entry (alongside the existing `enabled`), and the TUI renders the list
  straight from that single response.
- **Script-pool `queue_depth` / `active_tasks` metrics no longer leak on a timed-out script.** Both
  gauges were incremented per request but only decremented on the success path, so every script that
  hit its execution timeout (the exact case the pool bounds) permanently inflated them — the metrics
  drifted monotonically wrong under sustained load with slow scripts. Both counters are now released
  on every exit path (success, timeout, cancel) via an RAII guard.
- **`rift lint --fix` no longer corrupts valid multi-value header arrays.** The fixer rewrote every
  array-valued response header into a single comma-joined string and silently dropped any non-string
  element, so a valid `"Set-Cookie": ["a=1", "b=2"]` (a legitimate multi-value header since #238)
  was clobbered into one header with different runtime semantics — and a fully valid file could be
  rewritten just because a *different* file in the run had errors. `--fix` now leaves string-only
  arrays untouched and, for an array that genuinely contains a non-string element, stringifies the
  offending elements in place (preserving the array) instead of joining and dropping.
- **The TUI no longer panics on imposter names or paths containing multibyte UTF-8.** Several
  truncation sites guarded on byte length but sliced at a byte index, so a name/scenario/recorded
  path with multibyte characters (e.g. `日本語サービス` from imported JSON or proxy recordings)
  panicked with "byte index is not a char boundary" inside the render loop, tearing down the
  terminal (often leaving it in raw mode). Truncation is now char-based via a single shared helper.
- **Creating an imposter no longer silently succeeds when it can't be persisted to `--datadir`.** The
  create path wrote the config in a fire-and-forget task that only logged failures, so a datadir
  write error returned `201 Created` to the caller and the imposter then vanished on restart. Create
  now persists synchronously and, on failure, rolls back the in-memory imposter and returns a
  `503` (`ImposterError::PersistError`) — matching the durability contract already used by stub
  mutations (#173).
- **`rift lint` no longer executes JavaScript while syntax-checking it.** The `javascript`-feature
  validator ran scripts via the JS engine, so an inject/decorate body containing a loop (e.g.
  `while (true) {}`) hung the linter, and any engine error whose message lacked `SyntaxError`/
  `unexpected` was silently treated as valid. It now parses without executing and reports every
  syntax error.
- **`rift lint` no longer flags valid anonymous `async function`/generator inject bodies as syntax
  errors.** The `javascript`-feature validator wrapped a plain `function (…)` expression so Boa
  could parse it, but its detection missed the `async function (…)` and `function* (…)` forms, so
  those valid inject/decorate bodies were parsed as nameless declarations and mis-reported as
  errors. The detection now recognises the `async` prefix and the generator `*`.
- **Concurrent requests to a mixed-type response array no longer serve the wrong branch or a bogus
  empty 200.** Dispatch classified the response with a non-advancing peek and then advanced the
  cycler in a separate step, so under load a concurrent request could move the shared cursor between
  the two and, e.g., serve an empty `x-rift-no-match` 200 where a `proxy` or `is` response was
  intended. The cycler is now advanced exactly once per request and dispatched on the returned
  response. (Behavior note: the cursor now advances even when proxy/inject/script handling fails —
  a shared cursor can't be safely un-advanced under concurrency — where a failed handling previously
  left the cursor for the next request to retry.)
- **Flow-level `ctx.state.ttl(seconds)` no longer revives expired keys on the in-memory backend.**
  The positive-TTL branch re-stamped every entry in the flow — including entries already past their
  expiry that the amortized sweeper hadn't reaped yet — resurrecting them so a later `get`/`exists`
  saw them as live. It now drops already-expired entries before extending the survivors (and clears
  the flow map if that leaves it empty), matching the Redis backend, where expired keys are simply
  gone and never revived.
- **Per-key `ctx.state.ttl(key, seconds)` no longer leaks empty flow maps on the in-memory backend.**
  When a positive TTL was set on a key that had already expired and was the flow's last entry, the
  branch cleaned up the key but left the now-empty flow map in the store — so repeated calls across
  many flow ids grew the store without bound. It now drops the empty flow map, matching the sibling
  delete / `set_ttl` / sweep paths (issue #483).
- **The proxy no longer panics at startup when the native root certificate store can't be loaded.**
  `create_http_client` called `.expect(...)` on `with_native_roots()`, so running in a minimal or
  distroless image without `ca-certificates` aborted the process; it now returns the error so the
  server fails with a diagnostic instead of a panic.
- **`proxyOnce` no longer wedges when a client disconnects mid-proxy.** The pending claim taken when
  a request begins forwarding was only cleared once the response was recorded, so a client that
  disconnected before the upstream responded left the request signature stuck "pending" —
  subsequent matching requests got neither a proxy nor a recorded reply until a later completed
  request happened to self-heal it. The claim is now released if the forward is cancelled before it
  records.
- **A panic in the Redis flow-state backend no longer cascades into a repeating-panic storm.** Each
  pooled connection is a `Mutex<Connection>` that was accessed with `.lock().unwrap()`; one panic
  while a lock was held poisoned that mutex, so every later access panicked too, and the pool never
  discarded the connection (`is_valid`/`has_broken` panicked or reported it healthy). Poisoned locks
  are now recovered, and a poisoned connection is reported broken so the pool evicts it.

### Security

- **The intercept rule store is now capped at 10,000 rules, returning `429 Too Many Requests`.**
  `POST /intercept/rules` appended to an unbounded `Vec`, so a client could grow it without limit —
  exhausting memory and linearly slowing every intercepted request's rule-match scan. Additions past
  the cap are now rejected (a batch that would exceed it is rejected in full), bounding both. The
  same guard covers the FFI `rift_intercept_add_rules` path.
- **Admin API request bodies are now capped at 64 MiB, returning `413 Payload Too Large`.**
  `collect_body` previously buffered an entire request body into memory with no limit; since the
  admin plane binds `0.0.0.0` and `--apikey` is optional, an unauthenticated client could OOM the
  process with a multi-gigabyte `POST`. Every admin write handler funnels through the capped path.
- **Admin API key comparison is now constant-time.** The bearer-token check short-circuited at the
  first differing byte, leaking the configured `--apikey` to a timing side-channel; it now uses a
  constant-time comparison.
- **TLS-intercept per-SNI leaf cache is now bounded (LRU, 1024 entries).** The SNI on the intercept
  listener is attacker-controlled; the cache previously grew without limit and minted a fresh
  keypair per unique SNI, so a flood of unique names was a memory- and CPU-exhaustion vector. Old
  leaves are now evicted instead of accumulating.

## [0.13.2] - 2026-07-11

### Added

- **Per-key flow-state TTL and flow invalidation** (`ctx.state`): scripts can now set a single key's
  TTL with `ctx.state.ttl(key, seconds)` (returns `true` if the key existed, `false` if absent;
  `seconds <= 0` deletes it, matching Redis `EXPIRE`) alongside the existing flow-level
  `ctx.state.ttl(seconds)`. New `ctx.state.clear()` removes every key in the flow, and a new admin
  route `DELETE /admin/imposters/:port/flow-state/:flow_id` clears a whole flow (the test
  arrange/teardown tool). Both rhai and JavaScript engines expose the same surface.

- **Probabilistic TCP faults** (`_rift.fault.tcp`): the fault now accepts an object form
  `{ "probability": 0.1, "type": "CONNECTION_RESET_BY_PEER" }` alongside the existing bare string,
  so a connection reset can be made to fire only some of the time (e.g. "reset 10% of requests").
  The bare string form is unchanged and equivalent to `probability: 1.0`; each form round-trips
  unchanged through `GET /imposters`. `rift-lint` validates the object form (`probability` required
  and in `[0, 1]`, unknown fault types warned).

### Fixed

- **`--datadir` no longer silently drops malformed imposter files.** A file that can't be loaded
  (unreadable, invalid JSON, unresolvable scripts, or a creation failure) is now collected and
  reported together in a single prominent startup error listing every skipped file and why, instead
  of a per-file warning that was easy to miss — so a typo'd fixture that vanishes from the running
  set is visible. One bad file also no longer aborts loading of the remaining valid imposters.
- **Flow-level `ctx.state.ttl(seconds)` on the Redis backend** was a silent no-op — a script calling
  `ttl(3600)` got `true` back while nothing changed. It now re-stamps every key in the flow via
  `SCAN` + `EXPIRE`, matching the in-memory backend's behavior.
- **Non-positive `flowState.ttlSeconds`** (`< 1`) is now rejected with `400 Bad Request` at imposter
  creation instead of misbehaving later (in-memory: instant expiry of every write; Redis: a `SETEX`
  error on the first write).

## [0.13.1] - 2026-07-11

### Changed

- Renamed the `rift-core` crate to **`rift-mock-core`** to resolve a crates.io name collision — the
  `rift-core` name is owned by an unrelated project, which blocked publishing and had also frozen
  `rift-http-proxy` on crates.io at 0.4.0. This is purely a packaging change: the binary, FFI
  cdylib, Docker image, and npm package are functionally identical to 0.13.0. Rust code depending on
  the engine library from crates.io should switch the dependency name to `rift-mock-core`; the
  FFI / Docker / binary / npm distribution (what the language SDKs consume) is unaffected.

## [0.13.0] - 2026-07-10

This release lands the engine-side surface the official language SDKs build on — server-side
verification, the C-ABI admin long tail, a published conformance corpus, and runtime intercept —
plus a broad round of hot-path performance work and scripting/proxy fixes.

### Added
- **Server-side verification endpoint** (#494): `POST /imposters/{port}/verify` counts (and
  optionally returns) recorded requests matching a predicate set, evaluated by the engine's own
  predicate engine, and can return the closest non-match with per-clause `failedPredicates` for a
  readable diff. `flowId` scopes the count like `savedRequests`. A matching FFI symbol `rift_verify`
  gives embedded parity. This lets every SDK's `verify(match, times(n))` defer to the one true
  evaluator instead of re-implementing predicate matching (or shipping the whole journal over the
  wire), including operators impractical client-side (`xpath`, `inject`).
- **C-ABI admin long-tail symbols** (#491): twelve additive v2 FFI symbols — `rift_list_imposters`,
  `rift_get_imposter`, `rift_add_stub`, `rift_get_stub`, `rift_update_stub`, `rift_delete_stub`,
  `rift_clear_recorded`, `rift_clear_proxy_recordings`, `rift_set_imposter_enabled`,
  `rift_scenarios`, `rift_set_scenario_state`, `rift_reset_scenarios` — so an embedded SDK can drive
  the full admin surface without lazily booting an in-process admin plane over loopback HTTP. Each
  delegates to the same manager/imposter method its admin route uses.
- **`allowInjection` option for `rift_serve_admin`** (#492): the embedded admin plane now gates
  script/inject imposters submitted through it behind an explicit `allowInjection` flag (default
  off), mirroring the `--allowInjection` CLI gate.
- **Runtime intercept lifecycle over the admin API** (#493): `POST /intercept` starts the TLS-MITM
  intercept listener at runtime (201 with `{interceptPort, interceptUrl}`, 409 if already running),
  `GET /intercept` reports it (404 when not running), and `DELETE /intercept` stops it (204,
  idempotent). The endpoints are available on every server — a server started **without**
  `--intercept-port` can now enable intercept at runtime (SDK connect/spawn transport parity). The
  CLI flag, the FFI, and these routes all drive one shared listener, so a listener started by any
  surface is visible to the others. New FFI symbol `rift_stop_intercept` mirrors `DELETE /intercept`,
  and `rift_serve_admin` now serves the full `/intercept*` surface against the handle's listener
  (previously it 404'd). All endpoints are gated by `--apikey` like other admin routes.
- **SDK conformance corpus release artifact** (#460, #516, #517): each release now publishes
  `sdk-conformance-<version>.tar.gz` — imposter fixtures with `_verify` transcripts, `data/`, and
  injection modules, plus a README replay contract and a `manifest.json` index — so every SDK's CI
  replays the same fixtures for the engine version it pins and catches DSL/engine drift. An
  engine-side gate replays the whole corpus on every commit, and the SDK-relevant fixtures carry
  self-describing `_verify` sequences so SDKs assert behavior, not just DSL-expressibility.

### Changed
- **Case-insensitive `contains`/`startsWith`/`endsWith` predicates now fold ASCII only** (#480), for
  consistency with `equals` (already ASCII case-insensitive) and to avoid a per-request allocation on
  the matching hot path. Predicates over non-ASCII text that previously matched via Unicode case
  folding (e.g. `É` vs `é`) now require exact non-ASCII bytes; pure-ASCII matching is unchanged.

### Performance
- **Fewer per-request allocations in the imposter matching hot path** (#480, #508): the query string
  is parsed once per request (not once per predicate), case-insensitive string compares no longer
  allocate a lowercased copy of each side, and the request-context header map is captured directly
  instead of being rebuilt and re-validated per request.
- **Scripting hooks run inline on the async worker** (#501): Mountebank `inject`/`decorate`/predicate
  hooks no longer hop to `spawn_blocking` with a per-call timeout; each runs inline with a fresh Boa
  context, removing the blocking-pool round-trip on the scripted hot path.
- **Scenario-FSM Redis I/O offloaded off the tokio worker** (#503): the scenario state machine's
  Redis reads/writes run on `spawn_blocking` and fold `INCRBY`/`EXPIRE` into one round-trip, so a
  slow Redis backend no longer stalls a request worker.
- **HTTP connection pooling re-enabled for proxying** (#496): the proxy client reuses connections
  again (no fresh TCP+TLS handshake per proxied request) and drops a wasted clone of the recorded
  response body.
- **`InMemoryFlowStore` reaps expired entries** (#495): the in-memory flow store now evicts expired
  keys instead of growing unbounded, and `set_ttl` avoids a full-store scan.
- **Request-path regexes routed through the shared cache** (#489): path predicates and route anchors
  reuse cached/`LazyLock` regexes instead of recompiling per request.
- **Per-stub response work precomputed once** (#488): `_behaviors` and non-string bodies are parsed
  and precomputed once per stub rather than re-derived on every matching request.
- **`GET /imposters/{port}/savedRequests?match=` filters before cloning** (#485, #506): a `match=`
  query filters recorded requests over references before cloning, so it no longer deep-clones the
  whole journal to discard most of it.

### Fixed
- **A stub that only names a scenario (`scenarioName`) now gets a real flow store** (#514). Previously
  a stub declaring `scenarioName` without `requiredScenarioState`/`newScenarioState` landed on the
  no-op flow store, so `PUT /imposters/{port}/scenarios/{name}/state`, `POST .../scenarios/reset`
  (and the `rift_set_scenario_state`/`rift_reset_scenarios` FFI symbols) silently discarded the write
  and a subsequent read still showed the initial state. Any stub referencing a scenario now
  provisions an in-memory flow store, so the scenario surface behaves as documented.
- **Proxy `predicateGenerators.inject` failures no longer record a match-all stub** (#498, #507). When
  an inject predicate generator fails (script error, invalid output, script-pool failure, or
  timeout), Rift now skips auto-stub creation instead of silently recording a stub with empty
  predicates that would shadow every future request. The proxied response is still returned and
  carries an `x-rift-generator-error` header naming the failure. A generator that legitimately
  returns `[]` is unchanged.
- **Script timeouts are distinguished from broken-script errors in the response** (#499, #515): an
  `inject`/`decorate` script that times out now maps to `504` while a genuine script error stays
  `400`/`500`, so a slow script and a broken script are no longer conflated in the served response.
- **Per-imposter script state updates are atomic under concurrency** (#477, #486): concurrent
  requests mutating the same imposter's script/flow state no longer lose updates to a read-modify-
  write race.
- **`shellTransform` runs on the blocking pool, not a tokio worker** (#478, #505): the
  `shellTransform` behavior spawns its host subprocess on `spawn_blocking`, so a slow shell command
  can't stall a request worker.
- **Function-form `wait` behavior is clamped/capped like the Boa path** (#490, #504): the regex
  fallback for a JS-function `wait` now clamps and caps the delay the same way the Boa-evaluated path
  does.
- **Every `extern "C"` FFI entry point guards against panic-unwind across the C ABI** (#484, #487): a
  panic inside any FFI symbol is caught and converted to the symbol's error sentinel + `last_error`
  rather than unwinding across the C boundary (undefined behavior).
- **Abnormal intercept accept-loop exits are logged, not swallowed** (#523): a panicked intercept
  accept loop now surfaces its `JoinError` in a warning instead of letting `shutdown`/`stop` report
  success over a crashed listener.

## [0.12.0] - 2026-07-09

This release lands the scripting developer-experience redesign (Script API v2, file-based
authoring, declarative templating, and `rift script` tooling) and **removes the Lua engine** —
consolidating on Rhai and JavaScript. Removing Lua also eliminates the system-LuaJIT dynamic-link
dependency, so the published `librift_ffi` cdylibs are now self-contained on every platform.

### Added
- **Script API v2 — a unified `ctx` object** (#442). Injects and decorates receive a single `ctx`
  with `http(...)`, `delay(...)`, `reset()`, and `pass()` result constructors, replacing the older
  positional calling conventions.
- **Flow-scoped script state** (#443): `ctx.state` with `get_or` / `incr_by` / `cas` / `ttl`,
  backed by an auto-provisioned in-memory store; a configured backend that is down fails loud
  rather than silently dropping state.
- **Declarative response templating** (#444): `{{ … }}` template functions in response bodies and
  headers, behind an opt-in `templated` flag.
- **Script tooling** (#445): `rift script check` and `rift script run` subcommands, plus a
  debug-mode script trace showing which hook ran and its decision.
- **File-based script authoring** (#441): `file:` / `ref:` script references and a named script
  library resolved from `--scripts-dir` (`RIFT_SCRIPTS_DIR`).
- **Mountebank v2 fidelity bundle** (#438): the v2 `config`-first inject convention, a native
  `logger`, script timeouts, `--allowInjection`, error parity, wait functions, and EJS stringify.
- **`request.pathParams`** (#435): route-pattern path-parameter extraction as a stub field, usable
  in predicates and response templating.
- **`ffi-manifest.json` release asset** (#459): a `{version, abi, artifacts[]}` map of the
  `librift_ffi` cdylibs (platform / file / sha256 / url) so SDK consumers resolve natives without
  hardcoding release-URL patterns.
- **x86_64 musl `librift_ffi` cdylib** (#463): a dynamically-linked musl `.so`, for embedded SDK
  tests on Alpine-based CI hosts.
- **`rift_stub_warnings` FFI accessor** (#423): stub-overlap analysis warnings over the C-ABI, so
  embedded consumers get the config-lint the HTTP admin plane already exposed.

### Changed
- **Stub-overlap analysis moved into the engine, cached, and bounded to O(n)** (#423). It is
  computed once on stub mutation and cached — no per-`GET` recompute — exact-duplicate detection is
  O(n) via predicate hashing, and warnings are capped with a `truncated` summary. A multi-tenant
  imposter with hundreds of overlapping stubs no longer stalls admin create/read (seconds and
  hundreds of MB → milliseconds and a few MB), and embedded and standalone share one code path.

### Fixed
- **Predicate-inject errors fail loud** (#440) with a Mountebank-shaped `400`, instead of silently
  falling through.
- **Per-imposter script state is keyed on the bound port** (#439), so auto-bind imposters cannot
  collide in the process-global inject-state map.
- **Released `librift_ffi` cdylibs are self-contained** (#469): a release-time gate asserts each
  cdylib's dynamic imports are stock system libraries only, so they `dlopen` on stock hosts without
  extra packages.

### Removed
- **The Lua scripting engine** (#451) — Rift consolidates on Rhai and JavaScript. This also removes
  the system-LuaJIT dynamic-link dependency that made prior `librift_ffi` cdylibs fail to load on
  hosts without LuaJIT installed. **Breaking:** migrate Lua scripts to Rhai or JavaScript.
- **The v1 `should_inject` scripting contract** (#454). **Breaking:** use the v2 `ctx` API.
- **The dead `RIFT_STRICT_FLOW_STORE` toggle** (#456).

## [0.11.3] - 2026-07-08

### Added
- **`rift_start_intercept` accepts a caller-provided intercept CA** (#429). New optional
  `caCertPath`/`caKeyPath` options load a committed CA (via `CertificateAuthority::load_pem`)
  instead of only minting a fresh ephemeral one, so independent embedded instances can share a
  committed trust anchor — a long-lived containerized SUT can trust a CA that pre-exists its JVM
  startup. A half-configured pair (only one of the two) is rejected with a clear both-or-neither
  error; omitting both generates a CA exactly as before (unchanged default). The load-or-generate
  logic is now shared with the container adapter's `--intercept-ca-cert`/`--intercept-ca-key`.

## [0.11.2] - 2026-07-08

### Fixed
- **`rift_start_intercept` now returns a truthful `interceptUrl`** (#425). It previously hardcoded
  `http://127.0.0.1:<port>` even when the listener bound a non-loopback host, misreporting the
  endpoint as loopback for a `0.0.0.0`/NIC-IP bind (e.g. for cross-container reachability). The URL
  and port are now derived from the listener's real bound address; the loopback default is unchanged.

### Changed
- **Refreshed the Rift vs Mountebank benchmark and README performance numbers** (#419). Added a
  no-Docker, direct-process harness (`tests/benchmark/scripts/bench_direct.py`) that runs each engine
  in isolation on disjoint ports and asserts every scenario's response body actually matches before
  measuring, replacing the stale figures with reproducible ones.

## [0.11.1] - 2026-07-07

### Added
- **`rift_flow_state_get` now gives an unambiguous "not found" signal** over the embedded C-ABI
  (#416). It previously returned `null` both for an absent key and for an error, so a host could
  not tell the two apart; the call now reports "not found" distinctly from a genuine failure.

### Fixed
- **PKCS#12 truststore export is now loadable as a JVM trust store** (#417). `export_pkcs12` (and
  thus `rift_intercept_export_truststore` / `GET /intercept/truststore.p12`) previously wrote the CA
  as a bare cert bag that a JVM `TrustManagerFactory` did not surface as a trust anchor — TLS
  validation failed with "the trustAnchors parameter must be non-empty". The export now carries the
  trusted-certificate marker `keytool` writes, so the CA loads as a trust anchor, matching the JKS
  export.

## [0.11.0] - 2026-07-07

### Added
- **Direct C-ABI over `librift_ffi` for the embedded control plane**, so a host process (e.g. a JVM
  test harness) can drive Rift without standing up the loopback admin-HTTP server. `rift_serve_admin`
  becomes optional.
  - Scenario state & correlated spaces (#412): `rift_flow_state_get` / `rift_flow_state_put` /
    `rift_flow_state_delete` and `rift_space_add_stub` / `rift_space_list_stubs` /
    `rift_space_delete` / `rift_space_recorded` wrap the same `ImposterManager`/`Imposter` methods
    the admin-HTTP handlers use.
  - Intercept listener & rules (#413): `rift_start_intercept`, `rift_intercept_add_rules`,
    `rift_intercept_list_rules`, `rift_intercept_clear_rules`, `rift_intercept_ca_pem`,
    `rift_intercept_export_truststore` (writes a JVM-consumable trustStore to a file path), and
    `rift_stop` for teardown — the FFI equivalent of the intercept admin API shipped in 0.10.0.
  - Regenerated cbindgen header; documented in `docs/embedding/ffi.md`.

## [0.10.0] - 2026-07-07

### Added
- **Built-in intercept/redirect proxy mode (TLS-MITM).** Rift can now sit in the request path as an opt-in HTTPS forward proxy to mock an external dependency whose host the system-under-test hard-codes (e.g. a feature-flag SDK that always fetches `https://cdn.example.com/config.json`) — replacing an external mitmproxy sidecar with no committed crypto. It accepts HTTP `CONNECT`, TLS-terminates using an intercept CA (generated at startup, or loaded from PEM) that mints a per-SNI leaf certificate on demand, matches the decrypted request with the existing predicate engine, and either serves an inline stub or forwards it to an imposter port.
  - Admin API: `POST`/`GET`/`DELETE /intercept/rules`, plus `GET /intercept/ca.pem` and `/intercept/truststore.p12` / `/intercept/truststore.jks` to export the CA cert and a ready-to-use PKCS#12 or JKS truststore (with password) for a SUT to trust.
  - Standalone binary: `--intercept-port` (env `RIFT_INTERCEPT_PORT`) starts the listener; `--intercept-ca-cert` / `--intercept-ca-key` load an existing CA, otherwise one is generated in-memory. The rule store and CA are shared with the admin API.
  - Documented in `docs/features/intercept-proxy.md` with a runnable end-to-end example. Non-goals: HTTP/2, WebSocket proxying, chunked request bodies, and transparent (non-`CONNECT`) interception.

## [0.9.1] - 2026-07-04

### Fixed
- Release artifacts now include the `rift-verify` binary — the platform tarballs, the Windows zip, and the Homebrew formula ship it alongside `rift`, `rift-lint`, and `rift-tui`. It was built by the release job but never packaged, so no prior release contained it.

## [0.9.0] - 2026-07-04

### Added
- HTTP/2 and h2c support via hyper auto-negotiation on HTTP and HTTPS listeners; `RIFT_DISABLE_HTTP2` escape hatch forces HTTP/1-only.
- Socket tuning: `TCP_NODELAY` is on by default, with `RIFT_TCP_NODELAY` and `RIFT_TCP_BACKLOG` knobs.
- Feature-gated `mimalloc` global allocator (default-on for `rift-http-proxy`).
- `rift-verify -o json` machine-readable summary; ANSI/banner suppression when stdout is piped or `NO_COLOR` is set.
- Opt-in strict behaviors: per-imposter `strictBehaviors` flag / `RIFT_STRICT_BEHAVIORS` env var returns `500` on a `decorate`/`shellTransform`/binary failure instead of the lenient fallback.
- Opt-in `RIFT_STRICT_FLOW_STORE` env var raises on script flow-store op failures in all three engines.
- `flow_store.last_error()` lets scripts distinguish a down backend from an empty result.
- Script wall-clock timeout (`_rift.scriptEngine.timeoutMs`, default 5000 ms) plus JS loop-iteration and recursion bounds.

### Changed
- `POST /admin/reload` is now incremental (diff-based): unchanged imposters and stubs keep their runtime state, and the response reports `created`/`replaced`/`stubPatched`/`deleted`.
- Top-level `fault` responses reset the connection at the transport level (Mountebank parity) instead of returning HTTP 502.
- `decorate`/`shellTransform`/binary behavior failures are signaled via `x-rift-<behavior>-error` response headers instead of being served silently.
- Bare `jsonpath` selectors (no leading `$`) are treated as root-relative.
- Flat stub responses (top-level `statusCode`/`headers`/`body`, no `is` wrapper) are accepted and served identically to the wrapped form.

### Fixed
- An unknown `flowState` backend, or an unreachable/misconfigured redis flow-store, now fails imposter creation with `400` instead of silently downgrading to a no-op store.
- Runaway `_rift.script` execution is bounded so it can no longer wedge the engine.

## [0.8.0] - 2026-07-01

### Added
- Past offsets in date templates: `{{DAYS-N}}` / `{{MONTHS-N}}` (complementing `{{DAYS+N}}` / `{{MONTHS+N}}` / `{{NOW}}`).
- `rift-verify --verify-dynamic` asserts dynamic behaviors (inject/proxy/script, faults, binary mode, inline-flag regex, exists-query).

### Changed
- Flow-state config: `flowIdSource` is now flattened under `_rift.flowState`; the `mountebankStateMapping` wrapper was dropped.

### Fixed
- TCP faults now take precedence over error faults in `_rift.fault`.
- Multi-value response headers are preserved under `copy` / `lookup` / `decorate` behaviors.
- Request templates, `shellTransform`, and metrics are applied on the static-response path.
- `rift-lint` no longer emits W009 on Rhai or Mountebank config-arrow `decorate` scripts, and accepts multi-value header string arrays (E018).

## [0.7.0] - 2026-06-29

### Added
- Per-imposter HTTPS: imposters declared with `protocol: https` terminate TLS.
- Single-port imposter access via the `/__rift/:port/<path>` gateway.
- Date templates in response bodies: `{{DAYS+N}}`, `{{MONTHS+N}}`, `{{NOW}}`.

### Fixed
- `decorate` behavior supports the JavaScript `config =>` calling convention.

## [0.6.0] - 2026-06-29

### Added
- Real connection-level TCP faults for `_rift.fault.tcp`.
- Multi-value header support for responses and recorded requests.
- Hot-reload of imposters via `POST /admin/reload`.

## [0.5.0] - 2026-06-29

### Added
- Id-addressed stub operations: add / replace / delete a stub by its `Stub.id` (`/imposters/:port/stubs/by-id/:id`).
- `rift-ffi` crate: a C-ABI over `ImposterManager` for embedding Rift in-process.

### Changed
- Engine extracted into the CLI-free `rift-core` crate; shared types moved to `rift-types`.

## [0.4.0] - 2026-06-29

### Added
- Declarative stateful scenarios (`requiredScenarioState` / `newScenarioState`) plus flow-state admin inspection endpoints.
- First-class correlated isolation ("spaces"): space-scoped stubs and per-space teardown.
- `defaultForward` fallback proxy for unmatched requests.

## [0.3.0] - 2026-06-28

### Added
- Filter recorded requests by header or flow id (`GET /imposters/:port/savedRequests?match=...`).

### Fixed
- Script request headers are exposed with lowercase keys.
- `lookup` behavior applies on direct imposter responses.
- `rift-lint` accepts the imposters-wrapper and bare-array config shapes.

## [0.2.0] - 2026-06-28

### Added
- `--apikey` flag for admin API authentication.
- `--datadir` write-through persistence for live imposter mutations.
- `--rcfile` defaults merging and `save` defaults.
- EJS token preprocessing in `--configfile` (`<% include %>`, `<%= process.env.X %>`).
- `inject` predicate operation and `predicateGenerators` support in proxy recording.
- `?list=true` query parameter on `GET /imposters`.
- `--log` file logging (via tracing-appender); accepts `--noParse`, `--formatter`, `--protofile` for Mountebank compatibility.

### Fixed
- `allowCORS` injects CORS headers and handles `OPTIONS` preflight.
- Keep-alive connections are closed on imposter delete.
- XPath namespace maps (`ns`) are applied during predicate evaluation.
- Proxy pipeline preserves multi-valued headers and binary response bodies; recording race conditions and memory-exhaustion risks fixed.
- Numerous predicate-matching correctness fixes (`exists`, `except`, `deepEquals`, multi-valued query params, regex flags).

## [0.1.0-RC1 .. 0.1.0-RC13] - 2025-11-28 .. 2026-01-04

Initial release-candidate series establishing the Mountebank-compatible core: imposters, stubs,
predicates, responses, behaviors, proxy/record, and the `_rift` extension namespace (fault
injection, multi-engine scripting, flow state).

[Unreleased]: https://github.com/achird-labs/rift/compare/v0.26.0...HEAD
[0.26.0]: https://github.com/achird-labs/rift/compare/v0.25.0...v0.26.0
[0.25.0]: https://github.com/achird-labs/rift/compare/v0.24.0...v0.25.0
[0.24.0]: https://github.com/achird-labs/rift/compare/v0.23.0...v0.24.0
[0.23.0]: https://github.com/achird-labs/rift/compare/v0.22.0...v0.23.0
[0.22.0]: https://github.com/achird-labs/rift/compare/v0.21.0...v0.22.0
[0.21.0]: https://github.com/achird-labs/rift/compare/v0.20.0...v0.21.0
[0.20.0]: https://github.com/achird-labs/rift/compare/v0.19.0...v0.20.0
[0.19.0]: https://github.com/achird-labs/rift/compare/v0.18.1...v0.19.0
[0.18.1]: https://github.com/achird-labs/rift/compare/v0.18.0...v0.18.1
[0.18.0]: https://github.com/achird-labs/rift/compare/v0.17.0...v0.18.0
[0.17.0]: https://github.com/achird-labs/rift/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/achird-labs/rift/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/achird-labs/rift/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/achird-labs/rift/compare/v0.13.6...v0.14.0
[0.13.6]: https://github.com/achird-labs/rift/compare/v0.13.5...v0.13.6
[0.13.5]: https://github.com/achird-labs/rift/compare/v0.13.4...v0.13.5
[0.13.4]: https://github.com/achird-labs/rift/compare/v0.13.3...v0.13.4
[0.13.3]: https://github.com/achird-labs/rift/compare/v0.13.2...v0.13.3
[0.13.2]: https://github.com/achird-labs/rift/compare/v0.13.1...v0.13.2
[0.13.1]: https://github.com/achird-labs/rift/compare/v0.13.0...v0.13.1
[0.13.0]: https://github.com/achird-labs/rift/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/achird-labs/rift/compare/v0.11.3...v0.12.0
[0.11.3]: https://github.com/achird-labs/rift/compare/v0.11.2...v0.11.3
[0.11.2]: https://github.com/achird-labs/rift/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/achird-labs/rift/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/achird-labs/rift/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/achird-labs/rift/compare/v0.9.1...v0.10.0
[0.9.1]: https://github.com/achird-labs/rift/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/achird-labs/rift/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/achird-labs/rift/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/achird-labs/rift/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/achird-labs/rift/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/achird-labs/rift/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/achird-labs/rift/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/achird-labs/rift/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/achird-labs/rift/compare/v0.1.0-RC13...v0.2.0
[0.1.0-RC13]: https://github.com/achird-labs/rift/releases/tag/v0.1.0-RC13
