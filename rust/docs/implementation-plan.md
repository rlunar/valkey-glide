# Implementation plan: Valkey GLIDE for Rust

Turns [rfc-redis-rs-free-rust-client.md](rfc-redis-rs-free-rust-client.md)
(the "what" and "why"), [command-gap-analysis.md](command-gap-analysis.md)
(the command gaps) and [redis-rs-2.0-gap-analysis.md](redis-rs-2.0-gap-analysis.md)
(the non-command gaps against redis-rs 2.0) into ordered, reviewable work
items. Agent hand-off version with TDD briefs: [agent-tasks.md](agent-tasks.md).

**Targets:** Valkey 9.2.0, `valkey/valkey-bundle:9.2.0` (valkey-json 1.1.0,
valkey-bloom 1.0.1, valkey-search 1.3.0), redis-rs 2.0. Re-check each
tracking issue before starting a work item.

## Ground rules

These apply to every work item.

1. **One work item, one PR**, unless the item says otherwise. Branch from
   current `upstream/main`.
2. **Commits:** Conventional Commits with the `rust` scope (`core` for
   `glide-core`), DCO sign-off (`git commit -s`). Breaking changes use `!`
   (for example `fix(rust)!: …`).
3. **CHANGELOG:** add a line under `## Pending …` in the root `CHANGELOG.md`,
   in the existing style (`* Rust: … ([#NNNN](…))`), under Features, Fixes
   or Breaking Changes.
4. **Quality gate** (from `rust/AGENTS.md`), run in `rust/`:

    ```bash
    cargo fmt --all -- --check
    cargo clippy --all-features --all-targets -- -D warnings
    cargo clippy --all-targets -- -D warnings
    cargo deny --config ../deny.toml check
    RUSTDOCFLAGS="-Dwarnings" cargo doc --no-deps --document-private-items
    cargo unit-tests && cargo doc-tests && cargo integration-tests
    ```

    Integration tests need `valkey-server` 9.2 on `PATH` (or
    `VALKEY_SERVER_PATH`), a `valkey-cli`/`redis-cli` on `PATH`, and
    `python3`. Module tests need Docker. Toolchains: `1.94.1` (current CI)
    and `1.88` (target MSRV); tools: `cargo-deny`, `cargo-hack`,
    `cargo-semver-checks`, `cargo-public-api` (needs a nightly toolchain
    installed). A dependency change must ship an updated `rust/Cargo.lock`,
    since CI runs with `--locked`.

5. **`glide-core` changes** also run that crate's lint and test gate (see
   `glide-core/AGENTS.md`) and trigger every binding's CI (`glide-core.yml`,
   `ffi.yml`, `go.yml`, `java.yml`, `node.yml`, `python.yml`,
   `python-windows.yml`, `rust.yml`). They need a `glide-core` review.
