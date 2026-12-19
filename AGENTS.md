# AGENTS.md

Context for agents working with Madlib code and this repo's project listings.

## Scope

- Madlib is a Haskell-semantics language with a JavaScript-like surface: ADTs, pattern matching, currying and type inference, written with arrow functions, braces and C-style calls.
- This repo lists Madlib projects by domain and tabulates the released ones.
- `◌` marks an unreleased project. Planned projects may be listed before their repos exist.
- Most projects are owned by `brekk`. These are not: madserver, madui, madmarkdown-parser, madmarkdown-renderer, madparser, maddoc, maddoc-cli, strata, madjwt, madpostgres, madsqlite, madraylib, madpanda3d, madreact, madlib-website (madlib-lang), and game-of-life and madchat (aboeglin).

## Sources of truth

- Language and prelude: [madlib-lang/madlib](https://github.com/madlib-lang/madlib), especially `prelude/__internal__`.
- Most current language reference: [brekk/mad-docs](https://github.com/brekk/mad-docs) (main). [madlib.space](https://www.madlib.space/) may lag.
- Prelude docs: [madlib-lang.github.io/madlib](https://madlib-lang.github.io/madlib).
- Applied examples: [mad-literate](https://github.com/brekk/mad-literate), [party-bus](https://github.com/brekk/party-bus).
- For repo content, use `raw.githubusercontent.com` endpoints. Use `github.com` URLs in human-facing links. Don't fetch the HTML view.

## Syntax

- Definition: `name = (args) => body`. All functions are curried, so `add(5)` is partial application.
- Type signature: `modX :: (a -> a) -> Maybe x -> Maybe x`.
- `if (c) { a } else { b }` is an expression and `else` is mandatory. Ternary: `c ? a : b`.
- String concat is `++`. Interpolation uses backticks: `` `x ${show(x)}` ``.
- Lists are `[a, b]`. Tuples are `#[a, b]`. The boolean type is `Boolean`.
- `pipe(f1, f2, ...)(x)` applies `f1` first.
- JS-style names such as `toLowerCase` and `head` do not exist.

## Records

- Declare with `alias Name = { field :: Type }`. Literals are `{ field: value }`.
- Records are structurally typed but shape-exact. Different fields mean different types, with no subtyping.
- Only one `...` spread is allowed, in both `alias` definitions and record literals.
- Field access is `p.name`. As a function it is `.name(p)`, e.g. `pipe(.name, String.toLower)`.

## ADTs and matching

```mad
type Maybe a = Nothing | Just a
type Color = Hex(String) | RGB(Integer, Integer, Integer)

nextDay = (d) => where(d) {
  Mon => Tue
  Sun => Mon
}
```

- Lambda args can destructure: `(Book(_, _, tags)) => ...`.
- `List.find` returns `Maybe`.
- `map(f, Nothing)` stays `Nothing`.

## Imports

```mad
import IO from "IO"
import Maybe from "Maybe"
import { Just, Nothing } from "Maybe"
import type { Maybe } from "Maybe"
import { fn } from "./File"
import VV from "@/Version"
```

- A namespace and members cannot share one statement. `import Maybe, { Just } from "Maybe"` is invalid.
- `madlib.json` holds dependencies, C/C++ links, exports and `importAliases`. `@/` is the conventional alias for intra-project imports.
- `version.lock` pins exact dependency versions.

## Interfaces

- Prelude interfaces: `Functor`, `Applicative`, `Monad`, `MonadRec`, `Alternative`, `Bifunctor`, `Semigroup`/`Monoid`, `Scan`.
- Compiler-defined interfaces: `Eq`, `Comparable`, `Show`, `Json`.
- Interface methods are used bare: `map`, `chain`, `compare`, `show`, `toJson`. `List.map` and `Wish.map` are separate implementations of one contract.
- Module prefixes are for non-interface functions: `List.filter`, `String.split`, `Dict.get`, `Wish.fulfill`.
- Write `instance Json Package { ... }` in preference to bespoke encode functions.
- `derive` works only for `Comparable`. Write other instances by hand.

## Foreign interfaces

- Branch by target with `#iftarget js` / `#elseif llvm` / `#endif`, never at runtime. Declare the same exported signature in each branch.
- The fence `#- ... -#` must sit on a binding that has a Madlib type signature. Its contents are opaque to inference.
- Fenced values need a Madlib type at the boundary, or they evaluate to `{}`. Use `(#- expr -# :: String)` or a Madlib operation like `"" ++ #- expr -#`.
- `{Node}` and `{Browser}` segments subdivide JS code inside a fence.
- `extern "name"` needs an explicit type signature.
- Linked LLVM libraries are declared in `madlib.json` under `staticLibs`.

## Style

- Import names mirror the module: `import List from "List"`. The only shortenings are `Fn` for `Function` and `Dict` for `Dictionary`. Import `Maybe` by name.
- Everything is a pipe. Use `pipe(...)` chains of point-free stages. Name a lambda only if its value is used more than once or the chain is unreadable.
- No `|>` operator.
- Eta-reduce: `chain(fetchAll)`, not `chain((r) => fetchAll(r))`.
- Prefer pipes to nested application, so stages read in execution order.
- Put the data argument last. Use `$` as a placeholder when it isn't: `division($, 5)`.
- Combinators from `Function`: `when`, `unless`, `ifElse`, `complement`, `always`, `identity`, `equals`, `not`, `noop`.
- Use `??` for Maybe defaults in direct expressions (record fields, `where` branches, bindings): `row.tag ?? ""`. It cannot be a pipe stage.
- In pipes use `Maybe.fromMaybe(default)`.
- For debug output use `IO.pTrace("label", value)`. It pretty-prints and is `Show`-bound.

## Testing

- `Test` (prelude, run with `madlib test`) is for behaviour with setup and side effects. Bind assertions with `<-` inside `do`. Use `_ <-` for discarded ones. Prefer ending with `return {}` over returning the last assertion.
- `Study` (package) is for pure functions, as `#[input, expected]` tables. Specs are `<Thing>.spec.mad`, colocated with the module. Build a rig with `Study.report(Study.caseN2(fn))`. `caseN2` to `caseN7` adapt curried functions. Async variants are `asyncReport` and `asyncFail`.
- `study/Cli` is for executable output tests.
- Run specs before tagging a release.

```mad
Test.test("description", () => do {
  _ <- Test.assertEquals(expected, actual)
  return {}
})
```
