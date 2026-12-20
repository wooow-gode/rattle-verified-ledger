# rattle-demo — a tiny verified ledger in Anthropic's Rattle

A small, complete demo of [Rattle](https://github.com/anthropics/rattle),
Anthropic's Rust-like, dependently-typed language in which programs carry
mathematical proofs of their contracts, checked down to the executable.

中文简介：这是一个用 Anthropic 新开源语言 Rattle 写的演示软件——一个带数学证明的微型账本核心。每个函数都带 requires/ensures 契约，构建时由证明助手 AnTT 逐条验证，证明不过就出不了二进制。演示证明了三件事：钳制后的值必在区间内、封顶存款永不超限也永不溢出、取款严格守恒（余额永不为负）。

> **Status: not yet build-verified by the author.** This code was written
> against Rattle's guide and examples but has not been compiled locally
> (the toolchain needs ~16 GiB of RAM for its first build). The GitHub
> Actions workflow in this repo is the build of record: if the badge is
> green, every contract below was proved by CI. If a proof goal is left
> open, `bazel run //ledger:ledger.dev` prints it with the facts it may
> use — answer it in `ledger/proofs/Lib.antt` rather than weakening a
> contract.

> **Rattle itself is a research preview.** Anthropic states it is not
> maintained, not accepting contributions, not security audited, and has
> known holes. Do not use it for production. This demo is for learning
> and experimentation only.

## What is proved

`ledger/` is plain Rattle. Each function states a contract in AnTT
(`ledger/specs/Lib.antt` defines the vocabulary), and the build fails
unless every contract is proved for **all** inputs:

| Function | Contract |
| --- | --- |
| `clamp(value, low, high)` | Requires `low ≤ high`; result equals the spec's `clamped` and lies in `[low, high]`. |
| `capped_deposit(balance, amount, cap)` | Requires `balance ≤ cap`; result is exactly `min(cap, balance + amount)` and never exceeds `cap` — no overflow, no panic. |
| `can_afford(balance, amount)` | Result is exactly `amount ≤ balance`. |
| `withdraw(balance, amount)` | Requires `amount ≤ balance`; ensures `result + amount = balance` — money is conserved, balances never go negative. |

All four are marked `#[total]`: they also always terminate and never panic.

`demo/` is the command-line shell in Rattle's Rust dialect. It clamps the
user's inputs to establish the ledger's preconditions, then deposits and
withdraws, printing each step. Amounts are in cents:

```
$ bazel run //demo -- 9000 5000 10000 3000
opening balance : 90.00
after depositing 50.00 (cap 100.00): 100.00
after withdrawing 30.00: 70.00
```

(Expected output; see the status note above.)

## Building

You need x86-64 Linux with AVX2, about 16 GiB of memory, gcc, and
[Bazelisk](https://bazel.build/install/bazelisk) installed as `bazel`.
Rattle is pinned to a specific upstream commit in `MODULE.bazel`
(`git_override` with `strip_prefix = "rattle"`, since the toolchain lives
in that folder of the upstream repo).

```sh
bazel build //...        # builds, and proves every contract
bazel run //demo -- 9000 5000 10000 3000
bazel run //ledger:ledger.dev   # incremental proof checking while editing
```

The first build downloads the Rust toolchain and checks Rattle's logic and
standard library proofs, so it takes a while; later builds are cached.
On a 16 GiB machine, cap parallelism: `--jobs=2 --local_ram_resources=12288`
(as the CI workflow does).

## Layout

```
MODULE.bazel                  pins anthropics/rattle to one commit
ledger/
  BUILD.bazel                 rattle_library
  src/lib.rt                  the four contracted functions
  src/tests.rt                #[test] cases (examples; the contracts cover all inputs)
  specs/Lib.antt              contract vocabulary (clamped, capped_sum)
  proofs/Lib.antt             default tactic for the proof goals
demo/
  BUILD.bazel                 rattle_binary
  src/main.rt                 Rust-dialect CLI shell
.github/workflows/build.yml   CI: build + prove + run on ubuntu-latest
```

## License

Apache-2.0, same as Rattle itself. See [LICENSE](LICENSE).

## CI status (2026-12-20)

The GitHub Actions workflow currently fails before compiling this code: upstream Rattle's Bazel rules expect a prebuilt `build/rattle` compiler binary inside the Rattle tree ("Download build/rattle first, or run ./bootstrap.sh"), and Anthropic has not published a downloadable binary yet. Bootstrapping from source takes 4-6 
hours and 32 GiB of memory, which exceeds free CI runners. Once a prebuilt compiler is published (or you bootstrap one locally and point the module override at that tree), the same workflow should build and prove the demo unchanged.
