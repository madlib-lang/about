# AGENTS.md

Context for agents working with Madlib code and this repo's project listings.

## Scope

- Madlib is a Haskell-semantics language with a JavaScript-like surface: ADTs, pattern matching, currying and type inference, written with arrow functions, braces and C-style calls.
- This repo lists Madlib [projects by domain](https://github.com/madlib-lang/about/blob/main/projects-by-domain.md) and [tabulates the published ones](https://github.com/madlib-lang/about/blob/main/published-projects.md).
- `◌` marks an unreleased project. Planned projects may be listed before their repos exist.
- Most projects are owned by `brekk`. These are not: madserver, madui, madmarkdown-parser, madmarkdown-renderer, madparser, maddoc, maddoc-cli, strata, madjwt, madpostgres, madsqlite, madraylib, madpanda3d, madreact, madlib-website (madlib-lang), and game-of-life and madchat (aboeglin).

## Sources of truth

- Language and prelude: [madlib-lang/madlib](https://github.com/madlib-lang/madlib), especially [prelude/__internal__](https://github.com/madlib-lang/madlib/tree/master/prelude/%5F%5Finternal%5F%5F).
- Most current language reference: [brekk/mad-docs](https://github.com/brekk/mad-docs) (main). [madlib.space](https://www.madlib.space/) may lag.
- Prelude docs: [madlib-lang.github.io/madlib](https://madlib-lang.github.io/madlib).
- Applied examples: [mad-literate](https://github.com/brekk/mad-literate), [party-bus](https://github.com/brekk/party-bus).
- For repo content, use `raw.githubusercontent.com` endpoints. Use `github.com` URLs in human-facing links. Don't fetch the HTML view.

## Syntax

- Definition: `name = (args) => body` / `add = (a, b) => a + b`. All functions are curried, so `add(5)` is partial application where `a` is 5. `$` can be used as a placeholder: `add($, 5)` sets `b` to 5 instead, while waiting for `a`.
- Type signatures look just like Haskell: `add :: Integer -> Integer -> Integer`. This comes before the concrete definition, and cannot be `export`ed.
- `if (c) { a } else { b }` is an expression and `else` is mandatory. Ternary: `c ? a : b`.
- String concat is `++`. Interpolation uses backticks: `` `text ${show(x)} more` ``.
- Lists are `[a, b]`. Tuples are `#[a, b]`. The boolean type is `Boolean`, not `Bool`.
- `pipe(f1, f2, ...)(x)` applies `f1` first.
- JS-style names such as `toLowerCase` and `head` do not exist.

## Records

- Declare with `alias Name = { field :: Type }`. Literals are `{ field: value }`.
- Field names are alphanumeric plus underscores, and cannot start with a number.
- Records are structurally typed but shape-exact. A different number of fields, or different field types, means a different type. They can't be mixed in a collection or used interchangeably as return types.
- Only one `...` spread is allowed, in both `alias` definitions and record literals.
- Field access is `p.name`. As a function it is `.name(p)`, e.g. `pipe(.name, String.toLower)`.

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

## ADTs and matching

- Declare ADTs with `type`. Variant fields can hold type variables or other types.
- Match with `where`. It also works on `Maybe`: `Just(x) => ...` / `Nothing => ...`.
- Lambda args can destructure: `(Book(_, _, tags)) => ...`, with `_` as a wildcard.
- `List.find` returns `Maybe`, not a sentinel.
- `map(f, Nothing)` stays `Nothing`.

```mad
type Ordering = LT | EQ | GT                 // singletons
type Color = Hex(String) | RGB(Integer, Integer, Integer)
type Character a b = Character(String, String, List a, b)

nextDay = (d) => where(d) {
  Mon => Tue
  Sun => Mon
}
```

## Imports

```mad
import IO from "IO"                        // named from stdlib
import List from "List"                    // namespaced
import Party from "PartyBus"               // third-party package
import type { Maybe } from "Maybe"         // type import, deconstructed
import { fn } from "./File"                // named from local file
import Blah from "@/whatever"              // root-relative alias
```

- A namespace and members cannot share one statement. Use two:

```mad
import Maybe, { Just, Nothing } from "Maybe"   // ✗ invalid

import Maybe from "Maybe"                      // ✓
import { Just, Nothing } from "Maybe"
```

- `madlib.json` holds dependencies (pinned to tar.gz URLs), C/C++ links, root exports, executables and `importAliases`. `@/` is the conventional alias for intra-project imports.
- `version.lock` pins exact dependency versions and resolves package interfaces deterministically.

## Standard library

Madlib's standard library is called Prelude, the same as Haskell.

Modules: Alternative, Applicative, Array, Bifunctor, Byte, ByteArray, Char, Compare, Control, Crypto, Date, Dictionary, Directory, Either, File, FilePath, Float, Function, Functor, Http, Integer, IO, Json, List, Math, Maybe, Monad, MonadRec, Network, Number, Parse, PrettyPrint, Process, Random, Scan, Set, Short, Show, Stream, String, StringBuilder, Terminal, Test, Thread, Tuple, Url, Wish.


## Main files

These are executable files which have a `main` function.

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
`main`'s type is `main :: List String -> {}` where the values applied are the arguments given to the executable:

```madlib
import IO from "IO"

main = (args) => {
  IO.pTrace("arguments", args) 
}
```
If the above file is named `Arguments.mad`, running `madlib run src/Arguments.mad -- hello world` will print something like:

```
arguments ["/build/src/Arguments.mjs", "hello", "world"]
```

`Function` combinators:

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

`Random` is a Mersenne twister, for seeded randomness.

## Interfaces

- Prelude interfaces: `Functor`, `Applicative`, `Monad`, `MonadRec`, `Alternative`, `Bifunctor` (own modules), `Semigroup`/`Monoid` (Control.mad), `Scan` (Scan.mad).
- Compiler-defined interfaces (instances live in the prelude): `Eq`, `Comparable`, `Show`, `Json`.
- Interface methods are used bare: `map`, `chain`, `compare`, `show`, `assoc`, `scan`, `toJson`. `map(f)(someList)`, `map(f)(someWish)` and `map(f)(someMaybe)` all work the same at the call site.
- `List.map` and `Wish.map` are separate implementations of one contract.
- Module prefixes are for non-interface functions: `List.filter`, `List.reduce`, `String.split`, `Dict.get`, `Wish.parallel`, `Wish.chainRej`, `Wish.fulfill`.
- Userland types get instances the same way. Write `instance Json Package { ... }` in preference to bespoke encode functions.
- `derive` works only for `Comparable`. Write `Show`, `Json`, `Eq`, `Semigroup` and the rest by hand.

```mad
alias Package = { name :: String, owner :: String }
type PinType = TagPin | BranchPin | LocalPin | UnresolvedPin
```

## Foreign interfaces

- Branch by target with `#iftarget js` / `#elseif llvm` / `#endif`, never at runtime. Declare the same exported signature in each branch. The prelude's duplicated declarations are this pattern.
- The fence `#- ... -#` must sit on a binding that has a Madlib type signature. Its contents are opaque to inference.
- Fenced values need a Madlib type at the boundary, or they evaluate to `{}`.
- `{Node}` and `{Browser}` segments subdivide JS code inside a fence.
- `extern "name"` needs an explicit type signature.
- Linked LLVM libraries are declared in `madlib.json`: `"staticLibs": [ "./lib/build/libpickaxe.a" ]`.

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

Boundary typing. Without a binding, fenced expressions print and concatenate as `{}`:

```mad
import IO from "IO"

#- import { delimiter as slash } from "node:path" -#

main = () => {
  IO.pTrace(">>>", #- slash -#)          // prints ">>> {}"
  joined = #- "x" + slash + "a" -#       // "{}" too
}
```

The fix is an inline annotation, or a Madlib operation that forces the type:

```mad
#- import P from "node:path" -#
import IO from "IO"



main = () => {
  unhappy = #- P.delimiter -#
  a = (#- P.delimiter -# :: String)
  happy = "" ++ #- P.delimiter -#
  b :: String
  b = #- "" + P.delimiter -#
  IO.pTrace("delimiter 4-tuple:", #[unhappy, a, happy, b])
}

```

## Style

These are community conventions, not language requirements.

- Import names mirror the module: `import List from "List"`. The only shortenings are `import Fn from "Function"` and `import Dict from "Dictionary"`. Import `Maybe` by name.
- Prefer everything being piped. Use `pipe(...)` chains of point-free stages. Name a lambda only if its value is used more than once or the chain is unreadable.
- Eschew usage of the pipeline `|>` operator. `pipe` as a plain function call is fine.
- Eta-reduce identity closures:

```mad
chain((rows) => fetchAllManifests(rows))    // ✗
chain(fetchAllManifests)                    // ✓
```

- Prefer pipes to nested application, so stages read in execution order:

```mad
chain(fetchAllManifests)(map(parseTable)(File.read("./table.md")))   // ✗

pipe(
  File.read,
  map(parseTable),
  chain(fetchAllManifests),
)("./table.md")                                                      // ✓
```

- Put the data argument last. Use `$` as a placeholder for easier partial application:

```mad
division = (a, b) => a / b
fiveOver = division(5)          // b => 5 / b
valueOverFive = division($, 5)  // a => a / 5
```

- `when` and `unless` are `ifElse` with `identity` on the unused branch. They are made for threading through `pipe`.
- Use `maybeValue ?? discreteValue` for Maybe defaults in direct expressions (record fields, `where` branches, bindings). It cannot be a pipe stage. This is equivalent to `Maybe.fromMaybe(discreteValue, maybeValue)`.
- In pipes use `Maybe.fromMaybe(default)`.

```mad
latestTag: row.tag ?? ""

pipe(fetchTag, Maybe.fromMaybe("latest"), ...)
```

- For debug output use `IO.pTrace("label", value)`. It pretty-prints and is `Show`-bound. Many userland projects use `party-bus` for this, as it provides a 1:1 interface with `IO.pTrace` but is conditional and filterable.

## Testing

- `Test` (prelude, run with `madlib test`) is for behavior with setup and side effects. Bind assertions with `<-` inside `do`, and use `_ <-` for discarded ones. A failing assertion in a `<-` binding aborts the whole block, failing-fast, consistent with `chain` operations.
- `Study` (package) is for pure functions, as `#[input, expected]` tables. Prefer it for reusable rigs, segmented reporting and input/output tables, as it does not fail-fast the same way.
- `study/Cli` is for executable output tests.
- Spec files are `<Thing>.spec.mad`, colocated with the module (`src/Version.spec.mad` beside `src/Version.mad`).
- Run specs before tagging a release.

```mad
import Test from "Test"

Test.test("description", () => do {
  _ <- Test.assertEquals(true, true)
  _ <- Test.assertEquals(expected, actual)
  return {}
})
```

`Study`:

- `Study.report(fn)` builds a reusable rig. `Study.report(fn, "label", cases)` runs one named fixture. `cases` is a list of `#[input(s), expected]` tuples.
- `Study.caseN2` to `Study.caseN7` adapt curried functions of arity 2 to 7 to tuple fixtures.
- `Study.asyncReport` / `Study.reportAsync` run `Wish`-returning functions and assert on the resolved value. `Study.asyncFail` / `Study.failAsync` assert on the rejected value.

```mad
testwithinRange = Study.report(Study.caseN2(VV.withinRange))
testwithinRange(
  "withinRange - FromVersion true",
  [#[#[FromVersion(Version(1, 0, 0)), Version(2, 0, 0)], true]],
)
```

`study/Cli` handles `Process.exec`, command printing and rejection-to-test-failure internally:

```mad
import Cli from "study/Cli"

Cli.powerpoint(
  "my-executable",
  "label for the test",
  [#[["arg1", "arg2"], "expected stdout"]],
)
```
