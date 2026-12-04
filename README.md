# Go Programming Language — Solution Manual

A curated, runnable solution manual for every exercise in **"The Go Programming Language"** by Alan A. A. Donovan and Brian W. Kernighan.

The point is not to have answers. The point is to have answers that are worth reading: formatted, vetted, documented, and each one runnable with a single command.

<!-- Badges are added once CI is enabled (see docs/CONVENTIONS.md). -->

## What is inside

- **Examples from the book** — every listing that does something useful, named after the listing (e.g. `ch01/echo1`).
- **Exercises** — every numbered exercise, named after its number (e.g. `ch01/ex1.3`).
- **A chapter README per chapter** — what the chapter covers, the run command and real output for each program.

## How to run

You need Go 1.27.3 or newer. Everything runs from the repository root; no per-exercise setup, no `cd`.

```console
$ go run ./ch01/echo1 hello world
hello world
```

Programs that read arguments or stdin document their behaviour in the chapter README, together with a real sample output.

## Repository layout

```
gopldk/
├── ch01/              one directory per chapter
│   ├── README.md      run commands and real output for every program
│   ├── echo1/         book listing
│   └── ex1.3/         exercise 1.3
├── docs/
│   └── CONVENTIONS.md what "done" means here
├── go.mod             a single module for the whole repository
└── README.md
```

## Progress

| Chapter | Topic | Examples | Exercises |
|:---:|---|:---:|:---:|
| 1 | Tutorial | — | — |
| 2 | Program Structure | — | — |
| 3 | Basic Data Types | — | — |
| 4 | Composite Types | — | — |
| 5 | Functions | — | — |
| 6 | Methods | — | — |
| 7 | Interfaces | — | — |
| 8 | Goroutines and Channels | — | — |
| 9 | Concurrency with Shared Variables | — | — |
| 10 | Packages and the Go Tool | — | — |
| 11 | Testing | — | — |
| 12 | Reflection | — | — |
| 13 | Low-Level Programming | — | — |

Counts are filled in as chapters are completed.

## Quality bar

Every program in this repository passes the same checks before it is committed — formatting, vetting, building, and a recorded run with real output. The full checklist lives in [docs/CONVENTIONS.md](docs/CONVENTIONS.md), and the plan with the current position is in [docs/ROADMAP.md](docs/ROADMAP.md).

## References

- Alan A. A. Donovan, Brian W. Kernighan. *The Go Programming Language*. Addison-Wesley, 2015.
- [Effective Go](https://go.dev/doc/effective_go)
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
- [Google Go Style Guide](https://google.github.io/styleguide/go/)
- [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md)

## License

[MIT](LICENSE)