6. **New commands and options** follow `rust/docs/dev/options.md`: implement
   `ToValkeyArgs` (and `ToSingleValkeyArg` only when every value writes
   exactly one argument), add an encoding test covering every variant,
   doc-comment every type and variant, and state the minimum Valkey version
   for anything newer than Redis 6.2 (#7402).
7. **Tests** for new commands use `matrix_test!` (standalone and cluster,
   RESP2 and RESP3) and skip on servers older than the command.
8. **Parity guard:** any change to the command table in
   `src/commands/core.rs` updates `src/parity_tests/differences.json`.
9. **New configuration options** get a lowering unit test in
   `src/config/tests.rs` and an integration test that shows the behavior.

## Milestones

| Milestone | Release | Goal                                                       |
| --------- | ------- | ---------------------------------------------------------- |
| M1        | 0.10.x  | Guardrails in CI; MSRV 1.88; no API change                 |
| M2        | 0.11    | All breaking changes in one release                        |
| M3        | 0.12+   | Typed commands: Valkey 9.2, modules, management            |
| M4        | 0.12+   | GLIDE feature parity, redis-rs functional parity, engine stage 1 |
| M5        | 1.0     | GA                                                         |
| M6        | 1.x     | Engine stages 2–4                                          |

M3 and M4 can run in parallel.

---

## M1. Guardrails (0.10.x)

No public API change. Each item is a CI or metadata PR.

| ID   | Work | Files | Tracking | Depends on | Done when |
| ---- | ---- | ----- | -------- | ---------- | --------- |
| M1.1 | **L1 gate:** fail CI if a package named `redis` (crates.io redis-rs) enters the graph | `.github/workflows/rust.yml` | RFC L1 | — | Step runs `cargo tree -e normal -i redis --target all` for default, `--no-default-features` and `--all-features`, and passes only when the output contains `did not match any packages`. Checking the exit code alone would also pass on network errors |
| M1.2 | **L2 gate:** commit a public API snapshot and fail on any path containing `redis::` or `glide_core_engine`, and on an unreviewed diff | `rust/public-api.txt`, `rust.yml` | RFC L2 | — | `cargo public-api -sss` (run in `rust/`) or the `public-api` snapshot test from the tool's README matches the committed snapshot. Confirm the feature flags it accepts with `cargo public-api --help` and snapshot with all features enabled |
| M1.3 | **Feature matrix:** build and clippy for every feature combination; CI never builds `--no-default-features` today | `rust.yml` | RFC CI gates | — | `cargo hack clippy --feature-powerset --all-targets -- -D warnings` passes |
| M1.4 | **MSRV 1.88.** (a) `rust.yml`'s test job takes its toolchain from `rust-version` (the `msrv` step reads `rust/Cargo.toml`), and the committed `rust/Cargo.lock` pins `aws-config` 1.13.0, which needs Rust 1.94.1. So first move the test job to an explicit toolchain pin (keep 1.94.1) instead of `rust-version`. (b) Then set `rust-version = "1.88"` on `valkey-glide`, `glide-core`, `glide-telemetry`, `glide-logger`. (c) Add an MSRV job: install 1.88, regenerate the lockfile with `CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS=fallback cargo generate-lockfile` (not `--locked`), then build, clippy, unit and integration tests with `--all-features`. (d) Update the MSRV text in `rust/AGENTS.md` and `rust/docs/redis-rs-compatibility.md` (redis-rs 2.0 needs 1.96, so GLIDE's MSRV becomes the lower one) | 4 `Cargo.toml`, `rust.yml`, `rust/AGENTS.md`, `rust/docs/redis-rs-compatibility.md` | #7175, #6959 | M1.3 | Test job green on 1.94.1 with `--locked`; MSRV job green on 1.88 |
| M1.5 | **docs.rs build** with `--cfg docsrs` | `rust.yml` | #7297 | — | Job builds docs as docs.rs does |
| M1.6 | Makefile targets (`rust`, `rust-test`, `rust-lint`) and `rust/target` caching | `Makefile`, `rust.yml` | #6865, #6869 | — | `make rust-lint` runs the gate |
| M1.7 | Retag Redis-only entries in `differences.json` (vector sets, `BITOP DIFF/DIFF1/ANDOR/ONE`, `digest`, `xcfgset`, `xnack`) with a Redis-only reason instead of `TODO #7060` | `src/parity_tests/differences.json` | #7060 | — | `cargo unit-tests` passes; #7060's remaining list is only Valkey-applicable methods |

## M2. Breaking batch (0.11)

Every break lands here so 1.0 has no known-wrong semantics. Order matters:
naming and layout first, so later items don't churn twice.

### M2a. API shape (do first, in this order)

