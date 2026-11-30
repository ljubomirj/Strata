# macbook2 production engine — base `13eedf552` (engine 0.1.59) + the adaptive-tier fix

This branch is the **exact source the macbook2 service runs**, kept so the recipe can be repeated
months later without re-deriving it.

| | |
|---|---|
| Branch | `macbook2/13eedf552-adapt-null-residency` (on `ljubomirj/Strata`) |
| Base | `13eedf552` — "serve: the #4677 stop bound on every backend, not only HIP", engine 0.1.59-metal |
| Fix commit | `69705ba25` — "metal: the adaptive tier needs the residency table…" |
| Tag | **`macbook2-prod-2026-11-30`** — annotated tag on `69705ba25`, the compiled commit |
| This file | the commit after it; **no engine source changes**, the binary built from `69705ba25` is unchanged |
| Built | `ninja -C build-metal strata`, 3 hunks in `src/program/generate.cpp`, +9/−1 |
| Runs on | M2 Max (96 GiB), macOS 27.2.1, engine 0.1.59-metal, `SDKROOT=…/MacOSX26.5.sdk` |

## Why this base and not `main`

`main` (0.1.70) SIGSEGVs on this Mac in every configuration we tried — with and without
`--spec`/`--mtp`, both `STRATA_METAL_STREAM` values, both `--ple-io` modes, both HC quantisations,
and with both the 27.2- and 26.5-SDK builds. `13eedf552` built from source generates correctly. The
`macbook2/upstream-main-adapt-null-residency` branch carries the same guard ported to `main`, for
whoever fixes the 0.1.70 regression.

## The bug

`host_res`, the expert residency table, is allocated only on the on-device hit path:

```cpp
// generate.cpp:9679
if (graph_hits && !o.no_capture && !o.no_token_graph && layer_dump == nullptr && half_dump == nullptr)
```

with `graph_hits = hit_fn != nullptr && !profile.empty() && !o.no_pool` — so **no `--expert-profile`
means no `host_res`**. But the adaptive tier is armed independently of that (defaults
`--adapt-every 4`, `--adapt-swaps 96`):

```cpp
// generate.cpp:12869
if (o.adapt_every > 0 && o.adapt_swaps > 0 && !all_experts_resident)
    drive.d.usage.assign((size_t) (g.n_layers * g.n_expert), 0.0f);
```

The tier's worker then ranked misses against an empty table and dereferenced
`host_res.data() == nullptr` on its first round: `SIGSEGV at 0x0`, thread `strata-adapt`, at
`generate.cpp:13203` (`if (r[e] < 0)`), instruction `ldr w8, [x19, x25, lsl #2]` with `x19 = 0`.

## The fix (3 hunks, `src/program/generate.cpp`)

```cpp
// 1. arm the tier only when the table it ranks against exists
if (o.adapt_every > 0 && o.adapt_swaps > 0 && !all_experts_resident && !host_res.empty())
    drive.d.usage.assign(...);

// 2. and 3. both `adapt` lambdas (the serial/pipeline one at 13187 and the speculative one at 20704)
if (host_res.empty()) return true;   // no residency table: no tier
```

No profile now means "the adaptive tier is off" (slower), not a crash.

## How this was found

The 18 `.ips` crash reports were all identical; the launcher was missing `--expert-profile`, so the
crashes looked like "dies above 64K context" and "dies with `--kv int8`". Both were false: the same
engine with the profile runs 131072, 262144 and 524288 (YaRN x2), and `--kv int8` too. Dropping only
`--expert-profile` from a known-good command reproduces the crash exactly, at any context length.

## Measured here (Qwen3.8-Flash-Next abliterated IQ3_S, 54.8 GB, PLE on SSD, launchd)

| context | decode (warm short / 2.7k prompt) | VRAM free |
|---|---|---|
| 65 536 | 45–52 / — | 26 529 MiB |
| 131 072 | works | — |
| 262 144 (shipped default) | 49.6 / 51.7, 42.0 at 2.7k | 18 644 MiB |
| 524 288 (YaRN x2, 524 416 cells) | 45.5 / 51.7, 39.0 at 2.7k | 8 131 MiB |
| no `--expert-profile` | 34.8–37.2, tier off | — |

Prefill 2 677 tokens: 9–10 s (macOS 15 has no MetalPerformancePrimitives, so the fast prompt path
falls back to the decode windows).

## Rebuild

```sh
git worktree add ../Strata-0159 macbook2/13eedf552-adapt-null-residency   # or check the branch out
cd ../Strata-0159
SDKROOT=/Library/Developer/CommandLineTools/SDKs/MacOSX26.5.sdk \
  cmake -G Ninja -S metal -B build-metal -DCMAKE_BUILD_TYPE=Release \
    -DMETAL_CPP_DIR=$PWD/third_party/metal-cpp -DSTRATA_GGML_DIR=$PWD/third_party/llama.cpp
ninja -C build-metal strata        # ~15 s incremental after the first build
```

The binary bakes absolute paths (the Metal kernel tree, `data/`, the ggml sources for the CPU expert
kernels), so build it **where it will run** — moving the directory afterwards means rebuilding there.
