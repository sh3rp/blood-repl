# blood-repl

An interactive **Read-Eval-Print Loop (REPL)** for the [Blood](https://blood-lang.org) programming language, written in pure Blood.

## Features

- **Full Blood language support** — backed directly by your installed `blood` compiler (`blood run --dev` + persistent incremental `--db` store), so generics, traits, effects (`needs`/`provide`), `fails`/`try`/`catch`, structs, enums, `@derive`, ownership checks, and the full standard library work faithfully.
- **Persistent session state** — `let` bindings, mutations (`x += 1`, `v.push(42)`, `v.pop()?`), and top-level definitions (`fn`, `struct`, `enum`, `const`, `trait`, `impl`, `service`, `layer`) persist across turns.
- **Redefinition & rollback** — redefine any function, type, or constant cleanly; failed compilations or runtime traps roll back without corrupting your session.
- **Multiline input** — automatically detects unclosed `{ }`, `( )`, `[ ]`, triple-quoted / raw strings, and trailing continuations (`..>` prompt).
- **Friendly literals & non-`Show` handling** — bare expressions like `1 + 2`, `3.14`, and `let x = 10` automatically default to `i64`/`f64` (toggle exact compiler strictness with `:strict` / `--strict`), and values whose types don't implement `std.Show` still evaluate cleanly (`=> <MyType> (does not implement std.Show)`).
- **Exact compiler type inspection** — `:type <expr>` queries the Blood compiler for the inferred type of any expression.
- **Built-in docs & guides** — `:doc <symbol>` and `:guide [topic]` right at the prompt.
- **Interactive TTY line editor** — Left/Right/Home/End, Up/Down persistent history (`~/.blood_repl_history`), Ctrl-A/E/K/U/W/L/C/D, and Tab completion for `:commands` and session symbols, with seamless pipe/script mode fallback.

## Build & Run

```sh
cd blood-repl
blood build --release -o bin/blood-repl
./bin/blood-repl
```

Or run directly during development:

```sh
blood run
```

## CLI Usage

```sh
blood-repl                       # Interactive REPL
blood-repl -e '1 + 2 * 3'        # Evaluate an expression and exit
blood-repl -l helpers.blood      # Preload a .blood file before starting
blood-repl --strict              # Disable automatic i64/f64 defaulting on untyped literals
blood-repl --time                # Display compile + execution timings per turn
blood-repl --no-color            # Disable ANSI colors
```

## Example Session

```text
blood> 1 + 2 * 3
=> 7
blood> let x = 10
blood> x += 5
blood> x * 2
=> 30
blood> fn fib(n: i64) -> i64 {
   ..>     if n <= 1 { n } else { fib(n - 1) + fib(n - 2) }
   ..> }
defined fib
blood> fib(10)
=> 55
blood> :type [1i64, 2, 3]
[1i64, 2, 3] : [i64; 3]
blood> let v: Vec<i64> = []
blood> v.push(10)
blood> v.push(20)
blood> v
=> [10, 20]
blood> :save session.blood
Saved session to session.blood
```

## REPL Commands

| Command | Description |
| --- | --- |
| `:help`, `:h`, `:?` | Show commands and keyboard shortcuts |
| `:type <expr>`, `:t` | Show compiler-inferred type of `<expr>` |
| `:doc <symbol>`, `:d` | Show signature and docs for a stdlib or session symbol |
| `:guide [topic]` | Show `blood guide [topic]` |
| `:vars`, `:env` | List active definitions and statements in session |
| `:code`, `:show` | Print generated Blood source for the current session |
| `:undo` | Undo the last committed item or statement |
| `:clear`, `:reset` | Reset session state |
| `:load <path>` | Load definitions/statements from a `.blood` file |
| `:save <path>` | Export the session as a standalone `.blood` file |
| `:time` | Toggle per-turn timing output |
| `:strict` | Toggle strict mode (disable `i64`/`f64` literal defaults) |
| `:history` | Show recent command history |
| `:quit`, `:q`, `:exit` | Exit the REPL (or Ctrl-D) |

## Testing

```sh
blood test
blood check
blood lint
```
