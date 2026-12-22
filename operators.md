# Operators: Haskell, PureScript, Scala → Madlib

`†` = not verified against source.

## Functions

| Meaning | Madlib | Haskell | PureScript | Scala |
|---|---|---|---|---|
| Invoke `f` and apply its output to invoke `g`  | `pipe(f, g)` | `f >>> g` | `f >>> g` | `f andThen g` |
| Invoke `g` and apply its output to invoke `f`  | `pipe(g, f)`| `g . f` | `g <<< f` | `g compose f` |
| Apply  | `f(x)` | `f $ x` | `f $ x` † | `f(x)` |
| Pipe a value| `pipe(f)(x)` | `x & f` | `x # f` † | `x.pipe(f)` †  |
| Placeholder  | `divide($, 5)` | `(/ 5)` | `(_ / 5)` | `_ / 5` † |

## Containers and effects

| Meaning | Madlib | Haskell | PureScript | Scala |
|---|---|---|---|---|
| Wrap| `of(x)`, `pure(x)` | `pure x` | `pure x` | `Some(x)` †  |
| Map | `map(f, m)`| `f <$> m` | `f <$> m` | `m.map(f)` † |
| Bind | `chain(f, m)`| `m >>= f` | `m >>= f` | `m.flatMap(f)` |
| Kleisli, `f` then `g` | `pipe(f, chain(g))` | `f >=> g` | `f >=> g` | `Kleisli(f) andThen Kleisli(g)` (Cats) † |
| Applicative apply  | `ap(mf, m)` | `mf <*> m` | `mf <*> m` | `mf.ap(m)` (Cats) † |
| Alternative  | `alt(a, b)`, `a <\|> b` | `a <\|> b` † | `a <\|> b` † | `a orElse b` |
| Maybe default  | `m ?? d`, `fromMaybe(d, m)` | `fromMaybe d m` † | `fromMaybe d m` † | `m.getOrElse(d)` |
| Bind in a block  | `<-` in `do` | `<-` in `do` | `<-` in `do` | `<-` in `for` † |

## Data and comparison

| Meaning | Madlib | Haskell | PureScript | Scala |
|---|---|---|---|---|
| Append  | `++`| `++`, `<>` † | `<>` † | `++` † |
| Prepend | `[x, ...xs]` † | `x : xs` † | `x : xs` † | `x :: xs` † |
| Not equal  | `!=` | `/=` † | `/=` † | `!=` † |
| Type annotation  | `::` | `::` | `::` | `:` † |

## False friends

| Symbol | Elsewhere | Madlib |
|---|---|---|
| `>>>` | composition (Haskell, PureScript) | bit operator |
| `>>` | sequence, discarding a result (Haskell †) | bit operator |
| `&` | pipe a value (Haskell) | bit operator |
| `^` | power (Haskell †) | bit operator |
| `$` | apply (Haskell, PureScript) | placeholder |

## Sources

- [Haskell Control.Category](https://hackage.haskell.org/package/base/docs/Control-Category.html)
- [Haskell Data.Function](https://hackage.haskell.org/package/base-4.21.0.0/docs/Data-Function.html)
- [PureScript Semigroupoid](https://github.com/purescript/purescript-prelude/blob/master/src/Control/Semigroupoid.purs)
- [PureScript Bind](https://github.com/purescript/purescript-prelude/blob/master/src/Control/Bind.purs)
- [Scala Function1](https://www.scala-lang.org/api/current/scala/Function1.html)
- [Scala Option](https://www.scala-lang.org/api/current/scala/Option.html)
- [Madlib prelude](https://github.com/madlib-lang/madlib/tree/master/prelude/__internal__)

