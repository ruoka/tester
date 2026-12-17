# Release Policy

What counts as public, how versions are numbered, what breaks a consumer, and what has to
be true before a release is cut.

## Current status: v3.1.1

**`v3.1.1`** (17 December 2026) is the current **supported** SemVer release. It is a fix
release on `v3.1.0`: Ubuntu 26.04 CI installs libc++ from the distro when apt.llvm.org's
Release still carries SHA1, and parallel self tests each keep their own capture file.
The public surface is unchanged.

**`v3.1.0`** (24 October 2026) rejected a command that passes both `--tags` and a name
filter, points `first_failure` at the failing assertion, and added `--timeout`,
`--test-id`, per-test timeouts, and `summary.rerun_ids`.

**`v3.0.1`** (23 October 2026) is a fix
release on `v3.0.0`: CB skips `deps/<pkg>/deps/` and `deps/<pkg>/tests/` at any depth, so a
consumer that vendors a package at its root no longer collides on nested tester copies;
JUnit names stay `tester/…` when the runner runs from a consumer root; and `CMakeLists.txt`
compiles with CB's flags.

**`v3.0.0`** (4 August 2026) moved JSONL rebuild
and compile fields use `bmi_*` names (`version` 2), the object-cache profile is
`cb-object-cache-v4`, and `cb test --help` is CB usage rather than a forwarded
`test_runner` help. JUnit XML uses CI-readable `classname` / `name` (including
`path:line` and nested BDD step folding) for GitHub Actions test summaries.

**`v2.2.1`** (2 August 2026) validated imported BMIs and textual-header inputs before
two-phase modular object-only repairs reused a provider BMI.

**`v2.2.0`** (2 August 2026) added ready-edge compilation scheduling, early two-phase
BMI publication, bounded worker pools, overlapping source discovery with
standard-module work, and a full-profile-keyed shared `std.pcm` / `std.o` cache.

**`v2.1.3`** (2 August 2026) scoped project `-fmodule-file=` mappings to each
translation unit's direct and transitive imports. **`v2.1.2`** (2 August 2026) fixed
one-phase object recovery for reduced BMIs. **`v2.1.1`** (2 August 2026) fixed own-PCM
object recovery, aligned Make/CMake build trees and macOS LLVM linking, and stopped CB
from scanning top-level `build-*` output trees.

**`v2.1.0`** (2 August 2026) added `cb --modules=`, the CMake + Ninja build path, and
`posix_spawn` for CB subprocesses. **`v2.0.0`** (1 August 2026) was the first supported
modules-era release. The `v1.0.0` tag (27 November 2025) is a GitHub *pre-release* that
predates that surface; it is kept for history and is **not supported**.

Parents should pin a release tag or an explicit commit:

```bash
git submodule add https://github.com/ruoka/tester deps/tester
git -C deps/tester checkout v3.1.1   # or a later tag / deliberate commit
```

