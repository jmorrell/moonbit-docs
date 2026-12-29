# Native CLI Quickstart

This tutorial builds a small MoonBit command-line tool that downloads a URL.
It uses the standard MoonBit layout for CLI projects:

- Keep argument parsing and core logic in the root library package.
- Keep `cmd/main` small and focused on wiring.
- Use `moonbitlang/core/async` for native IO.
- Test argument parsing without network access.

## Create the module

Run `moon new` to create a new module and enter the directory:

```bash
moon new download_cli
cd download_cli
```

By default, `moon new download_cli` creates the `username/download_cli` module with these files:

- `moon.mod`: module manifest (defaults to `preferred_target = "wasm"`).
- `moon.pkg`: empty root package manifest.
- `download_cli.mbt`, `download_cli_test.mbt`, and `download_cli_wbtest.mbt`: starter library and test files.
- `cmd/main/moon.pkg`: executable package manifest.
- `cmd/main/main.mbt`: starter entry point.
- Repository files: `.gitignore`, `.githooks/`, `.github/`, `AGENTS.md`, `LICENSE`, and `README.mbt.md`.

Delete the three starter source files that this tutorial replaces:

```bash
rm download_cli.mbt download_cli_test.mbt download_cli_wbtest.mbt
```

Keep the repository files.
You will replace the manifests and `cmd/main/main.mbt` in the next steps.

## Configure the module manifest

`moon.mod` is the **module manifest**.
It sets the module name, version, and default build **target**.

Replace `moon.mod` to set `preferred_target = "native"`.
Then `moon run`, `moon build`, and `moon test` default to the `native` target:

```{literalinclude} /sources/cli-quickstart/moon.mod
:language: moonbit
:caption: moon.mod
```

After you add the remaining files, your source tree matches this layout:

```text
download_cli
├── cmd
│   └── main
│       ├── main.mbt
│       └── moon.pkg
├── cli_test.mbt
├── config.mbt
├── download.mbt
├── moon.mod
└── moon.pkg
```

## Configure the root package manifest

Each package has a `moon.pkg` **package manifest**.
It lists the packages to import and sets package options.

Replace `moon.pkg` with the following configuration:

```{literalinclude} /sources/cli-quickstart/moon.pkg
:language: moonbit
:caption: moon.pkg
```

Both `moonbitlang/core/argparse` and `moonbitlang/core/async` ship in the standard library.
You do not need `moon add` to use them.
The `for "test"` block imports `moonbitlang/core/test` only when you run tests.

`moonbitlang/core/async` supports the `native` target best, and its API is not yet stable for 1.0.
Add `options("allow-experimental-packages": true)` to opt in explicitly and silence experimental-package warnings.

## Keep parsing in the library package

The root package defines the CLI interface and parses arguments into a typed `Config` struct.
The `command()` function sets the displayed program name to `moon-fetch`.

Create `config.mbt`:

```{literalinclude} /sources/cli-quickstart/config.mbt
:language: moonbit
:caption: config.mbt
:start-after: start config
:end-before: end config
```

## Put async IO behind one function

The `run` function performs the HTTP download.
If the user passes `-o`, it writes the response body to a file.
Otherwise, it writes the body to standard output.

Create `download.mbt`:

```{literalinclude} /sources/cli-quickstart/download.mbt
:language: moonbit
:caption: download.mbt
:start-after: start run
:end-before: end run
```

## Keep `cmd/main` thin

The `cmd/main` package builds the executable binary.
Its `moon.pkg` declares `pkgtype(kind: "executable")` so MoonBit links it as a program instead of a library.
It imports `username/download_cli` as `@app`, matching `name` in `moon.mod` verbatim.

Replace `cmd/main/moon.pkg`:

```{literalinclude} /sources/cli-quickstart/cmd/main/moon.pkg
:language: moonbit
:caption: cmd/main/moon.pkg
```

Keep `cmd/main/main.mbt` minimal: read `argv`, parse the config, and call `@app.run`.

Replace `cmd/main/main.mbt`:

```{literalinclude} /sources/cli-quickstart/cmd/main/main.mbt
:language: moonbit
:caption: cmd/main/main.mbt
:start-after: start main
:end-before: end main
```

## Test the pure logic

Parsing and config logic do not perform IO, so black-box tests need no network access.
In `_test.mbt` files, MoonBit imports the root package as `@download_cli` automatically.

Create `cli_test.mbt`:

```{literalinclude} /sources/cli-quickstart/cli_test.mbt
:language: moonbit
:caption: cli_test.mbt
```

Check for errors and warnings:

```bash
moon check --deny-warn
```

Run the tests:

```bash
moon test --deny-warn
```

## Run and build the CLI

Place `--` before CLI flags so `moon run` passes them to your binary.

Write the response body to standard output:

```bash
moon run cmd/main -- https://example.com/feed.xml
```

Write the response body to a file:

```bash
moon run cmd/main -- https://example.com/feed.xml -o feed.xml
```

Show the CLI help text:

```bash
moon run cmd/main -- --help
```

Build a native binary:

```bash
moon build --target native
```

MoonBit writes the binary to `_build/native/debug/build/cmd/main/main.exe`.

As the CLI grows, keep this same structure:

- Parse and validate inputs in the library package.
- Put side effects in a small set of `async` functions.
- Keep `cmd/main` focused on wiring.
