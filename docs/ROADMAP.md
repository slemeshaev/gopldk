# Roadmap

Where the work stands, what comes next, and how a chapter is considered finished. Progress numbers live in the root [README](../README.md); the rules for code live in [CONVENTIONS](CONVENTIONS.md).

## How the work is sequenced

- Chapters run in book order, 1 to 13. Within a chapter, the listings come first, then the exercises, both in the order they appear in the book.
- Each listing and each exercise is its own directory and its own `main` package, so it can be read on its own.
- The English original is the source of truth for exercise text. No exercise is implemented from memory of its wording.
- Tasks are numbered in the working conversation; the repository tracks work by directory, not by task number.

## Current position

| | |
|---|---|
| Chapter | 1 — Tutorial |
| Done | repository skeleton, conventions, CI pending |
| Next | `ch01/echo1` — the first program |
| CI | enabled once the first `.go` file exists |

## When a chapter is finished

A chapter is closed when all of the following hold:

1. Every listing from the chapter that does something useful is present.
2. Every exercise from the chapter is present and passes the definition of done.
3. `chXX/README.md` has a row per program with the run command and real output.
4. The root progress table counts for that chapter are filled in.
5. `gofmt -l`, `go vet ./...`, `go build ./...` are clean and CI is green.
6. The chapter's questions have been answered in your own words and reviewed.

## Chapter plan

The middle column is what the chapter is really about — the thing worth being able to explain afterwards.

| Ch. | Focus | Proof that the chapter landed |
|:---:|---|---|
| 1 | Reading and writing Go: packages, imports, arguments, files, a first HTTP server | Programs that take input and produce output; the difference between a package and a program explained in your own words |
| 2 | Declarations, scope, lifetime, initialization order | Predict where a name is visible without running the compiler |
| 3 | Numbers, strings, `rune` vs `byte`, constants and `iota` | Explain why `len("привет")` is not 6, and what `iota` expands to in a realistic enum |
| 4 | Arrays vs slices, `map`, structs, JSON | Explain why appending to a slice passed by value sometimes loses data |
| 5 | Functions, variadics, closures, `defer`, `panic`/`recover` | Explain the order of `defer` evaluation and when `recover` does not help |
| 6 | Methods: value vs pointer receivers, embedding | Predict when a method call mutates the caller and when it does not |
| 7 | Interfaces: implicit satisfaction, `io`, `error`, type switches | Write an interface from the consumer side; explain why Go needs no `implements` |
| 8 | Goroutines and channels | Explain when a channel is better than a mutex, and see a goroutine leak |
| 9 | Shared state: mutexes, races, `-race`, `sync.Once` | Reproduce a race with `-race` and fix it |
| 10 | Packages, the `go` tool, build and module layout | Explain import paths, internal packages and how a module is laid out |
| 11 | Testing: table tests, benchmarks, coverage, examples | Write a test that fails for the right reason; read a benchmark result |
| 12 | Reflection | Explain when reflection is the right tool and when it is a maintenance cost |
| 13 | `unsafe`, alignment, cgo | Explain what `unsafe` breaks and why it is worth the risk here |

## Cadence

- At least one commit every day, however small.
- Session shape: warm-up drill, the concept in plain words, your prediction of the output, your code, review against the definition of done, your fixes, commit.
- Repeat the previous topics after three days and again after a week.
- Tests are added from chapter 11, then backfilled into earlier chapters where a test says something the example does not.