How a parent `tools/CB.sh` finds that checkout (`deps/tester` vs sibling `../tester` vs
`CB_FETCH_DEPS=1`) is in [README — Embedding & tester resolution](../README.md#embedding--tester-resolution).

**Nested pins.** If the parent also vendors packages that carry their own `deps/tester`
(cryptic, net4cpp, json4cpp), **every** nested `deps/tester` gitlink must be the **same
commit** as the parent's top-level pin. Bump those nested pointers with the parent pointer;
do not copy README/`docs/` from a newer pin into the nested tree. Ecosystem rule of record:
[YarDB `docs/versioning.md`](https://github.com/ruoka/YarDB/blob/master/docs/versioning.md).

`main` remains CI-gated on every push. Between tags, pin a commit deliberately —
compatibility promises apply to tagged releases, not to arbitrary `main` tips. What changed
is in [`CHANGELOG.md`](../CHANGELOG.md).

## What is public

| Surface | Contract |
|---------|----------|
| `import tester;` | The partitions re-exported by [`tester/tester.c++m`](../tester/tester.c++m) — `data`, `utils`, `basic`, `runner`, `assertions`, `behavior_driven_development`, `observer`, `console_observer`, `jsonl_observer`, `junit_observer` — plus the `tester::bdd` alias, `set_slowest`, and `set_run_argv` |
| `test_runner` CLI | The flags in `--help` and under [Running Tests](../README.md#running-tests) |
| Test JSONL | Event types and fields in [`docs/jsonl-schema.json`](jsonl-schema.json) (`schema: "tester-jsonl"`) |
| CB CLI | Subcommands and flags documented in [README](../README.md) and [`AGENTS.md`](../AGENTS.md) |
| CB JSONL | The build-phase events in the same schema file |
| `Makefile` | The alternative to CB for projects that build with make: the `module`, `tests`, `run_tests`, `examples`, and `clean` targets, the `build-make-<os>-<config>/{pcm,obj,lib,bin}` layout, and the `CXX` / `CXXFLAGS` / `PREFIX` / `TEST_TAGS` variables it reads from `config/compiler.mk` or a parent's |
| `tools/CB.sh` environment | `LLVM_PATH`, `CXX`, `CB_INCLUDE_FLAGS`, and the `CB_*` variables a parent repo sets |

Everything else may change in any release without notice: the internals of
`tester:engine`, the structure of [`tools/cb.c++`](../tools/cb.c++),
anything under `build-*/cache/` (only CB writes those files, and the documented fix for a
format change is `cache invalidate`), `tester/details/`, and the hidden `[.tag]` probe
fixtures the self-tests spawn.

## Versioning

Semantic versioning (`vMAJOR.MINOR.PATCH`), applied to the public surface above.

| Bump | Means |
|------|-------|
| MAJOR | Something public was removed or changed meaning: an exported name, a CLI flag, a JSONL field or event type, or the minimum toolchain |
| MINOR | Something was added: a matcher, an event, a flag, a field — existing usage keeps working unchanged |
| PATCH | A fix that leaves every documented behaviour intact |

After `v2.0.0`, breaking changes wait for a MAJOR. (The unsupported `v1.0.0` pre-release
does not define a compatibility baseline.)

**Modules-era major.** `v2.0.0` is the first modules-era line. Untagged / pre-JSONL history
(including `v1.0.0`) is treated as the prior major for SemVer purposes.

**JSONL.** Consumers must ignore unknown fields and unknown event types — adding either is
MINOR, which is why a new event never forces a schema version bump. The `version` field
increments only when an existing field disappears or changes meaning, and that is MAJOR.
The rule agents rely on — parse stdout, read the last `summary`, never infer pass/fail
from the exit code alone — is part of the contract, not an implementation detail.

**Toolchain.** Every release states its minimum compiler. Raising it is MAJOR: a consumer
cannot adopt the release without upgrading its own toolchain, which is a breaking change
whatever the source compatibility.

**Product vs dependency.** A consumer's own SemVer (e.g. YarDB) is independent of tester's
major. Bumping tester MAJOR does not by itself bump the product.

**No bump required.** Self-test-only, docs-only, or CI-only changes that leave the public
surface above unchanged do **not** require a new SemVer tag. Consumers updating their own
`*.test.c++` to a newer assertion form (e.g. after a deprecation) likewise do not, by
themselves, force a consumer product/library tag — see
[YarDB versioning — When not to bump](https://github.com/ruoka/YarDB/blob/master/docs/versioning.md#when-not-to-bump).

## Deprecation

A public name that is going away is first marked deprecated, with its replacement named in
the same place, kept working for at least one MINOR, and removed only in a MAJOR. The
instance form of `check_throws_as` / `require_throws_as` — which discarded the value and
existed only to deduce the type — is the standing example: it still compiles, it warns, and
it names `check_throws_as<E>(callable)` in the warning.

## Release criteria

A release is cut when all of these hold. There is no schedule — the criteria decide.

1. **CI green on Linux** for both `debug` and `release`: the `[self]` suite under both
   `--jobs=1` and `--jobs=$(nproc)`, the full standalone suite under both job modes, the
   failure-demo gate, JSONL schema validation, CB smoke, MCP smoke, the Makefile lane
   (`debug` and `release`: `make tests` + `[self]`, warning-free), and the CMake + Ninja
   lane (`debug` and `release`, warning-free, `[self]` plus the standalone suite).
2. **The same suites run by hand on macOS**, against a locally built LLVM, until a
   hosted runner ships a clang that can build C++23 modules and the lane becomes
   automatic.
3. **Both alternative build paths build and their runners pass**, warning-free: `make tests`
   and a fresh `cmake -G Ninja` configure plus build. CI gates them on every push
   (`makefile-build-and-test`, `cmake-ninja-build-and-test`); a release re-checks them on a
   clean tree. CB also surfaces compiler warnings from units it compiles (`diagnostics` on
   successful `compile_end` / `link_end` in `--jsonl=failures`), so neither is the only
   place `-Wall` noise is visible.
4. **[`docs/repository-technical-review.md`](repository-technical-review.md) rates the
   repository at or close to 9 / 10**, or an explicit release note accepts the current
   score with named residual risks. The review is re-run against the tree, with its claims
   verified rather than carried forward.
5. **No High priority item open** in that review that the release notes do not acknowledge.
6. **Documentation agrees with the code.** README, `AGENTS.md`, `CONTRIBUTING.md`, and
   `docs/` are checked against the current CLI, event names, flags, and paths — verified,
   not assumed.
7. **[`CHANGELOG.md`](../CHANGELOG.md) is current.** Every change to the public surface
   lands in `Unreleased` with the change, not afterwards; cutting a release renames that
   section to the version and its date.
8. **The minimum toolchain is stated** in the README requirements and matches the release
   notes.
9. **Open PRs that affect the release surface are merged or closed**, and nested consumer
   `deps/tester` pins can be aligned to the tagged commit in the same bump wave.

## Cutting a release

```bash
# 1. Verify — all of it, on a clean tree
./tools/CB.sh debug clean
./tools/CB.sh debug test --jsonl=failures --jobs=1 --tags='\[self\]'
./tools/CB.sh debug test --jsonl=failures --jobs="$(nproc)" --tags='\[self\]'
./tools/CB.sh debug test --jsonl=failures --jobs=1
./tools/CB.sh debug test --jsonl=failures --jobs="$(nproc)"
./tools/CB.sh release build --build-tests --jsonl=failures
./tests/cb/smoke.sh
./tests/mcp/smoke.sh
./tests/jsonl/validate.py --require-schema
make clean && make run_tests TEST_TAGS='--tags=[self]'

# 2. Rename CHANGELOG.md's Unreleased section to the version + date;
#    update README requirements if the toolchain moved

# 3. Tag on main, annotated
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin vX.Y.Z

# 4. Publish notes: highlights, breaking changes, minimum compiler, JSONL schema version
gh release create vX.Y.Z --title vX.Y.Z --notes-file release-notes.md

# 5. Align nested deps/tester pins in cryptic / net4cpp / json4cpp / YarDB to the tag
```

Release notes state, in this order: breaking changes and what to do about them, new
capabilities, fixes, the minimum compiler, and the JSONL `version`. A consumer should be
able to decide from the notes alone whether the upgrade is mechanical.

## Support window

The newest release only. No long-term backports: security-relevant fixes ship in the next
release, and if that is urgent the release is cut early rather than patched sideways.
