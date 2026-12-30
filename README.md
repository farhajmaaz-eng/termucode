# TermuCode

A minimal coding CLI for **Fedora proot-distro on Termux** — written in
[Blood](https://github.com/anomalyco/blood).

One small static binary (`tc`) that scaffolds projects, creates templated
source files, runs them with the right interpreter, and lists folders —
with friendly Fedora `dnf` hints when a runner is missing.

## Commands

```
tc init <name>      scaffold a project (README.md, .gitignore)
tc new <file>       create a file with a starter template
tc run <file> ...   run a file with its language runner
tc ls [dir]         list a directory: folders first, then files
tc help | --help    usage
tc --version        version
```

## Highlights

- **Templates** for `py sh js c cpp rs go blood html md` (unknown extensions
  become plain empty files).
- **Runners** for `py sh bash js mjs cjs lua rb pl php go blood c cpp rs`.
  `c`/`cpp`/`rs` are compiled to a temporary binary under `$TMPDIR`, run
  once, then cleaned up. The child process owns your terminal and its exit
  code becomes `tc`'s exit code.
- **Refuses to clobber**: `tc init`/`tc new` never overwrite existing files.
- **Proot-friendly errors**: a missing runner says what to install, e.g.
  `tc: not found: ruby (try: dnf install ruby)`.

## Build

Blood needs Clang 16+ and glibc's dev files (on a fresh Fedora proot-distro):

```sh
dnf install -y clang glibc-devel
```

Then, from this folder:

```sh
blood check && blood test     # verify
blood build termucode.main -o tc
install -m 755 tc /usr/local/bin/tc   # or any folder on PATH
```

> If `blood` picks up Termux's Android-targeting `clang` from `PATH`, point
> it at the Fedora one: `export BLOOD_CC=/usr/bin/clang`.

## Install a prebuilt binary (no toolchain needed)

CI builds `tc` for Linux x86_64 and arm64 on every tagged release. Inside the
Fedora proot-distro:

```sh
curl -sL https://github.com/farhajmaaz-eng/termucode/releases/latest/download/tc-linux-arm64 -o tc
install -m 755 tc /usr/local/bin/tc
tc --version
```

(x86_64 machines: use `tc-linux-x86_64` instead.)

## Layout

| File               | What it holds                                    |
|--------------------|--------------------------------------------------|
| `main.blood`       | CLI definition, dispatch, error reporting        |
| `lang.blood`       | Language table: runners and file templates       |
| `paths.blood`      | Small path/text helpers (`ext_of`, `stem_of`, …) |
| `run.blood`        | The `tc run` machinery (child processes)         |
| `scaffold.blood`   | `init` / `new` / `ls` implementations            |
| `main_tests.blood` | Tests (`blood test`)                             |
