# Prism

Prism is a small, statically typed programming language with runtime
reflection, made for a problem of Princeton COSCON 2026. This repository
holds everything you need to write and test a solution: the `prism`
command, the language reference and example programs.

## Download

Pick the archive for your machine from the
[latest release](https://github.com/benaepli/prism-coscon/releases/latest):

| Your machine | Archive |
| --- | --- |
| macOS, Apple silicon or Intel | `prism-v0.1.0-macos-universal.tar.gz` |
| Windows, x86-64 | `prism-v0.1.0-windows-x86_64.zip` |
| Linux, x86-64 | `prism-v0.1.0-linux-x86_64.tar.gz` |
| Linux, arm64 | `prism-v0.1.0-linux-aarch64.tar.gz` |

On macOS and Linux, downloading from a terminal avoids the warnings a
browser download can cause:

```bash
curl -LO https://github.com/benaepli/prism-coscon/releases/download/v0.1.0/prism-v0.1.0-macos-universal.tar.gz
tar -xzf prism-v0.1.0-macos-universal.tar.gz
cd prism-v0.1.0-macos-universal
./prism run examples/basics.prism
```

Each archive holds the `prism` command, a `README.txt`, the language
reference and the examples. Nothing needs installing.

## Using it

Open a terminal in the unpacked folder. On Windows write `.\prism.exe`
where this page writes `./prism`.

```bash
./prism run examples/basics.prism         # run a program
./prism check solution.prism              # type-check it without running it
./prism grade solution.prism              # grade a solution, every stage
./prism grade solution.prism --stage 1    # grade one stage
./prism fmt solution.prism                # format a file in place
./prism help grade                        # every option of a command
```

`prism grade` prints one line for each stage. Under a stage that failed it
shows the first test that failed: the types involved, the value, where your
result differs or the runtime error with its trace, and a command that runs
that one test again.

Save programs as UTF-8 without a byte order mark.

## If your system blocks the program

- **macOS** may refuse to open a copy that a browser downloaded, because
  the binary is not signed by an Apple developer. Run this once in the
  unpacked folder, then start it again:

  ```bash
  xattr -d com.apple.quarantine prism
  ```

- **Windows** may show a SmartScreen warning. Run `prism.exe` from
  PowerShell or the Command Prompt, not by double-click. If it is blocked,
  run this once in PowerShell in the unpacked folder, or choose "More
  info", then "Run anyway":

  ```powershell
  Unblock-File .\prism.exe
  ```

- **Linux**: if the shell answers "Permission denied", run
  `chmod +x prism`.

## Reading

- [The language reference](docs/language.md). Start with the sections on
  reflection and streams.
- [The grammar](docs/grammar.md).
- [Example programs](examples). `reflection.prism` and `refs.prism` are the
  two closest to the problem.