| ID     | Work | Tracking | Depends on | Done when |
| ------ | ---- | -------- | ---------- | --------- |
| M2.1   | `with_*` builder naming | #7702 | — | Every builder method uses `with_*`; old names removed; `migration.md` updated |
| M2.2   | Option types in one private `src/options/` module, exported at the crate root only | #7385 | M2.1 | One public path per option type (checked by the M1.2 snapshot) |
| M2.3   | Routing types shaped like redis-rs, GLIDE-owned, Valkey terms (`Primary`), validated `Slot` newtype rejecting ≥ 16384 | #7678 | M2.2 | `Route::SlotId` with 20000 cannot be constructed |
| M2.4   | Public `Cmd::<name>` constructors and `Pipeline::add_command` | #7292 | M2.2 | `Cmd::get("k").query_async(&c)` compiles and passes a test |
| M2.5a  | **redis-rs 2.0 typed returns:** `hmget`, `hget_ex`, `geo_hash` → `Vec<Option<String>>`; `zscore_multiple` → `Vec<Option<f64>>`; `lmove` → `Option<String>`; `zrangebyscore[_limit]_withscores` → `Vec<(String, f64)>` (clears the `TODO #7641` markers); `bool` parses `"true"`/`"false"`; map types accept RESP3 arrays of pairs (`src/value.rs`) | #7641 | M2.2 | Typed-return tests updated; parity entries for these methods removed |
| M2.5b  | **redis-rs 2.0 signatures:** drop `numkeys` from `blmpop`/`lmpop`; replace the ten `zinterstore_*`/`zunionstore_*` variants with `zinterstore`/`zunionstore` taking `SortedSetOperationOptions` plus `*_with_weights`; add `zinter`, `zunion`, `*_withscores`, `*_with_weights` to the core traits | #7641 | M2.5a | Encoding tests for every new signature; parity guard green |
| M2.5c  | **Name clashes with 2.0:** resolve the seven `json_*` names that 2.0's core traits now define (`json_get`, `json_set`, `json_del`, `json_clear`, `json_mget`, `json_toggle`, `json_type`) and the 14 spelled differently (for example `json_arr_append` against `json_arrappend`); resolve `zinter`/`zunion` against `SortedSetCommands` (rust/src/commands/sorted_set.rs) | #7641 | M2.5b | A type that imports both the core and extension traits compiles without ambiguity; `migration.md` no longer claims extension names never collide |
| M2.5d  | **Freeze the 2.0 parity snapshot:** bump `REDIS_RS_VERSION` in `src/parity_tests/mod.rs` from `1.7.0`, regenerate `redis_parity.json`, record remaining differences, drop the entries 2.0 made obsolete (strict integer decoding, `zpop*`/`zrev*_withscores` pairs, `blmpop` return, `xinfo_stream_with_idempotency`) | #7641 | M2.5c | Guard green against 2.0; `migration.md` covers 1.x and 2.x |

### M2b. Behavior fixes (parallel after M2a)

