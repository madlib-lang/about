# Madlib projects by domain

This file is a temporary artifact and will eventually be superseded by the forthcoming [grimoire](https://github.com/brekk/grimoire).

◌ = unreleased

## Madlib Ecosystem
* [grimoire](https://github.com/brekk/grimoire) ◌ - Package registry
* [mad-at-json](https://github.com/brekk/mad-at-json) - `madlib.json` related utilities

## Interfaces
* [origami](https://github.com/brekk/origami) ◌ - Foldable interface: `foldMap`, `foldLeft`, `foldRight`
* [mutant](https://github.com/brekk/mutant) ◌ - Early trait-based, extensible definition system

## Testing
* [pyrite](https://github.com/brekk/pyrite) - Golden / snapshot testing
* [study](https://github.com/brekk/study) - Table-driven `#[input, output]` testing
* [exam](https://github.com/brekk/exam) - whim-based study: testing tooling for whims
* [outline](https://github.com/brekk/outline) ◌ - Automatically generate study table tests

## Logging and tags
* [clown-car](https://github.com/brekk/clown-car) - The essential add-on for integrating `party-bus`
* [freitag](https://github.com/brekk/freitag) - Ad-hoc, nestable, relatable tags, with a lookup
* [party-bus](https://github.com/brekk/party-bus) - The de facto standard for logging in Madlib

## Async, effects and timing
* [might](https://github.com/brekk/might) - Deferred, stack-safe side-effect modeling, based on PureScript's Effect
* [recess](https://github.com/brekk/recess) - Timers and intervals
* [whim](https://github.com/brekk/whim) - Asynchrony made easier: Wishes without the bad path
* [might-could](https://github.com/brekk/might-could) - Combine `might` and `whim` for deferred asynchrony and fibers

## State and functions
* [ranked](https://github.com/brekk/ranked) - Function arity with n-tuples, and memoization
* [utter](https://github.com/brekk/utter) - Finite state machines

## Text and parsing
* [copyedit](https://github.com/brekk/copyedit) - Levenshtein-Damerau / edit distance
* [madmarkdown-parser](https://github.com/madlib-lang/madmarkdown-parser) - markdown parser
* [madparser](https://github.com/madlib-lang/madparser) - Parser monad and combinators, similar to attoparsec
* [orthography](https://github.com/brekk/orthography) - String conversion and casing utilities
* [platemail](https://github.com/brekk/platemail) ◌ - Handlebars-based templating
* [radicle](https://github.com/brekk/radicle) ◌ - Word stemmer, to relate, relating, related, relatedly
* [sleuth](https://github.com/brekk/sleuth) ◌ - Regex testing
* [spirit-gum](https://github.com/brekk/spirit-gum) - Rule-based parsing of a file into in-memory entities
* [bespoke](https://github.com/brekk/bespoke) - Read and render JSON with custom sorting

## Data formats
* [sane](https://github.com/brekk/sane) ◌ - XML parsing
* [sviggies](https://github.com/brekk/sviggies) ◌ - Read and write SVG files

## Data structures and math
* [buttload](https://github.com/brekk/buttload) ◌ - Infinity constants and maximum limits
* [dye](https://github.com/brekk/dye) - Color space functions
* [invective](https://github.com/brekk/invective) - Vectors
* [nathan-brazil](https://github.com/brekk/nathan-brazil) ◌ - Markov chains
* [stash](https://github.com/brekk/stash) ◌ - LRU cache
* [succotash](https://github.com/brekk/succotash) - Matrices
* [hippo](https://github.com/brekk/hippo) ◌ - Heaps
* [qq](https://github.com/brekk/qq) ◌ - Double-ended queue / catlist

## Graphs
* [madgraph](https://github.com/brekk/madgraph) ◌ - Wrapper around Graphviz (DOT)
* [vizier](https://github.com/brekk/vizier) - Graphviz structures, with optional DOT output

## System and CLI tooling
* [clinic](https://github.com/brekk/clinic) - CLI display tooling
* [ensign](https://github.com/brekk/ensign) - Argument parsing, help autogeneration
* [jam](https://github.com/brekk/jam) - Save to a file on exit, read it on load
* [mad-efsw](https://github.com/brekk/mad-efsw) ◌ - Bindings to the efsw file-system watcher
* [sentinel](https://github.com/brekk/sentinel) ◌ - Uniform file-watching API over mad-efsw and a fenced `fs.watch`
* [shroud](https://github.com/brekk/shroud) - Process.exec but friendly
* [signage](https://github.com/brekk/signage) ◌ - Box geometries for the command line

## Web and UI
* [mad-spinneret](https://github.com/brekk/mad-spinneret) - Browser-based component rendering
* [madmarkdown-renderer](https://github.com/madlib-lang/madmarkdown-renderer) - Markdown renderer for MadUI
* [madreact](https://github.com/madlib-lang/madreact) ◌ - React wrapper
* [madserver](https://github.com/madlib-lang/madserver) - Minimal server library
* [madui](https://github.com/madlib-lang/madui) - Client library for web applications
* [strata](https://github.com/madlib-lang/strata) - Makes BEM easy

## Security
* [madjwt](https://github.com/madlib-lang/madjwt) - Signing and decoding JSON Web Tokens

## Databases
* [madpostgres](https://github.com/madlib-lang/madpostgres) - PostgreSQL interface based on libpq
* [madsqlite](https://github.com/madlib-lang/madsqlite) ◌ - SQLite bindings

## Graphics and engine bindings
* [madpanda3d](https://github.com/madlib-lang/madpanda3d) ◌ - Panda 3D bindings
* [madraylib](https://github.com/madlib-lang/MadRaylib) ◌ - Raylib bindings

## Developer tooling
* [capgras](https://github.com/brekk/capgras) - Locally links Madlib dependencies
* [carabiner](https://github.com/brekk/carabiner) ◌ - Pre-publish checks against downstream dependents
* [challenger](https://github.com/brekk/challenger) ◌ - whim-based test runner
* [craving](https://github.com/brekk/craving) - Converts a Madlib file into a directed graph of dependencies in DOT format
* [locksmith](https://github.com/brekk/locksmith) ◌ - Lockfile fixery
* [mad-literate](https://github.com/brekk/mad-literate) - Literate programming, runnable markdown with madlib inside
* [maddoc-cli](https://github.com/madlib-lang/maddoc-cli) - CLI for maddoc
* [maddoc](https://github.com/madlib-lang/maddoc) - Document generator for `madlib doc` JSON output
* [pilcrow](https://github.com/brekk/pilcrow) - Badges and spirit-gum rules for READMEs
* [rage](https://github.com/brekk/rage) ◌ - Interactive project wizard
* [safe-space](https://github.com/brekk/safe-space) - Detects whether a folder is a git repo, and whether it has uncommitted or unstaged changes
* [symbiote](https://github.com/brekk/symbiote) ◌ - Interpreter wrapper around `madlib` for project organization and inference
* [zest](https://github.com/brekk/zest) - File x-ray

## Domain-specific libraries and applications
* [clay](https://github.com/brekk/clay) ◌ - Comic image layout
* [diurnal](https://github.com/brekk/diurnal) ◌ - Daily practice tool
* [gambit](https://github.com/brekk/gambit) - French-suited playing cards
* [madchat](https://github.com/aboeglin/madchat) ◌ - Chat client
* [madlib-website](https://github.com/madlib-lang/madlib-website) ◌ - Official Madlib website
* [pickaxe](https://github.com/brekk/pickaxe) ◌ - Obsidian notes to website
* [twork](https://github.com/brekk/twork) ◌ - Job hunting

## Games
* [casey](https://github.com/brekk/casey) ◌ - Roguelike
* [dungeonaire](https://github.com/brekk/dungeonaire) ◌ - Madlib x dungeoneer
* [game-of-life](https://github.com/aboeglin/game-of-life) ◌ - Conway's Game of Life
* [madafuda](https://github.com/brekk/madafuda) ◌ - Flower cards
* [oh-madness](https://github.com/brekk/oh-madness) ◌ - Oh Hell / Contract Whist
* [petri-dish](https://github.com/brekk/petri-dish) ◌ - Turn-based game of cellular delights

## Simulation and generative experiments
* [dramaturge](https://github.com/brekk/dramaturge) ◌ - Monadic stream actors
* [mad-creatures](https://github.com/brekk/mad-creatures) ◌ - Pseudo-genetics with pseudo-random values
* [math-thematics](https://github.com/brekk/math-thematics) ◌ - Factors and cross products
* [poehler](https://github.com/brekk/poehler) ◌ - Weighted-behavior actors; does not currently compile
* [upright-citizen](https://github.com/brekk/upright-citizen) ◌ - Modeling weighted wants and needs

## Docs and learning
* [mad-docs](https://github.com/brekk/mad-docs) ◌ - Most detailed documentation for Madlib
* [mad-examples](https://github.com/brekk/mad-examples) ◌ - Common software problems solved with Madlib
* [mad-notes](https://github.com/brekk/mad-notes) ◌ - Obsidian notes about Madlib
* [tidepool](https://github.com/brekk/tidepool) ◌ - A Madlib build-along

## Internet of Things
* [hectic](https://github.com/brekk/hectic) ◌ - [Busy Bar](https://busy.app/products/busy-bar) IoT display integration
