# Conventions

Rules for every file in this repository. They exist so that a reader can open any directory, run one command, and compare the output with what is written down.

## Layout

- One module for the whole repository, declared in the root `go.mod`.
- One directory per chapter: `ch01` ... `ch13`.
- One directory per program inside a chapter, named after its identity in the book:
  - book listing: the listing name, lower case, no separators — `ch02/echo4`
  - exercise: `ex` plus the exercise number — `ch01/ex1.3`
- Programs that belong together get their own subdirectory rather than extra files in one directory, because Go allows only one `main` function per package.

## Anatomy of a program

```go
// Exercise 1.3 prints the arguments of a program joined by spaces.
//
//	go run ./ch01/ex1.3 hello world
package main
```

- The first comment is the exercise number (or the listing name) and the English text of the task, in one or two lines.
- A run example follows the text, indented so `go doc` renders it as code.
- `package main` and a `func main` that does one thing.
- No `init` functions, no global mutable state. Configuration comes from `flag` or arguments.

## Style

Follow [Effective Go](https://go.dev/doc/effective_go) and [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments). Points that come up most often here:

- Names are short but meaningful; no `myVar`, no `data1`.
- Early return over nesting; the happy path stays at the left margin.
- Errors are wrapped with `%w` and carry context: `fmt.Errorf("read %s: %w", name, err)`. No `errors.New` for something the caller may need to inspect.
- Errors are never discarded silently. Where the book omits error handling on purpose, a comment says so.
- Exported identifiers have doc comments starting with their name. Unexported ones get a comment only when the purpose is not obvious.
- Comments explain *why*, not *what*. No commented-out code, no dead branches.
- `interface{}` is written `any`.

## Definition of done

A program is finished when every line below is true.

1. `gofmt -l .` prints nothing.
2. `go vet ./...` is silent.
3. `go build ./...` succeeds.
4. The program runs from the repository root and produces the output recorded in the chapter README.
5. The file opens with the exercise number and the English task text.
6. No dead code, no unused imports, no placeholders.
7. Errors are handled or their omission is explained.
8. The chapter README row is filled in: run command plus real output.
9. The root progress table is updated.

## Commits

- One commit is one logical change, and the repository builds after every commit.
- English, in this format:

```
Short imperative title

- What changed and why
- What changed and why
```

- Working directly on `main` is fine for this repository. One commit a day is the floor, not the target. A branch and a pull request are optional and only worth the overhead when a change is large enough to want a separate review step.

## Testing

Tests appear from chapter 11, where the book introduces them. After that, earlier exercises get tests retroactively where a test says something the example does not.

## Continuous integration

CI runs on every push once the first program exists: `gofmt -l`, `go vet ./...`, `go build ./...`, and `go test ./...` after chapter 11.
