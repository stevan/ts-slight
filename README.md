# ts-slight

slight is a small Lisp whose control state lives in the runtime rather
than on the host's stack. This is its first implementation, an
interpreter in TypeScript. A process is a chain of continuations
(konts) and a mailbox, so forking, waiting, preemption, faults and
killing are ordinary operations on data the scheduler owns.

I wrote it mostly by hand, from July to September 2026. Claude helped
with some refactors, a few features and the design documents in
`docs/`; those commits carry a `Co-Authored-By` line.

It was followed by [ts-cpi](https://github.com/stevan/ts-cpi), a
larger interpreter with errors as values and a virtual clock, and then
by [a64-slight](https://github.com/stevan/a64-slight), a native
compiler built by an AI agent to my design, which began from this
one's language and fifteen of its examples.

## Example

```lisp
; A counter is a process: its state is the argument of a function
; that waits for a message, then calls itself.
(defun counter (n)
    (let msg (recv))
    (case (head msg)
        (:inc (counter (+ n 1)))
        (:get (send (head (tail msg)) n)
              (counter n))))

(let c (fork (counter 0)))
(dotimes 0 3 (lambda (i) (send c (list :inc))))
(send c (list :get $$))
(pprint (recv))
(kill c)
```

This prints `3`. `fork` evaluates an expression in a new process,
`send` puts a value in a process's mailbox, `recv` takes the next
message and `$$` is the current process. `recv` is an ordinary call: it
can go anywhere, since a waiting process is only its kont chain.

## Running it

You need Node 22.18 or later, which runs the TypeScript as it is.

```
node bin/slight.ts examples/ping-pong.slight
npm install       # once: typescript, for the tests
npm test          # type-check, build to js/ and run tests/
```

`examples/` has 27 programs: actors (ping-pong, a tournament, the game
of life), objects as closures and as processes, a meta-circular
interpreter that time-slices two evaluations, hot code reload, a text
editor and a window manager for the terminal, and `million-forks`, a
chain of a million processes passing a message along.

## Design

- **Control state is data.** Every pending computation is an explicit
  kont chain (`src/konts.ts`, `src/strand.ts`), so a process can be
  suspended at any depth: `examples/meta-circular.slight` yields in the
  middle of a meta-evaluation.
- **A deterministic scheduler.** Single-threaded and cooperative, with
  a FIFO run queue and a quota of steps per turn. Everything that
  touches the outside world (timers, files, the terminal, the clock)
  crosses one syscall boundary. A killed process faults with `KILLED`
  and a trace, and processes that can never run again fault with
  `DEADLOCKED` instead of hanging.
- **Actors over immutable terms.** `fork`, `send`, `recv`, `join` and
  `kill`. Terms never change, so interleaving cannot corrupt state.
- **The outside world as messages.** `connect` subscribes a process to
  an event source such as key presses, which arrive in its mailbox; a
  test runs the same process against a scripted source
  (`tests/400-connect-test.ts`).
- **Late binding.** Global functions are looked up by name when they
  are called, so redefining one changes every running server loop at
  its next call (`examples/hot-code-reload.slight`).

## Status

An experiment, no longer developed; work on it stopped in September
2026. [`docs/vision.md`](docs/vision.md) says where it was meant to go,
a live image of actors over a mergeable store, and
[`docs/roadmap.md`](docs/roadmap.md) the steps toward it.
`docs/NOTES-*.md` are working notes.

## Licence

Copyright (c) 2026 Stevan Little. Released under the MIT License; the
text is in [`LICENSE`](LICENSE).
