# AGENTS.md

Instructions for AI coding agents working in this repository. `CONTRIBUTING.md` is the document for humans and covers the same ground at greater length; this file is the short version for an agent that edits files and runs commands, and it concentrates on the parts that are easy to get wrong.

## What this is

`awake` is a Windows keep-awake tool. A command line client (`awake.exe`) talks to a background daemon (`awake.daemon.exe`) over a single named pipe, and the daemon holds `ES_CONTINUOUS | ES_SYSTEM_REQUIRED` on a dedicated power thread so the machine does not fall asleep while work is running.

| Path | Contents |
|---|---|
| `common/` | Static library `awake_common`: console colors, configuration file, named pipe IPC, license gate, elevation check, process scan, wire protocol, time parsing |
| `main/` | Client: argument parsing, commands, status rendering, autostart, log export |
| `daemon/` | Daemon: state, logging, watch-list monitor, power thread, pipe server |
| `tests/` | Catch2 unit tests for the parsing and helper logic |
| `utils/` | Build scripts, test scripts, `devtool.py` |
| `docs/` | Review workflow, release checklist |

Four build targets: `awake_common` (static library), `awake` (`awake.exe`), `awake.daemon` (`awake.daemon.exe`) and `awake_tests` (unit tests, built unless `AWAKE_BUILD_TESTS=OFF`). Both executables link the static C runtime, so the output in `build/Release/` is portable.

## Build and verify

| Command | What it does |
|---|---|
| `utils\build.bat` | Configure and build Release into `build/Release/`. Wraps `utils/build.ps1`; needs Visual Studio with the MSVC x64 toolset, CMake and PowerShell 7. |
| `python utils\test\smoketest.py` | End-to-end CLI test. Prints `Summary: N passed, M failed`. |
| `ctest --test-dir build` | Unit tests. The `awake_tests` target can also be run directly. |
| `python utils\test\acceptance.py --tier auto` | Three-tier acceptance run. Required for daemon-core or wire-protocol changes. |
| `python utils\devtool.py hygiene` | The text rules CI enforces: ASCII, LF, trailing whitespace, final newline. |
| `python utils\devtool.py sign --base main` | Every commit on the branch must carry a GPG signature. |
| `python utils\devtool.py commit <paths> -F <msg> --push` | Stage, signed commit, signature check and push in one step. |

`python utils\devtool.py --help` lists the other six (`docs`, `sync`, `branches`, `reviews`, `gpg`, `selftest`). Prefer these over hand-assembled `git` and `gh` pipelines: each one exists because the manual version was typed wrongly at least once.

## Rules that are enforced or have bitten before

**Never edit generated files.** `common/include/version.h` is produced from `version.h.in` at configure time. The version is declared once, in the `project()` call in `CMakeLists.txt`; `AWAKE_VERSION_SUFFIX` handles pre-release suffixes. Changing a version anywhere else makes the smoke test fail.

**The wire protocol has one source of truth.** Verbs and `KEY=VALUE` fields live in `common/include/protocol.h`. `ParseStatusResponse` deliberately ignores unknown lines, which is what lets a newer daemon talk to an older client. Keep that property when adding a field.

**The power thread owns `SetThreadExecutionState`.** `ES_CONTINUOUS` is per-thread state, so every call must happen on the same thread, which is why the calls are confined to `daemon/src/power.cpp`. Calling it from a request handler silently breaks the keep-awake state.

**All text is ASCII.** Source, scripts and documentation must contain ASCII only. The check exempts `README.zh.md`, the local workspace directories (`.workbuddy/`, `.zcode/`), and the single language-switcher line in `README.md` that names the Chinese edition. `devtool.py hygiene` checks the git index rather than the working tree, because this repository is developed on a machine with `core.autocrlf=true`, where the working copy is CRLF while the index is LF.

**Markdown is one physical line per paragraph.** Do not hard-wrap prose; fenced blocks, tables and directory trees are exempt.

**Every new source file needs the Apache-2.0 header with the AI-generated notice.** Copy it from an existing file and use the comment syntax of that language.

## Change workflow

`main` is protected and protection also applies to administrators, so there is no direct push even for the repository owner.

1. Branch off `main`: `feat/`, `fix/`, `docs/`, `ci/`, `test/` or `chore/` plus a short description.
2. Commit with GPG signing. An unsigned commit is not acceptable even though `required_signatures` is currently off; verify with `devtool.py sign`, not with `git log --format=%G?`.
3. Push and open a pull request. CI starts with the pull request, not before it.
4. Wait for all three required checks: `Build and smoke test`, `Static analysis (/analyze)`, `Text hygiene`.
5. An independent account approves. Do not push again after the approval lands: `dismiss_stale_reviews` and `require_last_push_approval` invalidate it and force a second review.
6. Merge with a merge commit. Squash and rebase rewrite the signed commits and replace their signatures, so avoid both.

## Traps worth knowing

- `git log --format=%G?` starts gpg for every commit. When no agent is running it reports `N` for commits that are in fact signed, and on some machines it waits instead of failing. Read the `gpgsig` header out of the commit object instead; `devtool.py sign` does exactly that.
- A build that is piped into `head` or otherwise interrupted leaves a half-configured `build/` directory with empty compiler flags. Delete `build/` and reconfigure before drawing any conclusion about the toolchain.
- `git rev-parse origin/main` reads the local ref, which can be stale. To compare with the remote, ask the API for the commit (`gh api repos/<owner>/<repo>/commits/main --jq .sha`) and confirm the object is present with `git cat-file -e`.
- `cl.exe` writes its diagnostics in the console code page, which is GBK on this machine. Pipe it through `iconv -f GBK -t UTF-8` before grepping.
- Environment variables whose names differ only in case (`HTTPS_PROXY` and `https_proxy`) make MSBuild fail with a duplicate-item error. `utils/build.ps1` detects this and falls back to NMake; do not "fix" it by editing the registry.
- Failures reaching GitHub alternate between `502` (proxy layer) and `Timed out` (DNS layer). Check name resolution first; a retry loop is a workaround, not a diagnosis.
- Test scripts must explain their own failures. A check that reports "failed" without the command, exit code and output forces a manual re-run and is treated as a defect.

## Where the details live

| Question | File |
|---|---|
| How an agent should work in this repository | `AGENTS.md` (this file) |
| How to contribute, what is promised to stay compatible | `CONTRIBUTING.md` |
| How a pull request is reviewed | `docs/review-workflow.md` |
| How a release is cut | `docs/release-checklist.md` |
| What changed in each version | `CHANGELOG.md` |
| What the CLI does | `README.md`, `README.zh.md` |
| Security policy | `SECURITY.md` |
