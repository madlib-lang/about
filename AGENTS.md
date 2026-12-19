# Madlib Reference & Style Guide

A single reference for the Madlib language: what it is, what it can do,
and how we choose to write it idiomatically.

The official language source of truth is
[madlib-lang/madlib](https://github.com/madlib-lang/madlib), specifically
its internal prelude at
[prelude/__internal__](https://github.com/madlib-lang/madlib/tree/master/prelude/%5F%5Finternal%5F%5F).
Applied patterns are verified against community code such as
[brekk/mad-docs](https://github.com/brekk/mad-docs),
[brekk/mad-literate](https://github.com/brekk/mad-literate), and
[brekk/party-bus](https://github.com/brekk/party-bus).

_Last verified: 2026-09-22._

# Part I: Language Reference

## 1. What Madlib is

A Haskell-_semantics_ language with a JavaScript-_surface_ syntax: ADTs,
pattern matching, currying, and type inference, but written with arrow
functions, braces, and C-style calls. The `pipe` primitive is defined in
the Haskell compiler source.

## 2. Syntax quick reference

| Concept | Form |
|---|---|
| Definition | `name = (args) => body` |
| ADTs | `type Maybe a = Nothing \| Just a` |
| Type signatures | `modX :: (a -> a) -> Maybe x -> Maybe x` |
| Currying | all functions curried; `add(5)` is partial application |
| If / else | expression, `else` mandatory: `if (c) { a } else { b }` |
| Ternary | `cond ? a : b` |
| String concat | `++` |
| Interpolation | `` `text ${show(x)} more` `` (backticks) |
| Pipe composition | `pipe(f1, f2, ...)(x)` — Ramda-style; applies `f1` to `x` first |
| List literals | `[a, b, c]` |
| Tuple literals | `#[a, b]` |

## 3. Records, ADTs, and pattern matching

### Records

Records express key-value containers with possibly differing types,
delimited by single curly braces.

```mad
alias CoolRec = {
  j :: Boolean,
  k :: Boolean,
  l :: String
}

myRecord :: CoolRec
myRecord = {
  j: true,
  k: false,
  l: "hello"
}
```

- **Field naming**: alphanumeric + underscores; no spaces, cannot start
  with a number.
- **Type identity by shape**: records with a different number of fields,
  or different field types, are distinct types — they cannot be mixed in
  a collection or used interchangeably as return types.
- **`alias` for record types**: a shape is named with
  `alias Name = { field :: Type, ... }`.
- **Spreading `alias` definitions**: one `alias` can be merged into
  another with `...`, adding fields. Only _one_ record definition can be
  spread — multiple `...Alias` entries in a single record are not
  currently valid.
- **Spreading record _values_**: literals merge the same way, again with
  at most one spread per literal.
- **Field access**: dot access (`person.name`) or the dot shorthand as a
  _function_ (`.name(person)`) — the latter is handy in pipelines like
  `pipe(.name, String.toLower)`.

### ADTs and pattern matching

```mad
type Ordering = LT | EQ | GT                 // singletons
type Color = Hex(String) | RGB(Integer, Integer, Integer)
type Character a b = Character(String, String, List a, b)
```

- Variant fields can hold type variables or other types.
- Pattern matching via `where`:

```mad
nextDay = (d) => where(d) {
  Mon => Tue
  Sun => Mon
}
```

- Inline destructuring in lambda args: `(Book(_, _, tags)) => ...`
  (`_` wildcard).
- `where` also matches on `Maybe`: `Just(x) => ...` / `Nothing => ...`.

## 4. Imports and aliases

```mad
import IO from "IO"                       // named from stdlib
import List from "List"                    // namespaced
import Party from "PartyBus"               // third-party package
import type { Maybe } from "Maybe"         // type import, deconstructed
import { fn } from "./File"                // named from local file
import Blah from "@/whatever"              // root-relative alias
```

- **`madlib.json`**: project-level config. Pins dependencies to tar.gz
  URLs, links C/C++ modules, defines root exports / executables.
- **`version.lock`**: pins exact dependency versions and resolves package
  interfaces deterministically.
- **Path aliases** are configured in `madlib.json` via `importAliases`.
  A common convention is `@/` for intra-project imports:

```mad
import VV from "@/Version"
```

- When a module's *namespace* and specific *members* are both needed,
  use two separate import statements. This is invalid:

```mad
import Maybe, { Just, Nothing } from "Maybe"   // ✗
```

  The valid form:

```mad
import Maybe from "Maybe"
import { Just, Nothing } from "Maybe"
```

## 5. Prelude modules and standard library

The standard library ships with the language. These are the canonical
module names to import against:

```text
Alternative.mad    Applicative.mad    Array.mad          Bifunctor.mad
Byte.mad           ByteArray.mad      Char.mad           Compare.mad
Control.mad        Crypto.mad         Date.mad           Dictionary.mad
Directory.mad      Either.mad         File.mad           FilePath.mad
Float.mad          Function.mad       Functor.mad        Http.mad
Integer.mad        IO.mad             Json.mad           List.mad
Math.mad           Maybe.mad          Monad.mad          MonadRec.mad
Network.mad        Number.mad         Parse.mad          PrettyPrint.mad
Process.mad        Random.mad         Scan.mad           Set.mad
Short.mad          Show.mad           Stream.mad         String.mad
StringBuilder.mad  Terminal.mad       Test.mad           Thread.mad
Tuple.mad          Url.mad            Wish.mad
```

### Commonly used modules

**IO** — stdin/stdout interfaces:

```mad
import IO from "IO"

main = () => {
  IO.put("no trailing newline")
  IO.putLine("with trailing newline")
  pipe(
    (x) => x + 5,
    IO.trace("two plus five"),
    (x) => ({x}),
    IO.pTrace("pretty trace records")
  )(2)
}
```

Prefer `IO.pTrace("label", value)` for user-facing debug output: it
pretty-prints and is `Show`-bound.

**Function** — combinator toolkit:

| Function | Behavior |
|---|---|
| `complement(f)` | inverts a predicate |
| `always(x)` | nullary function returning `x` (K combinator) |
| `identity(x)` | returns `x` (I combinator) |
| `equals(x)(y)` / `notEquals(x)(y)` | curried equality predicates |
| `ifElse(pred, onTrue, onFalse)(x)` | branch as a function |
| `when(pred, f)(x)` | apply `f` if `pred` holds, else pass through |
| `unless(pred, f)(x)` | apply `f` if `pred` fails, else pass through |
| `not(b)` | functional `!` |
| `noop(x)` | anything in, Unit out |

`when`/`unless` are `ifElse` with `identity` on the unused branch —
combinators designed for `pipe` threading.

**Test** — built-in test-writing module, tied to `madlib test`. Pairs
with `Random` for reproducible pseudo-random inputs.

**Random** — Mersenne twister for seeded randomness in tests.

### Gotchas

- `List.find` returns `Maybe`, not a sentinel value.
- JS-style names (`toLowerCase`, `head`) do not exist.
- `Nothing` is inert under `map` — `map(f, Nothing)` stays `Nothing`.
- Records are structurally typed but shape-exact: no subtyping between
  record shapes.
- Only a single `...` spread is allowed, in both `alias` definitions and
  record literals.

## 6. Types and interfaces

- Records are declared with `alias`, ADTs with `type`:

```mad
alias Package = { name :: String, owner :: String }
type PinType = TagPin | BranchPin | LocalPin | UnresolvedPin
```

- The boolean type is `Boolean`, not `Bool`.
- Optional values are `Maybe a`.
- Records are structurally exact: two records with different fields are
  distinct types — don't try to reuse one where the other fits.
- Lists are `[a, b, c]`; tuples are `#[a, b]`. Lists for homogeneous
  collections that get mapped/joined/reduced; tuples for fixed
  heterogeneous payloads.

### Interfaces & instances

Interfaces define the abstract contract; `instance` definitions map that
contract to a per-type implementation, keeping calls polymorphic across
ADTs.

- **Prelude-defined interfaces**: `Functor`, `Applicative`, `Monad`,
  `MonadRec`, `Alternative`, `Bifunctor` (in their own modules);
  `Semigroup`/`Monoid` and `Scan` (in Control.mad / Scan.mad).
- **Compiler-defined interfaces** (instances live in the prelude, the
  interface itself is internal): `Eq`, `Comparable` (Compare.mad), `Show`
  (Show.mad), `Json` (Json.mad).
- **Interface methods are used bare, unqualified** — `map`, `chain`,
  `compare`, `show`, `combine`, `scan`, `toJson` — for any type carrying
  the instance. `map(f)(someList)`, `map(f)(someWish)`, and
  `map(f)(someMaybe)` all work identically at the call site.
- **`List.map` and `Wish.map` are separate functions** — each module
  provides its own implementation — but they fulfill the same type
  signature and contract enforced by the interface construct. The
  bare-name rule exists because the contract is shared, not because the
  functions are.
- **Module prefixes are only for data-structure-specific functions that
  aren't interface methods**: `List.filter`, `List.reduce`,
  `String.split`, `Dict.get`, `Wish.parallel`, `Wish.chainRej`,
  `Wish.fulfill`, ...
- **Userland types get instances the same way** — write
  `instance Json Package { ... }` declarations, and `show`/`compare`/
  `toJson` then work on your types polymorphically. Prefer writing
  instances over bespoke per-type encode functions.
- **`derive` currently only works for `Comparable`** at the time of this
  writing. Other instances (`Show`, `Json`, `Eq`, `Semigroup`, ...) must
  be written out by hand.

## 7. Foreign language interfaces

Madlib integrates with JavaScript and LLVM; several affordances segment
code per target. (Full reference: mad-docs → Reference → External
Interfaces.)

- **Target-segmented code uses `#iftarget`** — never branch on target at
  runtime. Declare the same exported signature under
  `#iftarget js` / `#elseif llvm` / `#endif`:

```mad
#iftarget js
exit :: Integer -> {}
export exit = (code) => #- {
{Node}
  process.exit(code)
{/Node}
} -#
#elseif llvm
exit :: Integer -> {}
export exit = extern "exit"
#endif
```

  "Duplicated" declarations in the prelude are this pattern — one logical
  interface, one implementation per target, compiler-picked.

- **The Fence (`#- ... -#`) always carries a Madlib type signature** on
  the enclosing binding. Fenced contents are opaque to type inference; an
  unannotated fence is an unchecked hole.
- **The Fence: boundary typing.** A value coming *out* of the fence must
  be bound to a Madlib type at the boundary to be consumable. Without
  that binding, fenced expressions evaluate to `{}`:

```mad
import IO from "IO"

#- import { delimiter as slash } from "node:path" -#

main = () => {
  IO.pTrace(">>>", #- slash -#)          // prints ">>> {}"
  joined = #- "x" + slash + "a" -#       // "{}" too
}
```

  The fix: an inline boundary annotation, or a Madlib-level operation that
  forces the type:

```mad
#- import P from "node:path" -#
main = () => {
  a = (#- P.delimiter -# :: String)
  happy = "" ++ #- P.delimiter -#
  b = (#- "" + P.delimiter -# :: String)
  IO.pTrace("VVVV", #[a, happy, b])
}
```

- **Fence segments `{Node}` / `{Browser}`** subdivide JS code by runtime
  target within a single fence.
- **`extern "name"` requires an explicit type signature** — the compiler
  cannot infer type or context from LLVM declarations.
- **Linked LLVM builds** are declared in `madlib.json` via
  `"staticLibs": [ "./lib/build/libpickaxe.a" ]`.

---

# Part II: Style Guide

These are community conventions, not language requirements. They assume
familiarity with the alternatives and, in the case of `Study` and
`study/Cli`, an additional dependency install.

## 8. Imports and naming

- Import statements mirror the prelude module name:
  `import List from "List"`, `import String from "String"`,
  `import Http from "Http"`, `import Wish from "Wish"`, etc.
- Only two sanctioned shortenings, for typing economy:
  - `import Fn from "Function"`
  - `import Dict from "Dictionary"`
- `Maybe` is imported by name everywhere (it's used constantly), and
  unwrapping has dedicated sugar (see Section 10).

## 9. Function composition and pipes

- **Everything is a pipe.** Prefer `pipe(...)` chains of point-free
  stages; introduce a named lambda only when a value is referenced more
  than once or the chain becomes unreadable.
- **No `|>` pipeline operator.** `pipe` as a plain function call is fine.
- **Eta-reduce identity closures.** `(a) => someFunction(a)` becomes
  `someFunction`.

```mad
chain((rows) => fetchAllManifests(rows))    // ✗
chain(fetchAllManifests)                    // ✓
```

- **Prefer pipe composition over nested application parens.** Nested
  calls read inside-out:

```mad
chain(fetchAllManifests)(map(parseTable)(File.read("./table.md")))   // ✗
```

  As a pipe, stages read top-down in execution order:

```mad
pipe(
  File.read,
  map(parseTable),
  chain(fetchAllManifests),
)("./table.md")
```

- **Data-last argument order.** Design multi-argument functions so the
  varying/data argument comes last:

```mad
division = (a, b) => a / b
fiveOver = division(5)          // b => 5 / b
```

- **`$` placeholder for gaps.** Partially apply at any argument position:

```mad
valueOverFive = division($, 5)  // a => a / 5
```

  Prefer data-last ordering so `$` is the exception.

## 10. Maybe handling

Two coexisting forms, chosen by context — neither deprecates the other:

- **`??` sugar for direct-expression contexts** (record construction,
  `where` branches, named bindings):

```mad
latestTag: row.tag ?? ""
```

  Caveat: `??` does not compose in pipes — it cannot appear as a pipeline
  stage, since there's no intermediate value in hand to apply it to.

- **`Maybe.fromMaybe(defaultVal, maybeVal)` for piped/point-free contexts**
  — the data-last, partially applicable function form:

```mad
pipe(fetchTag, Maybe.fromMaybe("latest"), ...)
```

## 11. Testing

Madlib has three testing layers. `Test` is built in; `Study` and
`study/Cli` are ecosystem packages.

### Prelude `Test` module

Built-in, monadic test blocks:

```mad
import Test from "Test"

Test.test("description", () => do {
  _ <- Test.assertEquals(true, true)
  _ <- Test.assertEquals(expected, actual)
  return {}
})
```

Assertions return a `Test` value, so they are bound with `<-` inside
`do`. Use `_ <- ...` for discarded assertions. The last expression may be a
`return Test.assertEquals(expected, actual)`, but this is not preferred
because a failing assertion in a `<-` binding aborts the whole block.

### Ecosystem `Study` (table-driven specs)

For pure, data-driven fixtures. Prefer `Study` when you want reusable
test rigs, segmented reporting, or testing pure functions against
input/output tables.

- Spec files are named `<Thing>.spec.mad` and colocated with the module
  they test (e.g., `src/Version.spec.mad` alongside `src/Version.mad`).
- Build a reusable rig with `Study.report(fn)`, then invoke it with named
  cases:

```mad
testwithinRange = Study.report(Study.caseN2(VV.withinRange))
testwithinRange(
  "withinRange - FromVersion true",
  [#[#[FromVersion(Version(1, 0, 0)), Version(2, 0, 0)], true]],
)
```

- `Study.report(fn, "label", cases)` runs a single named fixture, where
  `cases` is a list of `#[input(s), expected]` tuples.
- `Study.caseN*` adapts curried functions of arity 2–7 to tuple-style
  fixtures: `caseN2`, `caseN3`, `caseN4`, `caseN5`, `caseN6`, `caseN7`.
- `Study.asyncReport` / `Study.reportAsync` run `Wish`-returning
  functions and assert on the resolved value; `Study.asyncFail` /
  `Study.failAsync` assert on the rejected value.

### `study/Cli` — executable tests

For testing command-line programs:

```mad
import Cli from "study/Cli"

Cli.powerpoint(
  "my-executable",
  "label for the test",
  [#[["arg1", "arg2"], "expected stdout"]],
)
```

It handles `Process.exec`, command printing, and rejection-to-test-failure
internally.

Use `Test` for behavior with setup and side effects; use `Study` for pure
function table tests; use `study/Cli` for executable output tests. Run
specs before tagging — they catch bugs that typecheck identically either
way.

## 12. References & authorities

- **Official language & prelude source of truth**:
  [madlib-lang/madlib](https://github.com/madlib-lang/madlib), especially
  [prelude/__internal__](https://github.com/madlib-lang/madlib/tree/master/prelude/%5F%5Finternal%5F%5F).
- **Most up-to-date language reference**:
  [brekk/mad-docs](https://github.com/brekk/mad-docs/) (main branch).
  [madlib.space](https://www.madlib.space/) may lag behind it.
- **Prelude module docs**: [madlib-lang.github.io/madlib](https://madlib-lang.github.io/madlib).
- **Applied examples**:
  [brekk/mad-literate](https://github.com/brekk/mad-literate),
  [brekk/party-bus](https://github.com/brekk/party-bus).
- **Programmatic access to repo content**: use raw endpoints
  (`raw.githubusercontent.com/...`); for human-facing links, use
  `github.com` URLs. Never store a raw URL where a readable one belongs,
  and never fetch from the HTML view.
