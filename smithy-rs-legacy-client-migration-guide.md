## What changed and why you're here

The smithy-rs Rust SDK is making its **legacy client stack** (the hyper-0.14 /
http-0.2 HTTP client and the pre-`v2026_01_12` `BehaviorVersion`s) **opt-in**
instead of on-by-default. See https://github.com/awslabs/aws-sdk-rust/discussions/1257.

Historically, taking a dependency on a generated client crate pulled in the legacy
stack transitively through a default `rustls` feature — even if you never used it.
To stop shipping the legacy stack to everyone who doesn't need it, that default is
being removed (see smithy-rs PR
[#4755](https://github.com/smithy-lang/smithy-rs/pull/4755)). Once the default flips
to off, code that still relies on the legacy stack will **fail to compile** rather
than silently ship it.

This guide has two parts for each case:

1. **Immediate fix (unblock):** the minimal feature/config change that keeps your
   current behavior working. This is a stopgap.
2. **Recommended migration (long-term):** how to move off the legacy stack entirely
   so you no longer need any legacy feature. **This is the recommended end state** —
   the legacy stack will eventually be removed, so the opt-in features are temporary.

If you're not sure which case applies, jump to [How to identify your case](#how-to-identify-your-case).

---

## TL;DR — fix by case

| Your code… | Immediate fix | Long-term |
|---|---|---|
| Uses `aws_config::BehaviorVersion::v2025_08_07` / `v2025_01_17` / `v2024_03_28` / `v2023_11_09` | `features = ["legacy-client"]` on `aws-config` | Move to `BehaviorVersion::v2026_01_12()` (or `latest()`) |
| Uses `aws_smithy_runtime_api::client::BehaviorVersion::v20XX` (old) | `features = ["legacy-client"]` on `aws-smithy-runtime-api` | Move to `v2026_01_12()` / `latest()` |
| Old `BehaviorVersion` from a generated client crate | Set `includeLegacyClient = true` in the client's `smithy-build-template.json`, then regenerate | Regenerate against a current `BehaviorVersion` default |
| `aws_smithy_runtime::client::http::hyper_014::HyperClientBuilder` | `features = ["tls-rustls"]` on `aws-smithy-runtime` | Move to the shared client builder in `aws-smithy-http-client` (hyper 1.x) |
| `aws_smithy_http_client::hyper_014::HyperClientBuilder` | `features = ["legacy-rustls-ring"]` on `aws-smithy-http-client` | Move to the shared client builder in `aws-smithy-http-client` (hyper 1.x) |
| `aws_smithy_runtime::client::default_http_client_plugin` | `features = ["tls-rustls"]` on `aws-smithy-runtime` | Use a current default HTTP client plugin / `BehaviorVersion` |
| `test-util` that pulls `legacy-test-util` | Add `legacy-test-util` to the `features` of your `aws-smithy-runtime` `[dev-dependencies]` | Move tests to the hyper 1.x test utilities |

---

## How to identify your case

If your build starts failing after the default flips, the error tells you which case
you're in:

- **A missing `BehaviorVersion` associated function** (e.g. `no function
  v2024_03_28`) → **Case 1**. Note where the `BehaviorVersion` comes from
  (`aws_config::`, `aws_smithy_runtime_api::`, or a generated client crate) to pick
  the right sub-case.
- **`HyperClientBuilder` not found** under `hyper_014` → **Case 2**. Note whether you
  import it from `aws_smithy_runtime` (2.1) or `aws_smithy_http_client` (2.2).
- **`default_http_client_plugin` not found** → **Case 3**.
- **A test-only build failure** referencing hyper 0.14 / `take_requests` / legacy
  replay → **Case 4**.

You can also grep your crate before the flip:

```
# old behavior versions
grep -rn "BehaviorVersion::v2023_11_09\|BehaviorVersion::v2024_03_28\|BehaviorVersion::v2025_01_17\|BehaviorVersion::v2025_08_07" src tests
# legacy hyper client builder
grep -rn "hyper_014::HyperClientBuilder\|default_http_client_plugin" src tests
```

---

## Case 1 — You use a `BehaviorVersion` prior to `v2026_01_12`

The affected versions are `v2025_08_07`, `v2025_01_17`, `v2024_03_28`, and
`v2023_11_09`. These are being feature-gated because, without the legacy client
stack, they result in **no HTTP client being configured at runtime** — so the gate
is a compile-time error instead of a silent runtime failure.

See [Using behavior versions in the AWS SDK for Rust](https://docs.aws.amazon.com/sdk-for-rust/latest/dg/behavior-versions.html)
and the [`BehaviorVersion`](https://docs.rs/aws-config/latest/aws_config/struct.BehaviorVersion.html)
API docs for the available versions and what each one changes.

### 1.1 — Imported from `aws-config`

Example: `aws_config::BehaviorVersion::v2025_08_07()`

**Immediate fix** — add the `legacy-client` feature to your `aws-config` dependency:

```toml
# before
aws-config = { version = "1" }
# after
aws-config = { version = "1", features = ["legacy-client"] }
```

`aws-config/legacy-client` pulls in `aws-smithy-runtime/tls-rustls`, which provides
`aws-smithy-runtime-api/legacy-client` and keeps the old behavior versions available.

**Recommended migration** — move to the current default:

```rust
// before
let cfg = aws_config::defaults(aws_config::BehaviorVersion::v2024_03_28()).load().await;
// after
let cfg = aws_config::defaults(aws_config::BehaviorVersion::v2026_01_12()).load().await;
// or, to always track the latest defaults:
let cfg = aws_config::defaults(aws_config::BehaviorVersion::latest()).load().await;
```

Review the behavior changes between your pinned version and `v2026_01_12` before
switching (e.g. default retries, connect timeouts, stalled-stream protection), then
drop the `legacy-client` feature.

### 1.2 — Imported from `aws-smithy-runtime-api`

Example: `aws_smithy_runtime_api::client::BehaviorVersion::v2025_08_07()`

**Immediate fix** — add the `legacy-client` feature to `aws-smithy-runtime-api`:

```toml
aws-smithy-runtime-api = { version = "1", features = ["legacy-client"] }
```

**Recommended migration** — same as 1.1: move to `v2026_01_12()` / `latest()` and
drop the feature.

### 1.3 — Old `BehaviorVersion` re-exported from a generated client crate

Example: `amzn_isengard::config::BehaviorVersion::v2024_03_28()`

This applies to **code-generated client crates** (AWS SDK crates like `aws-sdk-s3`,
and internal Smithy service clients like `amzn-*-client`). There are two audiences
here — make sure you're reading the one that applies to you.

#### If you *consume* a generated client crate (take a dependency on it)

You do **not** run codegen and can't set `includeLegacyClient` on a crate you didn't
generate. Your lever is the crate's **Cargo features**. Generated client crates
expose a consumer-facing `rustls` feature, and it's on by default today:

```toml
[features]
rustls = ["aws-smithy-runtime/tls-rustls"]
default-https-client = ["aws-smithy-runtime/default-https-client"]
default = ["rt-tokio", "rustls", "default-https-client"]
```

- **Today (crate generated with `includeLegacyClient = true`):** `rustls` is a
  default feature, so you already get the legacy stack transitively — no action
  needed. The one exception: if you set `default-features = false` on the client
  crate, re-enable it explicitly:

  ```toml
  amzn-my-service-client = { version = "1", default-features = false, features = ["rustls", "rt-tokio"] }
  ```

- **Once the producer regenerates with `includeLegacyClient = false`:** the client
  crate no longer has a `rustls` feature to enable. If you still rely on an old
  `BehaviorVersion` or the legacy HTTP client, opt in at the runtime-crate level in
  your own `Cargo.toml` instead — this collapses into the other cases:
  - old `BehaviorVersion` via `aws-config` → **Case 1.1** (`legacy-client` on `aws-config`)
  - `HyperClientBuilder` from `aws-smithy-runtime` → **Case 2.1** (`tls-rustls` on `aws-smithy-runtime`)

#### If you *produce* the generated client crate (own the SDK / client package)

This is where `includeLegacyClient` lives. Do **not** hand-edit the generated
`Cargo.toml` — it's overwritten on regeneration. Set the config in the client's
`smithy-build-template.json` and regenerate. The setting defaults to `true`; the
placement depends on the client type:

**Generic smithy-rs clients** — under the top-level `codegen` object:

```json
{
  "projections": {
    "my-client": {
      "plugins": {
        "rust-client-codegen": {
          "service": "com.example#MyService",
          "module": "my-client",
          "moduleVersion": "0.1.0",
          "codegen": {
            "includeLegacyClient": true
          }
        }
      }
    }
  }
}
```

With `true`, the generated crate keeps the
`rustls` default feature (which your consumers rely on transitively) and keeps
`aws-smithy-runtime/legacy-test-util` in its `test-util` feature. With `false`, the
generated crate drops the `rustls` default feature and the `legacy-test-util`
dependency, and its doc examples reference `http` 1.x and
`BehaviorVersion::v2026_01_12()`.

**Recommended migration:** leave `includeLegacyClient` at its eventual
default (`false`), and have consumers migrate to a current off the legacy HTTP client before you regenerate.

---

## Case 2 — You use `HyperClientBuilder`

If you construct a `HyperClientBuilder` (typically to wrap a custom connector, mTLS
materials, or Amazon CA certs into a `SharedHttpClient`), you depend on the legacy
hyper-0.14 connector. It previously came for free via a generated client's default
`rustls` feature; declare it explicitly.

### 2.1 — Imported from `aws_smithy_runtime`

Example: `aws_smithy_runtime::client::http::hyper_014::HyperClientBuilder`

**Immediate fix** — add the `tls-rustls` feature to `aws-smithy-runtime`:

```toml
# before
aws-smithy-runtime = "1"
# after
aws-smithy-runtime = { version = "1", features = ["tls-rustls"] }
```

`tls-rustls` enables `connector-hyper-0-14-x`, which provides the builder — the same
feature a generated client used to provide for you.

### 2.2 — Imported from `aws-smithy-http-client`

Example: `aws_smithy_http_client::hyper_014::HyperClientBuilder`

**Immediate fix** — add the `legacy-rustls-ring` feature to `aws-smithy-http-client`:

```toml
# before
aws-smithy-http-client = "1"
# after
aws-smithy-http-client = { version = "1", features = ["legacy-rustls-ring"] }
```

`legacy-rustls-ring` enables `hyper-014`, which provides the builder.

### Recommended migration (both 2.1 and 2.2)

Move to the **shared client builder in `aws-smithy-http-client`** built on hyper 1.x:
[`aws_smithy_http_client::Builder`](https://docs.rs/aws-smithy-http-client/latest/aws_smithy_http_client/struct.Builder.html)
(behind the `default-client` feature). This removes the legacy stack entirely — you
won't need `tls-rustls`, `legacy-rustls-ring`, or `connector-hyper-0-14-x`.

How much work this is depends on *why* you used `HyperClientBuilder`:

- **You only needed a default HTTPS client** (no custom connector) — you likely
  don't need to build a client at all after migrating. The current default HTTP
  client is configured for you by a current `BehaviorVersion`; just drop the manual
  builder.
- **You customized TLS** (custom roots/CA certs, cipher suites, TLS provider) —
  configure this through the hyper 1.x
  [`ConnectorBuilder`](https://docs.rs/aws-smithy-http-client/latest/aws_smithy_http_client/struct.ConnectorBuilder.html),
  which exposes `tls_provider` and
  [`tls_context`](https://docs.rs/aws-smithy-http-client/latest/aws_smithy_http_client/tls/struct.TlsContext.html)
  (plus pooling, TCP, interface, and DNS options). Note the TLS provider is
  `rustls`/`aws-lc`/`s2n-tls`, not the legacy hyper-0.14 `hyper-rustls` stack.
- **You wrapped a fully custom connector** (a bespoke `tower`/hyper-0.14 connector —
  e.g. an interface-bound socket, a proxy tunnel, an in-sim/turmoil transport, or a
  custom mTLS connector) — there is **no drop-in 1:1 replacement**: the hyper 1.x
  `ConnectorBuilder` configures smithy's own connector rather than accepting an
  arbitrary one. Re-express your need with the `ConnectorBuilder` knobs where
  possible (`tls_context`, `build_with_resolver` for custom DNS, interface binding,
  proxy config). If your connector genuinely can't be expressed that way, confirm the
  supported path with the smithy-rs team before removing the legacy feature — for
  these packages the legacy opt-in may need to stay until an equivalent exists.

See also the SDK dev guide,
[Configuring HTTP-level settings](https://docs.aws.amazon.com/sdk-for-rust/latest/dg/http.html)
and [the hyper 1.x notes](https://docs.amazonaws.cn/en_us/sdk-for-rust/latest/dg/hyper1.html).

---

## Case 3 — You use `default_http_client_plugin`

Example: `aws_smithy_runtime::client::default_http_client_plugin`

This is now gated behind `tls-rustls` because it internally uses
`BehaviorVersion::v2024_03_28`.

**Immediate fix** — add the `tls-rustls` feature to `aws-smithy-runtime`:

```toml
aws-smithy-runtime = { version = "1", features = ["tls-rustls"] }
```

**Recommended migration** — this function was never intended to be public and is
deprecated. Configure your HTTP client through a current `BehaviorVersion` (which
installs an appropriate default HTTP client plugin for you) rather than calling it
directly.

---

## Case 4 — You use legacy test utilities

The `test-util` feature currently enables `legacy-test-util`, which pulls in the
hyper-0.14 test connector (`connector-hyper-0-14-x`) and http-0.2 replay helpers.

**Immediate fix** — opt into `legacy-test-util` explicitly on `aws-smithy-runtime`
(keep it in `[dev-dependencies]` so it never reaches production code):

```toml
[dev-dependencies]
aws-smithy-runtime = { version = "1", features = ["test-util", "legacy-test-util"] }
```

**Recommended migration** — move your tests to the hyper 1.x test utilities in
[`aws_smithy_http_client::test_util`](https://docs.rs/aws-smithy-http-client/latest/aws_smithy_http_client/test_util/index.html)
so you no longer need `legacy-test-util`. Where you used the legacy replay client's
`take_requests()` / hyper-0.14 connector, switch to the current `test-util` mock
transport on http 1.x. Once migrated, drop `legacy-test-util`.

> **Generated packages:** if the `test-util` → `legacy-test-util` wiring lives in a
> generated client's `Cargo.toml`, don't hand-edit it. The generated `test-util`
> feature includes `aws-smithy-runtime/legacy-test-util` **only while
> `includeLegacyClient` is `true`** (see Case 1.3); setting it to `false` drops
> `legacy-test-util` from the generated crate automatically. Fix it via the
> `includeLegacyClient` codegen config in `smithy-build-template.json` and regenerate.

---

## General guidance

- **Keep legacy features out of production closures.** Cargo unifies features across
  normal and dev dependencies, so a legacy feature enabled on a normal dependency —
  or reached transitively from one — lands in your production build. Put test-only
  legacy features on `[dev-dependencies]` and verify with
  `grep '^name = ' Cargo.lock` that you don't resolve two `hyper` versions.
- **The opt-in features are temporary.** They exist so you can unblock now and
  migrate deliberately. Plan to remove them; the legacy stack will eventually be
  removed.
- **Questions / help:** <add owning-team contact, wiki, or SIM link here before
  sharing>.

---

## References

- smithy-rs PR [#4755](https://github.com/smithy-lang/smithy-rs/pull/4755) — sets up the config and features for making the legacy client opt-in.
- [Changes to the default HTTPS client stack](https://github.com/awslabs/aws-sdk-rust/discussions/1257) — background on the hyper 1.x / aws-lc default.
- AWS SDK for Rust dev guide:
  - [Using behavior versions](https://docs.aws.amazon.com/sdk-for-rust/latest/dg/behavior-versions.html)
  - [Configuring HTTP-level settings](https://docs.aws.amazon.com/sdk-for-rust/latest/dg/http.html)
  - [hyper 1.x notes](https://docs.amazonaws.cn/en_us/sdk-for-rust/latest/dg/hyper1.html)
- Rustdoc:
  - [`aws_config::BehaviorVersion`](https://docs.rs/aws-config/latest/aws_config/struct.BehaviorVersion.html)
  - [`aws_smithy_http_client::Builder`](https://docs.rs/aws-smithy-http-client/latest/aws_smithy_http_client/struct.Builder.html) (shared hyper 1.x client builder)
  - [`aws_smithy_http_client::test_util`](https://docs.rs/aws-smithy-http-client/latest/aws_smithy_http_client/test_util/index.html) (hyper 1.x test utilities)
