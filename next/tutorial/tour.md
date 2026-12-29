# A Tour of MoonBit for Beginners

This guide introduces MoonBit to new users.
It walks through a small example, from creating a project to writing tests and publishing a module.

For a direct language reference, see [the General Introduction](../language/index.md).

## Installation

### Install the VS Code extension

Install the [MoonBit extension](https://marketplace.visualstudio.com/items?itemName=moonbit.moonbit-lang) from the VS Code Marketplace.

### Install the toolchain

> (Recommended) If you installed the VS Code extension, run **Install moonbit toolchain** from the action menu.
> You can then skip the shell commands below.
> ![runtime-installation](/imgs/runtime-installation.png)

To install from the command line on Linux or macOS, run:

```bash
curl -fsSL https://cli.moonbitlang.com/install/unix.sh | bash
```

To install from the command line on Windows, run this command in PowerShell:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser; irm https://cli.moonbitlang.com/install/powershell.ps1 | iex
```

The installer places MoonBit in `$HOME/.moon` and adds it to your `PATH`.

If your shell cannot find `moon`, restart your terminal or VS Code.
To update MoonBit later, run the same install command again (or run `moon upgrade`).

Run `moon help` to list all subcommands.
In this guide, you will use `new`, `run`, `check`, `test`, `login`, and `publish`.

## Create the project

Create a new MoonBit module with `moon new <path>`.
Run these commands to create and enter the `examine` module:

```bash
moon new examine
cd examine
```

`moon new examine` creates this directory structure (hidden Git files omitted):

```text
examine
├── AGENTS.md
├── cmd
│   └── main
│       ├── main.mbt
│       └── moon.pkg
├── examine.mbt
├── examine_test.mbt
├── examine_wbtest.mbt
├── LICENSE
├── moon.mod
├── moon.pkg
├── README.mbt.md
└── README.md -> README.mbt.md
```

Each file and directory has a specific role:

- `moon.mod`: The module manifest. It sets the module name, version, dependencies, license, and preferred target.
- `moon.pkg`: The package manifest for the root package. It lists package imports and settings.
- `cmd/main/moon.pkg`: The package manifest for `cmd/main`. It sets `pkgtype(kind: "executable")` to mark the package as an executable entry point.
- `cmd/main/main.mbt`: The executable entry-point source file containing `fn main`.
- `examine.mbt`: The root library package source file.
- `examine_wbtest.mbt`: White-box tests that can access private items in the root package.
- `examine_test.mbt`: Black-box tests that can access only the public API of the root package.
- `README.mbt.md`: The documentation file that supports runnable MoonBit code blocks. `README.md` is a symbolic link to `README.mbt.md`.
- `AGENTS.md`: Project guidelines for coding agents.
- `LICENSE`: The license text (`Apache-2.0` by default).

Run the executable entry-point package to confirm your setup works:

```bash
moon run cmd/main
```

The command prints `Hello`.

Run all remaining commands in this guide from the `examine` directory.

## Example: Count students who passed an exam

In this example, you write a library that counts how many students pass an exam for a given passing score.

You will follow four steps:

1. Define the data types.
2. Declare the function signatures with placeholder bodies.
3. Write white-box tests.
4. Implement the functions and run the tests.

### Define data types

The [built-in data types](/language/fundamentals.md#built-in-data-structures) in MoonBit include:

- `Unit`
- `Bool`
- `Int32`, `UInt32`, `Int64`, `UInt64`, `Byte` (`Int` and `UInt` are aliases for `Int32` and `UInt32`)
- `Float`, `Double`
- `Char`, `String`
- `Array[T]`
- Tuples

You could store a student ID and score in a tuple, `(String, Double)`.
However, a tuple does not name its fields, so it is easy to confuse with unrelated pairs such as `(String, Double)` for height.

Define a [struct](/language/fundamentals.md#struct) to give the fields clear names.
Open `examine.mbt`, replace the starter comments, and add this `struct`:

```{code-block} moonbit
:class: top-level
struct Student {
  id : String
  score : Double
}
```

A student either passes or fails an exam.
Define an [enum](/language/fundamentals.md#enum) for the result.
Append this code to `examine.mbt`:

```{code-block} moonbit
:class: top-level
enum ExamResult {
  Pass
  Fail
}
```

### Declare functions

A [function](/language/fundamentals.md#functions) takes inputs and returns a result.

First, declare a function that checks whether one student meets a passing score.
Append this code to `examine.mbt`:

```{code-block} moonbit
:class: top-level
fn is_qualified(student : Student, criteria : Double) -> ExamResult {
  ...
}
```

This function accepts a `Student` and a `criteria` score of type `Double`.
It returns an `ExamResult`.
The `...` placeholder marks the function body as unimplemented for now.

Next, declare a function that counts how many students pass.
Append this code to `examine.mbt`:

```{code-block} moonbit
:class: top-level
fn count_qualified_students(
  students : Array[Student],
  is_qualified : (Student) -> ExamResult,
) -> Int32 {
  ...
}
```

Functions are first-class values in MoonBit.
You can store a function in a variable, pass it as a parameter, or return it from another function.
Here, `count_qualified_students` accepts an array of `Student` values and a predicate function of type `(Student) -> ExamResult`.

### Write white-box tests

Write tests before implementing the functions to define the expected behavior and catch regressions later.

Because the types and functions are still private, place these tests in `examine_wbtest.mbt`.
Open `examine_wbtest.mbt`, replace the starter comments, and add this test:

```{code-block} moonbit
:class: top-level
test "is qualified" {
  assert_eq(is_qualified(Student::{ id: "0", score: 50.0 }, 60.0), Fail)
  assert_eq(is_qualified(Student::{ id: "1", score: 60.0 }, 60.0), Pass)
  assert_eq(is_qualified(Student::{ id: "2", score: 13.0 }, 7.0), Pass)
}
```

Run `moon check`.
The check fails because `assert_eq` requires the compared type to implement two traits:

- `Eq`: compares two values for equality.
- `Debug`: formats values in failure messages.

A **trait** defines a set of operations that a type supports.
Replace the `enum ExamResult` definition in `examine.mbt` to derive both traits automatically:

```{literalinclude} /sources/language/src/testing/exam_test.mbt
:language: moonbit
:start-after: start exam traits
:end-before: end exam traits
```

For custom behavior, write an explicit [trait implementation](/language/methods.md#implementing-traits) instead of using `#derive`.

Next, append a second test to `examine_wbtest.mbt`:

```{code-block} moonbit
:class: top-level
test "count qualified students" {
  let students = [
    { id: "0", score: 10.0 },
    { id: "1", score: 50.0 },
    { id: "2", score: 61.0 },
  ]
  let criteria1 = fn(student) { is_qualified(student, 10.0) }
  let criteria2 = fn(student) { is_qualified(student, 50.0) }
  assert_eq(count_qualified_students(students, criteria1), 3)
  assert_eq(count_qualified_students(students, criteria2), 2)
}
```

This test uses [lambda expressions](/language/fundamentals.md#local-functions) to reuse `is_qualified` with two different passing scores.

Run `moon check`.
It reports unused-code and `todo` warnings, with 0 errors.

### Implement the functions

Replace the `is_qualified` function in `examine.mbt` with this implementation:

```{code-block} moonbit
:class: top-level
fn is_qualified(student : Student, criteria : Double) -> ExamResult {
  if student.score >= criteria {
    Pass
  } else {
    Fail
  }
}
```

In MoonBit, the last expression in a function is its return value.
Each branch of an `if` expression also evaluates to a value.

Now implement `count_qualified_students` in `examine.mbt`.
Below are three ways to write it.

#### Option 1: Index-based `for` loop

Replace `count_qualified_students` in `examine.mbt` with a [`for` loop](/language/fundamentals.md#for-loop) and a mutable counter:

```{code-block} moonbit
:class: top-level
fn count_qualified_students(
  students : Array[Student],
  is_qualified : (Student) -> ExamResult,
) -> Int32 {
  let mut count = 0
  for i = 0; i < students.length(); i = i + 1 {
    if is_qualified(students[i]) == Pass {
      count += 1
    }
  }
  count
}
```

#### Option 2: `for .. in` loop

An index-based loop performs a bounds check on `students[i]` and adds index boilerplate.
Replace `count_qualified_students` in `examine.mbt` with a [`for .. in` loop](/language/fundamentals.md#for--in-loop):

```{code-block} moonbit
:class: top-level
fn count_qualified_students(
  students : Array[Student],
  is_qualified : (Student) -> ExamResult,
) -> Int32 {
  let mut count = 0
  for student in students {
    if is_qualified(student) == Pass {
      count += 1
    }
  }
  count
}
```

#### Option 3: Iterator pipeline

You can also avoid mutable state by using an [iterator](/language/fundamentals.md#iterator).
Replace `count_qualified_students` in `examine.mbt` with:

```{code-block} moonbit
:class: top-level
fn count_qualified_students(
  students : Array[Student],
  is_qualified : (Student) -> ExamResult,
) -> Int32 {
  students.iter().filter(fn(student) { is_qualified(student) == Pass }).count()
}
```

Choose any one of the three implementations, then run:

```bash
moon test
```

Both tests pass (`Total tests: 2, passed: 2, failed: 0.`).

## Expose and test the public API

Your library passes its white-box tests.
Before other packages can use it, make its public items visible and verify them with [black-box tests](/language/tests.md#blackbox-tests-and-whitebox-tests).

### Move the tests to `examine_test.mbt`

1. Open `examine_test.mbt` and replace its starter comments with the two tests from `examine_wbtest.mbt`.
2. Delete both tests from `examine_wbtest.mbt`.
3. Run `moon test`.

The compiler reports errors because the package items are not public:

- `is_qualified` and `count_qualified_students` are unbound.
- `Student` is not a record type outside the package, so its `id` and `score` fields cannot be constructed.

By default, functions are private to their package (their directory).
Types are private or abstract to outside callers unless you expose them.
Black-box tests catch missing visibility modifiers before users do.

### Add visibility modifiers

Update `examine.mbt` as follows:

1. Add `pub(all)` before `struct Student` so callers can construct `Student` values and read its fields.
2. Add `pub(all)` before `enum ExamResult` so callers can construct and match `Pass` and `Fail`.
3. Add `pub` before `fn is_qualified` and `fn count_qualified_students` so callers can call both functions.

The updated declarations in `examine.mbt` look like this:

```{code-block} moonbit
:class: top-level
pub(all) struct Student {
  id : String
  score : Double
}

#derive(Eq, Debug)
pub(all) enum ExamResult {
  Pass
  Fail
}

pub fn is_qualified(student : Student, criteria : Double) -> ExamResult {
  if student.score >= criteria {
    Pass
  } else {
    Fail
  }
}

pub fn count_qualified_students(
  students : Array[Student],
  is_qualified : (Student) -> ExamResult,
) -> Int32 {
  students.iter().filter(fn(student) { is_qualified(student) == Pass }).count()
}
```

### Qualify symbols in `examine_test.mbt`

Replace the contents of `examine_test.mbt` with this code:

```{code-block} moonbit
:class: top-level
test "is qualified" {
  assert_eq(
    @examine.is_qualified(@examine.Student::{ id: "0", score: 50.0 }, 60.0),
    @examine.Fail,
  )
  assert_eq(
    @examine.is_qualified(@examine.Student::{ id: "1", score: 60.0 }, 60.0),
    @examine.Pass,
  )
  assert_eq(
    @examine.is_qualified(@examine.Student::{ id: "2", score: 13.0 }, 7.0),
    @examine.Pass,
  )
}

test "count qualified students" {
  let students : Array[@examine.Student] = [
    { id: "0", score: 10.0 },
    { id: "1", score: 50.0 },
    { id: "2", score: 61.0 },
  ]
  let criteria1 = fn(student) { @examine.is_qualified(student, 10.0) }
  let criteria2 = fn(student) { @examine.is_qualified(student, 50.0) }
  assert_eq(@examine.count_qualified_students(students, criteria1), 3)
  assert_eq(@examine.count_qualified_students(students, criteria2), 2)
}
```

Always prefix public items from the package under test with `@examine.` in `examine_test.mbt`.
This matches how external packages import and call your library.
If you omit `@examine.` on top-level symbols such as `is_qualified`, `Student`, or `count_qualified_students`, the compiler emits a `test_unqualified_package` warning (`[0025]`).
The explicit `Array[@examine.Student]` annotation tells the compiler which struct type the record literals belong to.

Run `moon test`.
Both tests pass with 0 errors and 0 warnings (`Total tests: 2, passed: 2, failed: 0.`).

## Publish the module

You can publish your module to [mooncakes.io](https://mooncakes.io), the MoonBit module registry.

1. Run `moon login` and follow the prompts to link your GitHub account.
2. Open `moon.mod` and change `name` to `"<your-github-username>/examine"`.
3. Run `moon check` to confirm the module configuration is valid.
4. Run `moon publish` to upload the module to mooncakes.io.

By default, new modules use the [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0.html) license.
To use another license, such as [MulanPSL 2.0](https://spdx.org/licenses/MulanPSL-2.0.html), update the `license` field in `moon.mod` and replace the contents of `LICENSE`.

## Next steps

You have created a MoonBit module, defined types and functions, written white-box and black-box tests, and learned how to publish it.

Continue exploring with the [interactive language tour](https://tour.moonbitlang.com) and [the General Introduction](../language/index.md).
