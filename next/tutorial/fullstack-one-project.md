# Fullstack in One MoonBit Project

This tutorial builds a small fullstack app in one MoonBit module.
You will write one shared validation package and import it from two runnable packages:

- `frontend/` validates user input in the browser and calls the backend.
- `backend/` validates each request again and returns a JSON response.
- `shared/` holds the types and validation rules for both packages.

## Key Concepts

A MoonBit project uses two manifest files:

- `moon.mod` is the module manifest at the project root.
  It sets the module name, version, external dependencies, and allowed targets.
- `moon.pkg` is the package manifest in each package directory.
  It declares imports, package type, target limits, and compiler options.

This module uses `supported_targets` to keep target-specific code separate:

- `moon.mod` sets `supported_targets = "+wasm+wasm-gc+js+native"` for the whole module.
- `shared/moon.pkg` omits `supported_targets`, so the package stays target-agnostic.
- `frontend/moon.pkg` sets `supported_targets = "js"` for the JavaScript target.
- `backend/moon.pkg` sets `supported_targets = "native"` for the native target.

Both `frontend/` and `backend/` also declare `pkgtype(kind: "executable")`.
This setting marks a package as a runnable entry point with a `main` function instead of a library.

## Prerequisites

- Install the MoonBit toolchain (`moon`, `moonc`, and `moonrun`).
- Install `curl` for quick endpoint checks.
- Install `hurl` only if you want to run `make api-test` or `make verify-all`.

## Step 1: Create the Module Layout

Run `moon new` to create a starter module directory, then enter it:

```bash
moon new fullstack_one_project
cd fullstack_one_project
```

The starter template creates a single library package and a CLI entry point.
Remove those starter files and create the three package directories:

```bash
rm -rf cmd fullstack_one_project.mbt fullstack_one_project_test.mbt fullstack_one_project_wbtest.mbt moon.pkg
mkdir -p shared frontend backend
```

You can keep the generated files such as `.gitignore`, `README.md`, `README.mbt.md`, and `LICENSE`.
Your final layout will match this tree:

```text
fullstack_one_project
├── Makefile
├── moon.mod
├── backend
│   ├── api.hurl
│   ├── index.html
│   ├── main.mbt
│   └── moon.pkg
├── frontend
│   ├── main.mbt
│   └── moon.pkg
└── shared
    ├── moon.pkg
    ├── shared_test.mbt
    └── task.mbt
```

`moon new` writes a default module name like `username/fullstack_one_project` into `moon.mod`.
In this tutorial, `frontend/moon.pkg` and `backend/moon.pkg` import `moonbit-community/fullstack-one-project-doc/shared`.
Replace `moon.mod` with the manifest below so the module name and package imports match.
If you publish your module, rename `name` in `moon.mod` and both `shared` imports together.

```{literalinclude} /sources/fullstack-one-project/moon.mod
:language: moonbit
:caption: moon.mod
```

This manifest declares `moonbit-community/rabbita@0.16.4` for the frontend UI framework.
The `moon` tool downloads declared dependencies automatically when you run `moon check`, `moon test`, or `moon build`.

## Step 2: Create the Shared Package

The `shared` package defines the JSON contract and validation rules once.
It omits `supported_targets`, so it compiles for all module targets.

Create `shared/moon.pkg` to import the standard JSON package:

```{literalinclude} /sources/fullstack-one-project/shared/moon.pkg
:language: moonbit
:caption: shared/moon.pkg
```

Next, create `shared/task.mbt` to define the request, error, response, and validator:

```{literalinclude} /sources/fullstack-one-project/shared/task.mbt
:language: moonbit
:caption: shared/task.mbt
```

This file uses three MoonBit features:

- `suberror` defines a typed error value (`TitleValidationError`).
  Functions can `raise` it, and callers can handle it with `catch`.
- `#derive(Eq, ToJson, FromJson)` generates equality and JSON conversion methods from each type definition.
- `pub extend` exposes derived trait methods so importing packages can call them.

Now create `shared/shared_test.mbt` to verify validation rules, JSON encoding, and text formatting:

```{literalinclude} /sources/fullstack-one-project/shared/shared_test.mbt
:language: moonbit
:caption: shared/shared_test.mbt
```

## Step 3: Create the Frontend Package (`js`)

The `frontend` package runs in the browser and compiles only for the `js` target.
It uses Rabbita for state management and HTTP requests.

Create `frontend/moon.pkg`:

```{literalinclude} /sources/fullstack-one-project/frontend/moon.pkg
:language: moonbit
:caption: frontend/moon.pkg
```

Notice the import `"moonbit-community/rabbita/http" @rhttp`.
The `@rhttp` suffix is a package alias that gives the import a short local name.

Create `frontend/main.mbt` to validate input locally, send valid JSON to `/submit`, and display the response:

```{literalinclude} /sources/fullstack-one-project/frontend/main.mbt
:language: moonbit
:caption: frontend/main.mbt
```

## Step 4: Create the Backend Package (`native`)

The `backend` package compiles only for the `native` target.
It serves the HTML page, serves the built JavaScript bundle, and handles `POST /submit`.

Create `backend/moon.pkg`:

```{literalinclude} /sources/fullstack-one-project/backend/moon.pkg
:language: moonbit
:caption: backend/moon.pkg
```

The backend imports `moonbitlang/core/async` packages from the standard library.
Because these packages ship with the toolchain, you do not need to run `moon add`.
However, their API is not yet frozen for 1.0 and supports the `native` target best.
Add `options("allow-experimental-packages": true)` to opt in and silence experimental-package warnings.

Create `backend/index.html` for the browser page that loads the compiled frontend bundle:

```{literalinclude} /sources/fullstack-one-project/backend/index.html
:language: html
:caption: backend/index.html
```

Create `backend/main.mbt` to serve static files and validate incoming JSON requests:

```{literalinclude} /sources/fullstack-one-project/backend/main.mbt
:language: moonbit
:caption: backend/main.mbt
```

## Step 5: Add a Makefile and Run the App

Create `Makefile` in the module root to wrap the common build, run, and check commands:

```{literalinclude} /sources/fullstack-one-project/Makefile
:language: makefile
:caption: Makefile
```

Here is what the main targets do:

- `build-frontend` compiles `frontend` for the `js` target into `_build/js/debug/build/frontend/frontend.js`.
- `run-backend` starts the `native` HTTP server on `http://127.0.0.1:8080`.
- `check` runs `moon check --deny-warn --target all`.
- `test` runs `moon test --deny-warn --target all`.
- `api-test` builds the frontend, starts the backend temporarily, and runs Hurl tests.
- `verify` runs `check` and `test`.
- `verify-all` runs `verify` and `api-test`.
- `clean` removes `_build`.

Build the frontend and start the server from the module root:

```bash
make build-frontend
make run-backend
```

Open `http://127.0.0.1:8080/` in your browser to test the form.
Leave the server running if you want to run the `curl` checks in the next step.

## Step 6: Test the API

Hurl is a command-line tool that runs HTTP requests and checks responses from a plain-text file.
You only need Hurl if you run `make api-test` or `make verify-all`.

Create `backend/api.hurl` to define the automated HTTP checks:

```{literalinclude} /sources/fullstack-one-project/backend/api.hurl
:language: text
:caption: backend/api.hurl
```

Run the Hurl test suite from the module root:

```bash
make api-test
```

If you do not have Hurl installed, start the server with `make run-backend`.
Then run these `curl` commands in another terminal:

```bash
curl -i http://127.0.0.1:8080/
curl -i http://127.0.0.1:8080/frontend.js
curl -i -X POST http://127.0.0.1:8080/submit \
  -H "Content-Type: application/json" \
  -d '{"title":"Write docs"}'
curl -i -X POST http://127.0.0.1:8080/submit \
  -H "Content-Type: application/json" \
  -d '{"title":"bad #title"}'
curl -i -X POST http://127.0.0.1:8080/submit \
  -H "Content-Type: application/json" \
  -d '{"title":'
```

The endpoints return these results:

- `GET /` returns `200 OK` with HTML containing `<div id="app"></div>`.
- `GET /frontend.js` returns `200 OK` with the compiled JavaScript bundle.
- Valid `POST /submit` returns `200 OK` with `["Accepted","Write docs"]`.
- Invalid `POST /submit` returns `400 BadRequest` with `["ValidationError","ForbiddenHash"]`.
- Malformed JSON returns `400 BadRequest` with `"InvalidJson"`.

## Step 7: Verify Everything

Run all checks and tests for every target:

```bash
make verify
```

If Hurl is installed, run the full check including API tests:

```bash
make verify-all
```

This runs:

- `moon check --deny-warn --target all`
- `moon test --deny-warn --target all`
- `hurl --test backend/api.hurl`

You now have one MoonBit module where `frontend/` and `backend/` share one validation contract.