| ID    | Work | Tracking | Done when |
| ----- | ---- | -------- | --------- |
| M2.6  | Invalid config maps to `GlideError::Configuration` | #7665 | Every invalid-config test, including IAM settings, gets `GlideError::Configuration` |
| M2.7  | `WATCH`-aborted `exec` is distinguishable from an empty batch | #7672 | Aborted transaction returns `Ok(None)`; empty batch returns an empty result |
| M2.8  | Reject multi-node routes for batches (core + Rust). Account for per-command routes in non-atomic batches (#7879) | #7673 | Multi-node route on a batch is rejected; all bindings' CI green |
| M2.9  | Lazy-connect failure returns `GlideError::Connection` (core + Rust) | #7653 | Test with an unreachable server gets `GlideError::Connection` |
| M2.10 | Subscribe/unsubscribe wait for server confirmation | #7686 | Publish immediately after `subscribe` is received in a test |
| M2.11 | `pubsub_numsub`/`pubsub_shardnumsub` return `HashMap<Bytes, i64>`, like the other clients | #7688 | Return type changed; tests updated |
| M2.12 | Sharded pub/sub cluster-only, modeled on the C# client (separate subscription builders, cluster-only trait for sharded commands) | #7691 | Sharded subscribe not available on `GlideClient` |
| M2.13 | Reject pub/sub with RESP2 (core + Rust) | #7683 | `GlideError::Configuration` saying Pub/Sub requires RESP3, when connecting with subscriptions and RESP2 |
| M2.14 | Typed multi-node server commands work on cluster clients and return each node's reply (as Java's `ClusterValue`, Python/Node dictionaries). Build on the per-node results from #7752 | #7362 | Cluster integration tests for each affected method |
| M2.15 | Stop keyless `scan`/`scan_match` on cluster clients from paging random nodes: a standalone-only trait or an error pointing to `cluster_scan` (option chosen in #6872); standalone behavior unchanged | #6872 | Chosen behavior tested on cluster; doc comments and `TODO` markers updated; parity guard passes |
| M2.16 | OpenTelemetry exporters configured with endpoint strings | #7701 | Exporter config takes an endpoint string; test for each exporter kind |
| M2.17 | Deprecated `ZRANGE` variants: use `ZRANGE` with options | #7633 | No deprecated `ZRANGEBYSCORE`/`ZREVRANGE*` sent; replies unchanged |
| M2.18 | Reject empty/whitespace AZ in `ReadFrom` | #7815 | Config error test |
| M2.19 | Triage "Connection in recovery" retryability | #7169 | Decision recorded; fix if confirmed |

### M2c. New API that changes defaults or adds lifecycle (after M2a)

| ID    | Work | Tracking | Depends on | Done when |
| ----- | ---- | -------- | ---------- | --------- |
| M2.20 | **Explicit `close()`**: `async fn close(&self)`, `fn is_closed(&self) -> bool` on both clients; blocking `close` on sync clients. Needs a `glide-core` close entry point (closed flag in `ClientShared`, checked on dispatch; drop the inner client so connections close) | new issue (RFC "Client lifecycle") | — | After `close`, every clone returns `GlideError::Closing`; second `close` returns immediately; dropping without `close` still frees everything (test with a connection count) |
| M2.21 | **Blocking client inside a Tokio runtime** returns `GlideError::Configuration` instead of panicking (`Handle::try_current()` check in `src/sync/mod.rs`) | #6915 (RFC "Blocking layer") | — | Test calling a sync method inside `#[tokio::test]` gets the error |
| M2.22 | `from_url` accepts `valkey://`, `valkeys://`, `?protocol=`; GLIDE-owned parser | #7031 | — | URL tests for each scheme |
| M2.23 | **Cargo features in `glide-core`/`glide-telemetry`** (`tls`, `tls-aws-lc`, `tls-ring`, `iam`, `telemetry`, `compression`), default-on; bindings enable all. Re-export as `valkey-glide` features with `#[doc(cfg)]` | RFC "Cargo features" | — | `cargo hack --feature-powerset` green; every binding's CI green; crate count for `--no-default-features` recorded |
| M2.24 | **Engine stage 0:** delete fork code with no consumer, confirmed by building every crate after each removal. Candidates: `sentinel.rs`, `aio/connection_manager.rs` (the `connection-manager` feature is still enabled in `glide-core/Cargo.toml`, `java/Cargo.toml` and `python/glide-async/Cargo.toml` and must be removed there; check `tokio-retry2`'s other uses), `cluster_pipeline.rs`, and the `dummy-for-ort` package in `glide-core/redis-rs/Cargo.toml`. Then rename the fork's lib from `redis` to `glide_core_engine` in every crate | #2710 | — | Every binding's CI green; fork line count and release binary size recorded before/after |
| M2.25 | **Public dispatch trait:** a public trait that `GlideClient`, `GlideClusterClient` and user types can implement, covering `Commands`/`AsyncCommands`, pipelines and scripts, so apps can write generic code over both clients, wrap a client (metrics, retries) or substitute a test double. Today `CommandDispatch` (rust/src/commands/core.rs:272), `PipelineDispatch` (rust/src/client/pipeline.rs:12) and `ScriptInvoke` (rust/src/script.rs:31) are sealed; the extension traits are already open through `CommandExecutor` | #8027, #6915 | M2.2 | A generic function over the trait accepts both clients; a user-defined wrapper implementing it passes a test |
| M2.26 | **Structured errors:** error kind enum with server error code and retry hint (redis-rs `ServerErrorKind`, `retry_method`); per-command results for non-atomic pipelines (redis-rs `ignore_errors`, `into_server_errors`) | #7442 | M2.2 | Pipeline test with one failing command returns the other replies plus the indexed error; error kind is matchable without string parsing |

**M2 exit:** release `valkey-glide` 0.11.0 through `rust-cd.yml`, which
publishes, in order: `glide-logger`, `glide-telemetry`,
`glide-libfabric-sys` (`glide-rdma/glide-libfabric-sys`), `glide-rdma`,
`glide-core-engine`, `glide-core`, `valkey-glide` (`rust/`). Bump each
changed crate's version, and the `version` next to each `path` dependency.
The CHANGELOG lists every break with a one-line migration.

## M3. Command coverage (0.12+)

Order follows `command-gap-analysis.md` section 7. Each row is one PR. New
methods follow the redis-rs 2.0 shapes fixed in M2.5.

### M3.0. Module test infrastructure (first)

| ID    | Work | Done when |
| ----- | ---- | --------- |
| M3.0a | Harness accepts external endpoints (for example `GLIDE_STANDALONE_ENDPOINTS`, `GLIDE_CLUSTER_ENDPOINTS`) for a separate `tests/modules_*.rs` target that the `it_*` alias does not pick up | `cargo test --test 'modules_*'` runs against a given endpoint |
| M3.0b | New `.github/workflows/rust-modules.yml`, modeled on `node-modules.yml`: `./.github/actions/start-valkey-docker` with `image: valkey/valkey-bundle:9.2.0` | Workflow green on a smoke test |

### M3.1. Valkey 9.x data commands

| ID   | Commands | Tracking |
| ---- | -------- | -------- |
| M3.2 | `INCREX` | #7200 |
| M3.3 | `MSETEX` | #6152 |
| M3.4 | `XACKDEL`, `XDELEX` (`KEEPREF`/`DELREF`/`ACKED`) | #7197 |
| M3.6 | `EVAL_RO`, `EVALSHA_RO` with `ReadFrom` routing | #7880 |
| M3.7 | `CONFIG INFO` | new issue |

### M3.2. Modules

| ID    | Work | Tracking | Depends on |
| ----- | ---- | -------- | ---------- |
| M3.8  | `BloomCommands`: 9 `BF.*`; `bf_scandump`/`bf_loadchunk` recorded as differences (valkey-bloom uses `BF.LOAD`) | #4649 | M3.0 |
| M3.9  | `JSON.MERGE`; `JSON.MSET` (multi-key, check core multi-slot handling first). Use the names chosen in M2.5c | #5883 | M3.0, M2.5c |
| M3.10 | **Core search fixes:** #7859 read-only list, #7884 `WITHCURSOR` conversion (routing #7593 is in place through the opt-in `search_coordinator`) | #7859, #7884 | — |
| M3.11 | `SearchCommands` for valkey-search 1.3: `FT.CREATE` (including FLAT and HNSW vector fields), `FT.SEARCH`, `FT.AGGREGATE`, `FT.HYBRID`, `FT.CURSOR READ/DEL`, `FT.INFO`, `FT.DROPINDEX`, `FT._LIST`. Retarget #7286 from redis-rs's RediSearch shape. Do **not** add `FT.ALIAS*`/`FT.EXPLAIN*`/`FT.PROFILE` (not in valkey-search 1.3). Cursor ids are `u64` | #7286 | M3.0, M3.10 |

### M3.3. Path Hash

| ID    | Work | Tracking | Depends on |
| ----- | ---- | -------- | ---------- |
| M3.12 | Core: add read `PH*` commands to `is_readonly_cmd` (`glide-core/redis-rs/redis/src/cluster_routing.rs`); normalize `PHGETALL` and `PHPREFIXES WITHVALUES` to maps in `glide-core/src/client/value_conversion.rs` | Path Hash issue | — |
| M3.13 | `PathHashCommands` behind opt-in `unstable-pathhash`; byte cursor iterator for `PHPATHSCAN` (`ScanIter` is `u64`-only) | Path Hash issue | M3.12 |

### M3.4. Management

| ID    | Commands | Tracking |
| ----- | -------- | -------- |
| M3.14 | Read-only `CLUSTER` (`INFO`, `NODES`, `SHARDS`, `SLOTS`, `MYID`, `MYSHARDID`, `KEYSLOT`, `COUNTKEYSINSLOT`, `GETKEYSINSLOT`, `LINKS`, `REPLICAS`, `SLOT-STATS`) | #7299 |
| M3.15 | `COMMANDLOG`, `SLOWLOG`, `HOTKEYS` (9.2), `MODULE LIST`, `CLIENT KILL/LIST/INFO` | #6292, #7196 |
| M3.16 | `ACL` (17 redis-rs methods; `acl_log` returns `Vec<HashMap<String, Value>>` and selector rules are quoted, as in 2.0) plus 9.2 roles (`SETROLE`, `GETROLE`, `DELROLE`, `ROLES`, `DIGEST`) | #7060, new issue for roles |
| M3.17 | `CLUSTER` admin and atomic slot migration (`MIGRATESLOTS`, `GETSLOTMIGRATIONS`, `CANCELSLOTMIGRATIONS`, `FLUSHSLOT`) | #7299, #6151 |
| M3.18 | `COMMAND *`, `MEMORY *`, `LATENCY HISTOGRAM`, `ROLE`, `SWAPDB`, `WAITAOF`, `SHUTDOWN`, `GEORADIUS*` | #6292, #7060 |
| M3.19 | Remaining #7060 methods (stream conveniences, `scan_options` with `with_type(ValueType)`, `zadd_options`, `invoke_script`, `load_script` returning `String`) and #7082 option variants, `incr_by_float` (#7262) | #7060, #7082, #7262 |

**M3 exit (GA scope):** M3.2–M3.13 done. **M3 complete (1.x):** M3.14–M3.19
done, so every user-facing command in `command-gap-analysis.md` is typed or
explicitly excluded there, and `differences.json` has no `TODO #7060`
entries left (M3.19 clears them).

## M4. Feature parity and engine stage 1 (0.12+, parallel with M3)

### M4a. GLIDE feature parity

| ID    | Work | Tracking | Depends on |
| ----- | ---- | -------- | ---------- |
| M4.1  | Circuit breaker configuration | #6916 | — |
| M4.2  | Client-side caching (core has `ClientSideCache`) | #6918 | — |
| M4.3  | Client info tag | #6920 | — |
| M4.4  | Custom AWS credentials provider (core `credentials_provider`) | #6921 | — |
| M4.5  | Custom logger | #6922 | — |
| M4.6  | Value compression | #6878 | M2.23 |
| M4.7  | OpenTelemetry command spans | #7699 | — |
| M4.8  | Unix socket connections, standalone (core has `unix_socket_path`) | #7645 | — |
| M4.9  | `BigInt`/`BigUint` (`num-bigint` 0.5) and optional `rust_decimal`/`bigdecimal` features | #7664, #7663 | M2.23 |
| M4.10 | Dedicated connections: expose glide-core's client pool and isolated scopes (`glide-core/src/pool.rs`, `scope.rs`); then `MONITOR` | #6917, #6919 | — |
| M4.11 | `test-util` feature: mock executor with scripted replies, argument assertion helpers | RFC "Testing support" | M2.25 |
| M4.12 | Cargo workspace for the published crates; `cargo publish --workspace` in `rust-cd.yml`. #7261 lists five crates, but `rust-cd.yml` also publishes `glide-libfabric-sys` and `glide-rdma`; decide whether they join | #7261 | M2.24 |
| M4.13 | **Engine stage 1:** `glide_core::protocol` facade (`Value`, `Cmd`, `Pipeline`, `PushInfo`, `PushKind`, errors, routing types); remove `glide-core-engine` from the `Cargo.toml` of `ffi`, `java`, `node/rust-client`, `python/glide-async`, `rust`, `benchmarks/rust`; CI fails if any crate other than `glide-core` names the engine | RFC "Engine independence" | M2.24 |
| M4.14 | Extend the parity guard beyond the command table (hotkeys, pub/sub, `macros.rs` methods) | #7288 | M2.5d |
| M4.15 | Test coverage for untested extension-trait commands; migrate tests to the shared matrix; fix flaky tests #8064, #8106, #7956, #7935 | #7236, #7289, #6996, #6997 | — |

### M4b. redis-rs functional parity

Gaps an app hits when porting from redis-rs 2.0. Evidence and redis-rs
references are in [redis-rs-2.0-gap-analysis.md](redis-rs-2.0-gap-analysis.md).

| ID    | Work | Tracking | Depends on | Done when |
| ----- | ---- | -------- | ---------- | --------- |
| M4.16 | **Expose existing glide-core options**, one PR each: standalone `read_only` (connect with only a replica address), `address_resolver` (DNS / NAT address map), cluster `database_id` (verify the core cluster path honours it first), TLS cert reload (`client_cert_path`, `cert_reload`), `pubsub_reconciliation_interval_ms`, `refresh_topology_from_initial_nodes`, `recovery_requests_queue_size`, `allow_non_covered_slots` for `cluster_scan` | #6915, #8216, #8058 | — | Each option has a setter, a lowering unit test and an integration test |
| M4.17 | **Pub/Sub receive as a `futures::Stream` and as a callback**, plus a raw push channel for non-Pub/Sub pushes (for example `CLIENT TRACKING` invalidations) | new issue | M2.10, M2.12 | `StreamExt::next` on a subscription yields published messages; callback config test; push channel receives an invalidation |
| M4.18 | **`ScanIter` implements `futures::Stream`**; generic cursor iteration for `Cmd` (redis-rs `iter_async`) | new issue | — | `.try_collect::<Vec<_>>()` on a scan compiles and returns every key in a test |
| M4.19 | **Generic token-auth provider:** a callback that returns rotating credentials (OIDC, Vault), applied on connect and reconnect. Extend core's `credentials_provider` beyond IAM if needed (core + Rust) | new issue | M4.4 | Rotated token used after a forced reconnect in a test |
| M4.20 | **Connection tuning:** per-command timeout override, `max_connection_attempts`, response timeout changeable at runtime, TCP keepalive settings (core + Rust where core fixes the value) | new issue | — | Each setting has a test that shows its effect |
| M4.21 | **`transaction()` helper** for `WATCH`/`MULTI`/`EXEC` with retry on abort, on a dedicated connection | #6915 | M2.7, M4.10 | Concurrent-writer test retries and commits once |
| M4.22 | **Pool adapters:** `r2d2` and `bb8` managers behind features, built on M4.10 | #6915 | M4.10 | Manager hands out a working client; broken client is discarded |
| M4.23 | **TLS backend choice:** `native-tls` feature, `webpki-roots` root store option, custom `rustls::ClientConfig` (core + Rust) | new issue | M2.23 | TLS integration test per backend |
| M4.24 | **Custom read-routing strategy:** public trait like redis-rs `ReadRoutingStrategy`, alongside the `ReadFrom` enum (core + Rust) | new issue | — | User strategy picks the replica in a cluster test |
| M4.25 | **Conversions:** `uuid` and `hashbrown`/`ahash` features; `Json<T>` wrapper for serde types | new issue | M2.23 | Round-trip tests for each type |
| M4.26 | **Derive macros** for `ToValkeyArgs` and `FromValkeyValue` (a `valkey-glide-macros` crate) | #6915 | M4.25 | Derived struct round-trips through `HSET`/`HGETALL` in a test |
| M4.27 | **Pipeline and `Cmd` surface:** `Pipeline::len`, `is_empty`, `clear`, `cmd_iter`; `Cmd::get_packed_command`, `args_iter` | #7292 | M2.4 | Unit test for each method |

## M5. GA (1.0)

| ID   | Work | Tracking | Done when |
| ---- | ---- | -------- | --------- |
| M5.1 | Benchmarks: add `valkey-glide` to `benchmarks/rust` (it benchmarks `glide-core` directly today) and compare with redis-rs `MultiplexedConnection`/`cluster_async`: GET/SET 100 B and 16 KB, 90/10, pipelines of 100, cluster MGET over 3 and 9 shards; p50/p99, throughput, RSS, binary size | RFC "Benchmarking" | Report published; no regression against redis-rs |
| M5.2 | Docs refresh: README, `DESIGN.md`, `migration.md` (redis-rs 1.x and 2.x), feature-flag table, "Valkey-only features" page | #7205, #7295 | Docs reviewed |
| M5.3 | glide.valkey.io: Rust quickstart and Rust tabs in the concept pages (the docs repo has only `concepts/architecture/rust-core-design.mdx` today) | valkey-glide-docs | Rust selectable on the quickstart |
| M5.4 | `examples/rust/` (does not exist yet): standalone, cluster, pipeline, pub/sub, IAM, search, bloom | — | Examples build in CI |
| M5.5 | Release candidate, then `cargo semver-checks` gate against 1.0 from then on | #6915 | 1.0.0 published; #6915 closed |

**M5 entry criteria:** M2 shipped; M3.2–M3.13 done; M4.1–M4.9, M4.11,
M4.13 and M4.16–M4.20 done; all `breaking` + `Rust` issues closed.
M3.14–M3.19 and M4.21–M4.27 are additive and may land in 1.x minors after
GA.

## M6. Engine independence, stages 2–4 (1.x)

Each stage ships behind a compile-time `engine-next` feature in `glide-core`,
with every binding's suite run on both implementations; the default flips in
one release and the old code is deleted in the next.

| Stage | Work | Exit |
| ----- | ---- | ---- |
| 2     | RESP2/RESP3 parser, encoder, `Value`, `Cmd`, errors; fuzz targets, `proptest` round trips, differential tests against the old parser | No benchmark regression; fuzzing clean for an agreed run length |
| 3     | Multiplexed connection, handshake, TLS, push handling; move GLIDE-authored modules (cache, retries, buffer pool, pub/sub synchronizer) unchanged | Standalone suites of every binding pass on both |
| 4a    | Move cluster modules into `glide-core` unchanged; delete `glide-core-engine` | Every binding's suite passes with no glue changes; PHP picks it up on its next submodule bump |
| 4b    | Refactor cluster sub-parts in place (slot map and topology first, `cluster_async/mod.rs` last), each with a differential test | Cluster, failover and slot-migration suites pass on both, including PHP's (needs a cross-repo CI job) |

## Dependency graph (critical path)

```text
M1 ─► M2a (M2.1 → M2.2 → {M2.3, M2.4, M2.5a → M2.5b → M2.5c → M2.5d}) ─► M2b, M2c ─► 0.11
                                   │
M2.2 ─► M2.25 (dispatch trait) ─► M4.11 (test-util)
M2.23 (features) ─► M4.6, M4.9, M4.23, M4.25 ─► M4.26
M2.24 (stage 0)  ─► M4.12, M4.13 ─► M6
M2.5d ─► M3.* (new methods follow 2.0 shapes), M4.14
M3.0 (module CI) ─► M3.8, M3.9, M3.11
M3.10 (core FT)  ─► M3.11
M3.12 (core PH)  ─► M3.13
M4.10 (pool)     ─► M4.21, M4.22
M2 + M3.2–M3.13 + M4 (GA scope) ─► M5 ─► 1.0
```

Critical path to 1.0: M1.4 → M2.1 → M2.2 → M2.5a–d → M3.11 (search, the
largest item) → M5.

## Risks

| Risk | Mitigation |
| ---- | ---------- |
| `glide-core` changes (M2.8, M2.9, M2.13, M2.20, M2.23, M2.24, M3.10, M3.12, M4.13, M4.19, M4.20, M4.23, M4.24) break other bindings | `glide-core` review on every such PR; all binding CI must pass; land them early in their milestone |
| redis-rs 2.0 is still a release candidate | Do M2.5 against 2.0.0 final; until then pin the latest RC and re-run the guard at final |
| Path Hash API changes upstream (valkey#4706) | `unstable-pathhash` feature; `#[non_exhaustive]` options |
| MSRV 1.88 depends on fallback resolution picking older AWS SDK releases | MSRV CI job (M1.4); raise `rust-version` only in a minor release |
| Module CI image drift | Pin `valkey/valkey-bundle:9.2.0` by tag, as `start-valkey-docker` already pins 9.1.3 |
| Search scope is large (FT.CREATE/SEARCH/AGGREGATE/HYBRID options) | Split M3.11 into one PR per command; follow the shapes Java landed in #7379 |
| A public dispatch trait (M2.25) freezes internals that engine independence (M4.13, M6) needs to change | Keep engine types out of the trait's signatures; check with the M1.2 snapshot |

## Decisions already made

- `iam`, `telemetry`, `compression` stay default-on at 1.0.
- The redis-rs parity snapshot freezes at 2.0.
- No compat crate for redis-rs-based libraries.
- Explicit `close()` as specified in M2.20.
- MSRV 1.88 for the published crates.
- Engine independence is part of the plan and owned by `glide-core`; stage 4
  is move-then-refactor.
- Out of scope: Sentinel, smol runtime, Entra ID.

## Open decisions

1. Whether a GLIDE-supported server implements `FT.ALIAS*`/`FT.EXPLAIN*`/
   `FT.PROFILE`; until confirmed, Rust omits them (M3.11).
2. Whether `SUBSTR` and `HMSET` get typed APIs (low value; M3.18 can skip).
3. Whether to follow redis-rs 2.0's async shape (`impl Future` with no
   explicit lifetimes, return type `RV` as the last type parameter) or keep
   boxed `ValkeyFuture<'a, _>` with `RV` first. Decide before M2.5b.
4. JSON method naming in M2.5c: adopt redis-rs 2.0 names, keep valkey-json
   names, or offer both.
