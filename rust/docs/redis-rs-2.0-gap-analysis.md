# redis-rs 2.0 gap analysis

Compares Valkey GLIDE for Rust (`valkey-glide` 0.10.0) with redis-rs
`2.0.0-rc.6` (plus 10 commits, at `8d8c2fb`). Covers two things that
[command-gap-analysis.md](command-gap-analysis.md) does not:

1. What changes when the compatibility target moves from redis-rs 1.7.0 to
   2.0 (#7641).
2. Gaps outside the command table: connections, TLS, auth, Pub/Sub,
   pipelines, errors, conversions, testing.

Companion to [rfc-redis-rs-free-rust-client.md](rfc-redis-rs-free-rust-client.md)
and [implementation-plan.md](implementation-plan.md).

**Checked on:** 2026-12-18. Paths below are shortened: `RR` is
`redis-rs/redis/src`, `G` is `valkey-glide/rust/src`, `C` is
`valkey-glide/glide-core/src`. redis-rs 2.0 also includes 1.7.1 and 1.8.0,
which have no git tags (`redis/CHANGELOG.md:166`). Issue numbers marked
"new" had no tracking issue in the local docs; re-check GitHub before filing.

## Summary

- **Fastest wins:** five features glide-core already implements but the Rust
  wrapper does not expose (section 1). Mostly config wiring.
- **Biggest migration blockers:** Pub/Sub is poll-only, pipelines have no
  per-command error reporting, no generic token-auth hook, `ScanIter` is not
  a `futures::Stream` (section 2).
- **Moving to 2.0:** four documented differences disappear, about ten typed
  returns and signatures need to change, and new names clash with GLIDE
  extension traits (section 3).
- **MSRV:** redis-rs 2.0 needs Rust 1.96 (`redis/Cargo.toml:10`); GLIDE
  needs 1.94.1. [redis-rs-compatibility.md](redis-rs-compatibility.md)
  still says GLIDE needs the newer toolchain.

## 1. In glide-core, not exposed by the Rust wrapper

| Gap | glide-core evidence | Rust wrapper | Tracked |
|---|---|---|---|
| Unix sockets | `unix_socket_path` (C/client/types.rs:235, validated at C/client/mod.rs:241) | TODO at G/config/common.rs:172 | #7645, draft PR #7451, M4.8 |
| Standalone read-only (replica-only seed) | `read_only` (C/client/types.rs:63, used at :102 and :626) | never set; connecting to a replica fails with "No primary node found" | #6915 |
| DNS resolver / NAT address map | `address_resolver` (C/client/types.rs:66, C/address_resolver_registry.rs) | missing | new |
| Cluster `database_id` | read generically (C/client/mod.rs:310); cluster path not verified | standalone only (G/config/standalone.rs:34); no setter in G/config/cluster.rs | new |
| TLS cert hot-reload | `client_cert_path`, `cert_reload` (C/client/types.rs:53-57) | missing | new |
| Pub/Sub reconciliation interval | `pubsub_reconciliation_interval_ms` (C/client/types.rs:62) | missing | new |
| Client-side caching | `ClientSideCache` (C/client/types.rs:64, :134) | missing | #6918, M4.2 |
| Pooling and scoped connections | C/pool.rs, C/scope.rs | missing | #6917, M4.10 |
| Custom AWS credentials provider | `credentials_provider` (C/client/types.rs:183) | missing | #6921, M4.4 |
| Compression, RDMA, `refresh_topology_from_initial_nodes` | C/client/types.rs:45, :58, :60 | missing | compression #6878 / M4.6; others new (low) |

## 2. Non-command gaps for apps porting from redis-rs

Ranked by migration impact.

| # | Gap | redis-rs | GLIDE Rust | Tracked |
|---|---|---|---|---|
| 1 | Pub/Sub as a `Stream` or callback, plus a raw push channel (for example CLIENT TRACKING invalidations) | `on_message`/`Stream` RR/aio/pubsub.rs:470, :585; `split` :601; `AsyncPushSender` RR/aio/mod.rs:310 | poll only: `get_pubsub_message`/`try_get` (G/client/mod.rs:254, :261) | new; related bugs #7683, #7686, #7691 |
| 2 | Pipeline error handling: `ignore_errors`, per-command errors, server error codes | RR/pipeline.rs:119, :169; `into_server_errors` RR/errors/redis_error.rs:485; `ServerErrorKind` RR/errors/server_error.rs:9 | `raise_on_error` only; `GlideError` has 7 string-only variants (G/error.rs:13-40) | new; related #7442 |
| 3 | Generic token-auth provider (OIDC, Vault, Entra) | `StreamingCredentialsProvider` RR/auth.rs:60 | manual `update_connection_password` (G/client/mod.rs:295); IAM built in | new; #6921 is AWS-only |
| 4 | `ScanIter` implements `futures::Stream` | RR/cmd.rs:400 | `next_item` only (G/commands/scan.rs:60, :92) | new |
| 5 | Per-request timeout and retry controls | `max_connection_attempts`, response timeout set at runtime (RR/aio/multiplexed_connection.rs:934) | client-wide `request_timeout`, batch timeout, reconnect `BackoffStrategy` (G/config/common.rs:425) | new; queue size #8216 |
| 6 | TLS backend choice: native-tls, webpki-roots, custom `rustls::ClientConfig` | `tls-native-tls`, `tls-rustls-*-roots` features | rustls + aws-lc with platform verifier only | new; RFC covers the crypto provider only |
| 7 | Custom read-routing strategy | trait at RR/cluster_handling/read_routing/interface.rs:245 | fixed `ReadFrom` enum, with AZ affinity (G/config/common.rs:112) | new |
| 8 | Smaller items: uuid and hashbrown conversions (RR/types.rs:2833), Pipeline `len`/`clear`/`cmd_iter`, TCP keepalive settings, concurrency limits beyond `inflight_requests_limit` | — | missing | new (low) |

### Refinements to items in #6915

- **Sealed traits:** `CommandDispatch` (G/commands/core.rs:272),
  `PipelineDispatch` (G/client/pipeline.rs:12) and `ScriptInvoke`
  (G/script.rs:31) are sealed. The extension traits (hash, string, set,
  stream, ...) are blanket-implemented over the public, unsealed
  `CommandExecutor` (G/executor.rs:22), so they can be mocked today. Only
  `Commands`/`AsyncCommands`, pipelines and scripts are locked. See also
  #8027.
- **`SyncGlideClient` inside Tokio:** confirmed. The sync layer calls
  `runtime().block_on` on a hidden global runtime (G/sync/mod.rs:45-46).
- **Standalone read-only:** wiring only; glide-core already supports it.
- **`transaction()` helper:** redis-rs's helper is sync and built on
  `ConnectionLike` (RR/connection.rs:2500). On GLIDE's shared multiplexed
  connection WATCH state is shared between callers, so this needs a
  dedicated connection (pooling, M4.10) first. Builds on #7714.
- **Derives:** redis-rs ships no derive macros either. Demand comes from
  third-party crates such as `redis-macros`.

### Already at parity or GLIDE-only

- Multiplexed client with auto-reconnect and `lazy_connect`, cluster client,
  sync wrappers, auto-resubscribe, scripts, cluster routing and `cluster_scan`.
- TLS: insecure mode, custom CA, mTLS (G/config/common.rs:477, :615, :624).
- GLIDE-only: IAM auth, AZ affinity, OpenTelemetry, batch timeout and retry
  options.
- Out of scope per the RFC: Sentinel, smol runtime, Entra ID.

## 3. Moving the target from redis-rs 1.7 to 2.0

Sources: `version2.md` (V2) and `redis/CHANGELOG.md` in redis-rs, plus
`git diff redis-1.7.0..HEAD -- redis/src`.

### Documented differences that disappear

| Item in [migration.md](../migration.md) or gap analysis section 5 | Why |
|---|---|
| Integer decoding is strict | 2.0 errors on out-of-range replies too (V2:192) |
| `zpopmin`/`zpopmax`/`zrev*_withscores` return pairs | 2.0 returns pairs (V2:260) |
| `blmpop` typed return | 2.0 returns `Option<(String, Vec<String>)>`, as GLIDE does |
| `xinfo_stream_with_idempotency` (Redis-only list) | removed in 2.0 (V2:392) |

### Typed returns and signatures GLIDE must change

| Method | 2.0 | GLIDE today |
|---|---|---|
| `hmget`, `hget_ex`, `geo_hash` | `Vec<Option<String>>` (V2:228) | 1.7 types (G/commands/core.rs:868, :934, :1420) |
| `zscore_multiple` | `Vec<Option<f64>>` | 1.7 type (core.rs:1310) |
| `lmove` | `Option<String>` | 1.7 type (core.rs:790) |
| `zrangebyscore_withscores`, `zrangebyscore_limit_withscores` | `Vec<(String, f64)>` | `Vec<(String, usize)>`, with `TODO #7641` (core.rs:1224-1238) |
| `blmpop`, `lmpop` | no `numkeys` argument (V2:238) | takes `numkeys` (core.rs:749, :795) |
| `zinterstore_*`, `zunionstore_*` (10 variants) | removed; `zinterstore`/`zunionstore` take `SortedSetOperationOptions`, plus `*_with_weights` (V2:304) | all 10 1.7 variants (core.rs:1098-1113, :1315-1342) |
| `zinter`, `zunion` and `*_withscores`, `*_with_weights` | new on the core traits | `SortedSetCommands` extension with a different signature (G/commands/sorted_set.rs:267-320) |

### Name clashes

- **JSON:** 2.0 merges `JsonCommands` into `(Async)(Typed)Commands` (V2:125).
  Seven names clash with GLIDE's `JsonCommands` (G/commands/json.rs:20):
  `json_get`, `json_set`, `json_del`, `json_clear`, `json_mget`,
  `json_toggle`, `json_type`. Fourteen are spelled differently, for example
  redis-rs `json_arr_append` against GLIDE `json_arrappend`.
- **Sorted sets:** `zinter`/`zunion` on the core traits clash with
  `SortedSetCommands`.
- [migration.md](../migration.md) states extension-trait names never collide;
  that stops being true.

### API-shape changes

| Change | Evidence | GLIDE |
|---|---|---|
| Async methods return `impl Future` with no explicit lifetimes | V2:52 | boxed `ValkeyFuture<'a, _>` (core.rs:195-197) |
| Generic return type `RV` moves to the last type parameter | V2:291 | `RV` first (core.rs:195) |
| Map types accept RESP3 arrays of pairs | V2:360 | `into_map` splits flat arrays only (G/value.rs:289-300) |
| `bool` parses `"true"`/`"false"` | V2:461 | accepts `1` and `OK` only (G/value.rs:461-464) |
| `ScanOptions::with_type(ValueType)` | V2:340 | scan options not implemented |
| ~27 reply structs become `#[non_exhaustive]` | V2:92 | partial (G/commands/stream.rs:26, :49, :104, :601) |
| `ToRedisArgs` gains `args_size`/`num_of_args_and_size` | RR/types.rs:1187, :1238, :1245 | missing in `ToValkeyArgs` (additive) |
| `acl_log` returns `Vec<HashMap<String, Value>>`; selector rules quoted | V2:174, :182 | ACL not implemented |
| `load_script` returns `String` | V2:403 | missing |

### New in 2.0 with little or no GLIDE impact

- `FT.CREATE` vector fields (FLAT, HNSW, SVS-VAMANA): relevant to the
  valkey-search work (#7286); model on valkey-search, not Redis.
- `Aggregate::Count` for `ZINTER`/`ZUNION`: Redis 8.8; Valkey support
  unverified.
- TCP_NODELAY on by default: GLIDE already sets it (G/config/common.rs:728).
- Cluster transaction retry, IPv6 redirects, re-auth fixes, caching fixes,
  native-tls custom roots, and the changed cluster routing table: these live
  in glide-core's equivalents and were not compared.

### Parity test

`G/parity_tests/mod.rs:21` pins `REDIS_RS_VERSION = "1.7.0"`. The 2.0
method table grows from 283 to 303 methods (+21 JSON, +10 sorted set, −10
store variants, −1 `xinfo_stream_with_idempotency`). Regenerating
`redis_parity.json` changes about 33 rows and adds about 27 missing or
clashing methods.

## 4. Not verified

- Whether glide-core honours `database_id` on the cluster connection path.
- Multi-line method signatures in redis-rs; the diff compared single-line
  `fn` signatures and relies on `version2.md` for the rest.
- Map-argument encoding changes in 2.0, the `Role` reply type, and whether
  `ValueComparison` changes affect GLIDE.
- glide-core's cluster routing table against 2.0's (AUTH/SELECT/RESET to all
  nodes, BGSAVE/CLIENT PAUSE to all primaries, WAITAOF aggregated with MIN).
- Whether core exposes client statistics.
